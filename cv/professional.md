# 王昊

中国科学技术大学 - 合肥

lyingloong@mail.ustc.edu.cn ⋄ [github.com/lyingloong](https://github.com/lyingloong)

## 教育背景 · EDUCATION

**硕士研究生（已保研）**，中国科学技术大学 [MIRA Lab](https://miralab.ai/)
2027.09 入学
研究方向：大模型后训练、智能体强化学习

**计算机科学与技术（本科）**，中国科学技术大学，合肥
2023.09 – 2027.06
GPA 3.57/4.30

## 学术论文 · PUBLICATIONS

Yunlong Liu, Pengfei Zhou, **Hao Wang**, Zhiqiang Qin, Ji Wu, Wangqiu Zhou, Gang Luo, Qi Song, Xiangyang Li.
*ReLiB-100k: a real-world 100k-scale dataset and comprehensive benchmark for capacity estimation of retired lithium-ion batteries*. Data Mining and Knowledge Discovery (DMKD), 2026.

## 实习经历 · INTERNSHIPS

### 合肥畅合能源科技有限公司 - 智能体工程师实习生

2026.12 – 至今 · 安徽合肥

### 寒武纪科技 - 高性能计算库开发实习生

2026.04 – 2026.09 · 安徽合肥

- 算子编写：基于 MLU 实现大模型解码中的重复惩罚算子 apply_repetition_penalty，包含三级和四级流水调度方案，加速比 4.3
- 算子拆壳：将已有 BANG C 算子迁移至 torch_mlu
- CodeAgent 优化：维护 BANG C Skills 知识库，供内部 CodeAgent 使用

### SpikeCV（北京大学） - 科研实习生

2026.03 – 2026.07 · 远程实习

- 目标检测算法优化：用 Depth Anything V2 为多目标检测和跟踪生成深度图，优化内部模型性能
- 数据增强：统一 KITTI 与 aiMotive 数据集，开展过采样联合训练，模型 mAP 由 0.58 提高至 0.64
- 开源贡献：修复开源多目标跟踪框架 MCTrack 的 KITTI 评测脚本问题并合入 PR（[#37](https://github.com/megvii-research/MCTrack/pull/37)）

### 合肥灵心科技 - 机器学习算法实习生

2026.03 – 2026.04 · 安徽合肥

- 陪伴模型评测：基于 G-Eval 搭建陪伴机器人对话评测框架，评估内部 Qwen3.5 微调模型
- 记忆评测：基于 LongMemEval 构建多轮对话记忆评测框架，评估内部记忆解决方案

### LINKE（中国科学技术大学） - 科研实习生

2024.09 – 2026.01 · 中国科学技术大学

- 大学生研究计划：针对电力 / 交通 / 气象等时间序列预测场景，提出 DoubleCNN 通道感知模型，建模多变量时序通道关联
- 论文发表：作为 ReLiB-100k 论文共同作者，参与基准实验

## 科研与竞赛项目 · RESEARCH & COMPETITION PROJECTS

### 省挑战杯：基于 ROCm 的大模型端侧推理优化

2025 - 2026 · 安徽省揭榜挂帅挑战杯 - 一等奖/擂主

- 发榜单位： 速显微科技

- 量化方案：面向 Qwen3-4B 端侧推理场景，主导 INT4 / INT8 量化方案设计与精度测试
- 推理评测：基于 ROCm 软件栈完成边缘设备适配，搭建端侧 LLM 量化推理 Benchmark

### RoboGame：机器人视觉系统

2025 · 校学生机器人大赛 - 二等奖

- 视觉系统：基于 OrangePi 实现机器人实时视觉定位与姿态识别
- 控制联调：完成 TTL 串口上下位机通信、视觉部署与自动化控制联调

### iGEM：Wiki 开发与运维

2025 · 国际基因工程机器大赛 - 团队金奖

- 前端工具：开发 Markdown 转 React 组件渲染工具，参与团队 Wiki 前端开发
- 部署运维：负责项目服务器部署与日常运维

## 个人与开源项目 · PERSONAL & OPEN-SOURCE PROJECTS

### DeepSeek Harness 插件

2026

#### dsh-auto-workflow

工作流插件，允许用户用自然语言自定义工作流节点图，原生提供依托 GitHub 的自动开发工作流。

- [lyingloong.github.io/dsh-auto-workflow](https://lyingloong.github.io/dsh-auto-workflow/)
- [github.com/lyingloong/dsh-auto-workflow](https://github.com/lyingloong/dsh-auto-workflow)

#### dsh-llm-pool

将多家服务商的模型编入可配置的模型池，提供统一的调用接口，支持缓存优先、负载均衡和故障切换。

- [lyingloong.github.io/dsh-llm-pool](https://lyingloong.github.io/dsh-llm-pool/)
- [github.com/lyingloong/dsh-llm-pool](https://github.com/lyingloong/dsh-llm-pool)

### Mirally - Personal Agent

2026

面向 Windows 的桌面个人智能体。支持长期记忆、跨会话检索和多端使用。

- [lyingloong.github.io/Mirally](https://lyingloong.github.io/Mirally/)

### 游戏 Agent 与模组

2025 - 2026

#### StS Agent & ActionRecorder（2026）

搭建《杀戮尖塔》自动游玩 Agent。配套模组 ActionRecorder 将玩家操作和游戏状态记录为 JSONL。

- [github.com/lyingloong/sts-agent](https://github.com/lyingloong/sts-agent)
- [github.com/lyingloong/sts-action-recorder](https://github.com/lyingloong/sts-action-recorder)

#### Nine Sword Techniques（2025）

《杀戮尖塔》游戏模组，提供额外的游戏内容。

- [lyingloong.github.io/nine-sword-techniques-sts-mod](https://lyingloong.github.io/nine-sword-techniques-sts-mod/)
- [github.com/lyingloong/nine-sword-techniques-sts-mod](https://github.com/lyingloong/nine-sword-techniques-sts-mod)

## 荣誉奖项 · HONORS & AWARDS

- 安徽省 AI+ 信息素养大赛 二等奖（2026）
- 美国大学生数学建模竞赛 MCM Honorable Mention（2026）
- 第三届余庆杯校园软件设计竞赛 一等奖（2026）
- 安徽省揭榜挂帅挑战杯 一等奖 / 擂主（2025）
- iGEM 国际基因工程机器大赛团队金奖（2025）
- 校学生机器人大赛-RoboGame 二等奖（2025）
- 唐仲英德育奖学金（2025、2024）
- 优秀学生奖学金 铜奖（2025、2024）
- 第二届余庆杯校园软件设计竞赛 优胜奖（2024）
- 国家励志奖学金（2024）
- 校学生机器人大赛-RoboGame 优胜奖（2024）
- 优秀新生奖学金 金奖（2023）
- 全国中学生物理竞赛-CPhO 山东省二等奖（2022）
