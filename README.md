# rl-rollout

强化学习 Rollout 采样与训练评估实验框架（RL Rollout & Evaluation Framework）。

## 目录结构

```text
rl-rollout/
├── configs/            # 超参数与数据/权重路径配置文件（如 default.yaml）
├── notebooks/          # Colab 启动脚本与实验可视化 Notebook
├── src/                # 核心源码（数据加载、模型定义、Rollout 采样、训练与评估脚本）
├── .gitignore          # Git 忽略规则（严格过滤原始数据、模型权重与输出产物）
├── GEMINI.md           # 科研代码风格与工程约定说明
├── README.md           # 项目说明文档
└── requirements.txt    # Python 依赖列表
```

> 注：本地运行时生成的 `data/`、`checkpoints/`、`outputs/` 等目录均已在 `.gitignore` 中忽略，不会纳入版本控制。

## 快速开始（占位说明）

### 1. 环境安装

```bash
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
```

### 2. 配置参数与路径

在 `configs/default.yaml` 中修改数据路径、模型权重路径及实验超参数（不在代码中硬编码本地路径）。

### 3. 运行训练与 Rollout 采样（占位）

```bash
# 示例：通过配置文件启动训练或 Rollout 采样
python -m src.train --config configs/default.yaml
```

### 4. 模型评估与可视化（占位）

```bash
# 示例：指定配置文件与权重路径执行评估
python -m src.evaluate --config configs/default.yaml --checkpoint checkpoints/latest.pt
```

也可在 `notebooks/` 目录下通过 Jupyter / Google Colab 打开对应 Notebook 启动实验与结果可视化。