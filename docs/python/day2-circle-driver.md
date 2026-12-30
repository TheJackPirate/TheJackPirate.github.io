# Day 2 Python 练习：`circle_driver` 代码与语法说明

> 来源：[第一周行动计划](../roadmap/week1-plan.md) Day 2 的 `ros2_learning/circle_driver.py` 示例（含文件位置与目录层级说明）。
> 用途：作为 Python 工程基线练习的参考，集中解释这个 ROS 2 节点用到的 Python 语法。

## 一、代码

```python
from __future__ import annotations

from geometry_msgs.msg import Twist
import rclpy
from rclpy.node import Node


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

## 二、语法说明

### 1. 导入与注解

- `from __future__ import annotations`：启用延迟注解求值，让类型标注以字符串形式保存，避免前向引用和联合类型在定义时求值。
- `import rclpy` / `from rclpy.node import Node`：模块导入与从模块导入指定类。
- `class CircleDriver(Node):`：类定义并继承 `Node`；Python 用缩进表示代码块，不用花括号。
- `def __init__(self) -> None:`：构造方法；`self` 是实例自身，`-> None` 是返回类型标注。
- `def main(args: list[str] | None = None) -> None:`：默认参数 `None`；`list[str]` 是 PEP 585 泛型写法，`| None` 是 PEP 604 联合类型写法（Python 3.10+，Jazzy 的 Python 3.12 支持）。类型标注只是提示，运行时不会强制检查。

### 2. 类与对象

- `super().__init__('circle_driver')`：调用父类 `Node` 的初始化方法，传入节点名。
- `self.pub = ...`：在实例上创建属性。
- `self.create_publisher(Twist, '/turtle1/cmd_vel', 10)`：调用从 `Node` 继承的方法，参数依次是消息类型、话题名、QoS 队列深度。
- `self.create_timer(0.1, self.tick)`：注册 0.1 秒定时器。注意传的是绑定方法 `self.tick`，不是 `self.tick()`；后者会立即调用并把返回值传给定时器。
- `self.get_logger().info('...')`：方法返回日志对象后再链式调用 `info()`。
- `def tick(self) -> None:`：实例方法；定时器回调不需要额外参数。
- `msg = Twist()`：实例化消息对象。
- `msg.linear.x = 2.0`：多层属性赋值，`Twist` 消息里嵌套 `linear` / `angular` 字段。
- `self.pub.publish(msg)`：通过属性调用发布方法。

### 3. 函数调用与控制流

- `rclpy.init(args=args)`：关键字参数传参，与形参 `args` 同名。
- `node = CircleDriver()`：创建实例，`self` 自动绑定，无需显式传入。
- `try` / `except KeyboardInterrupt:` / `finally:`：
  - `KeyboardInterrupt` 是终端 `Ctrl+C` 触发的异常；
  - `pass` 是空语句占位，表示捕获后什么也不做；
  - `finally` 无论是否发生异常都会执行，用来保证清理节点并调用 `rclpy.try_shutdown()`（已 shutdown 时不会重复报错）。

### 4. 补充

- 这段只定义了 `main()`，没有 `if __name__ == '__main__':`，因为入口是在 `setup.py` 的 `console_scripts` 里注册 `ros2_learning.circle_driver:main`，由 `ros2 run` 调用。
- 代码依赖 `rclpy`、`Node`、`Twist` 的导入；`self.pub` 在 `__init__` 中创建，`tick` 中直接使用同一实例属性。
- `2.0`、`1.0` 是浮点字面量；`0.1`、`10` 分别传给定时周期和队列深度。

## 三、易错点

- `self.create_timer(0.1, self.tick)` 写成 `self.tick()` 会立刻执行一次，并把 `None` 传给定时器，运行时报错。
- 继承 `Node` 后忘了 `super().__init__('circle_driver')`，`create_publisher` 等父类方法无法工作。
- 没有 `finally` 清理时，`Ctrl+C` 退出可能留下未销毁的节点和未关闭的 `rclpy` 上下文。
- 类型标注（如 `-> None`、`list[str] | None`）不影响运行逻辑，不能代替参数校验。

## 四、Python 练习代码（Day 2）

练习要求：写 `test/test_circle_driver.py`，用 `monkeypatch` 替换 `node.pub.publish`，调用一次 `node.tick()`，断言 `linear.x == 2.0` 且 `angular.z == 1.0`。

文件路径：`~/ros2_learning/src/ros2_learning/test/test_circle_driver.py`

```python
from __future__ import annotations

from geometry_msgs.msg import Twist
import rclpy

from ros2_learning.circle_driver import CircleDriver


def test_tick_publishes_circle_command(monkeypatch) -> None:
    rclpy.init()
    node = CircleDriver()
    try:
        published: list[Twist] = []
        monkeypatch.setattr(node.pub, 'publish', published.append)
        node.tick()
        assert len(published) == 1
        assert published[0].linear.x == 2.0
        assert published[0].angular.z == 1.0
    finally:
        node.destroy_node()
        rclpy.try_shutdown()
```

说明：

- `monkeypatch.setattr(node.pub, 'publish', published.append)` 把发布方法临时替换为 `list.append`，消息只记录不真正发出；测试结束后 pytest 自动还原。
- `rclpy.init()` 是创建节点前必须调用的初始化；`finally` 中销毁节点并 `try_shutdown()`，避免残留 ROS 上下文。
- `test/` 下的文件才会被 `colcon test` 收集；`test_circle_driver.py` 放错目录无法被收集。

运行验证：

```bash
cd ~/ros2_learning
source /opt/ros/jazzy/setup.bash
colcon build --symlink-install
source install/setup.bash
pytest -q src/ros2_learning/test/test_circle_driver.py
colcon test --packages-select ros2_learning
colcon test-result --verbose
```
