# 内容检查与修订记录（2026-12-25）

针对原两份文本（10 周路线草案、第一周 7 天计划）逐条核对后的修订清单。只列会影响“能不能落地”或“数字对不对”的点。

## 一、事实性错误（已改）

| 位置 | 原内容 | 核对结果 | 修订 |
| --- | --- | --- | --- |
| 环境方案 | Ubuntu 22.04 + ROS 2 Humble + `gz-fortress` | Humble 2027-05 EOL；`gz-fortress` 不是 Fortress 的包名，Humble 对应的是 `ignition-fortress`，命令 `ign gazebo`；TurtleBot3 在 Humble 下走 Gazebo Classic 11 | 基线改为 Ubuntu 24.04 + Jazzy + Harmonic（`gz sim`）；Humble 作为备选，命令更正 |
| 路线标题 | “8 周学习路线”，但实际列了 10 周内容 | 文档实际含 9–10 周具身项目 | 统一为“10 周（核心 8 周 + 具身衔接 2 周）”，博客标题同步改为“10 周” |
| 时间安排 | 未考虑春节 | 2027 年春节是 2 月 6 日（周六），落在第 6 周 | 排期从 2026-12-28 开始；第 6 周改为“春节轻量周”（轻量设备可完成的 MoveIt 文档+复盘），MoveIt 实操顺延到 W7，整体 10 周不变 |
| MoveIt 2 接口 | “Python MoveIt Commander” | 那是 ROS 1 的接口 | 改为 `moveit_py` 或 `pymoveit2` |
| Isaac Sim 硬件 | 未提 AMD 显卡限制 | Isaac Sim/Lab 仅支持 NVIDIA RTX 显卡（带 RT Core），AMD 显卡及入门级 NVIDIA 显卡均不支持 | 明确排除 Isaac Sim，具身项目改用 Gazebo/MuJoCo + LeRobot；GPU 训练走 ROCm 或云 GPU |
| SO-101 安装 | “PyPI 上的 `so101` 包，含 scripts 脚本” | 没有官方 `so101` PyPI 包；LeRobot 原生支持 `--robot.type=so101`；`pip install lerobot` | 改为 `pip install lerobot`，脚本路径以 LeRobot 文档为准 |
| 招股书数字 | “毛利率从 87.67% 降至 63.18%、四足从 43.71% 升至 56.72%” | 数字正确，但缺中间年份和背景 | 补中间年（69.26%、51.65%）与均价下降（59.34→16.64 万元）；募资口径写明“总计划 42.02 亿，其中 20.22 亿投向模型研发” |
| 综述 | 标题+年份正确 | Ha et al., IJRR 2025, 44(8):1396–1427, DOI 10.1177/02783649241312698 | 保留，补充 DOI，便于直接检索 |
| Nav2 启动 | `bringup_launch.py use_sim_time:=true` | 该命令不带地图、不带 SLAM、不带机器人模型，单独跑会卡住 | 改为官方 `tb3_simulation_launch.py`：建图 `slam:=True`，导航 `map:=~/map.yaml`，均加 `headless:=False` |
| TF2 命令 | `gz sim --verbose`（第二周预习）；`static_transform_publisher` | Gazebo 用 `-v`，不是 `--verbose`；Jazzy 的 `static_transform_publisher` 用 `--frame-id/--child-frame-id`；`tf2_tools` 需 graphviz | 命令全部更正并给可直接粘贴的版本 |
| 博客平台 | “GitHub Pages 或 Hashnode，零成本” | 现有 `<账号>.github.io` 仓库可直接开 GitHub Pages，无需 Hashnode | 直接用现有仓库，说明 Pages 开启步骤 |
| IsaacLab Discord | “通过 README 的 Discord 链接进入 IsaacLab Discord” | 官方 README 无独立 IsaacLab Discord，仅 Discussions + NVIDIA Omniverse Discord | 更正入口；并且因 AMD 显卡跑不了 Isaac Sim，降级为“只看不投入” |
| r/robotics | “在 Weekly help thread 里发自我介绍”“r/robotics 只发有实质内容的帖子” | 规则 4：beginner/recommendation/career 问题去 r/AskRobotics；Weekly help thread 已被 r/AskRobotics 取代 | 改为 r/AskRobotics 回答一个具体技术问题；不发自我介绍帖 |
| Skydive 相关数字 | “17–26 倍”“66 秒”“CloudChef 装礼盒” | 数字核对无误（OpenAI 官方口径：默认 17 倍、最快 26 倍，OSWorld 单任务 11 分钟→2 分钟；Tutor Intelligence 66 秒） | 保留，并补充反向证据：宇树 G1 放可乐 37 秒但关抽屉 118 秒未完成；OpenAI 2026-11 解散独立机器人团队；优必选对比测试（直控 70 分钟/9558 万 Token/579 美元未完成 vs 协同 5 分钟/17 美元完成；叠碗 Token -83.6%、费用 -74.2%） |
| micro-ROS 装法 | `git clone micro_ros_setup` + `colcon build`（旧文档流程） | 现在更推荐 ESP-IDF Component Manager：`idf.py add-dependency "micro-ros/micro_ros_espidf_component^24"`，配合 Docker Agent | 示例命令更新，保留 `micro_ros_setup` 作为备选 |

## 二、可落地性修订（原计划没写清或写错的）

- **`ros2 pkg create` 依赖列表**：画圆节点需要 `geometry_msgs`、`rclpy`；Action 客户端需要 `turtlesim` 的 action 接口（`turtlesim/action/RotateAbsolute`），创建包时一并声明，避免“运行时报找不到模块”。
- **`setup.py` 的 `data_files`**：原计划没提 launch 目录安装，直接 `ros2 launch` 会报找不到文件；已补 `glob('launch/*.launch.py')` 与 `package.xml` 的 `launch_ros` 依赖。
- **`view_frames` 输出格式**：Jazzy 下生成 `.gv`，需要 `graphviz` 转 PDF；原计划让人“直接打开 PDF”会找不到文件。
- **每日时长**：原 7 天计划累计 8–10 小时/天，与“每天 6–8 小时全职”冲突；已压回 4–6 小时的刚性任务，明确留出缓冲。
- **交付物与验收标准**：为每天加上“交付/验收”，把“学习”变成“可验证产出”。
- **博客节奏**：Day 1 写开篇帖、Day 5 发复盘帖，共 2 篇，避免 Day 1 写一半、Day 5 重写。
- **`/turtle1/cmd_vel` 在 Jazzy 下仍是 `geometry_msgs/Twist`**：已核对 turtlesim 源码，不会出现 TwistStamped 兼容问题。
- **工作空间位置**：统一为 `~/ros2_learning`，与 GitHub 仓库 `ros2-learning` 对应，避免多设备路径不一致。

## 三、未展开但已在路线里标注的坑

- MoveIt Setup Assistant 生成的包在 Jazzy 下需要 `ros2_control` 控制器与 Gazebo 插件对齐，W7 按 bcr_arm 或官方教程顺序做，第一周不涉及。
- SO-101 真机在 Windows/WSL 上串口支持不稳定，串口调参放在 Ubuntu 原生环境。
- 投递前需自行核对目标城市 ROS 岗位在招数量（原文档中的城市 HC 数字为经验判断，无公开数据源）。
- 第 9 周 LLM 调用需要 API key 与配额，预算自行评估；本地小模型可替代但效果和 JSON 稳定性会下降。
