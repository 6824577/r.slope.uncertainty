# r.slope.uncertainty

> 为 GRASS GIS 生成逐像元坡度不确定性地图：在投入坡度分级或选址分析前，先看 DEM 误差可能怎样影响坡度。

`r.slope.uncertainty` 是 GRASS GIS 8.x 的 Python 扩展。它通过蒙特卡洛模拟回答一个现有工具没有直接回答的问题：**如果 DEM 存在给定大小的垂直误差，每个位置的坡度可能会波动多少？**

- `r.slope.aspect` 只给出一份确定的坡度；
- `v.habitat.dem` 对确定坡度做分区统计；
- `r.dem.errprop`（GRASS 官方 addons 仓库，2026-08 加入）解决的是“两个 DEM 的高程变化是否显著”；
- 本模块输出的是**单 DEM 在给定垂直误差假设下的逐像元坡度分布一、二阶矩**（均值与标准差），是新的分析结果，而不是现有工具的批处理封装。

## 输出

| 输出 | 说明 |
|---|---|
| `<prefix>_mean` | `iterations` 次模拟的平均坡度（度，DCELL 栅格） |
| `<prefix>_std` | 坡度的样本标准差（度，DCELL 栅格）——主要的不确定性地图 |
| `<prefix>_report.json` | 输入、误差假设、模拟次数、随机种子、GRASS 版本、CRS、计算区域、时间戳与概要统计（写入当前工作目录） |

## 安装

### 从 GitHub 安装（Linux / macOS）

需要 GRASS GIS 8.x、`make`、`python3` 与 `numpy`：

```bash
g.extension extension=r.slope.uncertainty \
  url=https://github.com/6824577/r.slope.uncertainty/src/raster/r.slope.uncertainty
```

### 从本地源码目录安装（开发调试）

```bash
git clone https://github.com/6824577/r.slope.uncertainty.git
g.extension extension=r.slope.uncertainty \
  url=r.slope.uncertainty/src/raster/r.slope.uncertainty
```

> Windows 上 `g.extension` 不支持从本地源码或 Git 仓库编译安装，需要预编译 ZIP 包；也可以在已启动的 GRASS 会话中直接用 `python src/raster/r.slope.uncertainty/r.slope.uncertainty.py ...` 调用脚本。

### 卸载 / 更新

```bash
g.extension -r extension=r.slope.uncertainty
g.extension -f extension=r.slope.uncertainty \
  url=r.slope.uncertainty/src/raster/r.slope.uncertainty
```

## 使用示例

先进入一个**投影坐标系**的 GRASS 项目/mapset（经纬度与 XY 项目会被拒绝）：

```bash
grass /path/to/grassdata/utm_zone/PERMANENT

# 可选：将计算区域对齐到 DEM
g.region raster=dem@PERMANENT

# 核心命令
r.slope.uncertainty elevation=dem@PERMANENT sigma_z=0.5 \
  iterations=100 seed=42 prefix=unc

# 计算确定坡度，用于对照制图
r.slope.aspect elevation=dem@PERMANENT slope=slope_det format=degrees precision=DCELL

# 查看不确定性统计
r.univar map=unc_std
```

**对照图建议**：左图 `slope_det`（原始坡度），右图 `unc_std`（坡度标准差），共用同一色带刻度范围并标注 `sigma_z`、`iterations`、`seed`。例如：

```bash
r.colors map=slope_det color=viridis
r.colors map=unc_std   color=viridis
# 在 GRASS wxGUI 中并排加载两幅栅格，或导出 GeoTIFF 后用 QGIS/matplotlib 出图
r.out.gdal input=slope_det output=slope_det.tif format=GTiff
r.out.gdal input=unc_std   output=unc_std.tif   format=GTiff
```

## 参数

| 参数 | 默认值 | 说明 |
|---|---|---|
| `elevation` | 必填 | 输入高程栅格（CELL / FCELL / DCELL） |
| `sigma_z` | 必填 | DEM 垂直误差标准差，与高程单位一致；允许 `0` |
| `iterations` | `100` | 蒙特卡洛模拟次数，`2..10000` |
| `seed` | 随机 | 随机种子；省略时自动生成并写入 JSON 报告 |
| `prefix` | `unc` | 输出栅格与报告文件名前缀 |
| `zscale` | `1.0` | 高程→水平单位换算因子，透传给 `r.slope.aspect` |

## 方法与假设

对有效 DEM 像元 $i$，第 $k$ 次模拟：

$$z_i^{(k)} = z_i + \varepsilon_i^{(k)}, \quad \varepsilon_i^{(k)} \sim \mathcal{N}(0,\ \sigma_z^2)$$

其中 $\varepsilon_i^{(k)}$ **像元间相互独立**。每次用 `r.slope.aspect`（Horn 3×3，度）重算坡度 $s_i^{(k)}$，并用 Welford 在线算法累积样本均值与样本标准差（`ddof=1`）。不保存任何中间坡度图，内存占用与 `iterations` 无关。这一蒙特卡洛误差传播思路遵循 Oksanen & Sarjakoski (2005) 与 Raaflaub & Collins (2006)。

- **计算区域**：在临时区域中运行，精确对齐输入 DEM，结束后恢复用户原区域；
- **MASK**：`r.slope.aspect` 忽略 MASK，本模块在加噪前显式将活动 MASK 应用到 DEM；
- **NULL**：NULL 像元不参与扰动，结果保持 NULL；边缘与 NULL 邻域按 `r.slope.aspect` 默认语义输出 NULL；
- **可复现性**：使用 `numpy.random.default_rng(seed)`（PCG64），同一种子与同一 GRASS/NumPy 版本、同一区域下结果逐像元一致。

### 重要声明

> **第一版是给定误差假设下的敏感性评估，不等同于真实精度报告。**
> 真实 DEM 的垂直误差通常具有空间相关性，且可能随地形、坡度、数据源而变化（Hunter & Goodchild, 1997; Oksanen & Sarjakoski, 2005）；本版本假设恒定 `sigma_z` 与像元间独立误差。由于忽略了空间相关性，独立误差情形**不能当作最坏情况**：Oksanen & Sarjakoski (2005) 指出，当 DEM 误差的自相关尺度接近坡度计算窗口大小时坡度误差最大。因此本模块给出的不确定性相对于真实（相关的）误差场**既可能被低估、也可能被高估**，方向取决于真实 DEM 误差的相关结构。请勿将 `unc_std` 直接当作 DEM 的实测精度或法定的误差界。

### 默认迭代次数与平地偏差

- **`iterations=100` 的理由**：这是运行时间与抽样精度的折中。样本标准差的相对抽样误差在 100 次时约 7%、500 次时约 3%（正态分布下样本标准差的相对标准误大致按 `1/sqrt(2*(n-1))` 递减）。需要更平滑的 `unc_std` 图时请增大 `iterations`。
- **平地正偏差**：在近似平坦的地形上，`<prefix>_mean`（平均坡度）存在正偏差——对平面加入零均值噪声会产生虚假的正坡度，使坡度量的期望值高于真实值。

路线图：空间相关误差、空间变化的 `sigma_z` 栅格、坡度分级越界概率与分区汇总、坡向/曲率扩展。

## 测试

```bash
# 合成数据测试（平面/平地、零误差收敛、同种子可复现、区域恢复、清理）
# conftest.py 会自动创建临时 GRASS 项目，无需预先启动 GRASS 会话
python -m pytest -v src/raster/r.slope.uncertainty/tests
```

## 参考文献

- Horn, B. K. P. (1981). Hill Shading and the Reflectance Map. *Proceedings of the IEEE*, 69(1):14-47. DOI: 10.1109/PROC.1981.11918.（`r.slope.aspect` 所用 3×3 差分公式，见 [GRASS 手册](https://grass.osgeo.org/grass-stable/manuals/r.slope.aspect.html)）
- Welford, B. P. (1962). Note on a Method for Calculating Corrected Sums of Squares and Products. *Technometrics*, 4(3):419-420. DOI: 10.1080/00401706.1962.10490022.
- Hunter, G. J., & Goodchild, M. F. (1997). Modeling the Uncertainty of Slope and Aspect Estimates Derived from Spatial Databases. *Geographical Analysis*, 29(1):35-49. DOI: 10.1111/j.1538-4632.1997.tb00944.x.
- Oksanen, J., & Sarjakoski, T. (2005). Error propagation of DEM-based surface derivatives. *Computers & Geosciences*, 31(8):1015-1027. DOI: 10.1016/j.cageo.2005.02.014.
- Raaflaub, L. D., & Collins, M. J. (2006). The effect of error in gridded digital elevation models on the estimation of topographic parameters. *Environmental Modelling & Software*, 21(5):710-732. DOI: 10.1016/j.envsoft.2005.02.003.
- GRASS Development Team. [r.dem.errprop addon manual](https://grass.osgeo.org/grass-stable/manuals/addons/r.dem.errprop.html), [v.habitat.dem addon manual](https://grass.osgeo.org/grass-stable/manuals/addons/v.habitat.dem.html).

更完整的来源与时间核查见 [DESIGN.md](DESIGN.md) 第 9 节。

## 许可证

GNU General Public License v2 or later (GPL-2.0-or-later) — 见 [LICENSE](LICENSE)。
