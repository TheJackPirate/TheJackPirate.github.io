# 第一周思考题与笔记

> 来源：[第一周行动计划](../roadmap/week1-plan.md) 与 [第一周任务执行清单](../roadmap/week1-execution.md)。
> 文档中明确标注的“思考题”只有 Day 3 一题；为避免漏题，下面一并整理了各天的理解题、笔记题和 Day 7 周复盘问题，答案直接写在每题下方。

## Day 2：Topics / Services 与招股书

### 1. `linear.x` 与 `angular.z` 的单位分别是什么？

答：`linear.x` 是线速度，单位 m/s；`angular.z` 是角速度，单位 rad/s。

### 2. 为什么 `circle_driver` 用 10Hz 发布 `Twist`？

答：turtlesim 超过约 1 秒没收到 `/turtle1/cmd_vel` 就会自动停车。`create_timer(0.1, self.tick)` 每 0.1 秒发一次（10Hz），持续刷新指令，既不会超时停车，也不会像高频发布那样浪费 CPU/DDS；用 `--once` 只发一次，海龟约 1 秒就停，画不出整圆。

### 3. `colcon build` 后为什么要 `source install/setup.bash`？

答：`colcon build` 只把产物写入 `build/`、`install/`，不会改变当前终端的环境变量。`source install/setup.bash` 才会把工作空间加入 `PATH`、`PYTHONPATH`、`AMENT_PREFIX_PATH`，让 `ros2 run` 找到包和可执行文件、Python 能 import。不 source 会报找不到包；新终端都要 source（或写进 `~/.bashrc`）。

### 4. 宇树“小脑强、大脑补课”对个人路线（先执行层、再模型侧）的启示是什么？

答：执行层（运动控制/小脑）相对成熟，但理解与规划（大脑）仍要补课。个人路线先做稳执行层（ROS 2、Nav2、MoveIt 2、真机闭环），再补模型侧（LLM 桥接、LeRobot/VLA）；执行层是模型落地和验证的基础，不能跳过。

## Day 3：Action

### 5. 为什么 Action 适合“下发导航目标/机械臂轨迹”，而不是 Topic 或 Service？

答：Topic 是持续数据流，没有目标接受、进度、结果、取消语义；Service 是一问一答，只有最终响应，执行中无进度，长任务还易阻塞调用方、无法抢占。Action 用 Service 管 goal/cancel/result、用 Topic 发 feedback/status，支持长任务的进度反馈、结果和取消，适合 Nav2 导航目标和 MoveIt 机械臂轨迹。

## Day 4：综述精读

### 6. 模型型（optimal control）与学习型（RL/模仿学习）的分界与互补是什么？

答：

### 7. 当前四足运动控制的主要瓶颈是什么？

答：

### 8. Sim2Real 相关挑战有哪些？

答：

## Day 5：TF2

### 9. 理解 `map → odom → base_link` 坐标链：`map` 到 `odom` 由谁发布？`odom` 到 `base_link` 由谁发布？`tf2_echo` 输出的是什么？

答：

## Day 7：周复盘

### 10. 这一周跑通了什么？

答：

### 11. 卡住了什么（报错、排查路径、耗时）？

答：

### 12. 补充学习收获有哪些（招股书 3 个数字、综述 1 个框架、5 个仓库技术栈、Python 类型标注/`logging` 用在哪里）？

答：

### 13. 下周要改的一件事是什么？

答：
