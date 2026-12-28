# ROS 简介：主要特点与 ROS 1 / ROS 2 的区别

> 用途：ROS 入门与面试速查，讲清 ROS 是什么、有哪些核心特点，以及 ROS 1 与 ROS 2 的关键差异。
> 环境基线：Ubuntu 24.04 + ROS 2 Jazzy + Gazebo Harmonic（与 [学习路线](../roadmap/learning-roadmap.md) 一致）。
> 对照对象：ROS 1 以最后一个发行版 Noetic 为代表（已 EOL），ROS 2 以当前基线 Jazzy 为代表；除特别注明外，命令均按 ROS 2 Jazzy 书写。

## 一、ROS 是什么

ROS（Robot Operating System，机器人操作系统）**不是**像 Linux 那样的操作系统内核，也不是实时操作系统（RTOS），而是运行在 Linux、Windows 等系统之上的**机器人软件开发框架**，通常包含四层：

- **通信中间件**：节点之间传递数据（话题、服务、动作、参数），屏蔽进程边界和机器边界。
- **客户端库与接口**：C++（`rclcpp`）、Python（`rclpy`）等库，以及语言无关的消息/服务/动作定义。
- **工具链**：`ros2` 命令行、RViz2、rqt、rosbag2、launch、Gazebo 仿真集成等。
- **功能包生态**：驱动、坐标变换（TF2）、导航（Nav2）、机械臂（MoveIt 2）、控制（ros2_control）、SLAM（SLAM Toolbox）、嵌入式（micro-ROS）等。

用后端类比：ROS ≈ 消息队列 + RPC 框架 + 服务注册/发现 + 配置中心 + 构建与包管理 + 可观测性工具，只不过通信对象换成了传感器、电机、控制器和算法节点，并且对实时性、网络质量和部署环境有更高要求。

ROS 不负责实时调度，也不直接替代底层控制器或硬件驱动；硬实时闭环仍要依赖 RTOS、MCU 固件或实时 Linux 配置。

**发行版与现状**：ROS 按发行版（distro）发布，每个发行版对应固定的 Ubuntu 版本和依赖集合，类似 Ubuntu 的 LTS。ROS 1 最后一个发行版 Noetic（2020-05 发布）已于 **2025-05-31 EOL**，官方不再提供新功能、安全更新、缺陷修复和更新后的二进制包；ROS 2 已成为新项目和新学习的主流选择。

| 发行版 | 发布时间 | 支持截止 | 目标平台 | 定位 |
| --- | --- | --- | --- | --- |
| ROS 1 Noetic Ninjemys | 2020-05 | 2025-05-31（EOL） | Ubuntu 20.04 | 只用于维护旧项目 |
| ROS 2 Humble Hawksbill | 2022-05 | 2027-05 | Ubuntu 22.04 | 存量项目维护 |
| ROS 2 Jazzy Jalisco | 2024-05 | 2029-05 | Ubuntu 24.04 | **本站学习基线** |
| ROS 2 Kilted Kaiju | 2025-05 | 2026-11（EOL） | Ubuntu 24.04 | 非 LTS，不选 |
| ROS 2 Lyrical Luth | 2026-05 | 2031-05 | Ubuntu 26.04（Tier 1） | 最新 LTS，后续迁移目标 |

> 本项目当前使用 Ubuntu 24.04 + ROS 2 Jazzy，选型理由与升级节奏见 [学习路线](../roadmap/learning-roadmap.md) 2.1 节。表中 Humble、Jazzy、Lyrical 为 LTS，Kilted 为非 LTS。

## 二、ROS 的主要特点

### 2.1 节点化与分布式架构

ROS 把机器人系统拆成多个**节点（Node）**：一个节点通常负责一件事，比如读激光雷达、发布速度指令、做路径规划。节点可以在同一进程、不同进程或不同机器上，通过统一接口通信；接口解耦后，单个节点崩溃或重启不会连带整个系统。这与微服务思想一致，也便于把传感器、算法、控制器分给不同人并行开发。

### 2.2 语言无关的接口与多语言开发

节点间通信的数据结构用 `.msg`（话题）、`.srv`（服务）、`.action`（动作）描述定义，由工具链为 C++、Python 等语言生成代码。接口就是契约：只要消息类型和字段不变，C++ 写的控制器可以和 Python 写的算法节点互通。工程上常见组合是 **Python 做原型、胶水和上层策略，C++ 做高性能或对实时性敏感的节点**。

### 2.3 四种通信模式覆盖不同场景

| 模式 | 语义 | 适合场景 | 典型例子 |
| --- | --- | --- | --- |
| 话题 Topic | 发布/订阅，多对多，异步数据流 | 持续产生的数据 | 激光雷达 `/scan`、速度指令 `/cmd_vel`、里程计 |
| 服务 Service | 请求/响应，一次调用一次结果 | 短耗时、可立即返回的操作 | `/reset` 重置仿真、查询状态 |
| 动作 Action | 目标 + 过程反馈 + 最终结果，可取消/抢占 | 长耗时、可能失败的任务 | 导航到目标点、机械臂抓取、旋转指定角度 |
| 参数 Parameter | 配置键值，可声明、查询、修改（ROS 2 为节点级） | 配置项而非数据流 | 速度上限、串口设备、话题名、仿真时间开关 |

选择原则：**持续的数据流用话题，短操作 RPC 用服务，长任务要反馈和取消用动作，配置用参数**。

### 2.4 可复用的功能包生态

ROS 以**功能包（Package）**为组织单元，包内放节点、接口、配置和启动文件，通过 `package.xml` 声明依赖。上层应用大多不需要从零实现：

- 通信与坐标：TF2（坐标系变换）、`robot_state_publisher`
- 导航与定位：Nav2、SLAM Toolbox、AMCL
- 机械臂：MoveIt 2、`ros2_control`
- 仿真：Gazebo Harmonic（`ros_gz`）
- 嵌入式与真机：micro-ROS、各类传感器和电机驱动

这套分层让应用开发者把精力放在**系统集成与调参排错**，而不是重写驱动和基础算法，对应 [学习路线](../roadmap/learning-roadmap.md) 中“工程/部署线”的能力定位。

### 2.5 完整的工具链与可观测性

ROS 自带的工具覆盖开发、调试、回放全流程：

- `ros2 topic`、`ros2 service`、`ros2 action`、`ros2 node`、`ros2 param`：在线查看、注入、调用
- `rqt_graph`：可视化节点与话题连接拓扑
- RViz2：传感器数据、地图、路径、TF 可视化
- `rosbag2`（`ros2 bag`）：录制和回放话题数据，用于复现问题和离线调试
- `ros2 launch`：一次拉起多个节点并传入参数
- 日志与诊断：`ros2 doctor`、日志级别、`/rosout`

类比后端：`rqt_graph` 类似服务调用拓扑，`rosbag2` 类似流量录制回放，`ros2 topic echo` 类似抓包或查看消息队列内容。

### 2.6 标准化的工程组织

工作空间（workspace）统一按 `src/` 放源码、`build/` 放构建中间产物、`install/` 放安装结果（ROS 2 的 colcon 布局）；依赖用 `rosdep` 解析安装；C++ 包用 `ament_cmake`、Python 包用 `ament_python`；自带测试与代码检查（`ament_lint`、`colcon test`）。工程结构固定，团队协作和 CI 更容易标准化。

### 2.7 面向生产部署的通信与安全能力（ROS 2 重点）

ROS 2 引入 DDS 作为底层中间件，带来一组面向生产环境的特性：

- **QoS 策略**：可靠性、持久性、历史深度、截止时间、存活检测等可按话题配置；传感器数据可以“尽力而为”，控制指令要求“可靠”
- **中间件可替换**：通过 RMW（ROS Middleware Interface）抽象层切换 Fast DDS、Cyclone DDS、Connext 等实现，不用改上层业务代码
- **安全通信**：DDS-Security / SROS2 提供身份认证、加密传输和访问控制
- **部署形态**：生命周期节点（受控启停）、组件节点（同进程组合降低通信开销）、执行器与回调组（并发与实时设计）
- **平台与嵌入式**：多操作系统支持，micro-ROS 可让 MCU 作为 ROS 2 网络中的一等节点

### 2.8 开源生态与事实标准

ROS 采用宽松开源许可（ROS 1 多为 BSD，ROS 2 核心多为 Apache-2.0），拥有全球社区和大量厂商支持。Nav2、MoveIt 2、Gazebo、micro-ROS，以及具身智能方向的 LeRobot 等工具链都与 ROS 2 对接，使 ROS 2 成为机器人软件的事实标准。对求职而言，**理解 ROS 2 的系统集成与排错，比会背某个算法更有可迁移性**。

## 三、ROS 1 与 ROS 2 的区别

### 3.1 总览对比

| 维度 | ROS 1（以 Noetic 为代表） | ROS 2（以 Jazzy 为代表） |
| --- | --- | --- |
| 设计目标 | 科研与单机器人原型 | 生产部署、多机器人、嵌入式、实时与安全 |
| 生命周期 | 2020-05 发布，2025-05-31 EOL | 2024-05 发布，支持到 2029-05 |
| 架构 | 中心化：`roscore`/`rosmaster` 管注册与发现，存在单点故障 | 去中心化：节点通过 DDS 自动发现，无 master |
| 通信中间件 | 自研：XML-RPC（注册/参数）+ TCPROS/UDPROS（传输） | DDS（RTPS），经 RMW 抽象可换 Fast DDS（默认）、Cyclone DDS、Connext 等 |
| 通信方式 | 话题、服务、动作（actionlib）、全局参数服务器 | 话题、服务、动作、节点级参数；QoS 可按话题配置 |
| 接口类型写法 | `geometry_msgs/Twist` | `geometry_msgs/msg/Twist`（服务 `pkg/srv/Type`，动作 `pkg/action/Type`） |
| 实时性 | 回调在 spin 中执行，无 QoS 与实时保障 | 执行器、回调组、组件节点、QoS，更利于实时设计，但仍不是 RTOS |
| 安全 | 默认无认证/加密，依赖可信网络 | DDS-Security / SROS2：认证、加密、访问控制 |
| 多机与多机器人 | 单 master，多 master 需额外方案；靠 `ROS_MASTER_URI` 等配置 | 天然支持多 Domain（`ROS_DOMAIN_ID`）、命名空间；DDS 自动发现 |
| 核心库 | `roscpp`、`rospy` | `rclcpp`、`rclpy`（底层 `rcl`），另有 Rust 等社区客户端 |
| 构建系统 | catkin：`catkin_make` / `catkin build` | ament + colcon：`colcon build` |
| 启动方式 | `roslaunch` + XML `.launch` | `ros2 launch` + Python `.launch.py`（也支持 XML/YAML） |
| 平台 | 以 Ubuntu 为主 | 官方支持 Ubuntu、Windows、RHEL 等多平台；支持 micro-ROS |
| 生态工具 | RViz、Gazebo Classic 11、MoveIt 1、`move_base`、rosbag（1 代） | RViz2、Gazebo Harmonic（`gz sim`）、MoveIt 2、Nav2、rosbag2 |

### 3.2 架构与发现机制：从 Master 到 DDS

ROS 1 采用中心化的 **Master**（`roscore` 同时启动 `rosmaster`、参数服务器等）：

```text
ROS 1：
节点 A ──XML-RPC 注册/查询──▶ rosmaster ◀──XML-RPC 注册/查询── 节点 B
节点 A ◀──────────── TCPROS / UDPROS（牵线后节点直连传数据） ────────────▶ 节点 B
```

- 启动节点前要先有 `roscore`；Master 只负责注册和牵线，数据仍是节点间直连
- 风险：Master 挂了，新节点无法发现、参数服务不可用；多机依赖 `ROS_MASTER_URI`、`ROS_IP`、`ROS_HOSTNAME` 配置
- 多机器人系统没有标准方案，通常要改造单 Master 结构

ROS 2 移除 Master，改为基于 **DDS** 的点对点发现：

```text
ROS 2：
节点 A ──DDS 发现 + RTPS 传输（经 RMW 层）──▶ 节点 B
（无中心节点；同一 ROS_DOMAIN_ID 内自动发现，QoS 协商成功才收发）
```

- 节点启动后自动发现同域节点，无单点故障
- `ROS_DOMAIN_ID`（默认 0）隔离通信域；同机不同域互相看不见
- 多机同域需要网络可达和正确的 DDS 配置；大规模系统可用 DDS Discovery Server 降低发现开销
- 调试第一步常是 `ros2 topic list -t`、`ros2 topic info -v`，确认节点和 QoS 是否匹配

关键架构变化：**ROS 1 自己实现了发现、序列化和传输（XML-RPC + TCPROS/UDPROS）；ROS 2 复用成熟的 DDS 中间件，并通过 RMW 屏蔽具体实现**。

### 3.3 通信机制与 QoS

- **话题/服务**：概念不变，但 ROS 2 接口命名带类别目录。例如 ROS 1 的 `geometry_msgs/Twist` 在 ROS 2 中写作 `geometry_msgs/msg/Twist`，服务写作 `std_srvs/srv/Empty`。
- **参数**：ROS 1 是全局参数服务器（`rosparam`），所有节点共享一个命名空间树；ROS 2 参数属于节点，节点通过 `declare_parameter` 声明类型，可设置描述、范围和变更回调，用 `ros2 param list/get/set/describe` 操作。参数不再是跨节点共享状态，跨节点同步要靠服务或话题。
- **动作**：ROS 1 用 `actionlib`；ROS 2 用基于话题和服务的原生 Action（`rclcpp_action` / `rclpy.action`），CLI 为 `ros2 action send_goal`，带反馈、取消、抢占等语义。
- **QoS**：ROS 1 只有队列长度 `queue_size`（发布端/订阅端）；ROS 2 把 `reliability`（`reliable` / `best_effort`）、`durability`（是否给后加入的订阅者补发历史）、`history`、`depth`、`deadline`、`liveliness`、`lifespan` 变成可配置项。发布者与订阅者 QoS 不兼容时不会建立通信，这是 ROS 2 特有的排错点，用 `ros2 topic info -v` 查看两端 QoS。详细说明见 [QoS 简介](qos.md)。
- **时间**：两者都有仿真时间（`use_sim_time`）；ROS 2 中它是节点级参数，节点声明后可用 `ros2 param get /节点名 use_sim_time` 查看。

### 3.4 构建、启动与接口定义

| 事项 | ROS 1 | ROS 2 |
| --- | --- | --- |
| 构建工具 | `catkin_make` / `catkin build` | `colcon build`（可加 `--packages-select`、`--symlink-install`） |
| 构建系统 | `catkin` | `ament_cmake`（C++）、`ament_python`（Python），也支持普通 CMake 包 |
| 工作空间布局 | `src/`、`build/`、`devel/`，source `devel/setup.bash` | `src/`、`build/`、`install/`、`log/`，source `install/setup.bash` |
| 依赖声明 | `package.xml` 中 `buildtool_depend` 为 `catkin` | `package.xml` 的 `<build_type>` 为 `ament_cmake` 或 `ament_python` |
| 消息编译 | `message_generation` / `message_runtime`，`add_message_files`、`generate_messages` | `rosidl_default_generators`、`rosidl_generate_interfaces`，接口包依赖 `rosidl_default_runtime` |
| 启动文件 | `roslaunch` + XML `.launch` | `ros2 launch` + Python `.launch.py`（也支持 XML/YAML） |
| 可执行入口 | `add_executable`、`catkin_install_python` 等 | C++：`ament_target_dependencies` + `install(TARGETS ...)`；Python：`setup.py` 的 `console_scripts` |

> 构建备忘：照搬 ROS 1 教程里的 `catkin_make`、`devel/setup.bash` 会导致“找不到包”；Python 包还要在 `setup.py` 里配置 `data_files` 安装 launch 文件，相关坑见 [困难问题与排错记录](../reference/troubleshooting-log.md)。

### 3.5 实时性、安全与部署

| 方向 | ROS 1 | ROS 2 |
| --- | --- | --- |
| 实时性 | 单线程 `spin` 回调、无 QoS，难以保证时序；实时需求常绕开 ROS 直接写驱动 | 执行器（单线程/多线程/静态单线程）、回调组、生命周期节点、组件节点、DDS 传输与 QoS 可选；仍是软实时框架，硬实时靠实时 OS/MCU 配合 |
| 安全 | 无内置认证、加密、访问控制，默认信任局域网 | SROS2 / DDS-Security：证书认证、加密、按域或节点的访问控制，`ros2 security` 管理密钥库 |
| 多机器人 | 单 Master，多机需额外方案 | 多 Domain、多命名空间、多机 DDS 发现 |
| 网络适应 | 弱网、断链时表现有限 | QoS 可取舍可靠与低延迟，支持持久化、存活检测，适应不稳定网络 |
| 平台 | 以 Ubuntu 为主 | 官方支持 Ubuntu、Windows、RHEL 等；嵌入式支持 micro-ROS |
| 部署形态 | 每个节点通常是独立进程 | 支持节点组合进同一进程（component container），减少进程开销与拷贝 |

### 3.6 生态与工具对照

| 能力 | ROS 1（Noetic） | ROS 2（Jazzy） |
| --- | --- | --- |
| 可视化 | `rviz` | `rviz2` |
| 仿真 | Gazebo Classic 11（`gazebo_ros`，2025-01 已 EOL） | Gazebo Harmonic（`gz sim` + `ros_gz`） |
| 导航 | `move_base` 等 ROS 1 导航栈 | Nav2（行为树、成本地图、MPPI 等） |
| 机械臂 | MoveIt 1 | MoveIt 2（`moveit_py` / `pymoveit2`） |
| 记录回放 | `rosbag`（1 代） | `rosbag2`（`ros2 bag`） |
| 坐标变换 | `tf` | `tf2` |
| 客户端库 | `roscpp` / `rospy` | `rclcpp` / `rclpy` |
| 语言基线 | Noetic：C++14、Python 3.8 | Jazzy：C++17、Python 3.12；Lyrical 起 C++20 |
| 桥接 | `ros1_bridge` | 同左，但受版本和平台限制，只作迁移过渡 |

### 3.7 常用命令与 API 对照

| 用途 | ROS 1 | ROS 2 |
| --- | --- | --- |
| 启动核心 | `roscore` | 无（节点直接启动，或用 `ros2 launch` 成组启动） |
| 运行节点 | `rosrun <pkg> <node>` | `ros2 run <pkg> <node>` |
| 查看节点 | `rosnode list` | `ros2 node list` |
| 话题调试 | `rostopic list/echo/pub/hz` | `ros2 topic list/echo/pub/hz`（类型写全 `<pkg>/msg/<Type>`） |
| 服务调用 | `rosservice list/call` | `ros2 service list/call`（类型写全 `<pkg>/srv/<Type>`） |
| 参数操作 | `rosparam get/set/load` | `ros2 param list/get/set/describe` |
| 启动文件 | `roslaunch <pkg> <file>.launch` | `ros2 launch <pkg> <file>.launch.py` |
| 录制回放 | `rosbag record/play` | `ros2 bag record/play` |
| C++ 初始化 | `ros::init` + `ros::NodeHandle` | `rclcpp::init` + `rclcpp::Node::make_shared` |
| Python 初始化 | `rospy.init_node` | `rclpy.init` + `Node` 子类 |
| 发布者/订阅者 | `advertise` / `subscribe` | `create_publisher` / `create_subscription` |
| 多机配置 | `ROS_MASTER_URI`、`ROS_IP`、`ROS_HOSTNAME` | `ROS_DOMAIN_ID`、`RMW_IMPLEMENTATION`、DDS 配置（多网卡场景） |

### 3.8 兼容与迁移

- **API 不兼容**：ROS 2 不是 ROS 1 的向后兼容升级，节点代码、启动文件、构建脚本和包描述基本都要改；保留下来的是核心概念（节点、话题、服务、动作、TF、Launch 等）。
- **桥接共存**：`ros1_bridge` 可在同一网络中转发部分 ROS 1/ROS 2 消息，用于迁移期间的过渡；受 ROS 版本、Ubuntu 版本和平台限制，不建议作为长期架构。
- **迁移顺序**：先把 ROS 1 包拆成可独立运行的节点，逐一改写为 ROS 2 包；优先迁移无状态的传感器和算法节点，最后迁移带状态的控制器与 launch 编排。官方提供 [ROS 1 → ROS 2 迁移指南](https://docs.ros.org/en/jazzy/How-To-Guides/Migrating-from-ROS1.html)。
- **不要直接翻译命令**：`roscore`、`rosparam`、`rosbag` 等没有一一对应的同名命令，按上表替换。

## 四、选型建议与常见误区

**选型建议**

- 新项目、新学习：直接用 **ROS 2 LTS**。当前环境用 Ubuntu 24.04 + Jazzy（支持到 2029-05），后续可迁 Lyrical Luth；不要在新机器上装 ROS 1。
- 维护存量 ROS 1 项目：能读懂 `roscore`、`catkin`、`actionlib`、`move_base` 等概念即可；迁移优先用 `ros1_bridge` 过渡或逐包重写，不要将 ROS 1 作为新功能的底座。
- 嵌入式与真机：MCU 侧优先看 micro-ROS；上位机用 ROS 2，二者通过 Agent 接入同一 DDS 域。

**常见误区**

| 误区 | 正确理解 |
| --- | --- |
| ROS 是操作系统 | 它是运行在操作系统之上的软件框架和中间件，不是内核；硬实时需 RTOS 或实时 Linux 配合 |
| ROS 2 只是 ROS 1 升级版 | API 不兼容；底层从 Master + TCPROS 换成 DDS，构建、启动、接口、参数体系都变了 |
| ROS 2 就是 DDS | DDS 是底层通信中间件，ROS 2 通过 RMW 抽象它，还包含接口、工具、launch、测试等一整套框架 |
| ROS 2 没有中心节点所以绝对可靠 | 无单点发现故障，但仍要正确配置 `ROS_DOMAIN_ID`、网络与 QoS；大规模系统可能需要 Discovery Server |
| 有 QoS 就是硬实时 | QoS 是通信质量与语义控制，不提供实时调度保证；确定性控制要放在实时执行器和底层控制器 |
| 节点能跑通就通信正常 | ROS 2 要同时满足同域、类型一致、QoS 匹配；否则 `ros2 node list` 能看到节点但数据不通，用 `ros2 topic info -v` 查两端 QoS |

## 五、参考资料

- ROS 2 设计文档：<https://design.ros2.org>（含 Why ROS 2、DDS、QoS、安全等专题）
- ROS 2 官方文档（Jazzy）：<https://docs.ros.org/en/jazzy/>
- ROS 2 发行版时间表 REP 2000：<https://ros.org/reps/rep-2000.html>
- ROS 1 Noetic EOL 公告：<https://www.ros.org/blog/noetic-eol/>
- 相关站内文档：[DDS 简介](dds.md)、[QoS 简介](qos.md)、[学习路线](../roadmap/learning-roadmap.md)、[第一周行动计划](../roadmap/week1-plan.md)、[双系统与 WSL2 环境清单](../setup/env-setup-checklist.md)、[困难问题与排错记录](../reference/troubleshooting-log.md)
