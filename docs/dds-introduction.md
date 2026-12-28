# DDS 简介：主要特点与实现

> 用途：DDS 入门与面试速查，讲清 DDS 标准、核心模型、主要特点、主流实现及其与 ROS 2 的关系。
> 范围：以 DDS 1.4（DCPS）和 DDSI-RTPS 线协议为主，覆盖 ROS 2 生态中常见的实现；不展开 RTPS 报文逐字段格式。
> 环境基线：Ubuntu 24.04 + ROS 2 Jazzy（默认 RMW 为 Fast DDS），与 [ROS 简介](ros-introduction.md)、[学习路线](learning-roadmap.md) 保持一致。

## 一、DDS 是什么

DDS（Data Distribution Service，数据分发服务）是 OMG（Object Management Group）制定的**数据中心化发布/订阅（Data-Centric Publish-Subscribe，DCPS）中间件标准**。它不是某一款具体软件，也不是操作系统或编程语言。

一句话概括：**应用只负责往“全局数据空间”里写数据、从里面读数据；数据怎么被发现、怎么传输、丢了是否重传、延迟与可靠性如何取舍，由中间件按 Topic 和 QoS 契约完成。**

三个要点：

- **标准与实现分离**：OMG 定义 API/语义（DDS 1.4）、互操作线协议（DDSI-RTPS），以及类型、安全、RPC 等规范；eProsima Fast DDS、Eclipse Cyclone DDS、RTI Connext DDS 是各自的具体实现。
- **数据面去中心化**：标准模型没有必须常驻的消息代理（broker），发布者与订阅者直接发现并交换数据；发现阶段默认用组播/单播，也可按实现能力使用 Discovery Server。
- **面向实时分布式系统**：提供细粒度 QoS、自动发现、多播和可插拔传输，长期用于机器人、车载、工业控制、航空电子等对时延和可靠性有要求的领域。

### 1.1 标准族

| 规范 | 作用 |
| --- | --- |
| DDS 1.4（DCPS） | 核心模型：Domain、DomainParticipant、Topic、DataWriter/DataReader、QoS、监听器等 |
| DDSI-RTPS 2.5 | 互操作线协议：报文格式、发现（SPDP/SEDP）、可靠传输；不同厂商实现靠它互通 |
| DDS-XTypes | 类型系统、类型演化与兼容规则，配合 IDL 定义数据结构 |
| DDS-Security | 安全模型：认证、访问控制、加密、安全日志，采用插件式 SPI 架构 |
| DDS-RPC 1.0 | 在 DDS 之上提供请求/应答服务模型，支持同步/异步调用和超时 |
| DDS-XML / DDS-JSON | QoS、实体、类型的 XML/JSON 配置语法 |
| DDS-XRCE 1.0 | 资源极度受限设备通过 Client-Agent 架构接入 DDS |
| DDS-TSN 1.0 | DDS 与时间敏感网络（TSN）的映射 |
| DDS-WEB / DDS-OPCUA | Web 接入、与 OPC UA 互通的网关规范 |
| DDS-DLRL 1.4 | 可选的数据本地重建层，较早且机器人领域少用 |

> 具体版本号以 OMG / DDS Foundation 页面为准；工程中高频使用的是 DDS 1.4 + DDSI-RTPS + XTypes + Security。

### 1.2 与 ROS 2 的关系

ROS 2 把通信层抽象为 RMW（ROS Middleware Interface），DDS 是最主流的 RMW 后端：

- **DDS 负责**：节点发现、消息序列化、网络传输、QoS 执行、可选的安全通信；
- **ROS 2 在上层负责**：节点/参数/生命周期、`rclcpp`/`rclpy` API、`.msg`/`.srv`/`.action` 接口、launch、`ros2` 命令行、rosbag2 等工具；
- 调 ROS 2 通信问题时要能穿透到 DDS 层：**Domain 是否一致、类型是否一致、QoS 是否匹配、发现是否可达**。

## 二、核心模型

```text
Domain（如 ROS_DOMAIN_ID=0，隔离的全局数据空间）
└── DomainParticipant（应用进程/节点在 DDS 中的身份）
    ├── Publisher ── DataWriter ──┐
    │   （可多个，支持 Partition） │
    ├── Subscriber ─ DataReader ──┼── Topic（名称 + 数据类型 + QoS）
    │   （可多个，支持 Partition） │         │
    └── Topic / ContentFilteredTopic        ▼
                                      Global Data Space（全局数据空间）
```

| 实体 / 概念 | 职责 |
| --- | --- |
| Domain | 隔离的通信域；不同 Domain 之间默认完全不可见。ROS 2 对应 `ROS_DOMAIN_ID` |
| DomainParticipant | 应用在 Domain 中的身份与资源容器，负责发现和创建实体；ROS 2 节点通常对应一个 Participant（由 RMW 决定） |
| Publisher / Subscriber | 发布/订阅侧容器，承载 Partition、Presentation 等 QoS，并管理 DataWriter/DataReader |
| DataWriter / DataReader | 真正收发数据的端点，持有 Reliability、Durability、History 等 QoS |
| Topic | 全局数据空间中的“数据主题”，由名称、数据类型和 QoS 共同定义；同名、类型兼容、QoS 兼容的 Writer/Reader 才会匹配 |
| Instance（实例） | 同一 Topic 内由 key 字段区分的多个数据对象，例如同一 Topic 下每台机器人、每个航班一个实例 |
| Sample（样本） | 某实例的一次数据快照；DataReader 缓存中可保存多个 Sample |
| Listener / WaitSet / StatusCondition | 事件与等待机制，用于异步回调或等待数据/状态变化 |
| Built-in Topics | DDS 内置发现主题（参与者、发布者、订阅者等），供实现交换发现信息 |

**读写语义**：DDS 提供 `read()`（读取但保留）和 `take()`（读取并移除）两种访问方式；每个 Sample 附带 `SampleInfo`，包含 **SampleState**（READ/NOT_READ）、**ViewState**（NEW/NOT_NEW）和 **InstanceState**（ALIVE / NOT_ALIVE_DISPOSED / NOT_ALIVE_NO_WRITERS），用于判断数据有效性、实例是否已销毁或写者是否已离线。`valid_data` 为 false 的 Sample 是状态通知，不是有效数据。

## 三、主要特点

### 3.1 数据中心化发布/订阅

DDS 以“数据”为中心，而不是以“消息队列”或“远程调用”为中心：

- 所有参与者共享一个虚拟的**全局数据空间**，通过 `Topic` 名定位数据；
- 写者不需要知道谁在读、读到哪里；读者不需要知道谁在写；
- 参与者可以随时加入、退出，系统拓扑变化无需重新配置；
- 同一 Topic 支持多写者、多读者，天然一对多、多对多；
- 后加入的读者可以通过 Durability 获取历史样本（见 3.3 节）。

类比后端：它更像“带强类型和多级 QoS 的共享状态总线”，而不是“点对点 RPC”或“持久化日志队列”。传感器状态、位姿、里程计、控制指令这类**持续覆盖最新值**的数据，用 `KeepLast(1)` 或 `KeepLast(N)` 就很自然。

### 3.2 自动发现与去中心化

DDS 不依赖中心 broker 做数据转发，节点通过 RTPS 发现协议自动组网：

1. **SPDP（Simple Participant Discovery Protocol）**：参与者周期性通过组播（或配置的单播 peers）宣告自己的存在；
2. **SEDP（Simple Endpoint Discovery Protocol）**：发现对方后，交换各自的 DataWriter/DataReader 信息，包括 Topic 名、数据类型和 QoS；
3. **匹配**：同一 Domain 内，Topic 名相同、数据类型兼容、QoS 互相满足（offered ≥ requested）时才建立通信；否则 Writer/Reader 可能都看得见，但数据不通。

工程注意点：

- 企业网络、VPN、Docker、WSL2 或部分 Wi-Fi 可能禁掉组播，此时需要配置单播 peers、Discovery Server 或限定发现范围；
- 默认发现流量随参与者数量近似 O(n²) 增长，几十个以上参与者的大系统可用 Domain 分段、Discovery Server 降低开销；
- 多网卡主机要明确 DDS 使用的网卡/地址，避免发现包发错网段。

### 3.3 QoS 契约（RxO）

QoS 是 DDS 最有辨识度的部分：每个 Writer **提供（Offered）**一组 QoS，每个 Reader **请求（Requested）**一组 QoS，只有满足 RxO（Requested vs Offered）兼容规则才会匹配。

常见策略：

| 策略 | 取值 | 作用 |
| --- | --- | --- |
| Reliability | `RELIABLE` / `BEST_EFFORT` | 是否保证送达；可靠模式可在 UDP 上重传 |
| Durability | `VOLATILE` / `TRANSIENT_LOCAL` | 是否给后加入的订阅者补发历史样本；标准另有 Transient/Persistent，但 ROS 2 主要暴露前两种 |
| History | `KEEP_LAST` / `KEEP_ALL` | 每个实例保留最近 N 条还是全部样本 |
| Depth | 队列深度 | `KEEP_LAST` 时的 N |
| Deadline | 周期 | 相邻样本之间允许的最大间隔，违约触发回调 |
| Lifespan | 时长 | 样本从发布到被接收的最大有效期，过期样本丢弃 |
| Liveliness + lease_duration | `AUTOMATIC` / `MANUAL_BY_TOPIC` | 写者如何证明存活，以及租期长度 |
| Ownership + strength | `SHARED` / `EXCLUSIVE` | 同一实例有多个写者时，是否只采用最强写者的数据（用于冗余/主备） |
| Partition | 字符串列表 | Publisher/Subscriber 级别的逻辑分区，不改变 Topic 名即可隔离匹配 |
| TimeBasedFilter | 最小间隔 | 读者端限流，只接收间隔内最新样本 |
| ContentFilteredTopic | 内容表达式 | 读者端按内容过滤，减少不相关数据（各实现/语言支持程度不同） |
| Presentation | 顺序 / 一致性 | 控制一组样本的访问顺序和原子性，高级场景使用 |
| ResourceLimits | 数量上限 | 限制实例数、样本数、写者数等，防止无界资源占用 |

> 范围说明：前 7 项（Reliability、Durability、History、Depth、Deadline、Lifespan、Liveliness）由 ROS 2 的 `QoSProfile` 直接暴露；ContentFilteredTopic 严格说是 Topic 级过滤能力，经订阅选项暴露；Ownership、Partition、TimeBasedFilter、Presentation、ResourceLimits 属于 DDS 级策略，ROS 2 的 `rclpy`/`rclcpp` QoS API 默认不暴露，通常通过 DDS XML 配置或实现特定接口设置。

兼容方向（Offered 必须满足 Requested）：

| 策略 | 兼容规则 | 例子 |
| --- | --- | --- |
| Reliability | Reliable 可满足 Reliable/BestEffort；BestEffort 只能满足 BestEffort | 写者 Reliable + 读者 BestEffort → 通；写者 BestEffort + 读者 Reliable → 不通 |
| Durability | TransientLocal 可满足 TransientLocal/Volatile；Volatile 只能满足 Volatile | 写者 TransientLocal + 读者 Volatile → 通（只收新数据）；写者 Volatile + 读者 TransientLocal → 不通 |
| Deadline | 写者承诺的 deadline ≤ 读者要求的 deadline | 写者 100ms、读者 50ms → 不满足 |
| Liveliness | ManualByTopic > ManualByParticipant > Automatic，且写者租期 ≤ 读者租期 | 写者 Automatic 不能满足读者 ManualByTopic |

QoS 还会产生事件回调：DeadlineMissed、LivelinessLost/Changed、OfferedIncompatibleQoS、SampleLost/Rejected 等，可用于诊断“为什么没有数据”。

#### 3.3.1 各 QoS 简要说明

**1. Reliability（可靠性）**

- 含义：控制样本是否必须送达。`RELIABLE` 会通过 AckNack/重传保证送达（UDP 上也能实现）；`BEST_EFFORT` 尽力发送，网络拥塞或丢包时可能丢失。
- 取值：`RELIABLE` / `BEST_EFFORT`（另有 `SYSTEM_DEFAULT`，ROS 2 还有 `BEST_AVAILABLE` 自动匹配对端能力）。
- 适用：控制指令、服务调用用 `RELIABLE`；高频传感器流（激光雷达、IMU、图像）用 `BEST_EFFORT`，丢帧换低延迟。
- ROS 2 默认：`RELIABLE`；`SensorDataQoS()` = `BEST_EFFORT`。
- 兼容：写者 `RELIABLE` 可满足读者的 `RELIABLE` 或 `BEST_EFFORT`；写者 `BEST_EFFORT` 不能满足读者 `RELIABLE`。

**2. Durability（持久性）**

- 含义：写者在样本发布后是否继续保留历史数据，供后加入的订阅者补收。`VOLATILE` 不保留历史；`TRANSIENT_LOCAL` 写者为晚加入的读者保留历史样本（类似 ROS 1 的 latched topic）。
- 取值：`VOLATILE` / `TRANSIENT_LOCAL`（标准还定义 `TRANSIENT`、`PERSISTENT`，但 ROS 2 默认只暴露前两种）。
- 适用：静态地图、静态 TF、最后已知状态等“只发布一次但晚到读者也需要”的数据用 `TRANSIENT_LOCAL`；实时流用 `VOLATILE`。
- 注意：`TRANSIENT_LOCAL` **不是**长期存储或数据库；历史深度仍受 History/Depth 限制，写者退出后样本通常不再保留。
- 补充：读者要真正收到历史样本，还需要 `Reliability=RELIABLE`；`BEST_EFFORT` 读者只能收新数据。
- 兼容：写者 `TRANSIENT_LOCAL` 可满足两种读者；写者 `VOLATILE` 不能满足请求 `TRANSIENT_LOCAL` 的读者。

**3. History（历史）**

- 含义：每个实例在缓存中保留样本的策略。`KEEP_LAST` 只保留最近 N 个样本（N 由 Depth 指定）；`KEEP_ALL` 尽可能保留所有样本，直到达到 ResourceLimits 或底层资源上限。
- 取值：`KEEP_LAST` / `KEEP_ALL`（ROS 2 还有 `SYSTEM_DEFAULT`）。
- 适用：机器人中绝大多数话题用 `KEEP_LAST + Depth(1~10)`，因为下游只关心最新状态；只有需要完整序列回放或审计时才考虑 `KEEP_ALL`，且应同时设置资源上限。
- 兼容性：History 不参与 RxO 兼容判断；写者与读者可以各自选择不同的 History，各自独立缓存。

**4. Depth（深度）**

- 含义：`History=KEEP_LAST` 时每个实例保留的样本数量；写端队列满会丢弃最旧样本，读端队列满也会丢弃旧样本或产生 `SampleLost` 事件。
- 取值：任意非负整数；ROS 2 中 `KEEP_LAST` 为 0 会被警告并当作 `SYSTEM_DEFAULT` 处理。
- 适用：控制指令常用 `Depth=1`（只要最新一条）；图像/点云这类大消息要控制 Depth，别堆积占用内存；默认 10 适合一般话题。
- 注意：Depth 越大不等于越可靠；高频率话题配大 Depth 会放大内存与延迟。

**5. Deadline（截止时间）**

- 含义：同一个实例相邻两个样本之间允许的最大间隔。读者请求的 Deadline 到期仍未收到新样本时触发 `RequestedDeadlineMissed` 事件；写者提供 Deadline 后若超时未发，触发 `OfferedDeadlineMissed`。
- 取值：`Duration`（默认无限）。
- 适用：看门狗式监控，例如 `/cmd_vel` 必须至少每 100ms 更新一次；心跳/状态话题做活性保证。
- 兼容：写者承诺的 Deadline 周期必须 ≤ 读者要求的周期（写者 100ms 可以满足读者 100ms 或 200ms，不能满足读者 50ms）。
- 说明：Deadline 只做检测与通知，**不会自动重发或恢复**，降级逻辑要自己实现。

**6. Lifespan（生命周期）**

- 含义：单个样本从发布时刻起在多长时间内有效；超过 Lifespan 的样本即使仍在缓存中也会被丢弃，不会被传给读者。
- 取值：`Duration`（默认无限）。
- 适用：带时效的状态估计（位姿、目标点、障碍物）、传感器融合中的过期数据；避免晚到的旧数据误导控制。
- 与 Deadline 的区别：Deadline 关注“**该来没来**”，Lifespan 关注“**来了但已经过期**”。
- 兼容性：Lifespan 不是 RxO 兼容项（RxO = NO），发布者与订阅者不会因 Lifespan 不同而拒绝匹配；标准主要定义在 Topic/DataWriter 侧，ROS 2 的 `QoSProfile` 虽然两端都可设置，实际过期控制以写者侧为主（各实现略有差异）。

**7. Liveliness + Lease Duration（活跃性与租期）**

- 含义：判断写者是否仍然存活的机制。`AUTOMATIC`：写者只要在该参与者内**任意**写者发布过数据，就视为存活；`MANUAL_BY_TOPIC`：写者必须显式调用 `assert_liveliness()`（或在该实例发布）来续期。`lease_duration` 是允许的最长“失联”时间，超过后读者侧收到 `LivelinessLost` 或 `LivelinessChanged`。
- 取值：`AUTOMATIC` / `MANUAL_BY_TOPIC`（标准另有 `MANUAL_BY_PARTICIPANT`，ROS 2 旧称 `MANUAL_BY_NODE`，已弃用）；`lease_duration` 默认无限。
- 适用：需要快速感知进程崩溃、通信静默或控制器掉线的场景；`MANUAL_BY_TOPIC` 粒度更细，成本也更高。
- 兼容：`MANUAL_BY_TOPIC` > `MANUAL_BY_PARTICIPANT` > `AUTOMATIC`；写者承诺的租期必须 ≤ 读者要求的租期。
- 注意：Liveliness 是基于时间的检测，不是毫秒级故障诊断；租期设得太短会因调度抖动误判。

**8. Ownership + OwnershipStrength（所有权与强度）**

- 含义：同一 Topic、同一实例有多个写者时，决定读者接收谁的数据。`SHARED`：所有写者的数据都接收；`EXCLUSIVE`：只接收 `ownership_strength` 数值最大写者的数据；该写者失联/降级后自动切到下一个最强写者。
- 取值：`SHARED` / `EXCLUSIVE`；强度是整数。
- 适用：主备冗余控制器、双激光雷达切换；写者故障时读者无需改代码即可切换来源。
- 注意：需要同时配置 Liveliness 才能及时触发切换；属于 DDS 级策略，ROS 2 `QoSProfile` 未直接暴露，需通过 DDS XML/QoS 配置或特定 RMW 接口设置。

**9. Partition（分区）**

- 含义：Publisher 和 Subscriber 各自携带一组字符串分区名；只有分区名有交集时才会匹配，Topic 名本身不变。
- 取值：字符串列表，支持通配符（由实现定义）。
- 适用：同一 Topic 逻辑隔离多组发布者/订阅者，例如 `robot_a`/`robot_b`、不同租户或不同测试环境；比创建多个 Topic 更省发现和配置成本。
- 注意：ROS 2 的 Topic 命名空间不完全等价于 DDS Partition；`rclpy`/`rclcpp` 的 QoS API 默认不暴露 Partition，需要时通过 RMW/DDS XML 配置。

**10. TimeBasedFilter（基于时间的过滤）**

- 含义：DataReader 端的最小更新间隔；同一实例在该时间窗内只接收一次更新，更快的样本被过滤掉。属于 DataReader 的 QoS。
- 取值：`Duration`（默认 0，不过滤）；`minimum_separation` 必须小于等于该读者的 Deadline 周期，否则 QoS 配置不一致。
- 适用：下游控制/显示不需要高频更新、希望降低回调频率和 CPU 占用的场景；例如视觉仪表盘只按 10Hz 显示 100Hz 的位姿。
- 注意：过滤效果取决于 DDS 实现（如 Fast DDS 中该策略可配置并随发现传播，但部分版本尚未完整实现）；它主要减少读者侧回调与处理开销，不能替代发布端降频。

**11. ContentFilteredTopic（内容过滤主题）**

- 含义：在 Topic 之上加过滤表达式，DataReader 只收到满足条件的样本（例如 `temperature > 100`）。严格说它是 TopicDescription 的一种，不是普通 QoS 策略。
- 取值：过滤表达式 + 表达式参数；表达式语法遵循 DDS 规范，具体字段和函数支持取决于 DDS 实现。
- 适用：只关心特定实例/字段的子集，如只订阅某个机器人或异常温度；ROS 2 设计文档也讨论过把 ContentFilteredTopic 用于 `/parameter_events` 和 action feedback/status，以减少无关数据的传输。
- ROS 2 对应：`rclpy` 的 `ContentFilterOptions`（`create_subscription(..., content_filter_options=...)`）和 `rclcpp` 的 `SubscriptionOptions::content_filter_options`；过滤由支持该能力的 RMW/DDS 执行，并非所有 RMW 都支持，具体支持程度以当前中间件实现为准。
- 注意：在不支持内容过滤的 RMW 上，数据可能全部传到读者进程后再由应用层过滤，网络与序列化开销不会降低。

**12. Presentation（表现）**

- 含义：控制一组相关样本对读者的可见顺序与一致性。`access_scope` 可设为 `INSTANCE`、`TOPIC` 或 `GROUP`；配合 `ordered_access`（是否按发布顺序交付）、`coherent_access`（是否把一组变更作为一个原子单元提交）。
- 取值：`access_scope` + `ordered_access` + `coherent_access`。
- 适用：需要把多个字段/实例作为一致快照读取的高级场景（如协同状态更新）；普通机器人话题几乎不需要改。
- 注意：Presentation 属于 Publisher/Subscriber 级 QoS；ROS 2 的 `QoSProfile` 未暴露，需通过 DDS XML 或实现 API 配置；开启一致性访问会增加缓存和延迟。

**13. ResourceLimits（资源限制）**

- 含义：限制实体可用的样本数、实例数、每实例样本数等，防止内存和缓存无界增长。典型项包括 `max_samples`、`max_instances`、`max_samples_per_instance`。
- 取值：整型上限；DDS 规范默认是 `LENGTH_UNLIMITED`，但具体实现有自带默认值（如 Fast DDS 默认 `max_samples=5000`、`max_instances=10`、`max_samples_per_instance=400`），需要结合场景收紧。
- 适用：`KEEP_ALL` 必须配 ResourceLimits；长期运行的机器人节点、多实例 Topic（大量传感器/目标）要设置上限，避免泄漏式增长。
- 注意：资源超限时会出现 `SampleRejected`、`SampleLost` 等事件或写失败；上限不是越大越好，要结合内存预算、消息大小和频率评估。

**小结**：日常开发最常改的是 Reliability、Durability、History/Depth 四项；Deadline、Lifespan、Liveliness 用于时效与活性监控；其余几项属于 DDS 高级能力，ROS 2 默认不暴露，需要时再查对应实现文档。

### 3.4 实时性与传输

- **传输通道可插拔**：标准以 RTPS over UDP/IP 为基础，支持单播与组播；实现通常还提供 TCP 和同机共享内存（SHM），可选自定义传输。
- **可靠通信**：Reliable 模式通过心跳（Heartbeat）、确认（AckNack）和重传在不可靠的 UDP 上实现可靠交付；BestEffort 模式面向低延迟/高频率、允许丢帧的传感器流。
- **实时相关配置**：同步/异步发布、流控制器（Flow Controller）限速、样本批处理、传输优先级、延迟预算（Latency Budget）、时间戳与 Destination Order、共享内存零拷贝/数据借用（loan）等。
- **实时边界**：DDS 本身不是实时操作系统，也不提供硬实时调度保证。硬实时闭环需要 RTOS / RT Linux、CPU 隔离、内存预分配、优先级设计和底层控制器配合；ROS 2 + DDS 常见的是软实时。

### 3.5 类型系统与互操作性

- 数据类型使用 **IDL** 定义，DDS 提供 C++、C、Java、Python 等语言映射（PSM），应用可以跨语言互通；
- **DDS-XTypes** 定义类型兼容与演化规则：字段增加/可选字段等可在匹配时检查兼容性，避免版本升级后通信直接断裂；
- 线上传输使用 **CDR/XCDR** 序列化，字段布局、字节序、对齐由标准统一约定；
- **DDSI-RTPS** 是开放线协议，不同厂商实现理论上可互通，这也使 DDS 不被单一供应商锁定；
- 配置可用 XML/JSON 描述 QoS、实体和类型，便于部署时调整而不改代码。

> 注意：理论上跨实现互通，不代表所有厂商组合都经过完整验证。ROS 2 官方文档也列出个别不支持的组合（如部分 `WString` 场景），生产系统尽量统一中间件实现。

### 3.6 实例、过滤与冗余

- **Key 与实例**：Topic 数据类型可声明 key 字段，不同 key 值对应不同实例；History、Deadline、Ownership 等 QoS 可按实例生效，避免为每个对象建独立 Topic；
- **实例生命周期**：写者可以 `dispose`（不再更新该实例）或 `unregister`，读者通过 `InstanceState` 感知对象上下线；
- **内容过滤**：ContentFilteredTopic 在读者端筛掉不相关实例/样本；TimeBasedFilter 控制更新频率；
- **冗余主备**：Ownership=EXCLUSIVE + OwnershipStrength 可让多个写者发布同一实例，只采用最强写者的数据，主写者失联后自动切换到备写者。

### 3.7 安全

DDS-Security 通过插件接口（SPI）提供四类能力：

- **Authentication**：参与者身份认证，基于 PKI 证书与握手；
- **Access Control**：按 Domain、Topic、Partition 等粒度控制谁能发布/订阅，使用 governance 与 permissions 文档；
- **Cryptographic**：传输加密、消息认证（如 AES-GCM/AES-GMAC），保护数据机密性与完整性；
- **Logging**：安全事件审计日志。

ROS 2 通过 **SROS2** 管理密钥库、证书与权限文件，并让 RMW 启用 DDS-Security。安全功能不是默认开启的；启用后证书签发、轮换、权限维护和调试复杂度都会上升。

### 3.8 扩展能力

- **DDS-RPC**：在 DDS 的发现、QoS、安全之上提供请求/应答调用，支持同步/异步、futures、超时；
- **DDS-XRCE**：MCU 等资源受限设备通过 XRCE Client 连接 Agent，由 Agent 代理接入 DDS 域；
- **DDS-TSN**：利用时间敏感网络提供确定性传输；
- **DDS-WEB / DDS-OPCUA**：接入 Web 客户端或与 OPC UA 工业系统互通；
- **DDS-XML/JSON**：声明式配置 QoS 和实体，适合多环境部署。

## 四、主流实现

### 4.1 实现分层

```text
应用代码（C++ / C / Python / ...）
        │  DDS API（IDL 语言映射）
        ▼
DDS 实现（DCPS：实体管理、QoS 匹配、发现、历史缓存、安全插件）
        │  RTPS 线协议（CDR/XCDR 序列化、SPDP/SEDP、可靠传输）
        ▼
传输层（UDPv4/UDPv6、TCP、共享内存 SHM、组播等）
        │
        ▼
操作系统与网络硬件
```

一个完整实现通常包含：DDS API 库、QoS/匹配引擎、发现协议、序列化与传输、IDL 编译器或代码生成器，以及可选的安全插件；不同实现的主要差异在资源占用、传输选择、发现策略、配置方式和商业支持。

### 4.2 主流实现对比

| 实现 | 维护方 | 许可 | 核心/语言 | 主要特点 | ROS 2 RMW |
| --- | --- | --- | --- | --- | --- |
| **Fast DDS** | eProsima | Apache-2.0（社区版），另有商业版 Fast DDS Pro | C++ | ROS 2 默认；UDP/TCP/SHM 传输；Discovery Server；安全插件；XML 配置和工具较全 | `rmw_fastrtps_cpp`（默认） |
| **Eclipse Cyclone DDS** | Eclipse 基金会 | EPL-2.0 / EDL（BSD-3-Clause） | C 核心，C++/Python 绑定 | 轻量、资源占用低、确定性延迟；多播和配置较简洁；内置安全插件 | `rmw_cyclonedds_cpp`（Tier 1） |
| **RTI Connext DDS** | RTI | 商业 / 研究许可 | C++/C/Java 等 | 工业级工具链，提供微控制器和功能安全认证变体；需单独安装 | `rmw_connextdds`（完整支持） |
| **GurumDDS** | GurumNetworks | 商业 | C++ | 轻量、启动快；社区资料较少；需单独安装 | `rmw_gurumdds_cpp`（社区支持） |
| **OpenDDS** | Object Computing（OCI）/ 社区 | 开源 | C++ | 历史悠久，支持 DDS 1.4、DDSI-RTPS、Security、XTypes；多传输可插拔 | 无官方 ROS 2 RMW |
| **Micro XRCE-DDS** | eProsima | Apache-2.0 | C99 Client / C++11 Agent | 实现 DDS-XRCE，让 MCU 接入 DDS；micro-ROS 默认中间件 | 经 micro-ROS / `rmw_microxrcedds` |

> Jazzy 发布时配套的中间件版本为 Fast DDS 2.14、Cyclone DDS 0.10、RTI Connext 6.0、GurumDDS 4.2（以发行版文档为准，后续以实际 apt 包版本为准）。

### 4.3 Fast DDS

- 由 eProsima 维护，开源版 Apache-2.0，另有面向工业/国防的 Fast DDS Pro（商业许可，增加 TSN、RPC、Discovery Server 优化等）；
- 提供高层 DDS API 和底层 RTPS API 两层接口，配套 `Fast DDS-Gen` 代码生成器和 Fast CDR 序列化库；
- 传输支持 UDPv4、UDPv6、TCPv4、TCPv6、SHM（共享内存）；
- 内置 Discovery Server，可在禁用组播或大规模节点场景下替代默认的组播发现；
- 支持同步/异步发布、流控、统计模块、可插拔安全插件和 XML profile 配置；
- **ROS 2 每个 LTS 版本的默认中间件**，`rmw_fastrtps_cpp` 随二进制包直接可用，文档和教程最丰富。

### 4.4 Eclipse Cyclone DDS

- Eclipse IoT 项目，核心用 C 实现（提供 C API），同时提供 C++（ISO/IEC C++ PSM）和 Python 绑定；
- 设计目标是轻量、低资源占用和可预测的实时表现，适合嵌入式板卡、节点数量较多或资源受限的系统；
- 支持 RTPS、组播、安全插件、XTypes、共享内存（可选 iceoryx 路线）；
- 通过 `CYCLONEDDS_URI` 加载 XML 配置；配置语法与 Fast DDS 完全不同，不能混用；
- ROS 2 的 Tier 1 RMW（`rmw_cyclonedds_cpp`），与 Fast DDS 同为官方完整支持实现。

### 4.5 RTI Connext DDS

- RTI 公司的商业 DDS 产品，提供研究/评估许可；有面向微控制器、功能安全认证等不同变体；
- 工具链、监控分析和合规文档完善，常见于汽车、航空、国防、工业等对稳定性和认证有要求的项目；
- ROS 2 的 `rmw_connextdds` 为完整支持，但 Connext 本体需要单独安装并配置 `NDDSHOME` 等环境。

### 4.6 GurumDDS

- GurumNetworks 的商业 DDS 实现，定位轻量、快速部署；
- ROS 2 提供 `rmw_gurumdds_cpp`，支持级别为社区支持，GurumDDS 需单独安装；社区资料相对较少。

### 4.7 OpenDDS

- 由 Object Computing（OCI）主导的开源实现，历史较长，广泛用于国防、仿真和大型分布式系统；
- 支持 DDS 1.4、DDSI-RTPS、DDS-Security、XTypes，传输可选 TCP/IP、RTPS/UDP、UDP/IP、IP 组播，并支持自定义传输；
- 不是 ROS 2 官方支持的 RMW，主要用于非 ROS 2 系统或需要与旧系统集成的场景。

### 4.8 Micro XRCE-DDS

- 由 eProsima 维护，Apache-2.0，实现 OMG DDS-XRCE 协议，用于资源极度受限的 MCU；
- 由 C99 编写的 Client 库（完全静态内存、无动态分配）和 C++11 编写的 Agent 组成；官方给出的简单发布/订阅占用约 < 75 KB Flash、约 3 KB RAM（随配置与消息大小变化）；
- 传输支持 UDP、TCP、串口及自定义传输，Client 可运行在 FreeRTOS、Zephyr、NuttX、裸机或 Linux/Windows；
- Agent 代替 Client 加入 DDS 域并代理收发，是 **micro-ROS 的默认中间件**。

```text
MCU / RTOS
  Micro XRCE-DDS Client
        │ Serial / UDP / TCP（DDS-XRCE 协议）
        ▼
Micro XRCE-DDS Agent（Linux / Windows）
        │ RTPS（DDS）
        ▼
DDS Domain（ROS 2 节点所在网络）
```

### 4.9 非 DDS 的 RMW：Eclipse Zenoh

Zenoh（Eclipse 基金会，EPL-2.0）**不是 DDS 实现**，而是另一套面向 IoT/边缘的发布/订阅与路由协议。ROS 2 提供 `rmw_zenoh_cpp` 作为 DDS 之外的 RMW 选择：

- 官方从 Kilted Kaiju 起随二进制包提供；Jazzy 需要单独安装 `ros-jazzy-rmw-zenoh-cpp`；
- 使用前需启动 `rmw_zenohd` 路由器（默认 TCP 7447），与 DDS 的发现模型不同；
- 线开销小、路由灵活，适合弱网、跨网络/云边协同，但工程案例和生态成熟度不如 DDS。

### 4.10 选型建议

- **学习和默认项目**：Jazzy 直接用默认 Fast DDS，资料最多、与教程一致；本路线保持默认，不混用 RMW；
- **资源受限、节点多、追求确定性时延**：考虑 Cyclone DDS，注意配置与 Fast DDS 不通用；
- **需要商业支持、安全认证或成熟工具链**：RTI Connext 商业版或 GurumDDS；
- **MCU 接入**：micro-ROS + Micro XRCE-DDS；
- **非 ROS 2 或存量系统**：OpenDDS；
- **弱网/跨网络路由**：评估 Zenoh，但不要把它和 DDS 当作同一种中间件混讲。

## 五、DDS 与 ROS 2 的对应关系

### 5.1 分层与实体映射

```text
rclcpp / rclpy
      │
     rcl（ROS Client Library）
      │
     rmw（ROS Middleware Interface）
      │
rmw_fastrtps_cpp / rmw_cyclonedds_cpp / rmw_connextdds / rmw_gurumdds_cpp / rmw_zenoh_cpp
      │
DDS 实现（Fast DDS / Cyclone DDS / Connext / ...）
      │
RTPS 线协议 → UDP / TCP / SHM
```

| DDS 概念 | ROS 2 对应 |
| --- | --- |
| Domain | `ROS_DOMAIN_ID`（默认 0，不同值互相隔离） |
| DomainParticipant | 节点上下文（通常一个 ROS 2 节点对应一个 Participant，具体由 RMW 决定） |
| Topic | ROS 2 Topic（名称/命名空间 + 消息类型 + QoS）；ROS 2 服务/动作由 RMW 用 DDS 的请求/应答话题机制实现 |
| Publisher → DataWriter | `create_publisher` 创建的发布者 |
| Subscriber → DataReader | `create_subscription` 创建的订阅者 |
| QoS | `rclcpp::QoS` / `rclpy.qos.QoSProfile`，映射到 DDS QoS 策略 |
| 发现 | DDS SPDP/SEDP；ROS 2 的节点图发现依赖 RMW |
| 参数/日志/时钟 | ROS 2 上层概念（参数事件等也以话题形式出现），不属于 DDS 标准本身 |

### 5.2 ROS 2 常用 QoS 配置

| 场景 | 常用配置 | 说明 |
| --- | --- | --- |
| 普通话题默认 | KeepLast(10) + Reliable + Volatile | ROS 2 发布者/订阅者默认值，行为接近 ROS 1 |
| 高频传感器数据 | BestEffort + KeepLast(5) + Volatile | `qos_profile_sensor_data`，丢帧换低延迟 |
| 服务 | Reliable + KeepLast(10) + Volatile | `qos_profile_services_default` |
| 静态地图 / 静态 TF / 最后状态 | Reliable + KeepLast + TransientLocal | 后加入的订阅者也能收到最后一份；地图/TF 工具通常默认此配置 |
| 参数事件 | Reliable + KeepLast(1000) + Volatile | ROS 2 参数事件默认配置，一般无需手工修改 |

常见踩坑：发布端用 BestEffort 发传感器数据，订阅端却用了默认 Reliable，QoS 不兼容导致**收不到任何数据**；反过来发布端 Reliable、订阅端 BestEffort 通常可以建立连接。

### 5.3 当前基线（Jazzy）的验证与切换

```bash
# 确认当前 RMW：无输出表示使用默认 Fast DDS
printenv | grep RMW_IMPLEMENTATION

# 查看中间件与 RMW 信息
ros2 doctor --report

# 查看话题两端 QoS 是否匹配（排错第一步）
ros2 topic info -v /turtle1/cmd_vel

# 切换到 Cyclone DDS（需先安装；同一组节点必须使用相同 RMW）
sudo apt install ros-jazzy-rmw-cyclonedds-cpp
export RMW_IMPLEMENTATION=rmw_cyclonedds_cpp
```

- 同一通信域内的所有节点应使用**相同的 RMW 实现**；不要在一个系统里一半 Fast DDS、一半 Cyclone DDS，除非做过完整的互通验证；
- 单机调试可把发现范围限制在本机（Jazzy 使用 `ROS_AUTOMATIC_DISCOVERY_RANGE=LOCALHOST`，旧版本使用 `ROS_LOCALHOST_ONLY=1`），减少同网段其他设备干扰；
- 修改 `RMW_IMPLEMENTATION` 或 `ROS_DOMAIN_ID` 只对设置后的终端/进程生效，launch 中也要确保环境变量一致。

## 六、与其他消息中间件的定位对比

| 维度 | DDS | MQTT | Kafka |
| --- | --- | --- | --- |
| 架构 | 数据面去中心化（发现可借助组播或 Discovery Server） | 中心 Broker 转发 | Broker 集群 + 分区日志 |
| 模型 | 数据中心化 pub/sub，Topic + Key 实例 | Topic pub/sub | Topic/Partition 追加日志 |
| QoS | 细粒度 QoS 契约（RxO），可组合 | QoS 0/1/2，较简单 | 副本、持久化、消费位点 |
| 历史数据 | TransientLocal 仅保留有限样本给后加入的订阅者 | Retained 消息（通常单条） | 长期保留，可回放 |
| 典型场景 | 机器人、车载、工业实时分布式控制 | IoT 设备接入、云端轻量通信 | 大数据管道、异步解耦、日志流 |

要点：DDS 不是持久化消息队列，也不是数据库；它擅长**实时、低延迟、动态拓扑下的数据分发**。需要长期存储、跨天回放或离线审计时，应搭配 rosbag2、数据库或 Kafka 等系统。

## 七、常见误区与排错清单

| 误区 | 正确理解 |
| --- | --- |
| DDS 是一个协议 | DDS 是 OMG 的标准族，包含 API/语义、类型系统、安全、RPC 等；RTPS 才是线协议 |
| DDS 必须有中心 broker | 标准数据面去中心化，无必须常驻的 broker；发现可用组播，也可选 Discovery Server |
| DDS 就是 ROS 2 | ROS 2 是机器人框架，DDS 是其主流通信后端，二者之间还有 RMW 层 |
| 有 QoS 就能保证硬实时 | QoS 是通信语义与质量策略，不是实时调度；硬实时需 RTOS/RT Linux 与底层控制配合 |
| 节点都在线就应该能通信 | 还要满足同 Domain、类型兼容、QoS 兼容、网络发现可达；否则会出现“节点看得见但没数据” |
| 不同 DDS 实现随便混用 | RTPS 提供互通基础，但 ROS 2 不保证所有厂商/类型组合；生产环境应统一 RMW |
| TransientLocal 等于持久化 | 它只保留有限历史给后加入的订阅者，不是长期存储 |

ROS 2 + DDS 通信排错顺序：

1. 确认两端 `ROS_DOMAIN_ID`、`RMW_IMPLEMENTATION` 一致（`printenv | grep -E 'ROS_DOMAIN_ID|RMW_IMPLEMENTATION'`）；
2. 用 `ros2 topic list -t` 确认话题名和类型一致；
3. 用 `ros2 topic info -v <topic>` 对比发布/订阅两端 QoS（Reliability、Durability、History）；
4. 同机单播测试：限制发现范围到本机，排除组播/网络问题；
5. 跨机/多网卡：检查 DDS 绑定网卡、防火墙 UDP 端口和组播配置；
6. 大数据量（图像、点云）：确认传输方式（SHM/UDP）、QoS 深度和带宽，避免无界队列；
7. 大规模节点：评估发现流量，使用 Discovery Server 或按 Domain 拆分。

## 八、参考资料

- OMG DDS 规范目录：<https://www.omg.org/spec/category/omg-data-distribution-service/About-omg-data-distribution-service>
- DDS Foundation 标准说明：<https://www.dds-foundation.org/omg-dds-standard/>
- Fast DDS 文档：<https://fast-dds.docs.eprosima.com/>
- Eclipse Cyclone DDS 文档：<https://cyclonedds.io/docs/cyclonedds/latest/>
- Micro XRCE-DDS 文档：<https://micro-xrce-dds.docs.eprosima.com/>
- ROS 2 不同中间件厂商（Jazzy）：<https://docs.ros.org/en/jazzy/Concepts/Intermediate/About-Different-Middleware-Vendors.html>
- ROS 2 QoS 设置（Jazzy）：<https://docs.ros.org/en/jazzy/Concepts/Intermediate/About-Quality-of-Service-Settings.html>
- 相关站内文档：[ROS 简介](ros-introduction.md)、[学习路线](learning-roadmap.md)、[第一周行动计划](week1-plan.md)、[困难问题与排错记录](troubleshooting-log.md)
