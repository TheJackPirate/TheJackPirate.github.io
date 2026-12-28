# QoS 简介：DDS QoS 策略与 ROS 2 用法

> 用途：QoS（Quality of Service，服务质量）速查，讲清 DDS QoS 契约（RxO）、各策略含义/取值/适用范围、ROS 2 的 QoS 配置方式与排错方法。
> 范围：以 DDS 1.4 的 QoS 策略和 ROS 2 Jazzy 的 `rclcpp::QoS` / `rclpy.qos.QoSProfile` 为主；不展开 DDS XML 配置细节。
> 环境基线：Ubuntu 24.04 + ROS 2 Jazzy（默认 RMW 为 Fast DDS），与 [DDS 简介](dds.md)、[ROS 简介](ros.md)、[学习路线](../roadmap/learning-roadmap.md) 保持一致。

## 一、QoS 是什么

QoS 是一组**通信质量与语义契约**，决定数据怎么发现后匹配、丢不丢、重不重传、给不给晚到的读者补历史、多久没更新算超时等。

- **Offered vs Requested（RxO）**：发布端提供（Offered）一组 QoS，订阅端请求（Requested）一组 QoS，只有满足兼容规则才会建立通信。
- **不是硬实时保证**：QoS 控制的是中间件的数据分发语义，不提供实时调度；硬实时仍需 RTOS/RT Linux 与底层控制器配合。
- **不兼容会静默不通**：两端节点都在线、Topic 名和类型一致，但 QoS 不兼容时不会收发数据；这是 ROS 2 + DDS 最常见的“节点看得见但没数据”根因。

## 二、策略总览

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

## 三、RxO 兼容规则

发布端 Offered 必须满足订阅端 Requested 才匹配：

| 策略 | 兼容规则 | 例子 |
| --- | --- | --- |
| Reliability | Reliable 可满足 Reliable/BestEffort；BestEffort 只能满足 BestEffort | 写者 Reliable + 读者 BestEffort → 通；写者 BestEffort + 读者 Reliable → 不通 |
| Durability | TransientLocal 可满足 TransientLocal/Volatile；Volatile 只能满足 Volatile | 写者 TransientLocal + 读者 Volatile → 通（只收新数据）；写者 Volatile + 读者 TransientLocal → 不通 |
| Deadline | 写者承诺的 deadline ≤ 读者要求的 deadline | 写者 100ms、读者 50ms → 不满足 |
| Liveliness | ManualByTopic > ManualByParticipant > Automatic，且写者租期 ≤ 读者租期 | 写者 Automatic 不能满足读者 ManualByTopic |

QoS 兼容判断只覆盖参与 RxO 的策略；History、Depth、TimeBasedFilter、ResourceLimits 不参与匹配判断，写者和读者各自维护自己的缓存与过滤配置。

QoS 还会产生事件回调：DeadlineMissed、LivelinessLost/Changed、OfferedIncompatibleQoS、SampleLost/Rejected 等，可用于诊断“为什么没有数据”。

## 四、各 QoS 策略说明

### 4.1 Reliability（可靠性）

- 含义：控制样本是否必须送达。`RELIABLE` 会通过 AckNack/重传保证送达（UDP 上也能实现）；`BEST_EFFORT` 尽力发送，网络拥塞或丢包时可能丢失。
- 取值：`RELIABLE` / `BEST_EFFORT`（另有 `SYSTEM_DEFAULT`，ROS 2 还有 `BEST_AVAILABLE` 自动匹配对端能力）。
- 适用：控制指令、服务调用用 `RELIABLE`；高频传感器流（激光雷达、IMU、图像）用 `BEST_EFFORT`，丢帧换低延迟。
- ROS 2 默认：`RELIABLE`；`SensorDataQoS()` = `BEST_EFFORT`。
- 兼容：写者 `RELIABLE` 可满足读者的 `RELIABLE` 或 `BEST_EFFORT`；写者 `BEST_EFFORT` 不能满足读者 `RELIABLE`。

### 4.2 Durability（持久性）

- 含义：写者在样本发布后是否继续保留历史数据，供后加入的订阅者补收。`VOLATILE` 不保留历史；`TRANSIENT_LOCAL` 写者为晚加入的读者保留历史样本（类似 ROS 1 的 latched topic）。
- 取值：`VOLATILE` / `TRANSIENT_LOCAL`（标准还定义 `TRANSIENT`、`PERSISTENT`，但 ROS 2 默认只暴露前两种）。
- 适用：静态地图、静态 TF、最后已知状态等“只发布一次但晚到读者也需要”的数据用 `TRANSIENT_LOCAL`；实时流用 `VOLATILE`。
- 注意：`TRANSIENT_LOCAL` **不是**长期存储或数据库；历史深度仍受 History/Depth 限制，写者退出后样本通常不再保留。
- 补充：读者要真正收到历史样本，还需要 `Reliability=RELIABLE`；`BEST_EFFORT` 读者只能收新数据。
- 兼容：写者 `TRANSIENT_LOCAL` 可满足两种读者；写者 `VOLATILE` 不能满足请求 `TRANSIENT_LOCAL` 的读者。

### 4.3 History（历史）

- 含义：每个实例在缓存中保留样本的策略。`KEEP_LAST` 只保留最近 N 个样本（N 由 Depth 指定）；`KEEP_ALL` 尽可能保留所有样本，直到达到 ResourceLimits 或底层资源上限。
- 取值：`KEEP_LAST` / `KEEP_ALL`（ROS 2 还有 `SYSTEM_DEFAULT`）。
- 适用：机器人中绝大多数话题用 `KEEP_LAST + Depth(1~10)`，因为下游只关心最新状态；只有需要完整序列回放或审计时才考虑 `KEEP_ALL`，且应同时设置资源上限。
- 兼容性：History 不参与 RxO 兼容判断；写者与读者可以各自选择不同的 History，各自独立缓存。

### 4.4 Depth（深度）

- 含义：`History=KEEP_LAST` 时每个实例保留的样本数量；写端队列满会丢弃最旧样本，读端队列满也会丢弃旧样本或产生 `SampleLost` 事件。
- 取值：任意非负整数；ROS 2 中 `KEEP_LAST` 为 0 会被警告并当作 `SYSTEM_DEFAULT` 处理。
- 适用：控制指令常用 `Depth=1`（只要最新一条）；图像/点云这类大消息要控制 Depth，别堆积占用内存；默认 10 适合一般话题。
- 注意：Depth 越大不等于越可靠；高频率话题配大 Depth 会放大内存与延迟。

### 4.5 Deadline（截止时间）

- 含义：同一个实例相邻两个样本之间允许的最大间隔。读者请求的 Deadline 到期仍未收到新样本时触发 `RequestedDeadlineMissed` 事件；写者提供 Deadline 后若超时未发，触发 `OfferedDeadlineMissed`。
- 取值：`Duration`（默认无限）。
- 适用：看门狗式监控，例如 `/cmd_vel` 必须至少每 100ms 更新一次；心跳/状态话题做活性保证。
- 兼容：写者承诺的 Deadline 周期必须 ≤ 读者要求的周期（写者 100ms 可以满足读者 100ms 或 200ms，不能满足读者 50ms）。
- 说明：Deadline 只做检测与通知，**不会自动重发或恢复**，降级逻辑要自己实现。

### 4.6 Lifespan（生命周期）

- 含义：单个样本从发布时刻起在多长时间内有效；超过 Lifespan 的样本即使仍在缓存中也会被丢弃，不会被传给读者。
- 取值：`Duration`（默认无限）。
- 适用：带时效的状态估计（位姿、目标点、障碍物）、传感器融合中的过期数据；避免晚到的旧数据误导控制。
- 与 Deadline 的区别：Deadline 关注“**该来没来**”，Lifespan 关注“**来了但已经过期**”。
- 兼容性：Lifespan 不是 RxO 兼容项（RxO = NO），发布者与订阅者不会因 Lifespan 不同而拒绝匹配；标准主要定义在 Topic/DataWriter 侧，ROS 2 的 `QoSProfile` 虽然两端都可设置，实际过期控制以写者侧为主（各实现略有差异）。

### 4.7 Liveliness + Lease Duration（活跃性与租期）

- 含义：判断写者是否仍然存活的机制。`AUTOMATIC`：写者只要在该参与者内**任意**写者发布过数据，就视为存活；`MANUAL_BY_TOPIC`：写者必须显式调用 `assert_liveliness()`（或在该实例发布）来续期。`lease_duration` 是允许的最长“失联”时间，超过后读者侧收到 `LivelinessLost` 或 `LivelinessChanged`。
- 取值：`AUTOMATIC` / `MANUAL_BY_TOPIC`（标准另有 `MANUAL_BY_PARTICIPANT`，ROS 2 旧称 `MANUAL_BY_NODE`，已弃用）；`lease_duration` 默认无限。
- 适用：需要快速感知进程崩溃、通信静默或控制器掉线的场景；`MANUAL_BY_TOPIC` 粒度更细，成本也更高。
- 兼容：`MANUAL_BY_TOPIC` > `MANUAL_BY_PARTICIPANT` > `AUTOMATIC`；写者承诺的租期必须 ≤ 读者要求的租期。
- 注意：Liveliness 是基于时间的检测，不是毫秒级故障诊断；租期设得太短会因调度抖动误判。

### 4.8 Ownership + OwnershipStrength（所有权与强度）

- 含义：同一 Topic、同一实例有多个写者时，决定读者接收谁的数据。`SHARED`：所有写者的数据都接收；`EXCLUSIVE`：只接收 `ownership_strength` 数值最大写者的数据；该写者失联/降级后自动切到下一个最强写者。
- 取值：`SHARED` / `EXCLUSIVE`；强度是整数。
- 适用：主备冗余控制器、双激光雷达切换；写者故障时读者无需改代码即可切换来源。
- 注意：需要同时配置 Liveliness 才能及时触发切换；属于 DDS 级策略，ROS 2 `QoSProfile` 未直接暴露，需通过 DDS XML/QoS 配置或特定 RMW 接口设置。

### 4.9 Partition（分区）

- 含义：Publisher 和 Subscriber 各自携带一组字符串分区名；只有分区名有交集时才会匹配，Topic 名本身不变。
- 取值：字符串列表，支持通配符（由实现定义）。
- 适用：同一 Topic 逻辑隔离多组发布者/订阅者，例如 `robot_a`/`robot_b`、不同租户或不同测试环境；比创建多个 Topic 更省发现和配置成本。
- 注意：ROS 2 的 Topic 命名空间不完全等价于 DDS Partition；`rclpy`/`rclcpp` 的 QoS API 默认不暴露 Partition，需要时通过 RMW/DDS XML 配置。

### 4.10 TimeBasedFilter（基于时间的过滤）

- 含义：DataReader 端的最小更新间隔；同一实例在该时间窗内只接收一次更新，更快的样本被过滤掉。属于 DataReader 的 QoS。
- 取值：`Duration`（默认 0，不过滤）；`minimum_separation` 必须小于等于该读者的 Deadline 周期，否则 QoS 配置不一致。
- 适用：下游控制/显示不需要高频更新、希望降低回调频率和 CPU 占用的场景；例如视觉仪表盘只按 10Hz 显示 100Hz 的位姿。
- 注意：过滤效果取决于 DDS 实现（如 Fast DDS 中该策略可配置并随发现传播，但部分版本尚未完整实现）；它主要减少读者侧回调与处理开销，不能替代发布端降频。

### 4.11 ContentFilteredTopic（内容过滤主题）

- 含义：在 Topic 之上加过滤表达式，DataReader 只收到满足条件的样本（例如 `temperature > 100`）。严格说它是 TopicDescription 的一种，不是普通 QoS 策略。
- 取值：过滤表达式 + 表达式参数；表达式语法遵循 DDS 规范，具体字段和函数支持取决于 DDS 实现。
- 适用：只关心特定实例/字段的子集，如只订阅某个机器人或异常温度；ROS 2 设计文档也讨论过把 ContentFilteredTopic 用于 `/parameter_events` 和 action feedback/status，以减少无关数据的传输。
- ROS 2 对应：`rclpy` 的 `ContentFilterOptions`（`create_subscription(..., content_filter_options=...)`）和 `rclcpp` 的 `SubscriptionOptions::content_filter_options`；过滤由支持该能力的 RMW/DDS 执行，并非所有 RMW 都支持，具体支持程度以当前中间件实现为准。
- 注意：在不支持内容过滤的 RMW 上，数据可能全部传到读者进程后再由应用层过滤，网络与序列化开销不会降低。

### 4.12 Presentation（表现）

- 含义：控制一组相关样本对读者的可见顺序与一致性。`access_scope` 可设为 `INSTANCE`、`TOPIC` 或 `GROUP`；配合 `ordered_access`（是否按发布顺序交付）、`coherent_access`（是否把一组变更作为一个原子单元提交）。
- 取值：`access_scope` + `ordered_access` + `coherent_access`。
- 适用：需要把多个字段/实例作为一致快照读取的高级场景（如协同状态更新）；普通机器人话题几乎不需要改。
- 注意：Presentation 属于 Publisher/Subscriber 级 QoS；ROS 2 的 `QoSProfile` 未暴露，需通过 DDS XML 或实现 API 配置；开启一致性访问会增加缓存和延迟。

### 4.13 ResourceLimits（资源限制）

- 含义：限制实体可用的样本数、实例数、每实例样本数等，防止内存和缓存无界增长。典型项包括 `max_samples`、`max_instances`、`max_samples_per_instance`。
- 取值：整型上限；DDS 规范默认是 `LENGTH_UNLIMITED`，但具体实现有自带默认值（如 Fast DDS 默认 `max_samples=5000`、`max_instances=10`、`max_samples_per_instance=400`），需要结合场景收紧。
- 适用：`KEEP_ALL` 必须配 ResourceLimits；长期运行的机器人节点、多实例 Topic（大量传感器/目标）要设置上限，避免泄漏式增长。
- 注意：资源超限时会出现 `SampleRejected`、`SampleLost` 等事件或写失败；上限不是越大越好，要结合内存预算、消息大小和频率评估。

**小结**：日常开发最常改的是 Reliability、Durability、History/Depth 四项；Deadline、Lifespan、Liveliness 用于时效与活性监控；其余几项属于 DDS 高级能力，ROS 2 默认不暴露，需要时再查对应实现文档。

## 五、ROS 2 常用 QoS 配置

### 5.1 预设配置

| 场景 | 常用配置 | 说明 |
| --- | --- | --- |
| 普通话题默认 | KeepLast(10) + Reliable + Volatile | ROS 2 发布者/订阅者默认值，行为接近 ROS 1 |
| 高频传感器数据 | BestEffort + KeepLast(5) + Volatile | `qos_profile_sensor_data` / `SensorDataQoS`，丢帧换低延迟 |
| 服务 | Reliable + KeepLast(10) + Volatile | `qos_profile_services_default` / `ServicesQoS` |
| 静态地图 / 静态 TF / 最后状态 | Reliable + KeepLast + TransientLocal | 后加入的订阅者也能收到最后一份；地图/TF 工具通常默认此配置 |
| 参数事件 | Reliable + KeepLast(1000) + Volatile | `qos_profile_parameter_events` / `ParameterEventsQoS`，一般无需手工修改 |

常见踩坑：发布端用 BestEffort 发传感器数据，订阅端却用了默认 Reliable，QoS 不兼容导致**收不到任何数据**；反过来发布端 Reliable、订阅端 BestEffort 通常可以建立连接。

### 5.2 rclpy 写法

```python
from rclpy.duration import Duration
from rclpy.qos import (
    DurabilityPolicy,
    HistoryPolicy,
    LivelinessPolicy,
    QoSProfile,
    ReliabilityPolicy,
)

qos = QoSProfile(
    history=HistoryPolicy.KEEP_LAST,
    depth=10,
    reliability=ReliabilityPolicy.RELIABLE,
    durability=DurabilityPolicy.TRANSIENT_LOCAL,
    deadline=Duration(seconds=1),
    lifespan=Duration(seconds=5),
    liveliness=LivelinessPolicy.AUTOMATIC,
    liveliness_lease_duration=Duration(seconds=2),
)
pub = node.create_publisher(MyMsg, 'my_topic', qos)
```

- `depth` 只对 `KEEP_LAST` 有意义；`KEEP_LAST` 不传 `depth` 会抛 `InvalidQoSProfileException`，`depth=0` 会被警告并按 `SYSTEM_DEFAULT` 处理。
- 预设可直接引用：`qos_profile_sensor_data`、`qos_profile_services_default`、`qos_profile_parameter_events`、`qos_profile_system_default`、`qos_profile_best_available`；`qos_check_compatible()` 可用于程序内判断两端是否兼容。

### 5.3 rclcpp 写法

```cpp
#include <chrono>
#include "rclcpp/rclcpp.hpp"

rclcpp::QoS qos(rclcpp::KeepLast(10));
qos.reliable();
qos.transient_local();
qos.deadline(rclcpp::Duration::from_seconds(1.0));
qos.lifespan(rclcpp::Duration::from_seconds(5.0));
qos.liveliness(rclcpp::LivelinessPolicy::Automatic);
qos.liveliness_lease_duration(rclcpp::Duration::from_seconds(2.0));
auto pub = node->create_publisher<MyMsg>("my_topic", qos);
```

- 常用预设类：`rclcpp::SensorDataQoS`、`ServicesQoS`、`ParametersQoS`、`ParameterEventsQoS`、`SystemDefaultsQoS`、`BestAvailableQoS`。
- `rclcpp::QoS` 的 setter 返回引用，可链式调用；`KeepAll()` 用于 `KEEP_ALL`，需配合资源上限。

### 5.4 命令行查看与注入 QoS

```bash
# 查看话题两端 QoS 是否匹配（排错第一步）
ros2 topic info -v /turtle1/cmd_vel

# 用指定 QoS 订阅/发布，验证链路
ros2 topic echo /chatter --qos-profile sensor_data
ros2 topic echo /chatter --qos-reliability best_effort --qos-durability volatile
ros2 topic pub --once /chatter std_msgs/msg/String "{data: test}" \
  --qos-reliability reliable --qos-durability transient_local
```

- `ros2 topic echo` 默认使用 `sensor_data` profile（BestEffort + KeepLast(5) + Volatile），这是常见误判来源：发布端 Reliable 但用默认 `echo` 可能因为 `--qos-profile` 默认值看到的数据行为与订阅节点不同，排查时先看 `ros2 topic info -v`。
- Jazzy 的 `ros2 topic echo/pub` 支持 `--qos-profile`、`--qos-depth`、`--qos-history`、`--qos-reliability`、`--qos-durability`、`--qos-liveliness`、`--qos-liveliness-lease-duration-seconds`。

## 六、排错顺序

1. 确认两端 `ROS_DOMAIN_ID`、`RMW_IMPLEMENTATION` 一致（`printenv | grep -E 'ROS_DOMAIN_ID|RMW_IMPLEMENTATION'`）；
2. 用 `ros2 topic list -t` 确认话题名和类型一致；
3. 用 `ros2 topic info -v <topic>` 对比发布/订阅两端 QoS（Reliability、Durability、History）；
4. 用 `ros2 topic echo --qos-profile ...` 或 `--qos-reliability/--qos-durability` 对齐 QoS 后验证链路；
5. 同机单播测试：限制发现范围到本机，排除组播/网络问题；
6. 跨机/多网卡：检查 DDS 绑定网卡、防火墙 UDP 端口和组播配置；
7. 大数据量（图像、点云）：确认传输方式（SHM/UDP）、QoS 深度和带宽，避免无界队列；
8. 大规模节点：评估发现流量，使用 Discovery Server 或按 Domain 拆分。

## 七、参考资料

- ROS 2 QoS 设置（Jazzy）：<https://docs.ros.org/en/jazzy/Concepts/Intermediate/About-Quality-of-Service-Settings.html>
- ROS 2 不同中间件厂商（Jazzy）：<https://docs.ros.org/en/jazzy/Concepts/Intermediate/About-Different-Middleware-Vendors.html>
- Fast DDS 标准 QoS 策略：<https://fast-dds.docs.eprosima.com/en/latest/fastdds/dds_layer/core/policy/standardQosPolicies.html>
- OMG DDS 规范目录：<https://www.omg.org/spec/category/omg-data-distribution-service/About-omg-data-distribution-service>
- 相关站内文档：[DDS 简介](dds.md)、[ROS 简介](ros.md)、[学习路线](../roadmap/learning-roadmap.md)、[第一周行动计划](../roadmap/week1-plan.md)、[困难问题与排错记录](../reference/troubleshooting-log.md)
