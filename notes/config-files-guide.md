# 配置文件说明

本文档记录项目中各配置文件的作用与关键配置项。

---

## `.gitignore`

**作用**：告诉 Git 哪些文件/目录不需要版本控制。

| 规则 | 说明 |
|---|---|
| `__pycache__/`、`*.pyc` | Python 字节码缓存 |
| `venv/`、`.venv/` | 虚拟环境目录（体积大，不应提交） |
| `.ipynb_checkpoints/` | Jupyter 自动生成的检查点 |
| `.vscode/`、`.idea/` | IDE 配置（每个人可能不同） |
| `data/raw/*`、`data/processed/*` | 数据文件通常较大，不提交 |
| `.env` | 环境变量文件，可能含敏感信息 |
| `.pytest_cache/`、`.mypy_cache/` | 工具缓存目录 |

> `!data/raw/.gitkeep` 是例外规则——允许 `.gitkeep` 占位文件被提交，确保空目录能被 Git 追踪。

---

## `.editorconfig`

**作用**：跨编辑器统一代码风格。VS Code、JetBrains、Sublime 等主流编辑器均原生支持或可通过插件支持。

| 配置项 | 值 | 说明 |
|---|---|---|
| `indent_style` | space | 使用空格缩进 |
| `indent_size` | 4 | 缩进宽度 4 格 |
| `end_of_line` | lf | 统一使用 LF 换行符 |
| `charset` | utf-8 | 文件编码 UTF-8 |
| `trim_trailing_whitespace` | true | 保存时自动删除行尾空格 |
| `insert_final_newline` | true | 文件末尾插入空行 |

特殊规则：
- `.md` 文件不删除行尾空格（Markdown 中用两个空格表示换行）
- `.yml`/`.yaml` 缩进为 2 格（YAML 惯例）
- `Makefile` 必须使用 Tab 缩进（语法要求）

---

## `pyproject.toml`

**作用**：Python 项目的"一站式"配置文件。定义项目元信息、构建系统和各工具的配置。

### `[project]` — 项目元信息

```toml
name = "python-for-beginning"       # 包名
version = "0.1.0"                    # 版本号
requires-python = ">=3.10"           # 最低 Python 版本要求
```

### `[build-system]` — 构建系统

指定打包工具（setuptools），使项目可通过 `pip install -e .` 以可编辑模式安装。

### `[tool.pytest.ini_options]` — pytest 配置

```toml
testpaths = ["tests"]   # 测试文件所在目录
```

### `[tool.ruff]` — Ruff 配置

Ruff 是一个极快的 Python linter + 格式化工具（替代 flake8 + isort + black 的组合）：

```toml
line-length = 100                    # 每行最大字符数
select = ["E", "F", "I", "N", "W"]  # 启用的规则集：
                                     # E: pycodestyle 风格错误
                                     # F: PyFlakes 逻辑错误
                                     # I: isort 导入排序
                                     # N: pep8-naming 命名规范
                                     # W: pycodestyle 警告
```

### `[tool.mypy]` — mypy 配置

mypy 是 Python 的静态类型检查器：

```toml
ignore_missing_imports = true  # 忽略缺少类型提示的第三方库
```

---

## `requirements.txt`

**作用**：记录项目运行所需的核心依赖及版本范围。

| 包 | 版本 | 用途 |
|---|---|---|
| `numpy` | ≥1.24 | 高性能数值计算 |
| `pandas` | ≥2.0 | 数据分析与处理 |
| `matplotlib` | ≥3.7 | 基础数据可视化 |
| `seaborn` | ≥0.12 | 统计图表（基于 matplotlib） |
| `jupyter` | ≥1.0 | Jupyter Notebook 核心 |
| `ipykernel` | ≥6.0 | Jupyter 的 Python 内核 |
| `scikit-learn` | ≥1.3 | 机器学习算法库 |

安装方式：`pip install -r requirements.txt`

> 版本号前的 `>=` 表示"不低于该版本"，pip 会自动安装满足条件的最新版。

---

## `requirements-dev.txt`

**作用**：在 `requirements.txt` 基础上增加开发/测试工具。

第一行 `-r requirements.txt` 会先引入运行依赖，再追加以下内容：

| 包 | 用途 |
|---|---|
| `pytest` | 测试框架 |
| `pytest-cov` | 测试覆盖率报告 |
| `ruff` | 代码检查 + 格式化 |
| `mypy` | 静态类型检查 |
| `black` | 代码格式化（备用） |
| `jupyterlab` | Jupyter 的现代 Web 界面 |

安装方式：`pip install -r requirements-dev.txt`

---

## `LICENSE`

**作用**：声明项目的开源许可证，规定他人使用、修改、分发此代码的权利与限制。

本项目使用 **MIT 许可证**，核心含义：
- ✅ 允许任意使用、复制、修改、分发
- ✅ 允许闭源商用
- ⚠️ 必须保留原始版权声明
- ⚠️ 作者不承担任何担保责任

---

## `CONTRIBUTING.md`

**作用**：向潜在贡献者说明如何参与项目。

包含以下内容：
- 笔记/练习/项目的提交规范
- 编码规范（PEP 8、docstring、命名）
- Git 分支与 PR 流程

---

## `README.md`

**作用**：项目的"门面"——仓库首页展示的内容。

包含：
- 仓库结构与用途概览
- 环境配置与快速开始步骤
- 学习路线图
- 技术栈一览

---

## 快速参考

| 场景 | 相关文件 |
|---|---|
| 首次克隆仓库后 | `requirements.txt` → 安装依赖 |
| 开始开发/贡献 | `requirements-dev.txt` → 安装开发工具 |
| 提交代码前 | `.gitignore` → 排除不应提交的文件 |
| 代码风格检查 | `pyproject.toml`（ruff 配置）、`.editorconfig` |
| 运行测试 | `pyproject.toml`（pytest 配置） |
| 想了解项目 | `README.md` |
| 想参与贡献 | `CONTRIBUTING.md` |
| 想了解许可 | `LICENSE` |
