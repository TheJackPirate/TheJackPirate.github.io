# 从后端开发到 ROS 2 工程部署：10 周学习路线

> 适用背景：有多年后端开发经验，目标是转向 ROS 2 / 机器人工程部署方向。
> 目标：ROS/机器人应用开发（保底），并向具身智能工程部署层过渡（目标）。
> 时间投入：每天 6–8 小时全职学习；核心 8 周 + 具身衔接 2 周，共 10 周。
> 环境基线：Ubuntu 24.04 + ROS 2 Jazzy + Gazebo Harmonic（2026-12 修订版；2026-12-28 补充 2026 机器人技术方向、基础编程语言与工具链学习）。

## 一、定位与能力策略

**岗位判断**：算法/研究线（VLA、强化学习、Sim2Real）普遍要求硕士及以上，且看重论文与实验室经历；工程/部署线看重系统集成、真机闭环和故障排查，学历权重低。既有的后端开发经验在“多节点系统编排、服务治理、异常处理”上可直接折算，不需要从零补运动控制或强化学习算法。

**结论**：以 10 周内可验证的产出——GitHub 仓库、演示视频、技术博客、硬件闭环记录——作为能力证明。面试时讲“遇到过什么问题、怎么定位、怎么改”的工程叙事，而不是“学过什么”。

**投递策略**：同时投两类岗位，两条腿走路。

- 保底：ROS/ROS 2 应用开发、机器人软件工程师（岗位数量相对多）。
- 目标：具身智能系统集成/部署工程师（竞争者基数小，但对项目证据要求高）。

**五个高价值技术点（竞争力所在）**：

1. **ROS 2 多节点系统编排（Launch + Action + TF2）**：不是会写单个发布者/订阅者，而是能组织多节点协同系统。VLA 模型输出动作指令后，靠 ROS 2 Action 下发给导航栈或机械臂控制器，靠 TF2 处理坐标变换。既有的服务编排经验在这里直接迁移。
2. **Nav2 导航栈配置与调参（Costmap + 行为树）**：不需要从零写规划算法，但需要能配置 Costmap 膨胀半径、调整行为树、排查“机器人为什么卡在某个点”。这是工程交付层的核心能力。
3. **真机/硬件闭环与 Sim2Real**：纯仿真项目在工程岗筛选中说服力有限。能完成“仿真基线 → 系统辨识 → 分级上真机 → 量化差距 → 故障注入”的闭环，才是工程部署层的分水岭（硬件方案见 2.8 节，方法见第四章）。
4. **工程诊断与安全降级**：能按固定方法定位“节点在但没数据、机器人不动、延迟抖动、真机急停”；能实现限速、限位、超时、看门狗、急停和失败降级，并把安全逻辑放在确定性节点。
5. **Python + C++ 工程化基本功**：ROS 2 核心库和 MoveIt/Nav2 生态以 C++ 为主、Python 负责快速原型与学习框架；能看懂 CMake、写测试、用调试工具定位问题，是前四个技术点能落地的底座（学习安排见 2.7 节）。

## 二、技术栈与硬件基线

### 2.1 ROS 2 发行版选择：Jazzy 为基线，Lyrical 为下一站

原计划基于 Ubuntu 22.04 + ROS 2 Humble。按 2026 年 12 月的时间点，Humble 已接近 EOL；Ubuntu 24.04 + Jazzy 仍是维护中的 LTS；2026-05 发布的 Lyrical Luth 是最新 LTS（支持到 2031-05），Tier 1 平台是 Ubuntu 26.04。

| 组合 | 支持截止 | 仿真 | 现状与定位 |
| --- | --- | --- | --- |
| Ubuntu 22.04 + ROS 2 Humble | 2027-05 | TurtleBot3 走 Gazebo Classic 11（已 EOL）；Fortress 需单独装 `ignition-fortress` | 老项目维护，不推荐新学 |
| Ubuntu 24.04 + ROS 2 Jazzy | 2029-05 | Gazebo Harmonic（`gz sim` 8.x，随 `ros-jazzy-ros-gz` 安装） | **本计划基线**：环境已装好，LTS 覆盖整个 10 周与求职期 |
| Ubuntu 26.04 + ROS 2 Lyrical Luth | 2031-05 | Gazebo Jetty | **新装机首选 / W10 后迁移目标**：2026-05 发布的最新 LTS |
| Ubuntu 24.04 + ROS 2 Kilted | 2026-11 底 | Gazebo Ionic | 非 LTS 且已 EOL，不要选 |

本计划继续以 Jazzy + Harmonic 为基线（本机已装好，Jazzy 支持到 2029-05，足够覆盖 10 周学习和求职）。**Lyrical 的 Tier 1 是 Ubuntu 26.04，Ubuntu 24.04 仅 Tier 3，不要在本机 24.04 上直接升 Lyrical**；等 W10 之后或重装环境时，再迁到 Ubuntu 26.04 + Lyrical + Gazebo Jetty（新装机可直接用这套最新 LTS 组合）。

Jazzy 的优势很具体：Nav2 官方的 `tb3_simulation_launch.py` 直接配好 TurtleBot3 + Gazebo Harmonic + Nav2；MoveIt 2、`pymoveit2`、`bcr_arm` 均有 Jazzy 版本；教程与二进制包还在维护期。只有需要维护旧项目时才选 Humble。Lyrical 值得关注的变化：`rclcpp` 新增 `EventsCBGExecutor`（比单/多线程执行器少 10%–15% CPU）、`rclpy` 新增支持 `asyncio` 的 `AsyncNode`、`rosbag2` 录制服务化、`resource_retriever_service` 远程加载模型，最小语言要求提升到 C++20 / Python 3.12。本路线命令默认按 Jazzy 写，遇到 Lyrical 差异会单独标注。

### 2.2 显卡现实：先排除跑不了的东西

- **台式机 AMD 显卡**：Linux 下 `amdgpu` 开源驱动可用，Gazebo Harmonic、RViz2、MuJoCo 都能跑。
- **笔记本 NVIDIA 显卡（GTX 16 系等无 RT Core 型号）**：WSL2 下走 D3D12 透传可用，`glxinfo -B` 显示 `D3D12 (NVIDIA GeForce ...)`，`nvidia-smi` 应能列出显卡；同样能跑 Gazebo Harmonic、RViz2、MuJoCo，但显存有限，少开相机/深度相机等渲染传感器。
- **Isaac Sim / Isaac Lab 跑不了**：官方要求 NVIDIA RTX 显卡（带 RT Core，最低档也在 RTX 3070/4080 级别），AMD 显卡及无 RT Core 的 NVIDIA 显卡不在支持范围。**不要把时间花在装 Isaac Sim 上**，第 8–10 周的真机/具身项目用 Gazebo/MuJoCo + LeRobot + 2.8 节硬件即可。
- **需要 GPU 训练时**：NVIDIA 卡可装 CUDA Toolkit 用 PyTorch CUDA，AMD 卡可试 ROCm（Datawhale 有 AMD 实测专区）；显存不足时更稳妥的是按量付费云 GPU，只跑训练、不在云上搭环境。
- **ESP32/micro-ROS 与 WSL2**：WSL2 下 USB 串口/设备需要 `usbipd-win` 透传，调试串口和烧录 ESP32 更推荐在台式机 Ubuntu 双系统完成；如果在 WSL2 做，先确认 `usbipd list`/`attach` 可用，否则把硬件调试留到台式机。

### 2.3 双系统还是 WSL2

**首选 Ubuntu 24.04 双系统**：性能零损耗、全部内存归 Ubuntu 使用、USB 设备直通简单（ESP32/SO-101 插上即用）。代价是需要分区（100–150GB）和重启切换。

安装要点：

1. 在 Windows 关闭“快速启动”（控制面板 → 电源选项 → 选择电源按钮的功能）。
2. Secure Boot 可以保留（Ubuntu 有签名，`amdgpu` 是内核自带驱动），遇到启动问题再关，不必一开始就关。
3. 安装时选“与 Windows 共存”，注意不要覆盖 Windows 引导分区。
4. 装完验证：`glxinfo -B | grep "OpenGL renderer"` 应显示 AMD 显卡型号；`gz sim --version` 应输出 8.x。

**备选 WSL2**：`wsl --install -d Ubuntu-24.04`。前提是 Windows 10 21H2 以上且 `wsl --version` 能看到 WSLg。WSL2 的 GPU 透传依赖 Windows 侧驱动，不要在 WSL 里再装 Linux 显卡驱动。验证 `glxinfo -B`：NVIDIA 卡应显示 `D3D12 (NVIDIA GeForce ...)`，并额外跑 `nvidia-smi` 确认驱动透传；AMD 卡应显示 `D3D12 (AMD Radeon ...)`。如果显示 `llvmpipe`，说明在走 CPU 软件渲染，可尝试 `export GALLIUM_DRIVER=d3d12` 或 `export MESA_LOADER_DRIVER_OVERRIDE=d3d12`；Gazebo 窗口黑屏时优先排查图形栈，而不是重装 ROS。另外，若需在 WSL 内运行 micro-ROS Agent 或连接 USB 设备，WSL2 需通过 `usbipd-win` 绑定串口，步骤多于双系统，这也是首选双系统的原因之一。

### 2.4 安装清单（Jazzy）

```bash
# 1. ROS 2 Jazzy（官方 apt 源）
sudo apt install software-properties-common curl -y
sudo add-apt-repository universe
export ROS_APT_SOURCE_VERSION=$(curl -fsSL -o /dev/null -w '%{url_effective}' https://github.com/ros-infrastructure/ros-apt-source/releases/latest | awk -F/ '{print $NF}')
curl -L -o /tmp/ros2-apt-source.deb "https://github.com/ros-infrastructure/ros-apt-source/releases/download/${ROS_APT_SOURCE_VERSION}/ros2-apt-source_${ROS_APT_SOURCE_VERSION}.$(. /etc/os-release && echo ${UBUNTU_CODENAME:-${VERSION_CODENAME}})_all.deb"
sudo dpkg -i /tmp/ros2-apt-source.deb
sudo apt update
sudo apt install ros-jazzy-desktop ros-dev-tools
echo "source /opt/ros/jazzy/setup.bash" >> ~/.bashrc

# 2. Gazebo Harmonic（ros_gz 会拉入 gz-harmonic，无需单独加 Gazebo 源）
sudo apt install ros-jazzy-ros-gz

# 3. Nav2 + SLAM Toolbox + TurtleBot3 仿真
sudo apt install ros-jazzy-navigation2 ros-jazzy-nav2-bringup ros-jazzy-slam-toolbox 'ros-jazzy-nav2-minimal-tb*'

# 4. MoveIt 2 + Panda 演示配置（ros-jazzy-moveit 元包不包含该 demo 配置）
sudo apt install ros-jazzy-moveit ros-jazzy-moveit-resources-panda-moveit-config

# 5. 常用工具（W2 的 Xacro/joint_state_publisher_gui 也在这一行）
sudo apt install ros-jazzy-rmw-cyclonedds-cpp ros-jazzy-tf2-tools ros-jazzy-tf2-ros ros-jazzy-urdf-tutorial ros-jazzy-xacro ros-jazzy-joint-state-publisher-gui graphviz mesa-utils

# 6. 可选：中间件、Python 机械臂接口与 Gazebo 控制器（W7/W8 需要时再装）
sudo apt install ros-jazzy-pymoveit2 ros-jazzy-gz-ros2-control
```

> 国内网络可用 FishROS 一键脚本装 ROS 2，但注意选 Jazzy；Gazebo 与 MoveIt 仍建议按上面的 apt 命令装，便于排查。
> 安装后可用 `ros2 pkg list | grep -E "moveit_resources_panda|gz_ros2_control|nav2_simple_commander|xacro|behaviortree_cpp"` 一次性核对关键包是否齐全。

**验证（全部通过才算环境就绪）**：

```bash
ros2 run demo_nodes_cpp talker      # 终端 A
ros2 run demo_nodes_py listener     # 终端 B，看到 "I heard [Hello World]"
gz sim --version                    # 应输出 Gazebo Sim, version 8.x
ros2 launch nav2_bringup tb3_simulation_launch.py headless:=False   # RViz + Gazebo 能起来
```

### 2.5 如果必须用 Humble

原文档里的命令有两处需要更正：

- 包名不是 `gz-fortress`，Fortress 的元包是 `ignition-fortress`，启动命令是 `ign gazebo`，不是 `gz sim`。
- TurtleBot3 在 Humble 下用的是 Gazebo Classic 11（`ros-humble-gazebo-ros-pkgs` + `export TURTLEBOT3_MODEL=burger`），不要和 Fortress 混装。

```bash
sudo apt install ros-humble-desktop
sudo apt install ignition-fortress          # 不是 gz-fortress
sudo apt install ros-humble-navigation2 ros-humble-nav2-bringup ros-humble-slam-toolbox
sudo apt install ros-humble-moveit
sudo apt install ros-humble-turtlebot3-gazebo ros-humble-turtlebot3-teleop
pkg-config --modversion ignition-gazebo6    # Fortress 版本 6.x；启动命令是 ign gazebo，不是 gz sim
```

### 2.6 代码同步

统一用 Git：在 GitHub 建 `ros2-learning` 仓库，多台设备 clone 同一份代码。每天学习结束 `git add && git commit && git push`，换机器 `git pull`。`.gitignore` 排除 `build/`、`install/`、`log/`、`*.bag`、地图/训练数据等大文件；地图、bag、模型权重单独用网盘或移动硬盘同步。

### 2.7 基础编程语言与工程技能（贯穿全程）

后端经验可直接迁移到系统分层、接口设计和排查方法，但 ROS 2 的代码底座是 Python + C++，必须补齐两门语言的机器人写法与工程工具链。**不单独开周**：每天安排 30–60 分钟，与当周任务绑定，每个特性都落到可运行/可编译的小产出上。

**Python（主线，W1–W6、W8–W10）**

- 语言：Python 3.12（Jazzy 对应版本）；类型标注、`dataclass`、异常处理、上下文管理器、推导式、`pathlib`、`logging`；按需学 `asyncio`（Lyrical 起 `rclpy` 有 `AsyncNode`；LeRobot 策略推理支持异步/流水线，具体以当前版本文档为准）。
- ROS 侧：`rclpy` 节点、发布/订阅、定时器、Service/Action 回调、参数、执行器（executor）、Launch；Python 包 `setup.py`/`package.xml`、`console_scripts`、`data_files`。
- 工程：venv 与系统 Python 分离；`pytest`/`ament_flake8`/`ament_pep257`（`colcon test`）；`pydantic` 校验 JSON 指令（W9）；日志级别与排查。
- 交付：W1 的 `circle_driver.py`/`rotate_client.py`/`bringup_turtle.launch.py`，W4 的 `nav2_simple_commander` 脚本，W8 的真机/数据脚本，W9 的 `Policy` 适配器与 JSON 校验。

**C++（必学，W2–W7、W10）**

- 基线：Jazzy 最低 C++17，Lyrical 起最低 C++20；本路线按 C++17 写，有余力再补 C++20 特性。
- 语言：从后端语言迁移到 C++：编译/链接、头文件与实现分离、值/引用/指针、`const`、RAII、智能指针、移动语义、Lambda/`std::function`、命名空间、模板基础、STL 容器与算法。
- ROS 侧：`rclcpp` 节点、发布/订阅/定时器/参数/回调组、执行器（单线程/多线程）、LifecycleNode、组件节点（composition）；读得懂 `rclcpp_action` 与 `ros2_control` 接口。
- 构建与质量：`ament_cmake`/`CMakeLists.txt`、`colcon build`、编译选项、`clang-format`/`clang-tidy`（需另装 `clang-format`、`clang-tidy` 包）、`gdb`；`ament_lint` 与测试。
- 交付：W2 的最小 C++ 发布者；W3 用 `ament_cmake` 新建一个 C++ 包；W7/W10 用 C++ 实现或扩展一个节点/插件（例如安全节点、自定义 BehaviorTree 节点或导航回调节点），能解释为什么用 C++（性能、部署、可维护性）。

**Shell / Linux / 工具链**

- Bash 与环境变量（`source`、`PATH`、`RMW_IMPLEMENTATION`）、进程/端口/日志排查、SSH 与 Git 分支/rebase/cherry-pick、`rosdep`/`colcon`/`ros2 bag`/`rqt`/RViz/graphviz、Docker（W8 的 micro-ROS Agent）、udev 规则与串口权限、YAML/XML/URDF/Xacro、Markdown 技术写作。
- 资源参考：Python 官方教程（<https://docs.python.org/3/tutorial/>）、C++ 参考（<https://en.cppreference.com/>）、ROS 2 官方 Tutorials（C++ 与 Python 两套都跑一遍）、`ament_cmake` 示例。

**每周语言与工程训练安排（与 10 周路线绑定）**

| 周次 | 语言 / 工程重点 | 当周可验收产出 |
| --- | --- | --- |
| W1 | Python 3.12 类型标注、logging、pytest；Git 提交与 `colcon test` | 包内测试跑通；提交记录可复现 |
| W2 | C++17 编译链接/RAII/智能指针；最小 `rclcpp` 发布者 | `cpp_talker` 可执行并与 `ros2 topic echo` 互通 |
| W3 | `ament_cmake`/CMake、`ament_lint`；YAML/XML | 新建 C++ 包并 `colcon build` 通过 |
| W4 | `nav2_simple_commander` Python API | 程序化导航脚本（超时/取消） |
| W5 | 读 `nav2_behavior_tree` 与 BT XML；C++ 插件概念 | 一份行为树执行/恢复流程笔记 |
| W6 | Python 测试补齐、`moveit_py`/`pymoveit2` 示例阅读 | 1 个 `pytest` 冒烟测试 + MoveIt 笔记 |
| W7 | `moveit_py`/`pymoveit2`；C++ `ros2_control` 概念；安全节点雏形 | 抓取脚本 + fake hardware 切换 + 安全限幅测试 |
| W8 | C/C++（ESP-IDF/底盘固件）或 Python venv（LeRobot）；故障注入与 Sim2Real | 真机演示 + 固件/训练脚本 + 量化差距报告 |
| W9 | Python `pydantic`、异步调用与接口抽象；安全节点工程化 | `Policy` 适配器 + 结构化输出校验 + 真机演示 |
| W10 | C++ 节点/插件扩展、`clang-format`、性能与资源检查 | README 中的构建/测试/性能/成本说明 |

> 学习顺序原则：**先用 Python 跑通概念，再用 C++ 重写一个最小节点**；每学一个语言特性都落到一个可 `colcon build`/`colcon test` 的小产出上，不脱离路线单独刷语法。

### 2.8 物理世界硬件方案与成本控制

> 目标：**10 周内拿到能在物理世界演示的作品**，且总硬件预算可控。推荐按“先底盘导航、后机械臂操作”两个作品准备；预算紧或时间不够时，至少完成 A 或 B 其中一项（优先 A，约 ¥650–1100）。

| 档位 | 组成 | 参考成本（2026-12，含运费浮动） | 能演示什么 | 适合 |
| --- | --- | --- | --- | --- |
| **A. 最小真机导航底盘（优先，必做）** | 两轮差速底盘 + 电机 + 编码器 + IMU + ESP32-S3 或 STM32 控制板 + 电池/电源 + 2D 激光雷达（LD19/LD06 约 ¥400–600，或 YDLIDAR X3 约 ¥250–400）+ 支架/线材/急停开关 | **约 ¥650–1100** | 真机建图、Nav2 导航、遥控、故障注入（断 WiFi/传感器超时/急停）、控制频率与延迟测量 | 所有方向；W3–W8 逐步用上 |
| **B. SO-101 单臂模仿学习（推荐）** | SO-101 follower 单臂（6 个 STS3215 舵机 + 控制板 + 电源 + 打印件；官方 BOM 约 ¥682 自装，整套约 ¥900–1300）+ USB 摄像头（¥50–100）+ 可选 leader 臂（全套约 ¥1343） | **约 ¥900–1500**（自装）/ ¥1500–2000（整套） | 真机遥操作/采集 10–20 条 episode、ACT 训练、真机抓放；与仿真同任务对比 Sim2Real 差距 | 偏具身/操作/LeRobot 方向；W8–W10 |
| **C. ESP32 + 传感器 + 舵机小实验（可选，最低成本）** | ESP32-S3 开发板（¥30–60）+ 舵机/电机驱动（¥50–150）+ IMU（¥20–50）+ 急停/按钮/电源 | **约 ¥100–300** | micro-ROS 节点、看门狗/心跳、限位/急停、MCU 与 ROS 2 控制闭环 | 只做硬件接入/嵌入式闭环时 |

**建议组合**：

- **标准方案（约 ¥1600–2600）**：A + B。A 做导航/安全/诊断，B 做操作/数据闭环/Sim2Real；两套共用同一台台式机 Ubuntu 24.04 和同一套 ROS 2 工作空间。
- **预算紧（约 ¥650–1100）**：先做 A；机械臂部分先用 MuJoCo + SO-101 同源模型或 LeRobot 公开数据集做仿真，W10 再决定是否补 B。
- **只做嵌入式（约 ¥100–300）**：C，但作品说服力弱于 A/B，只建议作为 W8 的补充。

**采购与接线原则**：

- 不买玩具级 4 自由度亚克力臂；不买封闭商用臂（如 ¥4000–6000 的桌面臂），底层难改、学习价值低。
- 电机/舵机优先选有编码器、有明确协议文档、社区有 ROS 2/LeRobot 驱动的型号（SO-101 用 Feetech STS3215；底盘用带编码器的直流减速电机）。
- 雷达选有 ROS 2 Jazzy 驱动、串口/USB 即插即用的型号；LD19/LD06 约 12m DToF，YDLIDAR X3 约 8m 三角测距；注意 udev 规则和供电（5V 2A 以上）。
- 底盘必须带物理急停开关和独立电源开关；电机电源与逻辑电源分开供电，共地。
- 所有外设统一用 `/dev/ros_*` 的 udev 规则固定设备名，避免 `/dev/ttyUSB0` 漂移。

**最小验收（每个作品）**：

- 作品 A：真机在物理房间完成一次 SLAM 建图 + 一次 Nav2 导航；录制 1 段演示视频；给出延迟/频率/失败模式数据；通过断网、传感器超时、急停三类故障注入测试。
- 作品 B：真机采集 ≥10 条 episode，训练 ACT，真机抓放成功率有数字；与 MuJoCo 仿真同任务对比，记录至少 3 类 Sim2Real 差距（延迟、摩擦/负载、相机位姿或标定）。
- 作品 C：ESP32 节点出现在 `ros2 node list`；心跳丢失后 500ms 内进入安全状态；急停按钮触发后电机断电/停止。

## 三、2026 年机器人相关技术方向（认知补强）

> 变化很快，本节只做方向判断和与本路线的连接；不新增周次，也不要求装 Isaac Sim/RTX。主线仍在 Gazebo + Jazzy，真机按 2.8 节方案 A/B 补齐（AMD 显卡 + GTX 16 系笔记本也能完成全部真机演示）。

### 3.1 ROS 2 发行版与中间件

| 方向 | 2026 现状 | 对本路线的用法 |
| --- | --- | --- |
| 最新 LTS | **Lyrical Luth**（2026-05 发布，支持至 2031-05；Tier 1 为 Ubuntu 26.04 + Windows 11；对应 Gazebo Jetty；最低 C++20 / Python 3.12） | W10 后或重装系统时的升级目标；当前 Jazzy（支持到 2029-05）继续学，不中途换 |
| 非 LTS | Kilted Kaiju 已于 2026-11-30 EOL | 不选、不迁移 |
| 通信中间件 | 默认仍是 Fast DDS；`rmw_zenoh_cpp` 自 Kilted 起随发行版提供，Lyrical 提供 Zenoh 1.8 RMW；需启动 `rmw_zenohd` 路由器（TCP 7447） | 先理解 DDS；W10 可选用 `RMW_IMPLEMENTATION=rmw_zenoh_cpp` 做一次 talker/listener 对比，绝不混用 RMW |
| 运行时新特性 | Lyrical：`rclcpp` 的 `EventsCBGExecutor`（较单/多线程执行器省 10%–15% CPU）、`rclpy` 的 `AsyncNode`（支持 `asyncio`）、`rosbag2` 录制服务化、`resource_retriever_service` | 当前 Jazzy 用不到，面试/升级时知道即可；W9 的异步接口设计可参考 |

### 3.2 VLA 模型与具身执行分层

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

### 3.3 世界模型与世界动作模型（WAM）

- **WAM（World Action Model）**：用视频/世界模型做 backbone，联合预测未来观测与动作（区别于 VLM 主干 + 动作头的 VLA）；物理先验有助于跨场景泛化，也能利用更杂乱的交互数据。
- **NVIDIA Cosmos 3**：开放全模态模型家族，Super 64B / Nano 16B / Edge 4B，基于 Mixture-of-Transformers；可后训练成机器人策略（`Cosmos3-Nano-Policy-DROID` / `Cosmos3-Edge-Policy-DROID`），Edge 4B 可在 Jetson Thor 上约 15Hz 输出动作块；同时用于合成数据、策略评估与世界仿真。
- **Google DeepMind Genie 系列**（Genie 3；Genie 4 仅有限研究预览）：从文本生成可交互环境的世界模型，目前不是现成的 ROS 机器人控制接口；Meta V-JEPA 2 属于潜空间预测路线，NVIDIA DreamDojo 等面向机器人世界模型。
- **与本路线的关系**：W9 的“LLM → JSON → ROS 2 Action”是工程入口，VLA/WAM 是策略层升级。当前显卡不跑 Cosmos/Isaac；面试能说清“VLA 学语义到动作映射，WAM 多学一个世界如何演化的物理先验”即可。

### 3.4 LeRobot、数据与仿真工具链

- **数据格式**：LeRobotDataset（Parquet 存状态/动作 + MP4 存视频，按时间戳对齐），可直接从 Hugging Face Hub 加载；`lerobot-record` 采集、`lerobot-calibrate` 校准、`lerobot-train` 训练，浏览器 GUI LeLab 可选。
- **策略库**（版本迭代快，以当前文档为准）：ACT、Diffusion Policy、VQ-BeT、SmolVLA、π0/π0.5、GR00T 等已进入 LeRobot 生态；先用 `--policy.type=act` 跑通，再按显存试 SmolVLA/π0。
- **硬件**：SO-101 / LeKiwi / Koch 等社区平台；没有硬件时，用公开 LeRobot 数据集 + 仿真基准（如 LIBERO、Meta-World）走一遍训练与评估。
- **仿真与控制**：Gazebo Harmonic（Jazzy）/ Jetty（Lyrical）；MuJoCo 适合接触密集与强化学习，可选放在 W7 之后；Isaac Sim/Lab 需要 RTX，不在本路线内；Nav2 的 MPPI / Smac / 行为树与 `ros2_control` + MoveIt 2 是工程主线。
- **环境隔离**：LeRobot 与训练依赖放独立 venv，运行 ROS 节点仍用系统 Python，避免 `rclpy` 导入失败（见环境清单第 6 节）。

### 3.5 对本路线的低成本行动

- W1：`printenv | grep RMW_IMPLEMENTATION` 确认默认 Fast DDS；知道 DDS/Zenoh 可切换，但同一组节点必须使用同一种 RMW。Jazzy 默认未装 `rmw_zenoh_cpp`，要试需先 `sudo apt install ros-jazzy-rmw-zenoh-cpp`。
- W4：用 `nav2_simple_commander` 程序化发送导航目标，不只手点 RViz。
- W7：先用 `moveit_py` / `pymoveit2` 跑通抓取，再读 `ros2_control` 的 controller manager 接口。
- W8：无 SO-101 时用 Hub 公开 LeRobot 数据集 + 小型 ACT 训练/评估；有硬件先采 10–20 条 episode。Hugging Face Hub 上的 `lerobot/svla_so101_pickplace` 可作为现成数据集起点（以当前 Hub 页面为准）。同时按 4.1 节诊断清单记录真机故障，按 4.4 节流程量化 Sim2Real 差距。
- W9：`Policy` 适配器 + mock 策略；模型服务与 ROS 控制节点分离，所有安全约束放在确定性节点；真机演示前先跑故障注入（超时、取消、超速、非法 JSON、断连）。
- W10：面试能讲清 VLA / WAM、Zenoh / DDS、慢思考 / 快控制分层；可选做一次 Zenoh talker/listener 对比；准备好讲自己的安全层、标定流程和一次真实故障排查。

## 四、工程实战方法论：诊断、延迟、安全与 Sim2Real

> 这一章是“有价值问题”的作战手册。每个技术点都要在 10 周路线里变成一个可验收的产出，而不是只停留在概念。

### 4.1 系统诊断清单：定位“机器人为什么不动”

遇到“节点在但没数据、机器人不动、导航卡住、真机没反应”时，按固定顺序排查，每次把结果写进 `docs/troubleshooting-log.md`（沿用 T-xxx 编号）：

1. **进程与节点**：`ros2 node list`、`ros2 doctor --report`；确认目标节点是否启动、是否崩溃、是否在正确的 `ROS_DOMAIN_ID`。
2. **话题与类型**：`ros2 topic list -t`、`ros2 topic info -v <topic>`；确认发布者/订阅者数量、消息类型、QoS 是否兼容（最常见根因：Reliability/Durability 不匹配，见 [QoS 简介](introduction/qos.md)）。
3. **数据与频率**：`ros2 topic hz <topic>`、`ros2 topic delay <topic>`、`ros2 topic echo <topic> --once`；确认有没有数据、频率是否掉、时间戳是否合理。
4. **坐标系**：`ros2 run tf2_tools view_frames`、`tf2_echo <parent> <child>`；确认 `map → odom → base_link → sensor` 没有断链，`frame_id` 与 `use_sim_time` 一致。
5. **参数与生命周期**：`ros2 param list`、`ros2 param get <node> <param>`、`ros2 lifecycle get <node>`；确认 launch 参数真正传进去了、节点已 configure/activate。
6. **执行器与阻塞**：检查回调是否阻塞（同步 sleep/大模型推理/重计算放在回调里会卡住 executor）；必要时拆分回调组、用多线程 executor 或组件节点。
7. **环境与网络**：`printenv | grep -E "RMW|ROS_DOMAIN|ROS_LOCALHOST"`；确认所有节点同一 RMW、同一 domain；多机/容器场景检查组播与防火墙。
8. **回放复现**：用 `ros2 bag record` 录关键话题，`ros2 bag play --clock` 离线复现；避免靠“再跑一次”碰运气。

> 交付要求：W4 起每遇到一次卡点，都按上述顺序写一条“现象 → 根因 → 解决 → 验证”记录；W8 汇总成自己的《ROS 2 诊断手册》。

### 4.2 延迟与频率预算：慢思考与快控制分离

| 层 | 典型频率 | 允许延迟 | 实现方式 | 本路线落点 |
| --- | --- | --- | --- | --- |
| 高层规划（LLM/VLM） | 1–10Hz | 数百 ms 到数秒 | 异步服务/动作、带超时与取消 | W9 的 `Policy` 适配器 |
| 策略（VLA/ACT/DP） | 10–50Hz | 20–200ms | 独立推理服务/进程，动作块（action chunk）异步执行 | W8 的 LeRobot 推理 |
| 控制与安全 | 100–1000Hz | 1–10ms | 确定性 ROS 2 节点 + 实时优先级/独立线程 | W3 底盘控制、W7 `ros2_control` |
| 传感器 | 10–100Hz | 视传感器 | 驱动节点 + 时间戳 + QoS | W3/W8 |

工程规则：

- 慢层永远不能阻塞快层：策略/LLM 放在独立节点或独立进程，超时返回“保持上一动作/安全停止”，控制节点不等待策略。
- 每个关键链路都要有测量：`ros2 topic delay`、端到端时间戳差、控制环实际频率（`ros2 topic hz` 或自测日志）；把测量值写进 W8/W9 报告。
- 控制频率不是越高越好：与仿真训练频率、执行器带宽、CPU 负载匹配；频率抖动比平均频率更重要。

### 4.3 安全与降级：把策略输出变成受约束的动作

最小安全节点必须实现（建议放在 `ros2_learning_safety` 包）：

- **限幅**：线速度/角速度/关节速度/加速度/扭矩上限；超限时截断并记录日志。
- **看门狗**：订阅命令心跳/策略输出时间戳；超过阈值（如 200–500ms）未更新则输出零速度或进入安全姿态。
- **超时与取消**：Action 目标超时取消；失败重试次数上限；重试失败后降级（停车/回到安全位/报警）。
- **急停**：物理急停按钮（硬件断电或 MCU 中断）优先于软件；软件侧订阅 `/emergency_stop` 后立即进入安全状态并锁存，需人工复位。
- **状态机**：`IDLE → READY → RUNNING → DEGRADED → ESTOP`；所有状态切换写日志，可查询。
- **故障注入测试**：强制发布超速命令、停发心跳、发布非法 JSON、断开传感器、触发急停；验证每类故障在 500ms 内进入预期安全状态。

### 4.4 Sim2Real 差距量化与缩小

**差距来源与对策**：

| 差距 | 表现 | 测量方法 | 缩小办法 |
| --- | --- | --- | --- |
| 几何/惯性参数 | 仿真能站稳/真机抖或翻 | 称重、量尺寸、阶跃响应拟合惯量 | 校准 URDF/Xacro 质量、惯量、质心、碰撞体 |
| 执行器 | 仿真响应理想、真机延迟/饱和/死区 | 阶跃/正弦测试，记录指令-实际曲线 | 建模延迟、饱和、摩擦、PD 增益；训练时随机化 |
| 传感器 | 仿真无噪声、真机漂移/延迟 | 静止/运动录包，统计噪声、延迟、外参误差 | 加高斯噪声、零偏、延迟、外参扰动；标定内参/外参 |
| 接触与摩擦 | 仿真抓取稳、真机打滑/穿透 | 不同材质地面/物体测摩擦 | 调摩擦/恢复系数/求解器步长；域随机化 |
| 控制时序 | 仿真固定步长、真机抖动 | 记录控制环实际周期与延迟分布 | 统一控制频率；加时间戳与延迟补偿 |
| 环境 | 仿真纹理/光照理想、真机反光/弱纹理 | 多场景重复实验 | 域随机化纹理/光照/背景；相机曝光与标定 |

**实验流程（W8 必做，写进报告）**：

1. **仿真基线**：在 Gazebo 或 MuJoCo 跑 10 次任务，记录成功率、平均耗时、失败模式。
2. **系统辨识**：真机做 3 个简单测试（静止噪声、阶跃响应、匀速跟踪），得到噪声/延迟/增益范围。
3. **单参数对照**：只改一个仿真参数（如动作延迟、摩擦、相机外参），记录成功率变化。
4. **真机评估**：相同任务、相同评估脚本跑 10 次；失败案例要分类（感知、规划、控制、机械、通信）。
5. **结论**：至少写清“哪类差距最大、对应改了哪个参数、成功率提升多少、还剩什么没解决”。

> 验收：W8 报告里必须有数字（延迟 ms、成功率 %、控制频率 Hz），不能只写“有差距”。

## 五、10 周路线总览

按 2026-12-28（周一）开始排期。**2027 年春节是 2 月 6 日（周六）**，正好落在第 6 周，因此第 6 周改为“轻量周”（可远程或轻量设备完成的文档、复盘、博客），MoveIt 实操顺延到第 7 周。若晚一周开始，整体顺延，春节周永远是轻量周。

| 周次 | 日期 | 主题 | 主要产出 | 验收标准 |
| --- | --- | --- | --- | --- |
| W1 | 12/28–01/03 | ROS 2 通信基础 | Turtlesim 画圆节点、Action 客户端、Launch、博客 2 篇 | 见《第一周行动计划》 |
| W2 | 01/04–01/10 | URDF/Xacro + TF2 + RViz2 | 自己的 `my_robot_description` 包 | `view_frames` 出现完整 TF 树；RViz 中关节可动 |
| W3 | 01/11–01/17 | Gazebo Harmonic 入门 | 机器人 URDF 放进 Gazebo，键盘遥控 | `gz sim` 中模型可控，`/odom`、`/scan` 有数据 |
| W4 | 01/18–01/24 | SLAM + Nav2 定位导航 | 建图、保存地图、设目标点自主导航 | `tb3_simulation_launch.py` 能完成一次导航 |
| W5 | 01/25–01/31 | Nav2 调参 | 调参记录（膨胀半径/控制器/行为树） | 同一目标点前后对比数据可复现 |
| W6 | 02/01–02/07（春节） | 轻量周：MoveIt 文档 + 复盘 | 笔记、博客、Panda demo 截图 | 轻量设备能跑 `demo.launch.py` |
| W7 | 02/08–02/14 | MoveIt 2 + ros2_control + 硬件接口 | 仿真抓取 + fake hardware 接口 + 安全节点雏形 | 仿真完成一次抓取；`ros2_control` 可切换到 fake hardware；安全限幅测试通过 |
| W8 | 02/15–02/21 | 真机硬件闭环 + Sim2Real | 真机导航或 SO-101 采集/训练 + 量化差距报告 | 物理世界演示视频 + Sim2Real 数字报告 + 故障注入测试通过 |
| W9 | 02/22–02/28 | 具身衔接 + 真机演示 | LLM/策略 → 安全层 → 真机 Action 闭环 | 文本/策略指令驱动真机完成一次任务，带超时/取消/急停 |
| W10 | 03/01–03/07 | 收尾与作品整理 | 两个物理世界作品 + 诊断手册 + 演示视频 | 作品可被陌生人按 README 跑通；README 含成本、接线、标定和排错 |

### 第 1 周：ROS 2 通信基础

详细日程见 [第一周行动计划](week1-plan.md)。目标：能独立写出包含 3 个以上节点、通过 Launch 启动、有 TF 变换的最小系统。

- 按 Jazzy 官方 Tutorials 顺序走：Nodes → Topics → Services → Actions → Parameters → Launch。
- 用 Turtlesim 跑通所有通信组件；**重点手写 Action 客户端**（长任务带反馈和取消），这是后续 VLA 指令下发的核心机制。
- 语言：Python 类型标注与 `logging`，给节点补一个 `pytest` 冒烟测试并用 `colcon test` 跑通；继续用 Git 做小步提交。
- TF2 只要求理解静态广播/监听与 `map → odom → base_link` 坐标链，不展开动态 TF。
- 产出：`circle_driver.py`、`rotate_client.py`、`bringup_turtle.launch.py`、博客开篇帖 + 第一周复盘。

### 第 2 周：URDF/Xacro + TF2 + RViz2

目标：从“会看 TF”到“能描述一个机器人”。

- 用 `urdf_tutorial` 跑通 link/joint/visual/collision/inertial；再写 Xacro 参数化版本。
- 建 `my_robot_description` 包：`robot_state_publisher` + `joint_state_publisher_gui` + `rviz2`。
- 理解 TF 是 `robot_state_publisher` 根据 URDF 和关节状态自动发布的，不是手写。
- C++ 起步：用 `ament_cmake` 写一个最小 `rclcpp` 发布者（`cpp_talker`），跑通编译、链接与 `ros2 topic echo` 互通；配合理解 RAII/智能指针/`const`。
- 产出：可复用的 URDF/Xacro 包；`ros2 run tf2_tools view_frames` 生成的 `.gv` 并用 `dot -Tpdf` 转成 PDF 截图。

### 第 3 周：Gazebo Harmonic 入门 + 底盘硬件接入

目标：在 Gazebo 里先把模型跑通，同时把 2.8 节的硬件底盘（方案 A 的最小部分）和 Gazebo 里的机器人模型对齐。

- `gz sim` 基础：世界 SDF、spawn 模型、`gz topic -l`、`ros_gz_bridge`。
- 给自己的差速小车加 Gazebo 插件（diff drive、lidar），用 `ros2 topic pub /cmd_vel` 或键盘遥控。
- 注意：Jazzy 的 Nav2 仍默认使用 `geometry_msgs/Twist`，可通过 `enable_stamped_cmd_vel` 参数切换为 `TwistStamped`；自己写节点前先 `ros2 topic info /cmd_vel -v` 确认消息类型。
- C++ 包：新建一个 `ament_cmake` 包（如 `my_robot_gazebo_cpp`），写一个订阅 `/scan` 或 `/odom` 的 C++ 节点；读 `CMakeLists.txt` 与 `package.xml` 依赖声明，跑 `ament_lint`。
- 硬件接入：把底盘控制板通过 USB 接到台式机，用 `udev` 规则固定设备名；确认能读到编码器/IMU，能发速度指令让轮子转（架空测试，先不外接电源或限幅）。
- 硬件接入产出：`esp32_base` 或 `stm32_base` 最小节点 + udev 规则 + 测试记录（电机响应方向、编码器计数、急停按钮接线）。
- 产出：`my_robot_gazebo` 包 + 启动文件；`ros2 topic hz /scan`、`/odom` 有稳定输出。

### 第 4 周：SLAM 建图 + Nav2 定位导航

目标：跑通“建图 → 保存地图 → 加载地图 → 设目标点 → 自主导航”。

```bash
# 建图（SLAM）
ros2 launch nav2_bringup tb3_simulation_launch.py slam:=True headless:=False
# 用 RViz 的 2D Goal Pose 或键盘遥控走一圈，然后保存
ros2 run nav2_map_server map_saver_cli -f ~/map
# 用保存的地图导航
ros2 launch nav2_bringup tb3_simulation_launch.py map:=$HOME/map.yaml headless:=False
```

- 不要用 `bringup_launch.py use_sim_time:=true` 单独启动：它需要显式传 `map:=` 或 `slam:=True`，且不会启动 Gazebo 仿真器和机器人模型，容易卡在“机器人不动”。
- 程序化导航：用 `nav2_simple_commander`（Python）写一个脚本，发送目标点、监听结果并处理超时/取消；理解 Action 客户端与 `NavigateToPose` 的对应关系。
- **真机尝试（如果硬件已到）**：把 Gazebo 的 2D 地图换成真机激光雷达 `/scan`，用 `slam_toolbox` 在物理房间建图；对比仿真地图与真机地图的差异（墙面缺失、反光、测距误差）。
- 产出：`map.pgm`/`map.yaml`、一次自主导航的录屏、`view_frames` 截图；如做真机，附一张真机建图对比。

### 第 5 周：Nav2 调参

目标：从“能跑”到“能解释为什么能跑”。

- Costmap：`inflation_radius`、`robot_radius`、`obstacle_layer`、`voxel_layer`。
- 控制器：DWB / MPPI 参数；规划器：NavFn / Smac Planner。
- 行为树：找到 `navigate_to_pose_w_replanning_and_recovery.xml`，改一处 recovery 并观察日志；阅读 `nav2_behavior_tree` 中对应的 C++ 节点/插件实现（`nav2_behavior_tree` 已随 Nav2 安装）。
- **真机调参（如果硬件已到）**：在真机上跑一次同一目标点，记录 `ros2 topic hz /cmd_vel`、控制延迟、打滑/碰撞情况；把仿真参数迁移到真机，记录哪些参数需要改。
- 产出：调参记录（例如“膨胀半径 0.3 → 0.5 后路径变化”），带 RViz 截图和前后对比；如做真机，附真机调参记录。

### 第 6 周：春节轻量周

目标：不依赖主力开发机也能保持进度。

- 在轻量设备上装 `ros-jazzy-moveit` 与 `ros-jazzy-moveit-resources-panda-moveit-config`，跑 `ros2 launch moveit_resources_panda_moveit_config demo.launch.py`（纯 RViz 规划，不启 Gazebo），观察 MotionPlanning 插件；不要跑 Gazebo + Nav2 全栈。
- 读 MoveIt 2 官方教程：URDF/SRDF、Planning Group、`ros2_control` 控制器。
- Python 工程：给 W1–W4 的代码补一个 `pytest` 冒烟测试（例如 Action 客户端超时路径或 JSON 校验），熟悉 `colcon test`。
- 补写博客、整理代码 commit、复盘前 5 周卡点。
- 产出：MoveIt 笔记、Panda demo 截图、至少 1 篇博客。

### 第 7 周：MoveIt 2 + ros2_control + Gazebo 抓取

目标：在仿真中完成“规划轨迹 → 抓取 → 放置”，并把 `ros2_control` 的硬件接口打通，形成“仿真/真机可切换”的控制器结构。

- 用 MoveIt Setup Assistant 生成配置包：`ros2 launch moveit_setup_assistant setup_assistant.launch.py`。
- Gazebo + `ros2_control` 集成：`joint_state_broadcaster`、`joint_trajectory_controller`。
- Python 接口用官方 `moveit_py`（`ros-jazzy-moveit-py`）或 `pymoveit2`（不要用 ROS 1 时代的 “MoveIt Commander” 说法）。
- C++ 视角：读 `ros2_control` 的 `ControllerInterface`/硬件接口与 `gz_ros2_control` 的配置，知道 controller manager 如何加载 `joint_trajectory_controller`。
- **硬件接口桥接（本周必做）**：用 `ros2_control` 的 fake hardware / mock hardware interface 把 `joint_trajectory_controller` 从 Gazebo 切到 fake 模式，再写一个最小硬件接口 stub（`read()`/`write()`），为 W8 的真机/舵机/电机接口做铺垫。
- **安全节点雏形（本周必做）**：实现 `ros2_learning_safety` 的最小限幅/看门狗节点，串在 MoveIt 轨迹和 `ros2_control` 之间；测试超速命令被截断、超时进入安全状态。
- 可选：直接跑 `bcr_arm`（`github.com/blackcoffeerobotics/bcr_arm`，支持 Humble+Fortress、Jazzy+Harmonic、Isaac Sim）再改造。
- 产出：抓取演示视频 + 代码仓库 + `ros2_control` fake hardware 切换记录 + 安全限幅测试记录；能讲清楚 MoveIt 的 action 接口和 `ros2_control` 的职责边界。

### 第 8 周：真机/硬件闭环 + Sim2Real

目标：让“仿真里的东西”碰到真实硬件，并用数字量化差距。按 2.8 节硬件方案，至少完成 A 或 B 其中一项的真机闭环（优先 A）。

**方案 A（优先，若已采购底盘）：真机导航闭环**

- 硬件：底盘 + ESP32/STM32 控制板 + 2D LiDAR + IMU + 急停。接入 ROS 2，固定 `udev` 设备名。
- 链路：`/cmd_vel` → 安全节点（限幅/看门狗）→ 底盘控制板（micro-ROS 或串口/WiFi 桥）→ 电机；编码器/IMU 回传 `/odom`、`/imu`。
- 流程：架空/低速测试 → `slam_toolbox` 真机建图 → Nav2 真机导航 → 录制演示视频。
- 必须做：断 WiFi/串口 3 秒、传感器超时、急停按钮三类故障注入，验证 500ms 内进入安全状态。
- 产出：真机建图 + 导航演示视频 + 故障注入记录 + 控制频率/延迟测量。

**方案 B（推荐同时做，若已采购 SO-101）：LeRobot + SO-101 真机数据闭环**

- 安装用 `pip install lerobot`（LeRobot 原生支持 `--robot.type=so101`），不是某个名为 `so101` 的 PyPI 包；具体 calibrate/teleoperate/record 脚本路径以 LeRobot 当前文档为准。
- 成本：官方 BOM 单臂约 ¥682（自装），双臂约 ¥1343；整套约 ¥900–2000，详见 2.8 节。
- 流程：`lerobot-find-port` → `lerobot-setup-motors` → `lerobot-calibrate` → 遥操作采集 10–20 条抓取 episode → 训练 ACT → 真机评估。
- **没有硬件时**：从 Hugging Face Hub 下载公开 LeRobotDataset（例如 `lerobot/svla_so101_pickplace`），在 venv 中用 ACT 或 SmolVLA 走一遍训练/评估；再用 MuJoCo 的 SO-101 同源模型做仿真对比。
- **必须做**：至少 3 类 Sim2Real 差距记录（延迟、摩擦/负载、相机位姿/标定），按 4.4 节流程写数字报告。
- 产出：训练日志 + 真机抓放视频（或公开数据集评估报告）+ Sim2Real 量化报告。

**方案 C（可选补充）：ESP32 + micro-ROS 嵌入式闭环**

```bash
# ESP-IDF 环境内
. $IDF_PATH/export.sh
pip3 install catkin_pkg colcon-common-extensions lark
idf.py add-dependency "micro-ros/micro_ros_espidf_component^24"   # Jazzy 用 ^24；Humble 用 ^22
idf.py set-target esp32s3
idf.py menuconfig        # 配 WiFi 与 micro-ROS 设置
idf.py build flash monitor
# 主机侧 Agent（Docker，UDP 8888）
docker run -it --rm --net=host microros/micro-ros-agent:jazzy udp4 --port 8888 -v6
```

验收：`ros2 node list` 出现 ESP32 节点；心跳丢失后 500ms 内进入安全状态；急停按钮触发后电机停止。语言上会写 C++ 固件入口、读懂 `rclc` 回调与定时器，能用 `idf.py`/串口日志定位问题。

**本周验收（三选一或组合）**：物理世界演示视频 + 至少 1 类硬件故障注入通过 + Sim2Real 数字报告（延迟 ms、成功率 %、控制频率 Hz）+ 一条“现象→根因→解决→验证”的排错记录。

### 第 9 周：具身智能衔接项目（作品集核心，真机演示）

目标：把前面技能串成“有具身感”的项目，并用真机演示。

- 架构：文本指令 → LLM API（OpenAI 兼容接口）→ JSON 动作序列 → 校验（pydantic）→ `Policy` 适配器 → 安全节点（限幅/超时/取消/急停）→ ROS 2 Action（Nav2 `NavigateToPose` / MoveIt 轨迹或 SO-101 策略）→ 执行反馈 → 失败重试或降级。
- JSON 示例：`{"action":"navigate","target":"table","x":1.2,"y":0.8,"yaw":1.57}`。
- 可测性：用 `pydantic` 定义指令模型并用 `pytest` 覆盖合法/非法输入；所有 Action 调用经过 `Policy` 适配器接口，测试时注入 mock 策略，不依赖真实机器人。
- **安全层必做**：把 4.3 节的安全节点工程化，作为独立包；故障注入通过后再接真机。
- **真机演示（必做）**：至少用方案 A 的底盘或方案 B 的 SO-101 完成一次任务；如果同时有 A/B，做“导航到桌前 → 机械臂抓取”串联更好。
- 若时间允许，加一个可选扩展：接入 LeRobot/SmolVLA 推理服务作为“策略层”，但安全约束仍由确定性 ROS 2 节点负责。
- 产出：GitHub 仓库 + 架构图 + 技术博客 + 真机演示视频。

### 第 10 周：收尾与作品整理

- 仓库 README：环境要求、一键启动命令、演示 GIF/视频链接、架构图、硬件 BOM 与接线图、标定文件、踩坑记录。
- 作品集：两个项目（真机导航闭环 + 真机操作/具身衔接项目），每条用“做了什么 → 用了什么 → 结果/指标”写；附成本、接线、标定和失败案例。
- 面试准备：Action 的 goal/feedback/result 生命周期、TF 树、Nav2 Costmap 膨胀、`ros2_control` 与 MoveIt 的分工、Sim2Real 差异；能讲清 VLA 与 WAM 的区别、`rclcpp`/`rclpy` 执行器与回调组、DDS 与 Zenoh 的取舍；能讲清自己的安全层、标定流程和一次真实故障排查。
- C++ 收尾：挑一个已有节点用 C++ 重写或扩展（例如 BehaviorTree 自定义节点、导航后处理节点），用 `clang-format` 统一风格并补一个 `ament_lint` 检查。
- 缓冲：补前面欠的账，不排新内容。

## 六、权威学习资料

| 资料 | 链接 | 用法 |
| --- | --- | --- |
| ROS 2 Jazzy 官方教程 | https://docs.ros.org/en/jazzy/Tutorials.html | 第 1–2 周主线，按顺序做；C++ 与 Python 两套都跑 |
| ROS 2 Lyrical 文档 | https://docs.ros.org/en/lyrical/ | 了解最新 LTS 与迁移差异（当前基线仍是 Jazzy） |
| 项目内 ROS / DDS / QoS 简介 | [ROS 简介](introduction/ros.md)、[DDS 简介](introduction/dds.md)、[QoS 简介](introduction/qos.md) | 第 1–3 周与 4.1 诊断清单配合看 |
| Python 官方教程 | https://docs.python.org/3/tutorial/ | 2.7 节 Python 基础语法与标准库 |
| C++ 参考 | https://en.cppreference.com/ | 2.7 节 C++17 语言与标准库查漏 |
| Nav2 官方文档 | https://docs.nav2.org/ | 第 4–5 周；先看 Jazzy Quickstart |
| MoveIt 2 官方教程 | https://moveit.picknik.ai/ | 第 6–7 周；Setup Assistant 教程 |
| Gazebo Harmonic 文档 | https://gazebosim.org/docs/harmonic/ | 第 3 周；`gz sim` 命令与 SDF |
| ros2_control 文档 | https://control.ros.org/jazzy/ | 第 7 周；硬件接口、controller manager、fake hardware |
| micro-ROS 官方教程 | https://micro.ros.org/ | 第 8 周；ESP-IDF 组件示例 |
| ESP-IDF micro-ROS 组件 | https://components.espressif.com/components/micro-ros/micro_ros_espidf_component | 第 8 周；Jazzy 用 24.x |
| LeRobot | https://github.com/huggingface/lerobot | 第 8 周；SO-101 数据采集与 ACT |
| SO-101 硬件与 BOM | https://github.com/TheRobotStudio/SO-ARM100 | 2.8 节；采购、装配与标定 |
| LDROBOT 雷达驱动 | https://github.com/ldrobotSensorTeam/ldlidar_stl_ros2 | 2.8 节硬件 A；LD19/LD06 串口接入 |
| Datawhale 具身智能教程 | https://github.com/datawhalechina/dive-into-embodied-ai | 中文体系化补充；含 AMD ROCm 专区 |
| bcr_arm | https://github.com/blackcoffeerobotics/bcr_arm | 第 7 周机械臂仿真改造底座 |
| FishROS 文档 | https://fishros.com/ | 国内网络装 ROS 2 的快捷方式 |
| 综述：Learning-based legged locomotion | Ha et al., IJRR 2025, 44(8):1396–1427, DOI 10.1177/02783649241312698 | 只读摘要与结论，建立术语框架 |

> 模型与框架版本迭代快（Lyrical、VLA/WAM 系列、LeRobot 策略库均以月为单位变化），涉及具体型号时先看官方发布页/模型卡，再引用本文档。

## 七、过渡到具身智能：工程部署线

具身智能开发分两条线：**算法/学习线**（VLA、强化学习、Sim2Real）和**工程/部署线**（系统集成、真机部署、数据闭环）。后端背景更适合后者。

行业里逐渐形成的分层是：通用大模型负责 S2 慢思考（理解指令、拆解长程任务），专用 VLA/策略负责 S1 高频视觉操作闭环，底层运控负责 S0 运动控制与力反馈。工程部署层正好卡在 S2 与 S1/S0 的接缝处——把模型输出变成安全的 Action Goal、处理反馈和异常、保证实时性与硬件约束。

**具体过渡步骤**：

1. **理解“大模型 ↔ ROS 2”的桥接**：LLM/VLA 输出结构化指令，通过 ROS 2 Action/Service 下发给导航栈和机械臂控制器。最小项目就是第 9 周的“文本指令 → JSON → Action”。
2. **用 LeRobot 走一遍“采集 → 训练 → 部署”闭环**：不需要从头训练 VLA，重点是理解“数据质量决定模型效果”。
3. **选一个方向做“有具身感”的项目**：
   - 方向 A（偏系统集成）：LLM 解析指令 → ROS 2 下发目标 → Nav2 导航 → MoveIt 2 抓取。
   - 方向 B（偏数据闭环）：LeRobot 采集 50 次抓取示范，训练 ACT 或 Diffusion Policy，仿真评测，分析失败案例。

**招聘 JD 对工程部署层的描述**：“能够与控制、硬件、系统工程师协作，将 VLA 模型输出的动作或高层决策接入机器人控制系统，实现真实机器人上的闭环执行。”要求是了解 ROS/ROS 2、坐标系、传感器数据、控制接口、轨迹执行，而不是要求独立训练 VLA。

**面试话术**：讲清楚 LLM 输出的 JSON 怎么映射到 ROS 2 Action Goal、Nav2/MoveIt 的反馈怎么回传给上层、失败时怎么降级（超时、目标不可达、规划失败重试）；再补一个真机案例：你怎么做系统辨识、怎么设置安全限幅/看门狗、怎么定位一次“真机不动”的故障。

## 八、应对 AI 冲击：Skydive 之后

### 发生了什么（2026-11 至 2026-12）

- **Skydive**：OpenAI 于 2026-12-14 发布的实时电脑操作工具，基于 GPT-6.1 Terra；官方称电脑操作响应速度是此前 Computer Use 的 17 倍（默认）/26 倍（最快），OSWorld 2.1 单任务耗时从约 11 分钟降到 2 分钟。
- **机器人侧实验**：Tutor Intelligence 把四路摄像头画面和按钮放到网页上，Skydive 零样本、首次尝试约 66 秒把积木放进盒子；CloudChef 用它控制没见过的双臂机器人装礼盒，并能自我纠错。
- **但长程任务仍会失败**：宇树 G1 仿真中，团队尝试 5 次后用 37 秒把饮料罐放进抽屉，但随后 118 秒始终没能关上抽屉；机器人能完成单段操作，做不到需要步步闭环的长程全身任务，且“看屏幕点按钮”的接口限制了精度与速度。
- **OpenAI 解散独立机器人团队**（2026-11 报道）：公司称 GPT-6 Astra 等通用模型已能直接应用于机器人领域，机器人仍是长期愿景，但研发逻辑从“做专用模型”转向“用通用模型赋能”。
- **优必选对比测试**：Astra 直接控制 Walker C1 抓魔方，约 70 分钟、约 9558 万 Token、约 579 美元，最终未完成；Astra 调用自研 VLA 抓福袋，约 5 分钟、约 17 美元完成。仿真叠碗：Astra 直控 40 次动作未完成；Astra + Thinker-WM 完成后，Token 消耗减少 83.6%、API 费用减少 74.2%。

### 被冲击的部分

纯“界面胶水”式工作：写简单 Qt 界面调几个 ROS 服务、做固定流程的按钮控制逻辑。如果只是“把已有能力拼起来”，通用大模型加上可操作界面，确实可能替代一部分。

### 不会被替代的部分

1. **Skydive 是“看屏幕点按钮”，不是直接控制底层**：它依赖一个已搭好的控制界面。谁来做这个界面？谁把机器人底层（电机、传感器、总线）抽象成可被界面调用的服务？谁保证真机上的实时性和可靠性？这些仍是机器人应用开发的活。
2. **精细操作和力反馈是通用大模型的硬伤**：通用模型缺少力触觉信息，凭视觉判断“完成了”就停止，容易撞机；长程任务还会出现“记住目标、忘记进度”的问题。
3. **真实场景的数据和部署经验无法被替代**：基础模型越强大，针对特定场景的部署经验和运行数据越珍贵。

### 个人定位

通用模型替代的是决策层的部分规则逻辑，但机器人应用开发的核心价值在执行层的可靠性和系统集成——把模型输出变成安全的 Action Goal、处理反馈和异常、保证实时性和硬件约束。模型越强大，把模型能力安全落到真机上的工程能力反而越稀缺。

本路线里的 Launch 多节点编排、Nav2 调参、TF2 坐标变换、micro-ROS 硬件闭环、Sim2Real 差距处理，都是“让机器人系统在真实物理世界里可靠运行”的工程能力，是 Skydive 类工具不会帮忙排查的。

## 九、关键提示与风险

- **不要照搬 90 天转算法岗的路线**：那类路线走仿真训练 + 强化学习 + Sim2Real，学历门槛高（硕士占比极高），与本路线定位不同。
- **纯仿真项目说服力有限**：仿真项目是入场券，但尽量加入真机或硬件环节（哪怕 ESP32 最小规模）。
- **ROS 岗位数量少但有效竞争比低**（经验判断，投递前需自行在招聘平台核实目标城市在招数量）：前提是用项目产出证明自己，而不是指望“学完 ROS 就能投”。
- **不要停在“写节点练习题”阶段**：真正具备机器人开发感觉的是 TF2 + URDF + 可视化，以及自己从头搭一个最小系统、再做一次实质性改造。
- **不要跳过 C++**：Python 能让你快速入门，但 Nav2/MoveIt/`ros2_control` 的核心实现与插件开发都在 C++；至少要能读 C++ 源码、改小节点、写 CMake 与测试（见 2.7 节）。
- **不要被新模型带偏**：VLA/WAM/世界模型迭代极快，10 周内只做认知与接口了解；把精力放在可复现的系统集成、导航调参、真机/数据闭环上，面试时讲“我如何把模型输出的动作安全落到 ROS 2”。
- **ROS 社区对后端语言不友好**：包和文档绝大多数是 C++/Python，C++/Python 绕不开，Java 等语言只能作为理解框架的跳板或通过 rosbridge 做外围控制。
- **全职学习的节奏**：每天 6–8 小时，卡住时优先保证“能跑通”而不是“全学懂”，细节在改造项目中补；语言学习每天 30–60 分钟即可，不要为刷语法额外开周。
- **预算（2026-12 参考，含浮动）**：方案 A 最小真机导航底盘约 ¥650–1100；方案 B SO-101 单臂约 ¥900–1500（自装）/ ¥1500–2000（整套）；方案 C ESP32 小实验约 ¥100–300；标准组合 A+B 约 ¥1600–2600。云 GPU 按量付费。详细拆解见 2.8 节。
- **采购节奏**：W1–W2 先不用买硬件；W2 结束前下单方案 A，W6 前根据方向决定是否加方案 B；不要一开始就买一堆用不上的传感器。
- **安全底线**：任何真机测试先架空/限速/限幅；物理急停和独立电源开关必须在手边。
