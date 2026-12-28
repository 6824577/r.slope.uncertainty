# r.slope.uncertainty 严谨设计说明书

> 面向 GRASS GIS 8.x 的 Python 扩展：在给定 DEM 垂直误差假设下，通过蒙特卡洛模拟输出逐像元坡度不确定性地图。

---

## 1. 问题定义与定位

### 1.1 要回答的问题

`r.slope.aspect` 对单个 DEM 给出一份**确定性**坡度图，但不回答：

> 如果 DEM 每个像元的高程存在标准差为 `sigma_z` 的误差，每个位置的坡度会波动多少？

`r.slope.uncertainty` 把 DEM 垂直误差作为随机输入，把坡度作为随机变量，输出坡度的**期望（均值）**与**离散度（标准差）**，供坡度分级、选址、阈值判定等下游分析评估敏感性。

### 1.2 与现有工具的关系（不重复）

| 工具 | 输入 | 输出 | 与本模块的区别 |
|---|---|---|---|
| `r.slope.aspect`（核心） | 单一 DEM | 确定性坡度/坡向/曲率 | 无误差传播 |
| `v.habitat.dem`（扩展） | DEM + 矢量 | 确定性坡度的分区统计 | 不做误差传播、不逐像元 |
| `r.dem.errprop`（官方 addons 仓库，2026-08 加入） | DoD（两期 DEM 之差）+ 1σ 误差栅格 | `sigma_DoD`、LoD、z-score、p-value、显著性分类 | 回答“两期高程变化是否显著”，不是单 DEM 的坡度不确定性 |
| **本模块** | 单 DEM + 恒定 `sigma_z` | `<prefix>_mean`、`<prefix>_std`、`<prefix>_report.json` | 逐像元坡度分布的一、二阶矩 |

结论：产出的是**新的分析结果**，不是现有模块的批处理封装。

### 1.3 第一版边界（明确的非目标）

- 单个 DEM、单个恒定 `sigma_z`；
- 像元间误差**相互独立**、同分布、零均值高斯：`ε_i ~ N(0, sigma_z²)`；
- 只研究坡度（度），不涉及坡向、曲率、水文或分区汇总；
- 这是**给定误差假设下的敏感性评估**，不等同于 DEM 真实精度报告，也不构成对真实地形不确定性的统计推断；
- 不含空间相关误差（后续版本）、不含分区汇总（后续版本）、不含多线程并行（后续版本）。

---

## 2. 统计模型与算法

### 2.1 数学定义

设有效 DEM 像元集合为 $\Omega$，原始高程 $z_i$，加入第 $k$ 次独立扰动：

$$
z_i^{(k)} = z_i + \varepsilon_i^{(k)}, \qquad \varepsilon_i^{(k)} \stackrel{\text{i.i.d.}}{\sim} \mathcal{N}(0,\ \sigma_z^2)
$$

NULL（无数据或被 MASK 排除）像元保持 NULL，不参与扰动与统计。

对每次扰动调用 `r.slope.aspect` 计算坡度（Horn 3×3 差分，单位：度）：

$$
s_i^{(k)} = \text{slope}\!\left(z^{(k)}\right)_i
$$

对每个像元在线累积样本均值与中心二阶矩（Welford 算法，$k = 1,\dots,N$）：

$$
\bar{s}_i^{(k)} = \bar{s}_i^{(k-1)} + \frac{s_i^{(k)} - \bar{s}_i^{(k-1)}}{k}
$$
$$
M_{2,i}^{(k)} = M_{2,i}^{(k-1)} + \left(s_i^{(k)} - \bar{s}_i^{(k-1)}\right)\left(s_i^{(k)} - \bar{s}_i^{(k)}\right)
$$

输出：

- `unc_mean` = $\bar{s}_i^{(N)}$
- `unc_std` = $\sqrt{M_{2,i}^{(N)} / (N - 1)}$（样本标准差，`ddof=1`）

> **为何用 Welford 而非 E[x²] - E[x]²**：后者在坡度值较大且方差较小时会发生灾难性相消，导致方差为负或精度严重损失；Welford 数值稳定，且无需保存全部 $N$ 份坡度图，内存为 $O(\text{rows} \times \text{cols})$ 而非 $O(N \cdot \text{rows} \times \text{cols})$。

### 2.2 关于“原始坡度”的语义

第 0 次模拟不是原始 DEM，而是第一次独立扰动。原始确定坡度不在本次输出中；如需对照，用户可单独运行 `r.slope.aspect elevation=dem slope=slope_det`。这一设计保证 `unc_mean` 与 `unc_std` 来自同一组 $N$ 个独立同分布样本，统计量自洽。

### 2.3 `sigma_z = 0` 的退化情形

当 `sigma_z = 0` 时，每次扰动都等于原始 DEM，故 `unc_mean` 等于确定性坡度，`unc_std = 0`。这是单元测试中“误差趋近于零时结果趋近确定坡度”的严格可验证情形。

---

## 3. 接口契约

### 3.1 参数表（ `#%` g.parser 头）

| 参数 | 类型 | 必填 | 默认 | 取值约束 | 说明 |
|---|---|---|---|---|---|
| `elevation` | raster | 是 | — | 必须为当前项目/mapset 搜索路径中存在的栅格 | 输入 DEM，CELL/FCELL/DCELL 均可 |
| `sigma_z` | double | 是 | — | `>= 0` | DEM 垂直误差标准差，单位与高程一致；作用于 `zscale` 之前 |
| `iterations` | integer | 否 | `100` | `2..10000` | 蒙特卡洛模拟次数；下限 2 是因为 `ddof=1` |
| `seed` | integer | 否 | 随机 | `>= 0` | 随机种子；省略时自动生成并写入 JSON 报告，保证事后可复现 |
| `prefix` | string | 否 | `unc` | `G_legal_filename`，非 `NULL` | 输出栅格与报告文件名前缀 |
| `zscale` | double | 否 | `1.0` | `> 0` | 透传给 `r.slope.aspect` 的高程→水平单位换算因子 |

标准 `--overwrite` / `--verbose` / `--quiet` 由 `g.parser` 自动提供，**不自定义额外 flag**，保持第一版接口精简。

### 3.2 输出

| 输出 | 类型 | 位置 | 说明 |
|---|---|---|---|
| `<prefix>_mean` | GRASS DCELL 栅格 | 当前 mapset | $N$ 次模拟的平均坡度（度） |
| `<prefix>_std` | GRASS DCELL 栅格 | 当前 mapset | $N$ 次模拟的坡度样本标准差（度），主要不确定性图 |
| `<prefix>_report.json` | JSON 文件 | 当前工作目录 | 输入、误差假设、模拟次数、种子、GRASS 版本、CRS、区域、时间戳、概要统计 |

> 报告文件落在当前工作目录而非 mapset 目录，是为了让 `prefix` 同时决定栅格与报告名，且便于脚本化收集；完整路径记录在 JSON 的 `outputs.report` 字段中。

### 3.3 概念命令

```bash
r.slope.uncertainty elevation=dem@PERMANENT sigma_z=0.5 \
  iterations=100 seed=42 prefix=unc
```

---

## 4. 关键 GRASS 语义与工程决策

以下决策依据官方手册，并在 GRASS 8.4.2 与 8.5.0 上实测确认：

### 4.1 投影坐标系校验

`r.slope.aspect` 的 Horn 3×3 差分假定水平与垂直坐标具有线性长度单位；在经纬度（度）或 XY 未投影坐标下计算坡度没有物理意义。

使用 `proj_shell_info()` 解析 PROJ 信息：GRASS 8.5 起 `-g` 已弃用，故优先 `g.proj -p format=shell`，若模块报错（8.0–8.4 不支持 `format=`）则回退 `g.proj -g`。两版本输出键完全一致，已在 8.4.2 与 8.5.0 实测。

- `proj` 为 `ll`（经纬度）、`xy`（未投影）或缺失 → `gs.fatal()` 拒绝执行；
- `unit` / `units` 为角度单位（degree/degrees 等）→ 拒绝执行；
- 其余视为投影坐标系，将 `name`、`proj`、`srid`、`units`、`meters` 记入 JSON 报告。

### 4.2 计算区域隔离与对齐（含 GRASS 8.4/pygrass 实测陷阱）

1. 用 `g.region -u save=<tmp_region>` 保存用户当前 `WIND`；
2. 执行 `g.region raster=<elevation>`，使当前 `WIND` 边界与分辨率**精确对齐输入 DEM**，避免重采样与亚像元错位；
3. **在区域对齐之后才延迟导入 `grass.pygrass.raster`**：pygrass 在模块导入时通过 `G_gisinit` 把 C 库窗口从 `WIND` 读入并缓存；在 GRASS 8.4 上该窗口**不响应** `WIND_OVERRIDE` / `GRASS_REGION`，若在对齐前导入 pygrass，会出现「子进程生成 100×100 栅格、Python 侧仍按旧 30×30 窗口读行」的错误（`request for row 30 is outside region`）；
4. `finally` 中用 `g.region region=<tmp_region>` 恢复用户原始计算区域，并删除临时区域文件；
5. 调用 `r.slope.aspect` 时传 `-a`（不再次对齐区域），保证 DEM、扰动 DEM、坡度图三者的 `(rows, cols)` 与数组索引严格一一对应。

### 4.3 MASK 与 NULL 语义（重要陷阱）

- 官方手册明确：`r.slope.aspect` **忽略当前 MASK**；而 `r.mapcalc` 在读取栅格时**遵循 MASK**。
- 处理策略：先以 `r.mapcalc "<tmp_dem> = double(<elevation>@<mapset>)"` 生成 DCELL 基准 DEM。由于 `r.mapcalc` 读取输入时应用 MASK，且 DCELL 的 NULL 在 NumPy 中表现为 `NaN`，因此**一次读取即同时获得“有效 DEM 值”与“有效/MASK 掩码”**。
- 若检测到活动 MASK（`gs.find_file("MASK", element="cell")`），发出警告说明 MASK 已显式应用到 DEM，以弥补 `r.slope.aspect` 忽略 MASK 的行为。
- 扰动时：仅对 `~np.isnan(dem)` 的像元加噪，其余写 `NaN`（GRASS DCELL NULL）。
- `r.slope.aspect` 默认（GRASS 8.4–8.6 手册一致）不对边缘及 NULL 邻域像元计算坡度，输出 nodata；第一版不启用 `-e`，保证原始坡度与每次模拟坡度语义一致。若某像元在任一次模拟中坡度为 NULL，则输出 `unc_mean` / `unc_std` 为 NULL。

### 4.4 数据类型与随机扰动实现

- 基准 DEM 统一转为 DCELL（`double()`），规避 CELL 的 `INT_MIN` NULL 特例与 FCELL 精度损失；
- 坡度输出 `precision=DCELL`、`format=degrees`，减少量化误差；
- 噪声用 `numpy.random.default_rng(seed)`（PCG64，跨版本流稳定），逐行生成 `rng.normal(0.0, sigma_z, size=cols)`，配合 `grass.pygrass.raster.RasterRow` + `Buffer` 流式写栅格；
- 每次模拟写临时栅格 `tmp_pert`，调用 `r.slope.aspect` 得 `tmp_slope`，再逐行读回并 Welford 累加；随后覆盖下一次模拟，**不保留历史坡度图**；
- 内存占用约 `3 × rows × cols × 8 bytes`（DEM + mean + M2）+ 单行缓冲，与 `iterations` 无关。

### 4.5 预检与原子性

在任何输出落地前完成全部前置校验：

1. `g.parser` 类型/范围校验；
2. 投影校验；
3. 输入 DEM 存在性（`gs.find_file`）；
4. 数值与命名合法性（`sigma_z >= 0`、`iterations >= 2`、`seed >= 0`、`zscale > 0`、`gs.legal_name(prefix)`）；
5. 输出栅格重名检查：若 `<prefix>_mean` 或 `<prefix>_std` 已存在且未设置 `GRASS_OVERWRITE=1`，直接 `gs.fatal()`，避免覆盖或半途失败；
6. DEM 有效像元数 > 0，且有效值全部有限（拒绝 Inf）。

### 4.6 临时资源清理

- 临时栅格名由 `gs.tempname(8)` 生成，集中登记在 `temp_maps` 列表；
- 内层 `try ... finally` 中统一 `g.remove -f type=raster name=<全部临时栅格>`（忽略清理异常但给出警告），确保任何失败路径都不残留临时图层；
- 外层 `try ... finally` 恢复并删除保存的原计算区域。

### 4.7 进度与日志

- `gs.percent(i + 1, iterations, 1)` 输出 1% 粒度进度；
- `--quiet` / `--verbose` 由 GRASS 环境自动传递到子模块；
- 关键决策（MASK、自动生成种子、有效像元数、区域对齐）用 `gs.message` / `gs.warning` 输出，便于排错。

---

## 5. JSON 报告结构（v1）

```json
{
  "module": "r.slope.uncertainty",
  "module_version": "1.0.0",
  "timestamp_utc": "2026-12-24T12:00:00+00:00",
  "grass_version": "8.4.2",
  "inputs": {
    "elevation": "dem@PERMANENT",
    "sigma_z": 0.5,
    "iterations": 100,
    "seed": 42,
    "seed_generated": false,
    "zscale": 1.0,
    "prefix": "unc"
  },
  "assumptions": {
    "error_model": "independent zero-mean Gaussian per cell",
    "error_spatial_correlation": "none",
    "sigma_spatially_constant": true,
    "slope_algorithm": "r.slope.aspect (Horn 3x3, format=degrees, precision=DCELL, flags=a)",
    "std_ddof": 1,
    "rng": "numpy.random.default_rng (PCG64)",
    "disclaimer": "Sensitivity analysis under the stated error assumption; not a DEM accuracy assessment."
  },
  "crs": {"name": "...", "proj": "utm", "srid": "EPSG:32633", "units": "meters"},
  "region": {"north": 0.0, "south": -100.0, "east": 100.0, "west": 0.0,
             "nsres": 1.0, "ewres": 1.0, "rows": 100, "cols": 100},
  "mask_active": false,
  "outputs": {
    "mean": "unc_mean",
    "std": "unc_std",
    "report": "/abs/path/to/unc_report.json"
  },
  "summary": {
    "valid_cells": 10000,
    "mean_of_slope_mean_deg": 12.345,
    "max_unc_std_deg": 3.21,
    "mean_unc_std_deg": 1.10
  }
}
```

---

## 6. 目录结构与打包

模块目录采用 GRASS 官方 addons 仓库（`OSGeo/grass-addons`）约定的 `src/<category>/<tool>/` 布局，便于直接向官方库提交：

```
r.slope.uncertainty/
├── README.md                     # 定位、安装、示例、假设与免责声明
├── DESIGN.md                     # 本设计说明书
├── LICENSE                       # GPL-2.0-or-later
└── src/raster/r.slope.uncertainty/
    ├── r.slope.uncertainty.py    # 唯一核心脚本（#% 头 + 实现）
    ├── r.slope.uncertainty.md    # GRASS Markdown 手册页
    ├── r.slope.uncertainty.html  # 与 .md 同步的 HTML 手册页
    ├── Makefile                  # MODULE_TOPDIR / PGM，Script.make
    ├── CMakeLists.txt            # build_addon（CMake 构建）
    └── tests/
        └── test_r_slope_uncertainty.py
```

安装方式（Linux/macOS 本地源码或 GitHub；Windows 需预编译 ZIP 或 GRASS 内置 Python 环境直接执行脚本）：

```bash
g.extension extension=r.slope.uncertainty \
  url=https://github.com/6824577/r.slope.uncertainty/src/raster/r.slope.uncertainty
```

---

## 7. 验证方案

| 测试 | 构造 | 期望 |
|---|---|---|
| T1 零误差收敛 | 合成倾斜平面 + `sigma_z=0` | `unc_mean` 与 `r.slope.aspect` 确定坡度逐像元一致；`unc_std` 全为 0 |
| T2 小误差收敛 | 合成倾斜平面 + `sigma_z=1e-6` | `unc_std` 远小于 1e-3 度，`unc_mean` 接近确定坡度 |
| T3 种子可复现 | 同一 DEM、种子 42 运行两次 | `unc_mean` / `unc_std` 逐像元完全一致（bit-exact） |
| T4 平地行为 | 常数高程平面 + `sigma_z>0` | 模拟坡度 > 0 且 `unc_std > 0`（噪声引入非零坡度），边缘/NULL 语义正确 |
| T5 NULL 传播 | DEM 中挖空洞 | 空洞及 3×3 邻域（无 `-e`）输出为 NULL，不抛异常 |
| T6 区域恢复 | 运行前 `g.region` 设为特定范围 | 运行后 `g.region -g` 与运行前完全一致 |
| T7 临时栅格清理 | 运行前后 `g.list type=raster` | 无 `tmp_*` 残留 |
| T8 非法输入 | 经纬度项目 / `sigma_z=-1` / `iterations=1` / 输出重名 | 报错退出，且不产生输出栅格 |
| T9 元数据完整性 | 检查 `<prefix>_report.json` | 包含输入、误差假设、次数、种子、GRASS 版本、时间戳、CRS、区域 |

合成平面坡度解析值：若 $z(x,y) = a x + b y$，则 $\theta = \arctan\sqrt{a^2 + b^2}$（度），可作为独立解析校验基准。

**实测结果**：

| 环境 | Python / NumPy | 结果 |
|---|---|---|
| GRASS GIS 8.4.2 / Windows | 3.12 / 1.26 | 9/9 通过；`--help` 正常；EPSG:4326 正确拒绝 |
| GRASS GIS 8.5.0 / Windows | 3.14 / 2.5 | 9/9 通过；`--help` 正常；EPSG:4326 正确拒绝 |

两个版本均通过 `grass --tmp-project EPSG:32633 --exec python -m unittest discover -s tests -v` 验证，证明插件对 8.4→8.5 的 `g.proj` 接口变更与 NumPy 2.x 均保持兼容。

---

## 8. 后续版本路线图（非 v1 范围）

- v1.1：可选 `-e` 透传、颜色表、可选 `report` 输出路径；
- v2.0：空间相关误差（高斯随机场 / `r.random.cells` 或协方差模型）；
- v2.1：误差栅格 `sigma_raster` 取代恒定 `sigma_z`；
- v3.0：坡度分级越界概率（`P(slope > threshold)`）与分区汇总（对接 `v.habitat.dem` 思路）；
- v3.1：扩展至坡向、曲率等地形指标。

---

## 9. 参考文献与来源核查

以下条目于 2026-12-24 逐条核对，均为真实存在的公开来源。

| 来源 | 时间 | 用途 | 核实地址 |
|---|---|---|---|
| Horn, B. K. P. (1981). Hill Shading and the Reflectance Map. *Proceedings of the IEEE*, 69(1):14-47 | 1981-01 | `r.slope.aspect` 采用的 3×3 一阶差分公式（官方手册 NOTES 明确写明 "Horn's formula is used" 并列出此文献） | <https://grass.osgeo.org/grass85/manuals/r.slope.aspect.html> |
| Welford, B. P. (1962). Note on a Method for Calculating Corrected Sums of Squares and Products. *Technometrics*, 4(3):419-420, DOI 10.1080/00401706.1962.10490022 | 1962-08 | 在线均值与中心二阶矩递推 | <https://doi.org/10.1080/00401706.1962.10490022> |
| Hunter, G. J., & Goodchild, M. F. (1997). Modeling the Uncertainty of Slope and Aspect Estimates Derived from Spatial Databases. *Geographical Analysis*, 29(1):35-49, DOI 10.1111/j.1538-4632.1997.tb00944.x | 1997-01 | 空间自相关 DEM 误差模型；说明坡度/坡向误差依赖误差的空间结构，也是"空间相关误差"声明的依据 | <https://doi.org/10.1111/j.1538-4632.1997.tb00944.x> |
| Oksanen, J., & Sarjakoski, T. (2005). Error propagation of DEM-based surface derivatives. *Computers & Geosciences*, 31(8):1015-1027, DOI 10.1016/j.cageo.2005.02.014 | 2005-10 | 解析与蒙特卡洛传播 DEM 误差到坡度/坡向；指出误差相关长度接近坡度计算窗口时误差最大 | <https://doi.org/10.1016/j.cageo.2005.02.014> |
| Raaflaub, L. D., & Collins, M. J. (2006). The effect of error in gridded digital elevation models on the estimation of topographic parameters. *Environmental Modelling & Software*, 21(5):710-732, DOI 10.1016/j.envsoft.2005.02.003 | 2006-05 | 相关/不相关误差下的蒙特卡洛模拟；坡度窗口邻域数越多，对 DEM 误差越不敏感 | <https://doi.org/10.1016/j.envsoft.2005.02.003> |
| GRASS Development Team, *r.slope.aspect* manual (GRASS 8.4 / 8.5 / 8.6) | 8.5.0 发布于 2026-05-08；8.6.0 发布于 2026-12-16 | `-a`、`-e`、`precision=DCELL`、`MASK` 忽略、边缘/NULL 语义 | <https://grass.osgeo.org/grass-stable/manuals/r.slope.aspect.html> |
| GRASS Development Team, *g.proj* manual (GRASS 8.5) | 2026-05-08 起 | `-g` 弃用、改用 `format=shell` | <https://grass.osgeo.org/grass85/manuals/g.proj.html> |
| White, C. T. (NC State University), *r.dem.errprop* addon manual | 首次提交 2026-08-20（commit d08d385，属 `r.dem` 工具集） | 与 DoD 显著性传播的边界区分 | <https://grass.osgeo.org/grass85/manuals/addons/r.dem.errprop.html> |
| *v.habitat.dem* addon manual | GRASS 7 时期已有；GRASS 7.2 手册已收录 | 与确定性坡度分区统计的边界区分 | <https://grass.osgeo.org/grass85/manuals/addons/v.habitat.dem.html> |
| GRASS 8.5.0 release notes | 2026-05-08 | `g.proj format=shell`、`grass.tools`、Python 3.10+ 等变更 | <https://github.com/OSGeo/grass/releases/tag/8.5.0> |

说明：`r.dem.errprop` 与 `v.habitat.dem` 均位于官方扩展仓库 `OSGeo/grass-addons`，不是核心发行版内置模块；文档中的“官方扩展”均按此含义使用。
