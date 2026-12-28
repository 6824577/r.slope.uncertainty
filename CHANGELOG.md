# 变更说明

## 2026-12-28 — 按官方模式修复 pytest 测试会话

对应 PR #1965 CI：`main`、`releasebranch_8_5`、`releasebranch_8_6` 三个
Python 3.11 job 在 `pytest` 阶段因 `OSError: Cannot find the executable
g.region` 失败——官方 CI 直接对 `tests/` 运行 pytest，不预先进入 GRASS
会话。

### 变更

- 新增 `tests/conftest.py`：沿用官方 `r.dem.errprop` 等模块的模式，用
  `gs.create_project()` + `gs.setup.init()` 自举临时投影项目（EPSG:32633）
  并生成合成 DEM；兼容 8.4 的 `SessionHandle`（无 `.env` 属性）。
- 重写 `tests/test_r_slope_uncertainty.py` 为 pytest 函数 + `session` fixture，
  所有 GRASS 调用显式传入 `session.env`，报告写入 `tmp_path`；
  用子进程 pygrass 读取栅格，避免 Windows 上 C 库不继承当前进程环境变量
  的限制。9 项测试断言与之前等价。
- 更新 `README.md` 测试命令为 `python -m pytest -v ...`。

### 验证

- GRASS 8.6.0、无预先 GRASS 会话：`pytest --verbose -ra` 9/9 通过（77 s）。
- `pre-commit run --all-files`：13 Passed、3 Skipped、0 Failed。
- `main`（Python 3.11）的 5 个 `UNEXPECTED SUCCESS` 来自官方既有
  `r.green.gshp/libgshp/testsuite/test_gpot.py`，与本模块无关。

## 2026-12-28 — 接入 pre-commit 代码质量检查

对应提交：`bfdfd9e`（个人仓库 `6824577/r.slope.uncertainty`）、
`35b5e40`（`OSGeo/grass-addons` PR #1965 分支）

### 新增

- `.pre-commit-config.yaml`：与 `OSGeo/grass-addons`（`grass8` 分支）同源的
  16 项 hook，覆盖 `pre-commit-hooks` v6.0.0、`ruff` v0.15.17、
  `markdownlint-cli` v0.48.0、`flake8` 7.3.0、`yamllint` v1.38.0、
  `editorconfig-checker` v3.7.0。`markdownlint-fix` 排除中文项目文档
  `README.md` / `DESIGN.md` / `CHANGELOG.md`，模块手册 `.md` 仍受官方
  80 列规则约束。
- 配套规则文件：`.editorconfig`、`.flake8`、`.markdownlint.yml`、
  `.yamllint`、`pyproject.toml`（ruff 配置）、`.gitattributes`，
  均取自官方 `grass8` 分支，未修改官方规则内容。

### 变更

- `r.slope.uncertainty.py`、`tests/test_r_slope_uncertainty.py`：
  按 `ruff-format` 统一代码格式（116 行新增、41 行删除，均为排版调整，
  算法、接口与输出不变）。
- `DESIGN.md`、`src/raster/r.slope.uncertainty/r.slope.uncertainty.md`：
  `markdownlint-fix` 将裸 URL 规范为 `<https://...>` 形式，引用内容与
  时间不变。

### 验证

- `pre-commit run --all-files`：13 Passed、3 Skipped（仓库无对应的
  JSON/XML/符号链接文件）、0 Failed。
- GRASS GIS 8.6.0 回归测试：
  `python -m unittest discover -s src/raster/r.slope.uncertainty/tests -v`
  → 9/9 通过（68.99 s）。

### 同步范围

- 个人仓库 `main`：上述 11 个变更文件已推送。
- 官方 PR #1965 分支：同步模块 `.py`、手册 `.md`、测试 `.py` 共 3 个
  文件，并更新 PR 描述中的测试版本为 8.4.2 / 8.5.0 / 8.6.0。

### 当前状态

PR #1965 为 `open`、`mergeable_state: blocked`，尚无 CI check runs，
等待维护者审查与工作流触发。

## 前序基线（2026-12-24）

- `919014d`：按 `OSGeo/grass-addons` 官方目录结构建立
  `src/raster/r.slope.uncertainty/`，许可采用 GPL-2.0-or-later，
  提交 PR #1965；9 项合成数据测试在 8.4.2 / 8.5.0 / 8.6.0 全部通过。
- `cfe3741`：按审核意见补充 Hunter & Goodchild (1997)、
  Oksanen & Sarjakoski (2005)、Raaflaub & Collins (2006) 三条方法学
  文献至手册与说明文档，并回复审核。
