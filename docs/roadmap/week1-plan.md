# 第一周行动计划（2026-12-28 至 2027-01-03）

> 定位：**ROS 2 通信基础跑通（5）：补充学习轻量化嵌入（3）：博客/社区账号建立（2）**；每天另安排 30–60 分钟 Python 工程练习（类型标注、`logging`、`pytest`），与当天任务绑定，不单独开周；Day 7 完成 W3 硬件方案 A 的采购规划（见 [物理世界真机硬件方案](../setup/hardware-plan.md)）。
> 环境基线：Ubuntu 24.04 + ROS 2 Jazzy + Turtlesim（`ros-jazzy-desktop` 自带）；双系统为主，WSL2 可作为备选。
> 每个交付物可验证：代码 push 到 `ros2-learning` 仓库、博客发布、每个产出有截图或命令输出。

## 一、本周目标与验收

| # | 交付物 | 验收方式 |
| --- | --- | --- |
| 1 | `circle_driver.py`：发布 `Twist` 让海龟画圆 | `ros2 run ros2_learning circle_driver` 后海龟画出闭合圆 |
| 2 | `rotate_client.py`：调用 `/turtle1/rotate_absolute` 并打印 feedback | 终端打印 `remaining` 递减、最后打印 `delta` |
| 3 | `bringup_turtle.launch.py`：同时启动 turtlesim 与客户端 | `ros2 node list` 出现 `turtlesim` 与 `rotate_client` |
| 4 | 博客 2 篇：开篇帖 + 第一周复盘 | GitHub Pages 可访问 |
| 5 | 笔记 3 份：招股书 3 个数字、综述 1 个框架、5 个仓库技术栈 | 博客草稿或仓库 `notes/` 下 Markdown |
| 6 | 本周代码 commit 并 push | `git log` 有 3–5 条有意义提交 |
| 7 | Python 工程基线：`pytest` 冒烟测试、类型标注、`logging`、`colcon test` | `colcon test --packages-select ros2_learning` 通过；测试覆盖 `circle_driver` 或 `rotate_client` |

## 二、七天日程

### Day 1（周一 12/28）：环境验证 + 博客落地

**上午（3h）：环境验证**

```bash
# 终端 A
ros2 run demo_nodes_cpp talker
# 终端 B
ros2 run demo_nodes_py listener        # 看到 "I heard [Hello World]" 即通过

echo $ROS_DISTRO                       # 应输出 jazzy
gz sim --version                       # 若已装 ros-jazzy-ros-gz，应显示 8.x
glxinfo -B | grep "OpenGL renderer"    # 需先 sudo apt install mesa-utils；台式机显示 AMD 型号，笔记本 WSL 显示 D3D12 (NVIDIA GeForce ...)，均非 llvmpipe
printenv | grep RMW_IMPLEMENTATION     # 无输出 = 默认 Fast DDS；本路线全程保持默认，不要混用 RMW
```

- 若用 WSL2：先 `wsl --version` 确认有 WSLg；`xclock` 能弹窗说明图形通道正常；NVIDIA 卡再跑 `nvidia-smi` 确认驱动透传，再装 ROS 2。
- 建工作空间与 Git 仓库（本地目录与 GitHub 仓库同名即可）：

```bash
mkdir -p ~/ros2_learning/src && cd ~/ros2_learning/src
ros2 pkg create --build-type ament_python ros2_learning --dependencies rclpy geometry_msgs turtlesim
cd ~/ros2_learning && git init && git add . && git commit -m "chore: init ros2_learning workspace"
git remote add origin git@github.com:<账号名>/ros2-learning.git
```

- 确认语言/测试基线（Jazzy 对应 Python 3.12、pytest 已随 ROS 桌面版提供）：`python3 --version`、`source /opt/ros/jazzy/setup.bash && python3 -c "import pytest; print(pytest.__version__)"`。之后每天任务里的 Python 练习都用 `from __future__ import annotations` 写类型标注。

**下午（2h）：博客发布**

- 在博客仓库 Settings → Pages 开启站点：Source 选 `Deploy from a branch`，Branch 选 `main` / `/docs`；站点首页是 `docs/index.md`。
- 发布第一篇开篇帖《从后端开发到 ROS 2 工程部署：10 周学习路线》，内容把学习路线文档的“定位与能力策略”和“第一周目标”改写成博客口吻；文末放仓库链接。
- 发布细则：GitHub Pages 的 Jekyll 只会把带 YAML front matter 的 Markdown 渲染成网页（`README.md` 默认作为站点首页）；每篇博客文件开头加 `---` + `title`/`date` 等字段，文件名用英文（如 `2026-12-28-week1-plan.md`），在 README 里做索引。

**傍晚（1h）：社区潜水**

- 加入 r/robotics（看 Wiki 的 rules、get started、FAQ 三页）与 ROS Discourse（discourse.ros.org，看几个 Jazzy 安装/环境帖）。
- 关于 IsaacLab：官方 README **没有**独立的 IsaacLab Discord，只提供 GitHub Discussions（`isaac-sim/IsaacLab/discussions`）和 NVIDIA Omniverse Discord（`discord.com/invite/nvidiaomniverse`）。现有显卡（AMD 或无 RT Core 的 NVIDIA 显卡）跑不了 Isaac Sim，这两个社区只记入口，不投入时间。
- 如果更想关注与硬件无关的中文社区，可加 Datawhale 的具身智能教程仓库（`github.com/datawhalechina/dive-into-embodied-ai`）Star 或 Issues，看别人怎么踩坑。

**交付**：环境验证截图、开篇帖链接、工作空间 commit。

---

### Day 2（周二 12/29）：Topics + Services 实操 + 招股书速览

**上午（3h）：Turtlesim Topic / Service**

**步骤 1：启动 turtlesim，熟悉话题与服务**

```bash
ros2 run turtlesim turtlesim_node
ros2 topic list                        # 应有 /turtle1/cmd_vel、/turtle1/pose
ros2 topic info /turtle1/cmd_vel -v    # Jazzy 下类型是 geometry_msgs/msg/Twist
ros2 topic echo /turtle1/pose --once
ros2 service list        # /spawn、/kill、/reset、/turtle1/set_pen 等
ros2 service call /reset std_srvs/srv/Empty
```

**步骤 2：手动发布速度**

- 手动发一条速度指令观察海龟移动（`Twist` 三个字段含义：`linear.x` 前进速度、`angular.z` 角速度）：

```bash
ros2 topic pub --once /turtle1/cmd_vel geometry_msgs/msg/Twist \
  "{linear: {x: 2.0}, angular: {z: 1.0}}"
```

**步骤 3：确认文件位置与目录层级**

`ros2_learning/circle_driver.py` 是**相对 ROS 包根目录**的简写，完整路径为 `~/ros2_learning/src/ros2_learning/ros2_learning/circle_driver.py`，不是 `~/ros2_learning/circle_driver.py`，也不是 `~/ros2_learning/ros2_learning/`。

```text
~/ros2_learning/                          # 工作空间根目录（colcon build 在这里执行）
└── src/
    └── ros2_learning/                    # ROS 2 包根目录
        ├── package.xml
        ├── setup.py                      # 注册 console_scripts 入口
        ├── resource/ros2_learning
        ├── test/
        │   ├── test_circle_driver.py     # 本日 pytest 用例放这里
        │   ├── test_copyright.py
        │   ├── test_flake8.py
        │   └── test_pep257.py
        └── ros2_learning/                # Python 模块目录
            ├── __init__.py
            └── circle_driver.py          # 本日要写的节点
```

| 层级 | 路径 | 作用 |
| --- | --- | --- |
| 工作空间 | `~/ros2_learning/` | `colcon build` 在这里执行，生成 `build/`、`install/`、`log/` |
| 包根目录 | `~/ros2_learning/src/ros2_learning/` | 定义 ROS 2 包元数据、构建配置和测试目录 |
| Python 模块目录 | `~/ros2_learning/src/ros2_learning/ros2_learning/` | 存放节点模块，与 `__init__.py` 同级 |

- `setup.py` 的 `console_scripts` 写 `circle_driver = ros2_learning.circle_driver:main`，冒号前是**模块路径** `ros2_learning.circle_driver`，对应模块目录下的 `circle_driver.py`。
- 放错位置（如工作空间根目录）时，`colcon build` 不会把它打进 Python 包，`ros2 run` 也找不到。

**步骤 4：编写节点 `ros2_learning/circle_driver.py`**

10Hz 持续发布，避免海龟 1 秒无指令自动停下；已含类型标注与 `logging`：

```python
from __future__ import annotations

import rclpy
from rclpy.node import Node
from geometry_msgs.msg import Twist


class CircleDriver(Node):
    def __init__(self) -> None:
        super().__init__('circle_driver')
        self.pub = self.create_publisher(Twist, '/turtle1/cmd_vel', 10)
        self.create_timer(0.1, self.tick)
        self.get_logger().info('circle_driver started')

    def tick(self) -> None:
        msg = Twist()
        msg.linear.x = 2.0
        msg.angular.z = 1.0
        self.pub.publish(msg)


def main(args: list[str] | None = None) -> None:
    rclpy.init(args=args)
    node = CircleDriver()
    try:
        rclpy.spin(node)
    except KeyboardInterrupt:
        pass
    finally:
        node.destroy_node()
        rclpy.try_shutdown()
```

**步骤 5：在 `setup.py` 注册入口**

在 `entry_points` 的 `console_scripts` 中加入下面一行；注意**字符串引号和结尾逗号**：

```python
    entry_points={
        'console_scripts': [
            'circle_driver = ros2_learning.circle_driver:main',
        ],
    },
```

**步骤 6：构建并运行**

```bash
cd ~/ros2_learning
source /opt/ros/jazzy/setup.bash
colcon build --symlink-install
source install/setup.bash
ros2 run ros2_learning circle_driver
```

- 圆半径 = v/ω = 2 m，周期 2π/ω ≈ 6.3 s，画布宽约 11 m，能完整闭合。
- 每开一个新终端都要先 `source install/setup.bash`，否则 `ros2 run` 可能找不到包；用 `ros2 pkg executables ros2_learning` 确认入口已注册。
- 理解三件事：`linear.x` 与 `angular.z` 的单位、为什么 10Hz、`colcon build` 后为什么要 `source install/setup.bash`。

**步骤 7：常见报错对照**

| 现象 | 根因 | 解决 |
| --- | --- | --- |
| `SyntaxError: invalid syntax. Maybe you meant '==' or ':=' instead of '='?` | `setup.py` 的 `console_scripts` 条目没加引号 | 写成 `'circle_driver = ros2_learning.circle_driver:main'`，保留结尾逗号 |
| `colcon: error: argument verb_name: invalid choice: 'bulid'` | 子命令拼错 | 改为 `colcon build --symlink-install` |
| `Package 'ros2_learning' not found` 或 `ros2 run` 找不到可执行文件 | 当前终端未 source，或入口未注册 | 执行 `source install/setup.bash`，再用 `ros2 pkg executables ros2_learning` 检查 |
| 节点文件放在 `~/ros2_learning/` 根目录 | 不在 Python 模块目录，`colcon build` 不会打包 | 移到 `~/ros2_learning/src/ros2_learning/ros2_learning/` |
| `Ctrl+C` 退出报 `failed to shutdown: rcl_shutdown already called` | 信号已触发一次 shutdown，`finally` 又调用 `rclpy.shutdown()` | 改用 `rclpy.try_shutdown()` |

**步骤 8：Python 练习（30 分钟）**

写 `test/test_circle_driver.py`，用 `monkeypatch` 替换 `node.pub.publish` 后调用一次 `node.tick()`，断言 `linear.x == 2.0` 且 `angular.z == 1.0`；`pytest -q` 本地通过后，再跑 `colcon test --packages-select ros2_learning` 看它被 colcon 收集。

**下午（1.5h）：宇树招股书速览**

- 用关键词定位，不通读：`毛利率`、`募投项目`、`大脑`、`小脑`、`自研`。
- 记三个数字（均为招股书/路演口径，2023→2025）：
  1. 人形机器人毛利率 **87.67% → 69.26% → 63.18%**（均价从 59.34 万元降到 16.64 万元，以价换量）。
  2. 四足机器人毛利率 **43.71% → 51.65% → 56.72%**（工艺降本 + 规模采购）。
  3. 募投项目总计划 42.02 亿元，其中 **20.22 亿元投向“智能机器人模型研发”**（“大脑”“小脑”），单项占比近半；招股书披露“前期研发侧重本体与小脑，2024 年起才逐步加强大脑研发”。
- 在博客草稿记一条笔记：宇树“小脑强、大脑补课”对应到个人路线——先做稳执行层（ROS 2/Nav2/MoveIt/真机），再补模型侧（LLM 桥接、LeRobot）。

**交付**：`circle_driver.py` commit；笔记 1 条。

---

### Day 3（周三 12/30）：Actions 重点突破 + GitHub 仓库筛选

**上午（3h）：Action 客户端手写**

```bash
ros2 run turtlesim turtlesim_node
ros2 action list -t                                   # /turtle1/rotate_absolute [turtlesim/action/RotateAbsolute]
ros2 interface show turtlesim/action/RotateAbsolute   # Goal: theta；Result: delta；Feedback: remaining
ros2 action send_goal /turtle1/rotate_absolute turtlesim/action/RotateAbsolute "{theta: 1.57}" --feedback
```

- 写 `ros2_learning/rotate_client.py`，重点掌握 `wait_for_server`、`send_goal_async`（带 `feedback_callback`）、`get_result_async` 三步：

```python
import math
import rclpy
from rclpy.duration import Duration
from rclpy.node import Node
from rclpy.action import ActionClient
from turtlesim.action import RotateAbsolute


class RotateClient(Node):
    def __init__(self):
        super().__init__('rotate_client')
        self.client = ActionClient(self, RotateAbsolute, '/turtle1/rotate_absolute')

    def wait_for_server(self, timeout_sec=5.0):
        deadline = self.get_clock().now() + Duration(seconds=timeout_sec)
        while not self.client.server_is_ready() and self.get_clock().now() < deadline:
            rclpy.spin_once(self, timeout_sec=0.1)
        return self.client.server_is_ready()

    def send(self, theta):
        if not self.wait_for_server():
            self.get_logger().error('action server not available')
            return False
        goal = RotateAbsolute.Goal()
        goal.theta = theta
        future = self.client.send_goal_async(goal, feedback_callback=self.on_feedback)
        rclpy.spin_until_future_complete(self, future)
        goal_handle = future.result()
        if not goal_handle.accepted:
            self.get_logger().error('goal rejected')
            return False
        result_future = goal_handle.get_result_async()
        rclpy.spin_until_future_complete(self, result_future)
        result = result_future.result().result
        self.get_logger().info(f'done, delta={result.delta:.3f} rad')
        return True

    def on_feedback(self, feedback_msg):
        self.get_logger().info(f'remaining={feedback_msg.feedback.remaining:.3f} rad')


def main(args=None):
    rclpy.init(args=args)
    node = RotateClient()
    node.send(math.pi / 2)
    node.destroy_node()
    rclpy.shutdown()
```

- 注册 `rotate_client = ros2_learning.rotate_client:main`，`colcon build --symlink-install` 后运行 `ros2 run ros2_learning rotate_client`。
- **Python 练习（30 分钟）**：给 `RotateClient` 补类型标注，把 `wait_for_server` 的超时路径写成 `pytest` 用例（`monkeypatch` `server_is_ready` 返回 `False`，断言返回 `False` 且不抛异常）；顺便把 `print` 换成 `get_logger()`，对比 `INFO`/`ERROR` 日志级别输出。
- 思考题（写进笔记）：为什么 Action 适合“下发导航目标/机械臂轨迹”，而不是 Topic 或 Service？

**下午（1.5h）：GitHub 筛选 5 个仓库 + 1 个只读认知**

只看 README 的 Architecture / Quick Start 与 `requirements`、`setup`、`package.xml`，不 clone：

| 仓库 | 看什么 | 对应周次 |
| --- | --- | --- |
| `ros2/examples` | `minimal_action`、`minimal_subscriber` 的标准写法 | W1–W2 |
| `ROBOTIS-GIT/turtlebot3_simulations` | `humble`/`jazzy` 分支、Gazebo 版本、launch 文件结构 | W3–W4 |
| `ros-navigation/navigation2` | `nav2_bringup` 参数文件、行为树 XML 位置 | W4–W5 |
| `moveit/moveit2` | 安装方式、`moveit_py` 示例入口 | W6–W7 |
| `huggingface/lerobot` | SO-101 支持、`--robot.type=so101`、数据采集 CLI | W8–W9 |
| `isaac-sim/IsaacLab`（只读） | 需要 RTX 显卡、Isaac Sim 版本对应表；现有显卡跑不了，作为认知储备 | 不实操 |

- 每个仓库记 3 项：语言（Python/C++）、ROS 2 版本要求、依赖的中间件或仿真器。
- 额外备选：`blackcoffeerobotics/bcr_arm`（W7 机械臂仿真改造底座）、`micro-ROS/micro_ros_espidf_component`（W8）。

**交付**：`rotate_client.py` commit；5 行仓库笔记。

---

### Day 4（周四 12/31）：Launch 多节点 + 综述摘要

**上午（3h）：Launch 文件**

- 新建 `launch/bringup_turtle.launch.py`：

```python
from launch import LaunchDescription
from launch_ros.actions import Node


def generate_launch_description():
    return LaunchDescription([
        Node(package='turtlesim', executable='turtlesim_node',
             name='turtlesim', output='screen'),
        Node(package='ros2_learning', executable='rotate_client',
             name='rotate_client', output='screen'),
    ])
```

- 在 `setup.py` 的 `data_files` 加入 launch 目录（并 `from glob import glob`），否则 `ros2 launch ros2_learning ...` 找不到文件：

```python
data_files=[
    ('share/ament_index/resource_index/packages', ['resource/' + package_name]),
    ('share/' + package_name, ['package.xml']),
    ('share/' + package_name + '/launch', glob('launch/*.launch.py')),
]
```

> `ros2 pkg create --build-type ament_python` 生成的 `setup.py` 默认已包含前两行，只需补 `launch` 这一行（并在文件顶部加 `from glob import glob`）；同时在 `package.xml` 中补 `<exec_depend>launch</exec_depend>` 与 `<exec_depend>launch_ros</exec_depend>`。

- `colcon build --symlink-install && source install/setup.bash && ros2 launch ros2_learning bringup_turtle.launch.py`。
- 验收：`ros2 node list` 同时出现 `/turtlesim` 与 `/rotate_client`；海龟旋转完成、客户端打印 `delta` 后退出，`turtlesim` 仍在运行（`Ctrl+C` 结束）。
- 排错提示：客户端先于 turtlesim 就绪时，`wait_for_server` 会最多等 5 秒；若报 `action server not available`，检查是否漏了 `ros2 run turtlesim turtlesim_node` 或命名空间不一致。
- `git add && git commit && git push`，commit message 写清楚改了什么（如 `feat: add rotate action client and launch file`）。

**下午（1.5h）：综述精读**

- 读 *Learning-based legged locomotion: State of the art and future perspectives*（Ha, Lee, van de Panne, Xie, Yu, Khadiv；IJRR 2025, 44(8):1396–1427；DOI `10.1177/02783649241312698`）。
- 只读摘要、引言前两段、结论，提取三点写进笔记：
  1. 模型型（optimal control）与学习型（RL/模仿学习）的分界：一个依赖动力学模型求局部最优，一个靠采样优化策略；两者互补。
  2. 当前四足运动控制的主要瓶颈：从“能走”转向复杂地形、鲁棒恢复、统一控制与任务耦合。
  3. Sim2Real 相关挑战：传感器噪声、执行器延迟与建模误差、仿真到现实的分布差异。
- 不必读正文公式；把综述当成术语地图，第 9–10 周做项目时再按需回查。

**交付**：Launch 运行录屏/截图；综述笔记 1 条；代码已 push。

---

### Day 5（周五 01/01）：TF2 入门 + 第一周复盘博客

**上午（2.5h）：TF2 静态广播与监听**

```bash
# 终端 A：发布静态 TF（Jazzy 使用 --frame-id / --child-frame-id 参数）
ros2 run tf2_ros static_transform_publisher \
  --x 0 --y 0 --z 1 --frame-id world --child-frame-id mystaticturtle
# 终端 B：查看两个坐标系之间的变换
ros2 run tf2_ros tf2_echo world mystaticturtle
# 终端 C：查看 TF 树（Jazzy 的 tf2_tools 需要 graphviz 才能转 PDF）
sudo apt install graphviz -y
ros2 run tf2_tools view_frames      # 当前目录生成 frames_*.gv
dot -Tpdf frames_*.gv -o frames.pdf # 用 graphviz 转成 PDF 查看
```

- 理解 `map → odom → base_link` 坐标链：`map` 到 `odom` 由定位/SLAM 发布，`odom` 到 `base_link` 由里程计/`robot_state_publisher` 发布；`tf2_echo` 输出的是子坐标系在父坐标系下的平移与旋转。
- 可选：按官方教程写一个最小 Python listener（`tf2_ros.Buffer` + `TransformListener` + `lookup_transform`），体会“TF 本质上是话题 `/tf`、`/tf_static`”。
- **Python 练习（30 分钟）**：把本周的 `colcon test --packages-select ros2_learning` 跑一遍，确认 `pytest` 用例与 `ament_flake8`/`ament_pep257` 一起通过；修复 lint 报出的行宽/命名问题。

**下午（2h）：发布第二篇博客（第一周复盘）**

- 标题：《第一周复盘：ROS 2 通信跑通 + 宇树招股书的三个信号》。
- 内容结构：环境验证结果（版本、截图）→ Topic/Service 练习 → Action 客户端代码片段与反馈日志 → Launch 文件结构 → 招股书三个数字 → 下周计划（URDF + Gazebo）。
- 发布后把链接贴到 r/AskRobotics 的一个相关讨论里，或仅在个人博客/仓库留档，不发“自我介绍”帖（见“不要做”清单）。

**交付**：博客链接；TF 树截图。

---

### Day 6（周六 01/02）：缓冲与补漏

**上午（3h）：处理卡点**

- 高概率卡点与排查顺序：
  1. **Action 回调不触发**：确认 `send_goal_async` 传了 `feedback_callback`，且 `rclpy.spin_until_future_complete(self, future)` 用的是同一个节点；`get_result_async()` 的返回值要取 `.result.result`。
  2. **`colcon build` 后 `ros2 run` 找不到可执行文件**：检查 `setup.py` 的 `console_scripts` 名称与 `ros2 pkg executables ros2_learning` 输出；每次新终端都要 `source install/setup.bash`。
  3. **Launch 报 `package not found`**：检查 `data_files` 是否安装了 `launch` 目录，`package.xml` 是否声明了 `launch_ros` 依赖。
  4. **Turtlesim 不动**：`ros2 topic info /turtle1/cmd_vel -v` 看发布者数量与消息类型；确认发布频率大于 1Hz。

**下午（2h）：社区一次低风险互动**

- 在 r/AskRobotics 或 ROS Discourse 找 1 个可以回答的具体问题（例如 Jazzy 下 `colcon build` 找不到包、WSL2 图形渲染、Turtlesim 消息类型），用 Day 1–3 的经验回一条；**不发“新手怎么学”类帖子**。
- IsaacLab 相关讨论只看不答（当前硬件跑不了，避免给错建议）。

**傍晚（1h）：整理提交**

- 清理调试输出、补 README（怎么运行 3 个节点）、`.gitignore` 排除 `build/ install/ log/`，写一条有意义的 commit。
- 跑一次 `colcon test --packages-select ros2_learning && colcon test-result --verbose`，确认本周新增的 `pytest` 用例与 lint 全部通过（`test_copyright.py` 仍会跳过，属预期）。
- 把本周遇到的卡点按 `docs/reference/troubleshooting-log.md` 的「现象 → 根因 → 解决 → 验证」格式补 1 条（编号接 T-00x）；先读 [学习路线](learning-roadmap.md) 4.1 节诊断清单，为 W3–W8 的真机排错做准备。

---

### Day 7（周日 01/03）：周复盘 + 第二周预习

**上午（2h）：复盘**

- 写进博客草稿或 `notes/week1-review.md`：
  - 跑通了什么：Talker/Listener、Turtlesim Topic 控制、Action 客户端、Launch 多节点、TF 静态广播、`pytest` 冒烟测试与 `colcon test`。
  - 卡住了什么：记录具体报错、排查路径、耗时。
  - 补充学习收获：招股书 3 个数字 + 综述 1 个框架 + 5 个仓库技术栈印象；Python 类型标注/`logging` 用在了哪里。
  - 下周要改的一件事（只写一条）。

**下午（2h）：第二周预习**

- 只做环境确认，不提前学 URDF：

```bash
gz sim -v 4                 # 能弹出 Gazebo 空窗口即通过（-v 4 是日志级别）
gz sim --versions           # 确认 gz-sim 8.x（Harmonic）
ros2 pkg list | grep -E "ros_gz|nav2_minimal|urdf_tutorial|xacro|joint_state_publisher_gui|ament_cmake"   # 确认关键包存在
```

- 若 Gazebo 黑屏/闪退：先 `glxinfo -B` 确认没有落到 `llvmpipe`；WSL2 下 NVIDIA 卡先看 `nvidia-smi`，再检查 Windows 显卡驱动与 `GALLIUM_DRIVER=d3d12` / `MESA_D3D12_DEFAULT_ADAPTER_NAME=NVIDIA` / `MESA_LOADER_DRIVER_OVERRIDE=d3d12`；双系统下更新 `mesa` 与内核。**不要在这个阶段折腾 Isaac Sim**（AMD 显卡与无 RT Core 的 NVIDIA 显卡均不支持）。
- 把第二周要用的包一次装好：`sudo apt install ros-jazzy-urdf-tutorial ros-jazzy-tf2-tools ros-jazzy-tf2-ros ros-jazzy-xacro ros-jazzy-joint-state-publisher-gui graphviz -y`。
- 确认 C++ 工具链就绪（W2 要写最小 `rclcpp` 发布者）：`g++ --version`、`cmake --version`、`source /opt/ros/jazzy/setup.bash && ros2 pkg prefix ament_cmake`。
- 读 [物理世界真机硬件方案](../setup/hardware-plan.md) 与 [学习路线](learning-roadmap.md) 4.1 节：按“方案 A 最小真机导航底盘”列采购清单（底盘/电机/编码器/IMU/ESP32 或 STM32/电池/雷达/急停/线材），**W2 结束前下单方案 A**；方案 B（SO-101）等 W6 左右再按方向决定，不在第一周买。采购前先确认房间/桌面空间与预算上限。

## 三、第一周“不要做”清单

- **不要通读招股书**：用关键词定位“毛利率”“募投项目”“大脑”“小脑”，1.5 小时足够；PDF 数百页，通读会吃掉两天。
- **不要按 star 数逐个打开 GitHub 仓库**：只看 README 前两屏和依赖文件，判断“第几周能用上”即可；第一周不 clone 任何具身大仓库（IsaacLab 尤其不要 clone，现有显卡跑不了）。
- **不要精读综述正文**：1 篇的摘要、引言、结论足够，其余留到第 9–10 周按需查。
- **不要在 r/robotics 发自我介绍或“新手怎么学”帖**：r/robotics 规则 4 明确把 beginner/recommendation/career 问题导向 r/AskRobotics，低 effort 帖子会被删；原帖提到的 “Weekly help thread” 也已被 r/AskRobotics 取代。想互动就在 r/AskRobotics 回答一个具体技术问题。
- **不要给 IsaacLab 的“Discord”找入口**：官方 README 没有独立 Discord，只有 GitHub Discussions 与 NVIDIA Omniverse Discord；且当前显卡跑不了 Isaac Sim，别在这上面花时间。
- **不要为了“环境完美”停工**：第一周只要 talker/listener、Turtlesim、Action、Launch、静态 TF 五件事跑通；Gazebo 留到第二周。
- **不要为 Python 语法单独停主线**：类型标注、`logging`、`pytest` 都绑在当天的节点代码里练，每天 30 分钟即可；先保证画圆、Action 客户端、Launch 跑通，再回头补测试与清理。

## 四、时间预算核对（每天 6–8 小时）

> 语言练习放在每天主线内（约 30 分钟），不另加整块时间；总时长仍控制在 6–8 小时。

| 天 | 主线（5） | 补充（3） | 博客/社区（2） | 合计 |
| --- | --- | --- | --- | --- |
| Day 1 | 环境验证 3h（含 RMW/Python 核对） | — | 博客 2h + 社区 1h | 6h |
| Day 2 | Topic/Service + 画圆 + Python 测试 3h | 招股书 1.5h | 笔记 0.5h | 5h（留 1–2h 缓冲） |
| Day 3 | Action 客户端 + Python 测试 3h | GitHub 筛选 1.5h | 笔记 0.5h | 5h（留缓冲） |
| Day 4 | Launch 3h | 综述 1.5h | 笔记/commit 0.5h | 5h |
| Day 5 | TF2 + `colcon test` 2.5h | — | 博客 2h + 发布 0.5h | 5h |
| Day 6 | 补漏 + `colcon test` 复核 3h | — | 社区 2h + 整理 1h | 6h |
| Day 7 | 预习 2h | 复盘 2h | — | 4h（休息半天） |
