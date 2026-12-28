# 2026 年机器人相关技术方向（认知补强）

> 用途：2026 年机器人相关技术方向的认知速查，作为 [学习路线](../roadmap/learning-roadmap.md) 的补充阅读。
> 边界：只做方向判断和与学习路线的连接；不新增周次，也不要求装 Isaac Sim/RTX。主线仍在 Gazebo + Jazzy，真机按 [物理世界真机硬件方案](../setup/hardware-plan.md) 方案 A/B 补齐（AMD 显卡 + GTX 16 系笔记本也能完成全部真机演示）。

## 一、ROS 2 发行版与中间件

| 方向 | 2026 现状 | 对学习路线的用法 |
| --- | --- | --- |
| 最新 LTS | **Lyrical Luth**（2026-05 发布，支持至 2031-05；Tier 1 为 Ubuntu 26.04 + Windows 11；对应 Gazebo Jetty；最低 C++20 / Python 3.12） | W10 后或重装系统时的升级目标；当前 Jazzy（支持到 2029-05）继续学，不中途换 |
| 非 LTS | Kilted Kaiju 已于 2026-11-30 EOL | 不选、不迁移 |
| 通信中间件 | 默认仍是 Fast DDS；`rmw_zenoh_cpp` 自 Kilted 起随发行版提供，Lyrical 提供 Zenoh 1.8 RMW；需启动 `rmw_zenohd` 路由器（TCP 7447） | 先理解 DDS；W10 可选用 `RMW_IMPLEMENTATION=rmw_zenoh_cpp` 做一次 talker/listener 对比，绝不混用 RMW |
| 运行时新特性 | Lyrical：`rclcpp` 的 `EventsCBGExecutor`（较单/多线程执行器省 10%–15% CPU）、`rclpy` 的 `AsyncNode`（支持 `asyncio`）、`rosbag2` 录制服务化、`resource_retriever_service` | 当前 Jazzy 用不到，面试/升级时知道即可；W9 的异步接口设计可参考 |

## 二、VLA 模型与具身执行分层

| 模型 / 系列 | 2026 进展要点 | 本路线怎么用 |
| --- | --- | --- |
| π0 / π0.5（Physical Intelligence，openpi） | 开放权重（Apache-2.0）；Flow Matching 动作头 + 动作块；π0.7 等前沿版本闭源 | 理解“动作块 + 慢思考/快执行”的最佳样本；微调需要 24GB 级显存，走云 GPU |
| NVIDIA Isaac GR00T N1.7 | 约 3B；Cosmos-Reason2-2B 主干 + 32 层 DiT；开放权重（NVIDIA Open Model License）；面向人形与 Jetson Thor/Orin；LeRobot 生态已集成 | 认知人形/跨本体路线；本机显卡不达标，只做概念与接口了解 |
| Gemini Robotics 2 / ER 2 | 闭源三层栈；ER 2 提供高层具身推理 API，On-Device 2 仅受信测试者 | 理解“上层规划模型 + 下层动作策略”分工；不在本地部署 |
| SmolVLA（Hugging Face / LeRobot） | 约 450M，Apache-2.0；可在 CPU / 小 GPU 推理；微调约 10–16GB 显存 | W8/W9 有余力时的轻量 VLA 首选，可先用公开数据集离线跑通 |
| OpenVLA / OpenVLA-OFT | 7B 学术基线，离散动作 token；OFT 用并行解码提升吞吐 | 论文/面试对比用；本地不训练 |
| ACT / Diffusion Policy | 轻量模仿学习策略，显存门槛低（约 2–6GB 起） | W8 的首选：有 SO-101 采 10–20 条 episode，或下载 LeRobot 公开数据集训练/评估 |

**工程分层（比追单个模型更重要）**：

- 常见系统分为：**S2 慢思考**（LLM/VLM 做任务规划，约 1–10Hz）→ **S1 动作策略**（VLA 输出动作块，推理 10–50Hz、异步执行）→ **S0 控制器与安全逻辑**（100–1000Hz 确定性闭环）。
- **ROS 2 是慢层与快层的边界**：策略节点发布目标位姿/动作块，确定性控制节点负责执行；急停、限位、速度/力限制、超时降级不得交给模型输出。
- 小模型优先：本地显存先跑 ACT / SmolVLA，π0/π0.5、GR00T 级微调走云 GPU；工程能力体现在数据质量、接口契约、失败处理和可复现，不是“下载了多少权重”。

## 三、世界模型与世界动作模型（WAM）

- **WAM（World Action Model）**：用视频/世界模型做 backbone，联合预测未来观测与动作（区别于 VLM 主干 + 动作头的 VLA）；物理先验有助于跨场景泛化，也能利用更杂乱的交互数据。
- **NVIDIA Cosmos 3**：开放全模态模型家族，Super 64B / Nano 16B / Edge 4B，基于 Mixture-of-Transformers；可后训练成机器人策略（`Cosmos3-Nano-Policy-DROID` / `Cosmos3-Edge-Policy-DROID`），Edge 4B 可在 Jetson Thor 上约 15Hz 输出动作块；同时用于合成数据、策略评估与世界仿真。
- **Google DeepMind Genie 系列**（Genie 3；Genie 4 仅有限研究预览）：从文本生成可交互环境的世界模型，目前不是现成的 ROS 机器人控制接口；Meta V-JEPA 2 属于潜空间预测路线，NVIDIA DreamDojo 等面向机器人世界模型。
- **与本路线的关系**：W9 的“LLM → JSON → ROS 2 Action”是工程入口，VLA/WAM 是策略层升级。当前显卡不跑 Cosmos/Isaac；面试能说清“VLA 学语义到动作映射，WAM 多学一个世界如何演化的物理先验”即可。

## 四、LeRobot、数据与仿真工具链

- **数据格式**：LeRobotDataset（Parquet 存状态/动作 + MP4 存视频，按时间戳对齐），可直接从 Hugging Face Hub 加载；`lerobot-record` 采集、`lerobot-calibrate` 校准、`lerobot-train` 训练，浏览器 GUI LeLab 可选。
- **策略库**（版本迭代快，以当前文档为准）：ACT、Diffusion Policy、VQ-BeT、SmolVLA、π0/π0.5、GR00T 等已进入 LeRobot 生态；先用 `--policy.type=act` 跑通，再按显存试 SmolVLA/π0。
- **硬件**：SO-101 / LeKiwi / Koch 等社区平台；没有硬件时，用公开 LeRobot 数据集 + 仿真基准（如 LIBERO、Meta-World）走一遍训练与评估。
- **仿真与控制**：Gazebo Harmonic（Jazzy）/ Jetty（Lyrical）；MuJoCo 适合接触密集与强化学习，可选放在 W7 之后；Isaac Sim/Lab 需要 RTX，不在本路线内；Nav2 的 MPPI / Smac / 行为树与 `ros2_control` + MoveIt 2 是工程主线。
- **环境隔离**：LeRobot 与训练依赖放独立 venv，运行 ROS 节点仍用系统 Python，避免 `rclpy` 导入失败（见 [环境清单](../setup/env-setup-checklist.md) 第 6 节）。

## 五、对本路线的低成本行动

- W1：`printenv | grep RMW_IMPLEMENTATION` 确认默认 Fast DDS；知道 DDS/Zenoh 可切换，但同一组节点必须使用同一种 RMW。Jazzy 默认未装 `rmw_zenoh_cpp`，要试需先 `sudo apt install ros-jazzy-rmw-zenoh-cpp`。
- W4：用 `nav2_simple_commander` 程序化发送导航目标，不只手点 RViz。
- W7：先用 `moveit_py` / `pymoveit2` 跑通抓取，再读 `ros2_control` 的 controller manager 接口。
- W8：无 SO-101 时用 Hub 公开 LeRobot 数据集 + 小型 ACT 训练/评估；有硬件先采 10–20 条 episode。Hugging Face Hub 上的 `lerobot/svla_so101_pickplace` 可作为现成数据集起点（以当前 Hub 页面为准）。同时按 [学习路线](../roadmap/learning-roadmap.md) 4.1 节诊断清单记录真机故障，按 4.4 节流程量化 Sim2Real 差距。
- W9：`Policy` 适配器 + mock 策略；模型服务与 ROS 控制节点分离，所有安全约束放在确定性节点；真机演示前先跑故障注入（超时、取消、超速、非法 JSON、断连）。
- W10：面试能讲清 VLA / WAM、Zenoh / DDS、慢思考 / 快控制分层；可选做一次 Zenoh talker/listener 对比；准备好讲自己的安全层、标定流程和一次真实故障排查。
