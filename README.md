# Python 入门学习仓库 🐍

从零开始系统学习 Python，涵盖基础语法、数据分析与机器学习。

## 📁 仓库结构

```
python/
├── notes/                   # 中文知识笔记
│   ├── python-basics/       # Python 基础
│   ├── data-analysis/       # 数据分析 (numpy, pandas, 可视化)
│   └── machine-learning/    # 机器学习
├── exercises/               # 按主题分类的练习
│   ├── python-basics/
│   ├── data-analysis/
│   └── machine-learning/
├── notebooks/               # Jupyter Notebook 探索
├── projects/                # 独立小项目
├── tests/                   # 公共代码测试
├── data/
│   ├── raw/                 # 原始数据
│   └── processed/           # 处理后的数据
└── scripts/                 # 通用脚本
```

## 🚀 快速开始

### 环境配置

```bash
# 创建虚拟环境
python -m venv venv

# 激活环境
# Windows:
venv\Scripts\activate
# macOS/Linux:
source venv/bin/activate

# 安装依赖
pip install -r requirements.txt
```

### 启动 Jupyter

```bash
jupyter lab
# 或
jupyter notebook
```

## 📖 学习路线

1. **Python 基础** — 语法、数据类型、流程控制、函数、面向对象
2. **数据分析** — NumPy 数值计算 → Pandas 数据处理 → Matplotlib/Seaborn 可视化
3. **机器学习** — scikit-learn 经典算法入门

## 🛠 技术栈

- **核心**: Python 3.10+
- **数据**: NumPy, Pandas, Matplotlib, Seaborn
- **机器学习**: scikit-learn
- **开发工具**: Jupyter, pytest, ruff, mypy
