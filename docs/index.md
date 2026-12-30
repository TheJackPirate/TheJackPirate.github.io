---
title: ROS 2 学习路线与第一周计划
---

# ROS 2 学习路线与第一周计划

从后端开发到 ROS 2 工程部署：10 周学习路线与第一周行动计划。

## 文档

### 概念入门

- [ROS 简介（主要特点 + ROS 1 / ROS 2 区别）](introduction/ros.md)
- [DDS 简介（主要特点 + 主流实现）](introduction/dds.md)
- [QoS 简介（DDS QoS 策略 + ROS 2 配置）](introduction/qos.md)

### 学习路线与周计划

- [学习路线（能力策略 + 10 周计划 + 环境基线）](roadmap/learning-roadmap.md)
- [第一周行动计划（2026-12-28 至 2027-01-03）](roadmap/week1-plan.md)
- [第一周任务执行清单（每日任务 + 资料准备 + 记录）](roadmap/week1-execution.md)

### Python 练习

- [Day 2 `circle_driver` 代码与语法说明](python/day2-circle-driver.md)
- [Day 3 `rotate_client` 代码与语法说明](python/day3-rotate-client.md)

### 笔记

- [第一周思考题与笔记](notes/week1-note.md)

### 环境与硬件

- [双系统与 WSL2 开发环境安装清单](setup/env-setup-checklist.md)
- [物理世界真机硬件方案与成本控制（BOM、接线、验收）](setup/hardware-plan.md)

### 速查、趋势与排错

- [ROS 2 工程问题速查（解决什么 + 差距与排查入口）](reference/ros2-problem-lookup.md)
- [2026 年机器人相关技术方向（ROS 2 / VLA / WAM / LeRobot）](reference/robot-tech-trends-2026.md)
- [困难问题与排错记录（VPN、架构选错）](reference/troubleshooting-log.md)

## 环境基线

Ubuntu 24.04 + ROS 2 Jazzy + Gazebo Harmonic；双系统优先，WSL2 备选；Isaac Sim 需要 RTX 显卡，现有显卡（AMD / GTX 16 系）不支持，本路线不涉及。
