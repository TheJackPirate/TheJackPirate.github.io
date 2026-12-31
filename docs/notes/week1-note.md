# 第一周思考题与笔记

> 来源：[第一周行动计划](../roadmap/week1-plan.md) 与 [第一周任务执行清单](../roadmap/week1-execution.md)。
> 文档中明确标注的“思考题”只有 Day 3 一题；为避免漏题，下面一并整理了各天的理解题、笔记题和 Day 7 周复盘问题，答案直接写在每题下方。

## Day 2：Topics / Services 与招股书

### 1. `linear.x` 与 `angular.z` 的单位分别是什么？

答：linear.x 的单位是m, angular.z 的单位是rad（弧度）

### 2. 为什么 `circle_driver` 用 10Hz 发布 `Twist`？

答：turtlesim 对 `/turtle1/cmd_vel` 有超时机制：超过约 1 秒收不到新的 `Twist` 就会自动停车。`circle_driver` 用 `create_timer(0.1, self.tick)` 每 0.1 秒发布一次（10Hz），持续刷新速度指令，既不会触发 1 秒超时，也不会像高频发布那样浪费 CPU/DDS 带宽；如果只用 `--once` 发一次，海龟约 1 秒后就会停下，画不出完整圆。

### 3. `colcon build` 后为什么要 `source install/setup.bash`？

答：`colcon build` 只是把构建产物和生成脚本写入 `build/`、`install/`，不会修改当前 shell 的环境变量。`source install/setup.bash` 在当前终端执行生成的脚本，把工作空间的 `install/ros2_learning` 加入 `AMENT_PREFIX_PATH`，把 `install/ros2_learning/lib/ros2_learning` 加入 `PATH`（`ros2 run` 找可执行文件），并把 Python 包路径加入 `PYTHONPATH`（让 `import ros2_learning` 成功）。不 source 时会报找不到包/找不到可执行文件；每个新终端都需要 source，或在 `~/.bashrc` 里自动加载。

### 4. 宇树“小脑强、大脑补课”对个人路线（先执行层、再模型侧）的启示是什么？

答：宇树的“小脑强、大脑补课”说明：运动控制和执行层已经相对成熟，但环境理解、任务规划和泛化决策等“大脑”能力仍在投入补强。对个人路线的启示是先用 ROS 2、Nav2、MoveIt 2 和真机闭环把执行层做稳，再补模型侧（LLM 桥接、LeRobot/VLA 等）；因为模型最终要依赖可靠的执行层才能落地和验证，跳过执行层直接堆模型很难在真机上定位问题。

## Day 3：Action

### 5. 为什么 Action 适合“下发导航目标/机械臂轨迹”，而不是 Topic 或 Service？

答：Topic 是发布/订阅的持续数据流，没有内置的目标接受、进度、结果和取消语义；Service 是一问一答的短请求，执行期间无法主动推送进度，长任务还容易阻塞调用方、无法取消或抢占。Action 由 Service（goal/cancel/result）和 Topic（feedback/status）组合而成，有明确的目标、周期反馈、最终结果、状态机和取消机制，适合耗时的导航目标（如 Nav2 `NavigateToPose`）和机械臂轨迹（如 `FollowJointTrajectory`）这类长任务。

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
