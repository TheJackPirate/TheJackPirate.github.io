# Day 3 Python 练习：`rotate_client` 代码与语法说明

> 来源：[第一周行动计划](../roadmap/week1-plan.md) Day 3 的 `ros2_learning/rotate_client.py` 示例。
> 用途：理解 ROS 2 Action 客户端的执行流程，并补充 [Day 2 语法说明](day2-circle-driver.md) 未覆盖的 Python 语法。

## 一、代码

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

## 二、代码作用与执行流程

`rotate_client` 是一个 **ROS 2 Action 客户端节点**，让 Turtlesim 海龟转到指定绝对角度；这里是 `math.pi / 2`，即 90°。

和 Day 2 的 `circle_driver` 不同：

- `circle_driver` 用 **Topic** 持续发布速度指令；
- `rotate_client` 用 **Action** 发送“转到 θ 角度”的目标，过程中能收到进度反馈 `remaining`，结束后拿到结果 `delta`。

执行流程：

1. 创建节点并建立 Action 客户端，连接到 `/turtle1/rotate_absolute`，Action 类型是 `turtlesim/action/RotateAbsolute`。
2. `wait_for_server()` 最多等 5 秒，确认 Action 服务端（由 `turtlesim_node` 提供）在线。
3. 创建 `Goal`，设置 `theta`。
4. 用 `send_goal_async(..., feedback_callback=self.on_feedback)` 异步发送目标。
5. 用 `rclpy.spin_until_future_complete(self, future)` 等待目标被接受，并检查 `goal_handle.accepted`。
6. 用 `get_result_async()` 等待最终结果；期间 `on_feedback` 持续打印剩余角度 `remaining`。
7. 结果返回后打印实际转动角度 `delta`；服务端不可用或目标被拒绝时打印错误并返回 `False`。

运行前需先启动 `ros2 run turtlesim turtlesim_node`。`main()` 调用 `node.send(math.pi / 2)` 后直接销毁节点，是一次性调用示例。

## 三、相比 Day 1 文档新增的语法与写法

Day 1 文档已覆盖类、继承、`self`、`super().__init__`、类型标注、`try/except/finally`、`rclpy.init(args=args)`、属性赋值、方法链式调用、默认参数、`rclpy.spin` 等。下面列出本段新增或未详细说明的内容。

### 1. `while` 循环、布尔运算符

```python
while not self.client.server_is_ready() and self.get_clock().now() < deadline:
    rclpy.spin_once(self, timeout_sec=0.1)
```

- `while <条件>:`：条件为真时循环。
- `not`：逻辑非；`and`：逻辑与，带短路——左边为 `False` 就不再计算右边。
- `<`：比较运算，结果为 `bool`。
- `server_is_ready()` 返回布尔值；`now()` 返回时间对象，可与 `deadline` 比较。
- `spin_once(self, timeout_sec=0.1)`：只处理一次回调，最多等待 0.1 秒；等待循环中靠它接收 ROS 事件。

### 2. 运算符重载：时间对象相加

```python
deadline = self.get_clock().now() + Duration(seconds=timeout_sec)
```

- `+` 在这里不是数字加法，而是 ROS 时间对象实现的运算符重载（底层是 `__add__`）。
- `Duration(seconds=...)` 用关键字参数创建时间段对象；`self.get_clock().now()` 是链式方法调用。

### 3. `if` 判断、布尔字面量和提前 `return`

```python
if not self.wait_for_server():
    self.get_logger().error('action server not available')
    return False
```

- `if not ...:` 判断方法返回值。
- `True` / `False` 是布尔字面量。
- `return False` 立即结束方法并返回 `False`；方法末尾的 `return True` 表示成功。`main()` 中只调用 `node.send(...)`，未使用返回值。

### 4. 嵌套类访问：`RotateAbsolute.Goal()`

```python
goal = RotateAbsolute.Goal()
goal.theta = theta
```

- `RotateAbsolute` 是生成的 Action 类型，内部有嵌套的 `Goal`、`Result`、`Feedback` 类。
- `RotateAbsolute.Goal()` 通过点号先取类再实例化。

### 5. 把方法对象作为回调传入（不调用）

```python
feedback_callback=self.on_feedback
```

- 传的是方法对象本身，不加括号；加括号会立即执行并把返回值传进去。
- `feedback_callback=` 用关键字参数指定回调。
- 回调签名 `def on_feedback(self, feedback_msg):`，ROS 会把 Feedback 消息作为参数传入。

Day 1 的 `self.create_timer(0.1, self.tick)` 也是同类写法，这里多了“命名关键字参数 + 回调带消息参数”的形式。

### 6. `Future` 与异步调用链

```python
future = self.client.send_goal_async(...)
rclpy.spin_until_future_complete(self, future)
goal_handle = future.result()
```

- `send_goal_async()` 返回 `Future` 对象，表示“未来才有结果”。
- `spin_until_future_complete(self, future)` 阻塞当前线程处理 ROS 回调，直到 Future 完成。
- `future.result()` 取出结果（这里是 `GoalHandle`）。
- `goal_handle.accepted` 检查目标是否被接受。
- `result_future = goal_handle.get_result_async()` 再拿一个 Future。
- `result = result_future.result().result` 是链式访问：第一个 `.result()` 调用 Future 方法取 Action 结果对象，第二个 `.result` 是该结果对象里 Action 定义的 `Result` 字段。

要点：`send_goal_async` 和 `get_result_async` 都不会立刻拿到结果，必须 `spin_until_future_complete` 处理回调后才能调用 `.result()`，否则可能拿不到或报未完成错误。

### 7. f-string 和格式说明符

```python
self.get_logger().info(f'remaining={feedback_msg.feedback.remaining:.3f} rad')
self.get_logger().info(f'done, delta={result.delta:.3f} rad')
```

- `f'...'`：格式化字符串，`{}` 内可直接写表达式或属性链。
- `feedback_msg.feedback.remaining`：多层属性访问（反馈消息 → feedback 子消息 → remaining 字段）。
- `:.3f`：格式说明符，保留 3 位小数。
- Day 1 的 `circle_driver` 没有 f-string，这里是新增语法。

### 8. 其他差异点

- 多处方法省略了返回类型标注，如 `def __init__(self):`、`def send(self, theta):`；语法上允许，Day 3 练习要求补全类型标注（`from __future__ import annotations`、`-> None`、`-> bool` 等）。
- `math.pi / 2` 用到标准库 `math` 和浮点除法 `/`。
- `main()` 中没有 Day 2 `circle_driver` 的 `try/except/finally`，直接 `node.destroy_node(); rclpy.shutdown()`；运行中按 `Ctrl+C` 时清理可能不完整，后续可改成 `try/finally` 并用 `rclpy.try_shutdown()`。
- 返回值 `False` 在 `main()` 中未被检查，只打印日志；调用失败时程序不会抛出异常。

## 四、易错点

- 忘记 `rclpy.spin_until_future_complete(self, future)` 就直接 `future.result()`：Future 还没完成，会失败或拿不到 `goal_handle`。
- `get_result_async()` 的结果要取 `.result.result`，少一层会拿错对象。
- `feedback_callback` 传 `self.on_feedback()` 是立即调用，应传 `self.on_feedback`。
- 没启动 `turtlesim_node` 时 `wait_for_server()` 会超时并打印 `action server not available`。
- 服务端拒收目标时 `goal_handle.accepted` 为 `False`，需要单独处理。

## 五、Python 练习代码（Day 3）

练习要求：给 `RotateClient` 补类型标注；把 `wait_for_server` 的超时路径写成 pytest 用例（`monkeypatch` `server_is_ready` 返回 `False`，断言返回 `False` 且不抛异常）；把 `print` 换成 `get_logger()`，对比 INFO/ERROR 日志级别输出。

### 1. 补全类型标注后的 `rotate_client.py`

```python
from __future__ import annotations

import math
from typing import Any

import rclpy
from rclpy.action import ActionClient
from rclpy.duration import Duration
from rclpy.node import Node
from turtlesim.action import RotateAbsolute


class RotateClient(Node):
    def __init__(self) -> None:
        super().__init__('rotate_client')
        self.client: ActionClient = ActionClient(
            self, RotateAbsolute, '/turtle1/rotate_absolute')

    def wait_for_server(self, timeout_sec: float = 5.0) -> bool:
        deadline = self.get_clock().now() + Duration(seconds=timeout_sec)
        while not self.client.server_is_ready() and self.get_clock().now() < deadline:
            rclpy.spin_once(self, timeout_sec=0.1)
        return self.client.server_is_ready()

    def send(self, theta: float) -> bool:
        if not self.wait_for_server():
            self.get_logger().error('action server not available')
            return False
        goal = RotateAbsolute.Goal()
        goal.theta = theta
        future = self.client.send_goal_async(
            goal, feedback_callback=self.on_feedback)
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

    def on_feedback(self, feedback_msg: Any) -> None:
        self.get_logger().info(
            f'remaining={feedback_msg.feedback.remaining:.3f} rad')


def main(args: list[str] | None = None) -> None:
    rclpy.init(args=args)
    node = RotateClient()
    try:
        node.send(math.pi / 2)
    finally:
        node.destroy_node()
        rclpy.try_shutdown()
```

说明：

- 新增 `from __future__ import annotations`、`from typing import Any`。
- `__init__` 返回 `None`；`wait_for_server` 参数 `timeout_sec: float`、返回 `bool`；`send` 参数 `theta: float`、返回 `bool`；`on_feedback` 的 `feedback_msg` 是 rclpy 包装对象，先用 `Any` 简化；`main` 参数 `list[str] | None`、返回 `None`。
- `self.client: ActionClient` 标注客户端属性；`main` 中顺手补了 `try/finally` + `rclpy.try_shutdown()`，属于可选清理改进。

### 2. 超时路径测试 `test/test_rotate_client.py`

文件路径：`~/ros2_learning/src/ros2_learning/test/test_rotate_client.py`

```python
from __future__ import annotations

import rclpy

from ros2_learning.rotate_client import RotateClient


def test_wait_for_server_timeout(monkeypatch) -> None:
    rclpy.init()
    node = RotateClient()
    try:
        monkeypatch.setattr(node.client, 'server_is_ready', lambda: False)
        assert node.wait_for_server(timeout_sec=0.05) is False
    finally:
        node.destroy_node()
        rclpy.try_shutdown()
```

说明：

- `monkeypatch.setattr(node.client, 'server_is_ready', lambda: False)`：强制认为服务端永远不在线，走超时分支。
- `timeout_sec=0.05`：测试时缩短超时，避免默认 5 秒拖慢测试。
- `assert ... is False`：验证超时返回 `False`；若方法抛异常会直接让测试失败，因此同时验证“不抛异常”。
- `rclpy.init()` / `destroy_node()` / `rclpy.try_shutdown()`：创建节点前初始化、测试结束后清理上下文。

### 3. 日志 `print` → `get_logger()` 与级别对比

原示例已使用 `get_logger()`；若自己写了 `print`，按语义替换：

```python
# 之前
print('action server not available')

# 之后
self.get_logger().error('action server not available')
```

- `self.get_logger().info(...)`：普通运行信息，带 `[INFO]` 前缀，如 `remaining`、`delta`。
- `self.get_logger().error(...)`：失败信息，带 `[ERROR]` 前缀，如服务端不可用、目标被拒绝。
- 默认日志级别为 `INFO`，INFO 与 ERROR 都会显示；把级别改为 `WARN` 或 `ERROR` 后 INFO 被过滤、ERROR 保留；`debug()` 默认不显示。
- 可用启动参数临时调整级别：

```bash
ros2 run ros2_learning rotate_client --ros-args --log-level rotate_client:=WARN
```

### 4. 运行验证

```bash
cd ~/ros2_learning
source /opt/ros/jazzy/setup.bash
colcon build --symlink-install
source install/setup.bash
pytest -q src/ros2_learning/test/test_rotate_client.py
colcon test --packages-select ros2_learning
colcon test-result --verbose
```

预期：`pytest` 1 passed；`colcon test-result` 中 `test_rotate_client` 与 `test_flake8` 均通过。
