# 第一周任务执行清单（2026-12-28 至 2027-01-03）

> 用法：每天开始前看“需准备的资料”，完成后勾选任务清单、填写“执行记录”。本文件随仓库提交，周末直接作为复盘素材。
> 计划详情与代码见 [第一周行动计划](week1-plan.md)；背景见 [学习路线](learning-roadmap.md)。
> 语言练习：每天 30–60 分钟 Python 工程练习（类型标注、`logging`、`pytest`）已并入对应 Day 的任务，不单独加时；W2 的 C++ 起步只需在 Day 7 确认工具链；真机硬件采购按 [物理世界真机硬件方案](../setup/hardware-plan.md)，Day 7 先列清单、W2 结束前下单方案 A。

## 〇、开工前准备（Day 0 完成）

### 0.1 账号与仓库

| 项目 | 填写 | 状态 |
| --- | --- | --- |
| ROS 2 学习仓库名称（建议 `ros2-learning`） | `ros2-learning` | [x] 已建 |
| 博客 Pages 是否已开启（Settings → Pages → main / docs） | 已开启（main / docs） | [x] 已开 |
| 社区账号是否已注册（r/robotics / ROS Discourse） |  | [x] 已注册 |
| 笔记存放位置（博客草稿 / `notes/` / Notion） |  | [x] 已定 |

### 0.2 环境检查

逐项安装、验证与排错见 [双系统与 WSL2 开发环境安装清单](../setup/env-setup-checklist.md)。

- [x] Ubuntu 24.04 双系统或 WSL2 可用（WSL2：`wsl --version` 能看到 WSLg）
- [x] `echo $ROS_DISTRO` 输出 `jazzy`
- [x] `ros2 run demo_nodes_cpp talker` 与 `demo_nodes_py listener` 互通
- [x] `glxinfo -B | grep "OpenGL renderer"` 显示真实 GPU（台式机 AMD 型号 / 笔记本 WSL `D3D12 (NVIDIA GeForce ...)`，非 `llvmpipe`）；NVIDIA 卡 `nvidia-smi` 正常
- [x] 已装 `mesa-utils`、`graphviz`、`ros-jazzy-tf2-tools`、`ros-jazzy-tf2-ros`
- [x] 已装 `ros-jazzy-urdf-tutorial`、`ros-jazzy-xacro`、`ros-jazzy-joint-state-publisher-gui`（W2 用）
- [x] 已装 C++ 构建依赖 `ament_cmake`（`ros2 pkg prefix ament_cmake` 有输出，W2 用）
- [x] 默认 RMW 为 Fast DDS：`printenv | grep RMW_IMPLEMENTATION` 无输出（本路线全程不要混用 RMW）
- [x] Python 基线：`python3 --version` 为 3.12.x；`source /opt/ros/jazzy/setup.bash && python3 -c "import pytest; print(pytest.__version__)"` 有输出
- [x] 工作空间 `~/ros2_learning` 已创建并首次 commit
- [x] `.gitignore` 已排除 `build/`、`install/`、`log/`

### 0.3 需准备的资料（一次性下好，本周不再找）

| 资料 | 获取方式 | 用在哪天 | 已就绪 |
| --- | --- | --- | --- |
| 学习路线 | 本仓库 `docs/roadmap/learning-roadmap.md` | 每天 | [x] |
| 第一周计划 | 本仓库 `docs/roadmap/week1-plan.md` | 每天 | [x] |
| ROS 2 Jazzy 官方教程 | https://docs.ros.org/en/jazzy/Tutorials.html（重点：Understanding topics / services / actions、Launch） | Day 1–4 | [x] |
| Python 官方教程 | https://docs.python.org/3/tutorial/（类型标注、`logging`、异常） | Day 1–5 | [x] |
| pytest 文档 | https://docs.pytest.org/en/stable/（`monkeypatch`、fixture） | Day 2–3 | [x] |
| Turtlesim 包说明 | `ros2 interface show turtlesim/action/RotateAbsolute`（终端直接查） | Day 3 | [x] |
| 宇树科技招股书 PDF | 交易所/公司官方披露渠道下载，备好可 Ctrl+F 的 PDF（不是图片扫描版） | Day 2 | [x] |
| 综述论文 | *Learning-based legged locomotion: State of the art and future perspectives*，Ha et al., IJRR 2025, 44(8):1396–1427，DOI 10.1177/02783649241312698；只需摘要 + 引言 + 结论 | Day 4 | [x] |
| `ros2/examples` | https://github.com/ros2/examples | Day 3 | [x] |
| `ROBOTIS-GIT/turtlebot3_simulations` | https://github.com/ROBOTIS-GIT/turtlebot3_simulations | Day 3 | [x] |
| `ros-navigation/navigation2` | https://github.com/ros-navigation/navigation2 | Day 3 | [x] |
| `moveit/moveit2` | https://github.com/moveit/moveit2 | Day 3 | [x] |
| `huggingface/lerobot` | https://github.com/huggingface/lerobot | Day 3 | [x] |
| `isaac-sim/IsaacLab`（只读） | https://github.com/isaac-sim/IsaacLab（现有显卡不实操） | Day 3 | [x] |
| 博客 front matter 模板 | 新建 `_posts/` 或 `docs/` 下的 `.md`，开头写 `---` + `title` / `date` | Day 1 | [x] |

> 招股书关键词：`毛利率`、`募投项目`、`大脑`、`小脑`、`自研`、`智能机器人模型研发`。不要通读。

---

## 一、Day 1（周一 12/28）：环境验证 + 博客落地

### 需准备的资料
- [x] 官方教程：Installation 已通过、Turtlesim 了解
- [x] GitHub 仓库名与用户名（填 0.1 表）
- [x] 一篇参考博客的排版（可参考任意 Jekyll 默认主题页面）

### 任务清单
- [x] 终端 A：`ros2 run demo_nodes_cpp talker`；终端 B：`ros2 run demo_nodes_py listener`，看到 `I heard [Hello World]`
- [x] 记录环境版本：`echo $ROS_DISTRO`、`gz sim --version`、`glxinfo -B | grep "OpenGL renderer"`
- [x] 确认默认 RMW：`printenv | grep RMW_IMPLEMENTATION` 无输出（默认 Fast DDS，全程不混用）
- [x] 确认 Python 基线：`python3 --version`（3.12.x）、`source /opt/ros/jazzy/setup.bash && python3 -c "import pytest; print(pytest.__version__)"`
- [x] 创建包与工作空间：
  - [x] `mkdir -p ~/ros2_learning/src && cd ~/ros2_learning/src`
  - [x] `ros2 pkg create --build-type ament_python ros2_learning --dependencies rclpy geometry_msgs turtlesim`
  - [x] `git init` 并首次 commit
- [x] GitHub 建 `ros2-learning` 仓库，关联 remote，push 首次 commit
- [x] 开启博客 Pages（仓库 Settings → Pages → main / docs）
- [x] 发布开篇帖《从后端开发到 ROS 2 工程部署：10 周学习路线》（改写路线文档的定位与第一周目标）
- [x] 浏览 r/robotics Wiki 的 rules / get started / FAQ，浏览 ROS Discourse 几个 Jazzy 帖子（只潜水）
- [x] 记录 IsaacLab 社区入口：GitHub Discussions 与 NVIDIA Omniverse Discord（只看，不投入时间）

### 验收
- [x] talker/listener 互通截图或日志已存
- [x] RMW 与 Python/pytest 基线检查结果已记录
- [x] 开篇帖链接可访问：______
- [x] `git log` 有 1 条工作空间初始化提交

### 执行记录

| 项目 | 记录 |
| --- | --- |
| 实际开始 / 结束 |  |
| 实际耗时 |  |
| 卡点与报错 |  |
| 解决方式与耗时 |  |
| 产出（链接 / 截图 / commit） |  |
| 今日反思（1 条） |  |

---

## 二、Day 2（周二 12/29）：Topics + Services + 招股书速览

### 需准备的资料
- [x] 官方教程：Understanding topics、Understanding services
- [x] 招股书 PDF 打开到目录页，准备关键词搜索
- [x] 笔记文件 `notes/day2-notes.md`（可自建）

### 任务清单
- [x] `ros2 run turtlesim turtlesim_node`；`ros2 topic list` 确认 `/turtle1/cmd_vel`、`/turtle1/pose`
- [x] `ros2 topic info /turtle1/cmd_vel -v` 确认类型是 `geometry_msgs/msg/Twist`
- [x] `ros2 topic echo /turtle1/pose --once`；`ros2 service list | grep turtle`；`ros2 service call /reset std_srvs/srv/Empty`
- [x] 命令行发布一次速度：`ros2 topic pub --once /turtle1/cmd_vel geometry_msgs/msg/Twist "{linear: {x: 2.0}, angular: {z: 1.0}}"`
- [x] 编写 `circle_driver.py`（10Hz 定时发布 `Twist`，`linear.x=2.0`，`angular.z=1.0`）
- [x] Python 工程（30 分钟）：给 `circle_driver.py` 补 `from __future__ import annotations`、类型标注与 `self.get_logger().info(...)`
- [x] 编写 `test/test_circle_driver.py`：`monkeypatch` `node.pub.publish`，调用 `node.tick()`，断言 `linear.x == 2.0`、`angular.z == 1.0`；`pytest -q` 通过
- [x] `setup.py` 的 `console_scripts` 注册 `circle_driver`，`colcon build --symlink-install`，`source install/setup.bash`
- [x] 运行 `ros2 run ros2_learning circle_driver`，确认海龟画出闭合圆（半径 2 m、周期约 6.3 s）
- [x] 跑一次 `colcon test --packages-select ros2_learning`，确认新用例被收集且通过
- [x] 笔记：`linear.x`/`angular.z` 单位、为什么用 10Hz、为什么要 `source install/setup.bash`
- [x] 招股书速览（1.5h），记三个数字：
  - [x] 人形毛利率 87.67% → 69.26% → 63.18%（均价 59.34 万 → 16.64 万元）
  - [x] 四足毛利率 43.71% → 51.65% → 56.72%
  - [x] 募投总计划 42.02 亿元，其中 20.22 亿元投向智能机器人模型研发
- [x] 笔记 1 条：宇树“小脑强、大脑补课”对个人路线（先执行层、再模型侧）的启示

### 验收
- [x] 海龟画圆截图已存
- [x] `circle_driver.py` 已 commit（提交信息写清做了什么）
- [x] `test_circle_driver.py` 在本地 `pytest -q` 与 `colcon test` 中通过
- [x] 招股书笔记 3 个数字完整

### 执行记录

| 项目 | 记录 |
| --- | --- |
| 实际开始 / 结束 |  |
| 实际耗时 |  |
| 卡点与报错 |  |
| 解决方式与耗时 |  |
| 产出（链接 / 截图 / commit） |  |
| 今日反思（1 条） |  |

---

## 三、Day 3（周三 12/30）：Action 重点突破 + GitHub 仓库筛选

### 需准备的资料
- [x] 官方教程：Understanding actions
- [x] 6 个 GitHub 仓库链接（见 0.3 表），只看 README 前半部分与依赖文件
- [x] 笔记文件 `notes/day3-notes.md`

### 任务清单
- [x] `ros2 run turtlesim turtlesim_node`
- [x] `ros2 action list -t`；`ros2 interface show turtlesim/action/RotateAbsolute`（Goal `theta` / Result `delta` / Feedback `remaining`）
- [x] 命令行验证：`ros2 action send_goal /turtle1/rotate_absolute turtlesim/action/RotateAbsolute "{theta: 1.57}" --feedback`
- [x] 编写 `rotate_client.py`：`ActionClient` + `wait_for_server`（带超时轮询）+ `send_goal_async(goal, feedback_callback=...)` + `get_result_async()` + `.result.result`
- [x] 注册 `rotate_client`，build 后运行，确认打印 `remaining` 递减和最终 `delta`
- [x] Python 工程（30 分钟）：给 `RotateClient` 补类型标注；写 `test/test_rotate_client.py`，`monkeypatch` `server_is_ready` 返回 `False`，断言 `wait_for_server` 超时返回 `False` 且不抛异常；对比 `get_logger().info/warn/error` 输出
- [x] 填表：6 个仓库的语言 / ROS 2 版本要求 / 依赖的中间件或仿真器

| 仓库 | 语言 | ROS 2 版本 / 仿真要求 | 依赖中间件或关键包 | 对应周次 |
| --- | --- | --- | --- | --- |
| `ros2/examples` | C++/Python | Jazzy 用 `jazzy` 分支（默认 `rolling`）；无仿真器 | `rclcpp`/`rclpy`、`std_msgs`、`example_interfaces`、`launch_ros`；默认 DDS（Fast DDS） | W1–W2 |
| `ROBOTIS-GIT/turtlebot3_simulations` | C++/Python | Jazzy 用 `jazzy` 分支；Gazebo Harmonic（`gz_sim` 8.x）+ `ros_gz` | `ros_gz_sim`、`ros_gz_bridge`、`ros_gz_image`、`gz_sim_vendor`、`turtlebot3`、`sensor_msgs`、`tf2` | W3–W4 |
| `ros-navigation/navigation2` | C++/Python | Jazzy 用 `jazzy` 分支；仿真示例需 Gazebo + TurtleBot3 | `nav2_*`（planner/controller/bt_navigator/behaviors）、`nav2_msgs`、`pluginlib`、`tf2`、`BehaviorTree.CPP`、`nav2_simple_commander`；示例含 `ros_gz_bridge`、`slam_toolbox`、`diff_drive_controller` | W4–W5 |
| `moveit/moveit2` | C++/Python（`moveit_py`） | Jazzy 用 `jazzy` 分支；仿真可选 Gazebo + `ros2_control`，配置/可视化用 RViz + MoveIt Setup Assistant | `moveit_core`、`moveit_ros_planning_interface`、`moveit_ros_planning`、`pluginlib`、`OMPL`、`FCL`、`Eigen`、`pybind11`（moveit_py）、`rclcpp`/`rclpy` | W6–W7 |
| `huggingface/lerobot` | Python | 非 ROS 2 包，无 ROS 2 版本要求；Python ≥ 3.12（支持 3.12/3.13）；仿真可选 `aloha`/`pusht`/`libero`/`metaworld` extras | PyTorch、Transformers、datasets、huggingface_hub、numpy、OpenCV、safetensors；SO-101 真机需 `lerobot[feetech]`（rustypot + pyserial） | W8–W9 |
| `isaac-sim/IsaacLab` | Python（依赖 CUDA/Isaac Sim 扩展） | 非 ROS 2 包；当前 3.1.0 对应 Isaac Sim 6.3（旧版见兼容表）；需 NVIDIA RTX GPU（RT Core）+ CUDA | Isaac Sim/Omniverse、PyTorch、CUDA、Newton/PhysX 等后端；现有 AMD/GTX 16 系显卡跑不了，只读认知 | 不实操 |

> **快速查看方法（不 clone）**：
> 1. 打开仓库，切到对应发行版分支（Jazzy 找 `jazzy`；默认分支可能是 `rolling` 或 `main`）。
> 2. 语言：顶层有 `rclpy`、`setup.py`、`pyproject.toml` 多为 Python；有 `rclcpp`、`CMakeLists.txt`、`.cpp` 为 C++。
> 3. 版本/仿真：看 README 的 Build Status、Quick Start 与分支名；`package.xml` 的 `<depend>`/`<exec_depend>` 里搜 `ros_gz`、`gz_sim`、`ros2_control`。
> 4. Python 项目看 `pyproject.toml` 的 `requires-python`、`dependencies` 和 `extras`。
> 5. 每个仓库只记“语言 / 版本或仿真要求 / 关键依赖”3 项填表；不 clone、不安装。

- [x] 笔记回答：为什么 Action 适合“下发导航目标 / 机械臂轨迹”，而不是 Topic 或 Service？

### 验收
- [x] `rotate_client.py` 运行日志（含 `remaining` 与 `delta`）已存
- [x] `test_rotate_client.py` 超时路径用例通过
- [x] 仓库表格 6 行填写完整
- [x] 代码已 commit

### 执行记录

| 项目 | 记录 |
| --- | --- |
| 实际开始 / 结束 |  |
| 实际耗时 |  |
| 卡点与报错 |  |
| 解决方式与耗时 |  |
| 产出（链接 / 截图 / commit） |  |
| 今日反思（1 条） |  |

---

## 四、Day 4（周四 12/31）：Launch 多节点 + 综述摘要

### 需准备的资料
- [ ] 官方教程：Launch（Creating launch files）
- [ ] 综述论文（选读摘要、引言前两段、§1.3、§5、§8、§10 结论）
- [ ] Turtlesim 已知路径：`turtlesim_node` 与 `ros2_learning` 的可执行名

### 任务清单
- [ ] 新建 `launch/bringup_turtle.launch.py`：同时启动 `turtlesim_node` 与 `rotate_client`
- [ ] `setup.py` 顶部 `from glob import glob`，`data_files` 追加 `('share/' + package_name + '/launch', glob('launch/*.launch.py'))`
- [ ] `package.xml` 补 `<exec_depend>launch</exec_depend>` 与 `<exec_depend>launch_ros</exec_depend>`
- [ ] `colcon build --symlink-install && source install/setup.bash && ros2 launch ros2_learning bringup_turtle.launch.py`
- [ ] 验收：`ros2 node list` 同时出现 `/turtlesim` 与 `/rotate_client`；客户端打印 `delta` 后退出，turtlesim 保持运行
- [ ] 综述笔记三点（需结合正文 §1.3/§5/§8/§10 提炼）：
  - [ ] 模型型（optimal control）与学习型（RL / 模仿学习）的分界与互补
  - [ ] 当前四足运动控制主要瓶颈（复杂地形、鲁棒恢复、统一控制、任务耦合）
  - [ ] Sim2Real 挑战（传感器噪声、执行器延迟、建模误差）
- [ ] `git add`（逐文件）→ commit → push，提交信息示例：`feat: add rotate action client and launch file`

### 验收
- [ ] Launch 运行录屏 / 截图已存
- [ ] 综述笔记 1 条（三点齐全）
- [ ] `git log` 有 Launch 相关提交且已 push
- [ ] `colcon test --packages-select ros2_learning` 已运行并记录结果

### 执行记录

| 项目 | 记录 |
| --- | --- |
| 实际开始 / 结束 |  |
| 实际耗时 |  |
| 卡点与报错 |  |
| 解决方式与耗时 |  |
| 产出（链接 / 截图 / commit） |  |
| 今日反思（1 条） |  |

---

## 五、Day 5（周五 01/01）：TF2 入门 + 第一周复盘博客

### 需准备的资料
- [ ] 官方教程：Understanding TF2、Writing a simple publisher/subscriber（Python，TF 监听部分）
- [ ] 已装 `graphviz`、`ros-jazzy-tf2-tools`、`ros-jazzy-tf2-ros`
- [ ] 博客第二篇草稿（基于 Day 1 开篇帖 + 本周实际进展）

### 任务清单
- [ ] 终端 A：`ros2 run tf2_ros static_transform_publisher --x 0 --y 0 --z 1 --frame-id world --child-frame-id mystaticturtle`
- [ ] 终端 B：`ros2 run tf2_ros tf2_echo world mystaticturtle`（观察平移与旋转输出）
- [ ] 终端 C：`ros2 run tf2_tools view_frames`，`dot -Tpdf frames_*.gv -o frames.pdf`
- [ ] 理解并记下：`map → odom` 由定位 / SLAM 发布，`odom → base_link` 由里程计 / `robot_state_publisher` 发布
- [ ] 可选：写最小 Python TF listener（`Buffer` + `TransformListener` + `lookup_transform`）
- [ ] Python 工程（30 分钟）：跑 `colcon test --packages-select ros2_learning`，修掉 `ament_flake8`/`ament_pep257` 报出的行宽或命名问题，记录通过结果
- [ ] 发布博客《第一周复盘：ROS 2 通信跑通 + 宇树招股书的三个信号》
- [ ] 内容包含：环境验证结果 → Topic/Service → Action 代码片段与反馈日志 → Launch 结构 → 招股书三个数字 → 下周计划

### 验收
- [ ] TF 树 PDF / 截图已存
- [ ] `colcon test` 与 lint 通过记录已存
- [ ] 第二篇博客链接可访问：______

### 执行记录

| 项目 | 记录 |
| --- | --- |
| 实际开始 / 结束 |  |
| 实际耗时 |  |
| 卡点与报错 |  |
| 解决方式与耗时 |  |
| 产出（链接 / 截图 / commit） |  |
| 今日反思（1 条） |  |

---

## 六、Day 6（周六 01/02）：缓冲与补漏

### 需准备的资料
- [ ] 本周全部报错记录（从每天“执行记录”汇总）
- [ ] 官方故障排查：colcon / ros2 launch 相关 issue 或 Discourse 帖

### 任务清单
- [ ] 按优先级补漏（只选真正卡住的）：
  - [ ] Action 回调不触发：检查 `feedback_callback`、`spin_until_future_complete(self, future)` 与 `.result.result`
  - [ ] `ros2 run` 找不到可执行文件：检查 `setup.py` 的 `console_scripts` 与 `ros2 pkg executables ros2_learning`
  - [ ] Launch 报 `package not found`：检查 `data_files` 与 `package.xml` 的 `launch_ros`
  - [ ] Turtlesim 不动：`ros2 topic info /turtle1/cmd_vel -v`，确认发布频率 > 1Hz
- [ ] 在 r/AskRobotics 或 ROS Discourse 回答 1 个具体技术问题（或记录想回答但答不了的）
- [ ] 清理调试输出，补 `README.md`（3 个节点怎么运行），确认 `.gitignore` 生效
- [ ] 跑一次 `colcon test --packages-select ros2_learning && colcon test-result --verbose`，确认新增 `pytest` 用例与 lint 全部通过（`test_copyright.py` 跳过属预期）
- [ ] 按 `docs/reference/troubleshooting-log.md` 的「现象 → 根因 → 解决 → 验证」格式补 1 条本周卡点（编号接 T-00x），并读学习路线 4.1 节诊断清单
- [ ] 写一条有意义的 commit 并 push

### 验收
- [ ] 补漏清单每项要么已解决，要么写明未解决原因
- [ ] 社区互动记录（链接或截图）已存
- [ ] 仓库 README 能让陌生人跑通 3 个节点
- [ ] `colcon test-result --verbose` 无失败项

### 执行记录

| 项目 | 记录 |
| --- | --- |
| 实际开始 / 结束 |  |
| 实际耗时 |  |
| 卡点与报错 |  |
| 解决方式与耗时 |  |
| 社区互动记录 |  |
| 今日反思（1 条） |  |

---

## 七、Day 7（周日 01/03）：周复盘 + 第二周预习

### 需准备的资料
- [ ] 本周所有 commit 记录（`git log --oneline`）
- [ ] 第二周计划（`docs/roadmap/learning-roadmap.md` 第 2 周部分）

### 任务清单
- [ ] 环境确认（不提前学 URDF）：
  - [ ] `gz sim -v 4` 能弹出 Gazebo 空窗口
  - [ ] `gz sim --versions` 确认 gz-sim 8.x
  - [ ] `ros2 pkg list | grep -E "ros_gz|nav2_minimal|urdf_tutorial|xacro|joint_state_publisher_gui|ament_cmake"` 有输出
- [ ] 若 Gazebo 黑屏 / 闪退：先 `glxinfo -B`，排查 `llvmpipe` / Windows 驱动 / `GALLIUM_DRIVER=d3d12`（NVIDIA 卡同时看 `nvidia-smi`），记录排查结果
- [ ] 确认 W2 依赖已装：`ros-jazzy-urdf-tutorial`、`ros-jazzy-tf2-tools`、`ros-jazzy-tf2-ros`、`ros-jazzy-xacro`、`ros-jazzy-joint-state-publisher-gui`、`graphviz`
- [ ] 确认 C++ 工具链就绪：`g++ --version`、`cmake --version`、`source /opt/ros/jazzy/setup.bash && ros2 pkg prefix ament_cmake`
- [ ] 读 [物理世界真机硬件方案](../setup/hardware-plan.md) 与学习路线 4.1 节，按“方案 A 最小真机导航底盘”列采购清单（底盘/电机/编码器/IMU/ESP32 或 STM32/电池/雷达/急停/线材），确认房间与预算上限；**W2 结束前下单方案 A**，方案 B（SO-101）等 W6 再决定
- [ ] 写周复盘（博客草稿或 `notes/week1-review.md`）：
  - [ ] 跑通了什么（Talker/Listener、Topic 控制、Action 客户端、Launch、静态 TF、`pytest` 冒烟测试与 `colcon test`）
  - [ ] 卡住了什么（报错、排查路径、耗时）
  - [ ] 补充学习收获（招股书 3 个数字、综述 1 个框架、5 个仓库技术栈；Python 类型标注/`logging` 用在了哪里）
  - [ ] 下周要改的一件事（只写 1 条）
- [ ] 更新本文件“周度汇总”

### 验收
- [ ] 周复盘成文
- [ ] Gazebo 能启动（或已记录阻塞原因与计划）
- [ ] W2 依赖与 C++ 工具链确认结果已记录

### 执行记录

| 项目 | 记录 |
| --- | --- |
| 实际开始 / 结束 |  |
| 实际耗时 |  |
| 卡点与报错 |  |
| 解决方式与耗时 |  |
| 产出（链接 / 截图 / commit） |  |
| 今日反思（1 条） |  |

---

## 八、周度汇总（周日填写）

### 8.1 交付物验收

| # | 交付物 | 完成 | 链接 / 证据 |
| --- | --- | --- | --- |
| 1 | `circle_driver.py` | [ ] |  |
| 2 | `rotate_client.py` | [ ] |  |
| 3 | `bringup_turtle.launch.py` | [ ] |  |
| 4 | 博客开篇帖 | [ ] |  |
| 5 | 博客第一周复盘 | [ ] |  |
| 6 | 招股书笔记 | [ ] |  |
| 7 | 综述笔记 | [ ] |  |
| 8 | 5 个仓库笔记 | [ ] |  |
| 9 | 代码 push 到 `ros2-learning` | [ ] |  |
| 10 | `test/test_circle_driver.py`、`test/test_rotate_client.py` 与 `colcon test` 通过 | [ ] |  |

### 8.2 时间统计

| 天 | 计划（主线 / 补充 / 博客社区） | 实际耗时 | 偏差原因 |
| --- | --- | --- | --- |
| Day 1 | 环境 3h / — / 3h |  |  |
| Day 2 | Topic 3h / 招股书 1.5h / 0.5h |  |  |
| Day 3 | Action 3h / GitHub 1.5h / 0.5h |  |  |
| Day 4 | Launch 3h / 综述 1.5h / 0.5h |  |  |
| Day 5 | TF2 2.5h / — / 2.5h |  |  |
| Day 6 | 补漏 3h / — / 3h |  |  |
| Day 7 | 预习 2h / 复盘 2h / — |  |  |

### 8.3 下周交接

- 本周卡点里仍未解决、需要带进 W2 的：______
- 下周只改的一件事：______
- 下周开始前要准备的资料（URDF 教程、`my_robot_description` 包规划、C++ `rclcpp` 最小发布者示例）：______
- 本周 Python 类型标注/`logging`/`pytest` 哪些已用顺手、哪些需要 W2 继续补：______
- 真机方案 A 采购清单是否已列好、是否已下单：______
