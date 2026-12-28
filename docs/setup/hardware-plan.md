# 物理世界真机硬件方案与成本控制（2026-12）

> 用途：[学习路线](../roadmap/learning-roadmap.md) 2.8 节的详细版，覆盖选型、BOM、预算、采购、接线、装配、软件接入与验收。
> 关联：[学习路线](../roadmap/learning-roadmap.md)（第四章诊断/安全/Sim2Real）、[双系统与 WSL2 环境清单](env-setup-checklist.md)、[ROS 2 工程问题速查](../reference/ros2-problem-lookup.md)、[困难问题与排错记录](../reference/troubleshooting-log.md)。
> 前提：已有 Ubuntu 24.04 + ROS 2 Jazzy 的台式机/笔记本；不需要 RTX。价格为 2026-12 估算，含运费/渠道浮动，下单前自行比价。

## 一、目标与原则

目标：**10 周内做出能在物理世界演示的作品**，并且预算可控。推荐“先底盘导航、后机械臂操作”两个作品；预算紧或时间不够时，至少完成 A 或 B 其中一项（优先 A）。

| 档位 | 组成 | 参考成本 | 能演示什么 | 时间 |
| --- | --- | --- | --- | --- |
| **A. 最小真机导航底盘（优先）** | 两轮差速底盘 + 编码器电机 + IMU + ESP32-S3/STM32 控制板 + 电源 + 2D 激光雷达 + 急停/线材 | **约 ¥650–1100**（复用现有电脑作上位机） | 真机建图、Nav2 导航、遥控、断网/超时/急停故障注入、延迟与频率测量 | W3–W8 |
| **B. SO-101 单臂模仿学习（推荐）** | SO-101 follower 单臂 + USB 摄像头；可选 leader 臂 | **约 ¥900–1500**（自装）/ ¥1500–2000（整套） | 遥操作采集 10–20 条 episode、ACT 训练、真机抓放、Sim2Real 对比 | W8–W10 |
| **C. ESP32 小实验（可选）** | ESP32-S3 + 电机驱动/舵机 + IMU + 急停/电源 | **约 ¥100–300** | micro-ROS 节点、看门狗/心跳、限位/急停、MCU 控制闭环 | W8 热身 |

**选型原则**：

- 先仿真、后买硬件：W1–W2 不买；W2 结束前下单方案 A；W6 前根据方向决定是否加方案 B。
- 一次只买一条路线：不要同时买 A+B；先完成 A 再评估 B。
- 不买玩具级 4 自由度亚克力臂；不买 ¥4000–6000 封闭商用桌臂（底层难改、学习价值低）。
- 电机/舵机选有编码器、有协议文档、社区有 ROS 2/LeRobot 驱动的型号（底盘用带编码器直流减速电机；机械臂用 Feetech STS3215）。
- 雷达选有 ROS 2 Jazzy 驱动、串口/USB 即插即用的型号；先确认驱动在 Ubuntu 24.04 / GCC 13 下可编译。
- 复用已有电脑、显示器、键盘、电源、网线和 3D 打印/亚克力加工渠道；不买用不上的高端传感器。

## 二、方案 A：最小真机导航底盘

### A.1 架构选择

| 架构 | 组成 | 优点 | 代价 |
| --- | --- | --- | --- |
| **A0（最低成本）** | 现有笔记本/台式机作 ROS 2 上位机，USB/WiFi 连接 ESP32 与雷达 | 复用现有电脑，成本最低 | 移动时可能有 USB 线/距离限制，适合桌面或短距离演示 |
| **A1（推荐演示）** | A0 + 树莓派 4B/5 8GB 作车载主机（Ubuntu 24.04 arm64 + ROS 2 Jazzy） | 可脱离电脑独立移动演示 | 增加约 ¥600–900（板卡 + microSD + 供电 + 散热） |

数据流（A0/A1 相同）：

```text
LiDAR（USB 转接板）→ ldlidar 驱动 → /scan
ESP32-S3（micro-ROS）↔ micro-ROS Agent（USB 串口或 UDP 8888）
   ├─ 订阅 /cmd_vel → PID/电机驱动 → 左右电机
   ├─ 编码器 → /odom；IMU → /imu
   └─ 固件看门狗：>500ms 无 /cmd_vel 或 Agent 失联 → 停电机
上位机：
   robot_state_publisher（URDF） + robot_localization（EKF）
   → slam_toolbox（建图） / Nav2（导航）
   → safety_supervisor（限幅、超时、急停）→ /cmd_vel
```

### A.2 BOM（按 A0 估算）

| 部件 | 规格/说明 | 数量 | 参考价 | 注意 |
| --- | --- | --- | --- | --- |
| 差速底盘套件 | 2WD/4WD 底盘、轮子、万向轮、支架；匹配带编码器电机 | 1 | ¥100–250 | 优先金属/亚克力可扩展底盘 |
| 带编码器直流减速电机 | 12V 或 6V，带霍尔/光电编码器 | 2/4 | ¥50–150 | 需配套编码器线；核对电机堵转电流 |
| 电机驱动 | TB6612FNG/DRV8833 或更大电流驱动 | 1 | ¥15–40 | 额定电流留 1.5–2 倍余量 |
| 主控板 | ESP32-S3 DevKitC-1（WiFi）或 STM32（串口/WiFi 模块） | 1 | ¥35–80 | 支持 micro-ROS；留出串口/GPIO |
| IMU | MPU6050（入门）/ BMI088 / WT61C（更稳） | 1 | ¥15–150 | 固定牢固，做零偏校准 |
| 2D 激光雷达 | LD19/LD06（约 ¥350–500）或 YDLIDAR X3（约 ¥250–400） | 1 | ¥250–500 | 需 USB 转接板/驱动；确认 ROS 2 驱动 |
| 电池与电源 | 2S/3S 锂电或 12V 电池组 + 5V/3A 降压 + 充电器 + 开关 | 1 套 | ¥80–160 | 电机与逻辑电源分开，共地；加保险丝 |
| 急停/电源开关 | 自锁急停按钮、独立电源开关 | 1 套 | ¥20–50 | 急停优先切断电机动力 |
| USB 摄像头（可选） | 720p/1080p UVC 摄像头 | 1 | ¥50–100 | W9 视觉/演示用，导航非必须 |
| 线材/端子/支架/打印件 | 杜邦线、XT60/DC 头、扎带、热缩管、雷达支架 | 1 套 | ¥50–100 | 线材留余量，走线固定 |
| **合计（A0）** |  |  | **约 ¥650–1100** | 不含 A1 树莓派 |

**A1 可选车载主机**：树莓派 4B/5 8GB（约 ¥500–750）+ 64GB microSD（¥40–60）+ 5V/5A USB-C 供电/线（¥40–70）+ 外壳/散热（¥40–80），合计约 ¥600–900。树莓派 4GB 也能跑 Nav2，但建议 8GB。

### A.3 软件栈与接入步骤

1. **主机**：Ubuntu 24.04 + ROS 2 Jazzy（见 [环境清单](env-setup-checklist.md)）；安装 `ros-jazzy-navigation2`、`ros-jazzy-nav2-bringup`、`ros-jazzy-slam-toolbox`、`ros-jazzy-robot-localization`、雷达驱动。
2. **雷达驱动**：
   - LD19/LD06：`ldlidar_stl_ros2`（LDROBOT 官方/社区维护版本），输出 `/scan`；若 Ubuntu 24.04 上编译失败，使用适配 GCC 13 的补丁 fork 或改用 YDLIDAR X3 等有 Jazzy 驱动的雷达。
   - YDLIDAR：`ydlidar_ros2_driver` + `YDLidar-SDK`，输出 `/scan`。
   - 验证：`ros2 topic hz /scan` 稳定在约 10Hz；`ros2 topic echo /scan --once`。
3. **ESP32-S3 micro-ROS**：
   - 使用 ESP-IDF v5.x（推荐 5.4/5.5/6.0 之一）创建工程；在 ESP-IDF 环境安装 `catkin_pkg`、`colcon-common-extensions`、`lark`。
   - 添加组件：`idf.py add-dependency "micro-ros/micro_ros_espidf_component^24"`（Jazzy 对应 24.x；Humble 22.x、Kilted 25.x、Lyrical 26.x）。
   - 主机 Agent（Docker）：`docker run -it --rm --net=host microros/micro-ros-agent:jazzy udp4 --port 8888 -v6`；串口方式用 `serial --dev /dev/ttyACM0 -v6`。
   - 固件职责：读取编码器计数与 IMU、接收 `/cmd_vel`、PID 输出 PWM、发布 `/odom` `/imu`、**固件看门狗**（无新指令/失联 >500ms 停电机）、急停中断。
4. **URDF/TF 与里程计**：写 `my_robot_description`（`base_link`、`laser_link`、`imu_link`、`camera_link`），用实测轮半径/轮距更新 `diff_drive` 参数；用 `robot_localization` EKF 融合 `/odom` + `/imu`。
5. **导航**：`slam_toolbox` 建图 → `map_saver_cli` 保存 → Nav2 加载地图；`safety_supervisor` 串在 Nav2 `/cmd_vel` 与底盘之间，限速/限角/看门狗/急停。
6. **验证与录像**：录 `/scan /odom /imu /tf /cmd_vel /cmd_vel_safe`，跑通断 WiFi/串口、遮挡雷达、超速命令、急停四类测试；保存短视频与指标。

### A.4 接线与 udev 要点

- 电源树：电池 → 保险丝/总开关 → 电机驱动 VM；电池 → 5V/3A 降压 → ESP32/雷达/IMU；所有模块共地；电机大电流不要走 ESP32 的 3.3V。
- 信号线：电机 PWM/DIR、编码器 A/B、IMU I2C、雷达 UART/ USB 转接板；具体引脚看开发板引脚图，避开启动配置引脚。
- 串口权限：`sudo usermod -aG dialout $USER`，重新登录；用 `ls -l /dev/ttyUSB* /dev/ttyACM*` 确认。
- 固定设备名：用 `udevadm info -a -n /dev/ttyUSB0` 找到 `idVendor`/`idProduct`/序列号，在 `/etc/udev/rules.d/99-ros-hardware.rules` 中用 `SYMLINK+="ros_lidar"`、`SYMLINK+="ros_base"` 命名，然后 `sudo udevadm control --reload-rules && sudo udevadm trigger`。
- 上电前先用万用表确认正负极、无短路；电机先架空测试方向与编码器计数。

### A.5 验收清单

- [ ] `ros2 node list` 能看到底盘/雷达节点；`/scan`、`/odom`、`/imu` 有稳定数据（记录 `ros2 topic hz`）。
- [ ] `slam_toolbox` 在真实房间建图并保存 `map.pgm`/`map.yaml`。
- [ ] Nav2 真机完成至少 3 个目标点导航；记录成功率、耗时、碰撞/急停次数。
- [ ] 故障注入：停发 `/cmd_vel` 或断开 Agent 后 500ms 内停车；超速命令被安全节点裁剪；物理急停立即停止电机。
- [ ] 录制一段真实导航 `rosbag2` 并能回放；输出延迟/频率/失败模式表。

### A.6 A0 选购与到货验收清单

> A0 边界：现有笔记本/台式机作上位机，雷达和 ESP32 通过 USB（或 ESP32 WiFi micro-ROS）连接。雷达 USB 接固定台式机时移动范围受线长限制，适合桌面/1–2 米短距验证；需要全屋自由移动演示时再升 A1 树莓派车载主机。
> 目标：尽量避免“买回来用不了/装不起来”。策略是**买成套兼容件、分批下单、保留包装与退换期、先台架验证再装车**。

**A0 采购清单（按风险从高到低）**

| 优先级 | 部件 | 推荐规格 | 不要买/注意 | 到货验证 |
| --- | --- | --- | --- | --- |
| P0 | 底盘 + 2 个带编码器减速电机 + 轮子 + 万向轮 + 电机支架 + 螺丝 | 同一家店的 **2WD 差速底盘套件**，明确写“带编码器电机”，含轮毂、支架、螺丝 | 不要底盘和电机分开买；不要只有两根电机线、无编码器的版本；2WD 接线比 4WD 少，先 2WD | 机械件能直接对上孔位；手转轮子无卡滞；编码器为 6 线（电机 +/-、VCC/GND/A/B） |
| P0 | ESP32-S3 开发板 ×2 + USB 数据线 | ESP32-S3-DevKitC-1（N16R8 或 N8R8）；官方或旗舰店 | 不要买成 ESP32-C3 或来路不明的贴牌板；USB 线必须能传数据，不能是纯充电线 | 上电能识别串口；`idf.py set-target esp32s3` 后能烧录 blink/串口示例 |
| P0 | 电机驱动 ×2（1 用 1 备） | TB6612FNG 或 DRV8833 模块，逻辑 3.3V 兼容，带接线端子 | 不建议用 L298N（压降大、体积大）；驱动持续电流给电机堵转电流留 1.5–2 倍余量 | 空载能让单电机正反转、PWM 调速；驱动不烫 |
| P0 | 电源与保护件 | 2S/3S 带保护 18650 电池盒 + 5V/3A 降压 + 充电器 + 总开关 + 保险丝 | 不用来路不明的锂电池；不要给 ESP32/雷达直接接 12V；电机电源与逻辑电源分开、共地 | 万用表确认正负、无短路；先调降压到 5.0V 再接负载 |
| P0 | IMU ×2（1 用 1 备） | MPU6050（入门）或 BMI088 / ICM42688；也可考虑 WT61C 串口模块 | 假 MPU6050 较多；不要买无电平说明、无引脚的裸芯片 | I2C 能读到 `0x68`/`0x69`；读取 WHO_AM_I 和原始加速度/角速度正常 |
| P1 | 2D 激光雷达 + USB 转接板 | LD19/LD06 或 YDLIDAR X3；必须含 USB-UART 转接板；卖家明确支持 ROS 2 Jazzy 并有驱动/示例 | 不买无型号、只有 Windows 软件、无 ROS 2 驱动的雷达；LD19 驱动在较新 GCC 上可能需要社区补丁 | 出现 `/dev/ttyUSB*`；驱动能编译/启动；`ros2 topic hz /scan` 约 10Hz；RViz 能看到完整一圈 |
| P1 | 急停按钮 + 独立电源开关 | 自锁急停按钮 + 独立电源开关 | 不要只靠软件急停；急停要能切断电机动力或驱动使能 | 按下急停电机立即停；松开不自动恢复 |
| P1 | 线材、端子、支架、万用表 | 杜邦线、带端子排的扩展板/转接板、M3 螺丝/铜柱/亚克力支架、扎带、热缩管、万用表 | 没有 3D 打印机就选亚克力/成品支架，不要买必须打印才能装的套件；少买需要自行焊 PCB 的散件 | 端子/杜邦线能直接接好模块；螺丝孔位能固定；万用表通断/电压档正常 |

**下单顺序与预算**：

- **第一批（先买）**：底盘套件 + 电机驱动 + ESP32-S3 ×2 + IMU ×2 + 电源降压 + 急停 + 线材/万用表；先做机械装配、烧录、电机/编码器/IMU 台架验证。
- **第二批（雷达）**：第一批通过后再下单，或同时下单但选支持 7 天无理由/可退换的店。到货 **当天/48 小时内**确认驱动和 `/scan`，退换期内不要剪线、焊线或粘死。
- **保留原包装**：所有模块先用杜邦线/端子连接，验证通过后再固定走线；不要一上来就焊接或打胶。
- 预算建议：A0 基础约 ¥650–1100；加备用 ESP32/驱动/IMU 和万用表后按 **¥800–1300** 准备。

**下单前问卖家（复制发给客服）**：

1. 雷达具体型号？是否包含 USB 转接板和供电板？有没有 ROS 2 Jazzy 的驱动与 launch 文件链接？
2. 电机是否带编码器？线序和电压是多少？轮子、联轴器和底盘孔位是否匹配？堵转电流多少？
3. 电机驱动型号？每路持续电流多少？逻辑电平是否兼容 ESP32-S3 的 3.3V？
4. ESP32-S3 的具体板型/模组/串口芯片？有没有 ESP-IDF v5.x + micro-ROS 示例和引脚图？
5. 底盘是否包含电机支架、轮子、万向轮、螺丝？雷达安装支架是否需要 3D 打印？
6. 电池电压/容量/保护板/充电器是否匹配？有没有保险丝、总开关和接线图？
7. 是否支持 7 天无理由退换和质保？能否提供接线图和示例代码？
8. Ubuntu 24.04 + ROS 2 Jazzy + micro-ROS 方案你们实际验证过哪些模块？

> 客服答不清型号/规格、只发图片、没有 ROS 2 驱动链接的店，直接换一家。

**到货后 30–60 分钟验收（先台架，后装车）**：

1. **清点拍照**：核对型号、数量、接口；保留包装。
2. **电脑识别 USB**：`lsusb`、`ls /dev/ttyACM* /dev/ttyUSB*`、`dmesg | tail`；确认不是纯充电线。
3. **ESP32 烧录**：`idf.py set-target esp32s3`，烧 blink/串口示例，确认编译、烧录、串口日志正常；再跑 micro-ROS 示例。
4. **调电源**：电池先不接负载，万用表测正负/无短路；降压先调到 5.0V 再接 ESP32/雷达。调试时尽量只用 USB 给 ESP32 供电、电池只给电机驱动，避免 USB 5V 与降压 5V 直接并联。
5. **电机架空测试**：轮子离地，低速 PWM 让单电机正反转；确认方向、调速、驱动温度；手转轮子看编码器计数；测试急停能中断电机动力。
6. **IMU 测试**：I2C 扫描找地址，读 WHO_AM_I 与原始数据；固定到车身再做零偏校准。
7. **雷达测试**：接 USB 转接板，编译/启动驱动，`ros2 topic hz /scan`、`ros2 topic echo /scan --once`，RViz 看房间轮廓；再测遮挡/旋转。
8. **micro-ROS 联调**：`ros2 node list` 看到 ESP32 节点；发布 `/cmd_vel` 电机响应；断开 Agent/WiFi，确认 500ms 内停车。
9. **全部通过后再装车**：固定支架、整理走线、实测轮距/轮半径，再上地面低速测试。

**常见“买回来用不了/装不起来”的坑**：

- 编码器是 5V 输出，直接接 ESP32-S3 GPIO（**ESP32-S3 GPIO 不是 5V 兼容**）：编码器用 3.3V 供电或加电平转换。
- 买成只有两根线（电机 +/-）的电机，**没有编码器 A/B 相**。
- 底盘、电机、轮子分开买，轴径/孔位/轮毂对不上。
- 雷达没有 USB 转接板、只有闭源 Windows 软件，或 ROS 2 驱动链接打不开。
- 电机驱动电流不够，一堵转就保护/发烫；或驱动逻辑电平不兼容 3.3V。
- 给 ESP32/雷达直接接 12V，或降压没先调好 5V 就接负载。
- 买到假 MPU6050（I2C 扫不到/寄存器不对）；尽量买有资料、可退换的模块。
- 套件需要 3D 打印件但没有打印机；提前问清，选亚克力或含打印件套装。
- 忘记 A0 是有线/短距演示：雷达 USB 接固定台式机时机器人走不远。

## 三、方案 B：SO-101 单臂模仿学习

### B.1 BOM 与配置选择

| 部件 | 说明 | 参考价 |
| --- | --- | --- |
| SO-101 follower 单臂 | 6× Feetech STS3215 舵机 + 控制板 + 电源 + 线材 + 打印件 | 自购料约 ¥682 / 整套约 ¥900–1300 |
| SO-101 leader+follower | 主从两臂，支持 LeRobot 遥操作采集 | 自购料约 ¥1343 / 整套约 ¥1800–2800 |
| USB 摄像头 | 腕部/第三人称视角 | ¥50–150/个 |
| 桌面夹具/支架/线材 | 固定机械臂、理线 | ¥50–100 |
| 3D 打印件 | 无打印机时找代打或买含打印件套装 | ¥100–300 |

**注意**：SO-101 官方 BOM、接线和电压（leader 与 follower 供电不同）以 [SO-ARM100 仓库](https://github.com/TheRobotStudio/SO-ARM100) 为准；不要按来路不明的接线图给 12V 舵机接错电源。若只做 MoveIt/ros2_control 抓放，可先买单 follower；若要做 LeRobot ACT 数据采集，优先 leader+follower。

### B.2 软件与流程

1. **独立 venv**：`python3 -m venv ~/.venvs/lerobot && source ~/.venvs/lerobot/bin/activate`；安装 LeRobot 与 Feetech extras（例如 `pip install "lerobot[feetech]"`，具体以当前官方安装文档为准）。运行 ROS 节点时不要激活该 venv。
2. **装配与校准**：串口权限、`lerobot-find-port` 找端口、`lerobot-setup-motors` 写舵机 ID、`lerobot-calibrate` 校准关节中位与行程；参考官方当前 CLI 参数。
3. **采集**：遥操作采集 10–20 条抓取 episode（任务统一、相机固定、光照稳定）；检查图像/关节/动作时间戳对齐，无丢帧。
4. **训练**：先用 ACT（`--policy.type=act`，显存约 2–6GB 起），数据量足够再考虑 SmolVLA（约 10–16GB 显存）；记录数据集版本、归一化配置、训练超参。
5. **ROS 2 侧**：LeRobot 直接通过串口控制机械臂；ROS 2 集成可写一个 `so101_bridge` 节点发布 `/joint_states`、订阅 `/joint_trajectory` 或 `/policy_action`，并在前面加安全节点（限位/限速/超时/急停）；可选复用社区 SO-101 `ros2_control`/MoveIt 2 栈。
6. **评估**：同任务真机跑 10 次，记录成功率、周期时间、失败模式；按 [学习路线](../roadmap/learning-roadmap.md) 4.4 节与 MuJoCo 同任务对比。

### B.3 验收清单

- [ ] 舵机 ID/零位/行程校准完成，急停与限位有效。
- [ ] 遥操作采集 ≥10 条 episode，数据可回放，时间戳对齐。
- [ ] ACT 训练完成并有回放/评估视频。
- [ ] 真机 10 次抓放有明确成功率数字；至少 3 类 Sim2Real 差距记录（延迟、摩擦/负载、相机位姿/标定）。

## 四、方案 C：ESP32 小实验（低成本热身）

| 部件 | 参考价 | 用途 |
| --- | --- | --- |
| ESP32-S3 开发板 | ¥30–60 | micro-ROS 节点 |
| 舵机/电机驱动 + 小电机/舵机 | ¥50–150 | 执行器控制 |
| MPU6050/IMU | ¥15–50 | 姿态数据 |
| 急停按钮、按钮、电源模块 | ¥20–50 | 安全/供电 |

验收：ESP32 节点出现在 `ros2 node list`；心跳丢失 500ms 内停执行器；急停按钮触发后断电/停止；可作为 W8 硬件热身，但不单独作为最终作品。

## 五、采购与时间表

| 时间 | 动作 |
| --- | --- |
| W1 | 只列清单、不买；确认预算上限与房间/桌面空间 |
| W2 | 结束前下单方案 A（优先）；核对到货清单 |
| W3 | 收货验货、底盘装配、轮子架空测试、ESP32 micro-ROS 环境 |
| W4 | 雷达驱动与 `/scan`、真机 SLAM 建图 |
| W5 | 真机 Nav2、安全节点、延迟/频率测量 |
| W6 | 春节轻量周：评估是否加方案 B，决定后再下单 |
| W7 | MoveIt + `ros2_control` fake hardware；若 B 到货先做装配/校准 |
| W8 | 真机闭环 + Sim2Real 量化 + 故障注入 |
| W9 | 安全层 + 真机演示（导航或抓取） |
| W10 | 演示视频、README、BOM/接线/标定归档 |

**成本控制**：

- 预算上限建议：方案 A ≤ ¥1100；A+B ≤ ¥2600；加树莓派车载主机约 +¥600–900。超预算先停在 A。
- 优先复用：现有电脑、显示器、键盘、电源、网线、USB 线、3D 打印/代打渠道。
- 不要同时买 A+B；不要在 Jetson/人形/昂贵深度相机上投入；云 GPU 只按量付费做训练。
- 留 10% 预算给线材、端子、运费和损坏替换。

## 六、风险与排错

- **雷达驱动编译失败**：LD19 上游驱动可能在新 GCC/glibc 下报错，优先用官方或社区适配 Jazzy 的维护版本；备选 YDLIDAR X3 等。
- **micro-ROS 连不上**：串口方式比 WiFi 稳定；确认 Agent 与固件版本匹配（Jazzy 对应 24.x / jazzy Agent）、`/dev/ttyACM*` 权限、ESP-IDF venv 未 source ROS 环境。
- **电机不转/反向/编码器计数不对**：先架空测方向；确认驱动使能、PWM/方向线、编码器电源与 A/B 相、轮半径/轮距符号。
- **电量与安全**：锂电池远离易燃物，使用带保护板的电池和匹配充电器；加保险丝与总开关；禁止无人看管充电。
- **舵机异常**：先确认供电电压、ID 是否冲突、是否校准；限位/急停先于动作测试；负载不超过规格。
- **WiFi 延迟/丢包**：控制链路优先 USB 串口；WiFi 只做调试或低速命令；固件看门狗必须独立于 WiFi 工作。

## 七、相关命令速查

```bash
# 串口权限与设备
sudo usermod -aG dialout $USER   # 重新登录生效
ls -l /dev/ttyUSB* /dev/ttyACM*
udevadm info -a -n /dev/ttyUSB0  # 查 idVendor/idProduct 写 udev 规则

# micro-ROS Agent（Docker UDP / 串口）
docker run -it --rm --net=host microros/micro-ros-agent:jazzy udp4 --port 8888 -v6
docker run -it --rm -v /dev:/dev --privileged --net=host microros/micro-ros-agent:jazzy serial --dev /dev/ttyACM0 -v6

# ROS 2 验证
ros2 topic hz /scan
ros2 topic hz /odom
ros2 topic hz /imu
ros2 run tf2_tools view_frames
ros2 bag record /scan /odom /imu /tf /cmd_vel /cmd_vel_safe
```

> 具体驱动安装、LeRobot CLI 参数和各板卡引脚以对应官方文档为准；每次采购/接线/标定结果记录到项目 `docs/` 或 `notes/`，复现时只改一个变量。
