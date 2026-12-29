---
title: 项目
date: 2026-07-29 16:00:00
layout: page
---

## 项目说明

这里列出七个公开项目的简短 About 文案。每个项目页都会写清主线、证据环境和未验证范围；`vcan`、Gazebo 和 QEMU 只能说明软件或仿真路径跑通，不能代替真机测试。

### det-embodied-rt

- **About：** 具身端侧推理运行时：ACT 动作块时间契约、ONNX/ORT 后端与可复判的执行安全——按实际应用时刻选步、迟到/过期整块拒收、超时 fail-closed。
- **证据：** C++ ORT CPU parity 4.77e-7 / 7.45e-7（tol 1e-3）；bench P50 51.7 ms / P99 56.1 ms（x86 CPU 示例）；80 ms 就绪→第 4 步、57 ms 块整块拒收；5 s live 有效动作 98.4–99.1%；核心回归 38 组 / 488 条 CHECK + ACT adapter 64 条 CHECK；SkillRuntime 17 组 / 798 条 CHECK（fake backend）；本机 Linux 绑核 idle tick jitter p99 57.3 µs（未绑定 84.5 µs），推理核被抢占时 infer p50 303→581 ms 而控制 p99 55.7 µs；POSIX SHM 往返 p50 1.44→1.02 ms（mock IPC）。
- **边界：** 本机无 GPU；TensorRT / Orin 板端路径仅代码与 runbook 就绪（未链接、未运行）；真实相机未测；闭环是 x86 CPU + MuJoCo 仿真；ACT 不是 VLA。
- [看项目说明](/projects/det-embodied-rt/) · [源码与文档](https://github.com/Quchaosheng/det-embodied-rt)

### Workbench Mobile Home Robot

- **About：** 证据优先的移动家务机器人运行时；受限语义动作、追加式事件库，以及能给出 `confirmed`/`refuted`/`insufficient_evidence` 三态结论的验证器；`apps/rua-console` 用 scripted provider 跑通 det SkillRuntime 与 RoboTraceOpt 的三仓联动。
- **证据：** 只读看板、离线 `scripted` fixture、SHA-256 校验的回放 artifact，50 个 golden task 与 26 个危险请求（`validate_golden_set.py` 可重算）；三仓联动 92 项 API / 产物检查；SkillRuntimeGate 并发测试 35 项；故障注入里模型自称完成也会被拦下。
- **边界：** 未验证真实电机运动、硬件急停、DDS 安全或闭环控制；MCU、CAN、Motion、BSP 停在软件边界。
- [看项目说明](/projects/workbench-mobile-home-robot/) · [源码与文档](https://github.com/Quchaosheng/workbench-mobile-home-robot)

### RoboTraceOpt

- **About：** 把一次 Agent 执行拆成 plan / validate / dispatch / execute / observe / verify 阶段，回答“时间花在哪一段”；缺阶段标 `missing` 不补零。旧的 7 跳因果 DAG 与证据门禁保留，证据不全时返回 `InsufficientEvidence`。
- **证据：** C++20 主路径 40 项断言 / 9 组；Agent 阶段 CLI 自检 13/13（格式 fixture）；无 root `/proc` 调度采集器 4/4；det `--export-trace` 真实 1 kHz 控制/推理 trace 转换 2/2（只覆盖 plan/execute/observe）。
- **边界：** 真实 LLM/工具/机器人 agent 采集、真实 eBPF/PMU（无 root EPERM）与 GPU 对时未实测；旧 Python/ROS 2 Humble 流程保留在仓库历史与 `v2-legacy` 分支。
- [看项目说明](/projects/robotraceopt/) · [源码与运行步骤](https://github.com/Quchaosheng/RoboTraceOpt)

### Embodied Agent Runtime

- **About：** 受任务契约约束的 ROS 2 运行时；规则、模型输入和视觉触发器只能申请固定工作流，不能直接发送 CAN 命令。
- **证据：** X5/Humble、UVC ArUco、双 CANable 通信和受限 Provider 集成。
- **边界：** 未验证真实电机运动、硬件急停、DDS 安全或闭环机器人控制。
- [看项目说明](/projects/embodied-agent-runtime/) · [源码与演示](https://github.com/Quchaosheng/embodied-agent-runtime)

### ros2_control vcan Motor Demo

- **About：** ROS 2 Humble 差速驱动的软件链路，把 `cmd_vel` 经 `ros2_control` 和 SocketCAN 送到双虚拟电机。
- **证据：** ACK、反馈超时、watchdog、错误注入、原始 CAN 检查和软件 safe-stop。
- **边界：** vcan/虚拟电机不模拟真实电机负载、电气 CAN、ECU HIL 或硬件急停。
- [看项目说明](/projects/ros2-control-vcan/) · [源码与演示](https://github.com/Quchaosheng/ros2-control-vcan-motor-demo)

### AprilTag Docking Demo

- **About：** Jazzy/Gazebo 中的 AprilTag 感知到停靠软件链路；自定义映射、观测门限和 Guard，复用 Nav2 `SimpleChargingDock` 完成最后接近。
- **证据：** 低置信、多 Tag、连续有效观测、位姿跳变、取消和状态诊断路径。
- **边界：** 不声明真实相机、底盘、充电接点或生产级自主停靠；不把诊断消息去重写成检测帧去重。
- [看项目说明](/projects/apriltag-docking/) · [源码与演示](https://github.com/Quchaosheng/ros2-apriltag-docking-demo)

### Quard Star RISC-V64

- **About：** 基于 rCore-Tutorial 设计的 C 语言 RISC-V64 SMP 重实现；OpenSBI domain 策略连接七个普通 hart、一个 FreeRTOS trusted hart 和 VirtIO/TAP。
- **证据：** QEMU 中的 DTS 权限声明、固件输出和双向访问异常探针共同验证预期边界。
- **边界：** 第一方工作是 domain 策略与验证；真实芯片、DMA、物理时序和性能结论仍未验证。
- [看项目说明](/projects/quard-star-riscv64/) · [源码与测试记录](https://github.com/Quchaosheng/quard-star-riscv64-net)
