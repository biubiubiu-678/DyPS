# DyPS 新人快速上手指南

本指南面向第一次接触本仓库的同学，帮助你在 1~2 天内建立“代码地图”和实验复现路径。

## 1. 代码库整体结构（先看这个）

- `README.md`：项目背景、基础安装、主要运行入口。
- `run/`：**实验入口脚本**（不同算法/对照组的启动配置）。
- `algo/`：**核心算法实现**（DyPS/HRL/PPO 及其变体、工具层）。
- `simulator/`：**环境模拟器**（状态、对象、环境步进逻辑）。
- `tools/`：环境构建、经验回放、数据处理等辅助模块。
- `logs/`：训练输出（TensorBoard events、参数、最佳模型）。
- `plot/`：可视化 notebook 与绘图相关辅助代码。

## 2. 新人需要先理解的 5 个关键模块

### 2.1 训练入口：`run/`
建议从脚本读起，理解“参数如何进入算法”和“训练循环怎么跑”。

- `run/run_lstm_hrl.py`：论文主方法入口（含 LSTM + HRL 变体）。
- `run/run_hrl.py`：不带 LSTM 的 HRL 入口。
- `run/run_cvae.py`：CVAE 相关实验入口。
- `run/PS_noid.py`：参数共享基线。

通常入口脚本会完成：
1) 构建参数；2) 创建环境；3) 实例化 agent；4) 训练与评估；5) 写日志。

### 2.2 环境模拟器：`simulator/`
- `envs.py`：环境 reset/step、观测与奖励相关主逻辑。
- `objects.py`：环境中订单、司机等对象定义。
- `utilities.py`：环境侧工具函数。

如果你不理解 reward 或 state 维度，优先读这里。

### 2.3 算法主体：`algo/`
- `hrl.py`、`lstm_hrl.py`：DyPS/HRL 主实现。
- `PPO2.py`、`seac.py`、`independent.py`：不同强化学习基线。
- `utils/`：网络层、value norm 等通用组件。
- `non_nueral/`：非神经基线（如 myopic、mdp）。

建议先“横向扫文件名”，再“纵向跟一次 forward + update 调用链”。

### 2.4 环境与数据构造：`tools/`
- `create_envs.py` / `create_envs_OD.py`：环境初始化、任务构造。
- `replay_buffers.py`：经验缓存。
- `utility.py`、`distribution.py`：通用工具。

### 2.5 结果与可视化：`logs/` + `plot/`
- `logs/synthetic/PPO2/` 内已有设置、参数和 TensorBoard 文件。
- 用 `tensorboard --logdir logs` 可查看曲线。
- `plot/plot.ipynb`、`run/grid_map.ipynb` 可查看地图/热力图相关可视化。

## 3. 推荐阅读顺序（高效版）

1. `README.md`（确认运行命令和实验分组）。
2. `run/run_lstm_hrl.py`（主实验入口：参数 + train loop）。
3. `tools/create_envs.py`（环境创建方式）。
4. `simulator/envs.py`（状态、动作、奖励、step）。
5. `algo/lstm_hrl.py` 与 `algo/hrl.py`（策略与更新核心）。
6. `logs/synthetic/PPO2/setting.txt`（把代码参数和已有实验对齐）。

## 4. 新人最容易踩的坑

- **环境版本不一致**：`README.md` 中 conda 环境名与 `requirements.txt` 的 python/torch 版本不完全一致，先固定一套可运行版本再动代码。
- **入口脚本参数分散**：很多超参直接写在 `run/*.py` 中，改实验请记录 diff。
- **日志覆盖风险**：默认日志目录较固定，建议每次实验加入唯一 tag。
- **随机性**：训练脚本会设置 seed，但并行回合、环境随机过程会带来波动，比较结果时看均值/方差。

## 5. 后续学习建议（按周）

### 第 1 周：跑通与对齐
- 跑通 `run_lstm_hrl.py`。
- 打开 TensorBoard，确认 loss、回报、ORR 等指标正常变化。
- 对照 `logs/.../setting.txt`，保证你运行的参数可追溯。

### 第 2 周：建立“因果理解”
- 做 3 组最小消融（例如：关掉 LSTM、改 team reward、改 parallel episode）。
- 每组只改 1 个变量，并记录曲线和结论。

### 第 3 周：读算法细节并尝试改进
- 画出从 `train()` 到 `agent.update()` 的调用图。
- 尝试小改动（如正则项、优势归一化、价值裁剪）并验证稳定性。

### 第 4 周：形成可复用实验模板
- 把常用参数抽成配置文件（如 yaml/json）。
- 统一日志命名规则（日期 + 数据集 + 算法 + seed）。
- 整理“复现实验清单”：命令、参数、模型、曲线、结论。

## 6. 给新人一句话建议

先把“**入口脚本 -> 环境 step -> 算法 update -> 日志指标**”这条主链打通，再做局部优化；不要一开始就在网络结构上做大改。
