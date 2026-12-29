---
title: 关于
date: 2026-07-14 10:00:00
layout: page
---

我是渠超胜，C++ / Linux 系统软件工程师，专注端侧 AI 推理与性能优化；也做机器人系统软件、ROS 2 任务运行时、跨层观测与 RISC-V 启动/隔离的工程实践。目前在公开 ACT 模型上做 ONNX 导出 → C++ ORT 推理运行时（时间契约、parity、timeline/live），并向上补了 CUA / RUA 共用的 SkillRuntime 执行层；把「证据不足时拒答」的门禁与动作来源追溯沉淀成可复跑材料。

这里的项目和文章按代码、测试、运行日志与验证环境说明。AI 辅助开发、仿真和虚拟总线可以帮助复现软件路径，但不自动等于个人全量原创，也不替代真机结论。

## 从哪里开始

- [项目记录](/projects/)：查看七个公开项目的主线、证据环境和当前边界（含 det-embodied-rt、RoboTraceOpt、Workbench）。
- [学习路线](/paths/)：把 Linux 内核、ROS 2、嵌入式和机器人主题串成阅读顺序。
- [文章分类](/category/)：按主题查找工程笔记。
- [站内搜索](/search/)：按命令、函数名或问题关键词检索。

## 项目主线文章

项目主线文章按证据准备情况推进，前三篇已经发布：

1. `2026-09-05`：[BehaviorTree.CPP 与固定工作流的可审查性边界](/2026/09/05/behavior-tree-cpp-auditable-workflow/)。
2. `2026-09-12`：[`ros2_control` 硬件接口的生命周期与实时性约束](/2026/09/12/ros2-control-hardware-interface-deadlines/)。
3. `2026-09-19`：[OpenSBI domain 与 PMP 的 DTS 策略和异常探针](/2026/09/19/opensbi-domain-pmp-access-probes/)。

后续按同样方式补：每篇发布前补齐可运行命令、验证环境、来源和未验证边界。站点 `_config.yml` 保持 `future: false`，未完成文章不提前进入生成站点。

## 当前方向（2026-12）

- **端侧推理运行时**：C++20 时间契约、ACT 100×14 动作块、ONNX/ORT parity、SkillRuntime 执行协议与 TensorRT 板端路径（未实测）；本机 Linux 实时隔离：绑核 idle tick jitter p99 57.3 µs，推理核被抢占时控制 p99 55.7 µs。
- **跨层证据**：RoboTraceOpt 的 Agent 阶段时间线（缺阶段标 `missing`）、7 跳因果 DAG 与证据门禁；证据不足时返回 `InsufficientEvidence`。
- **三仓联动**：Workbench `apps/rua-console` 用 scripted provider 跑通三仓，92 项 API / 产物检查，SkillRuntimeGate 并发测试 35 项。
- **上游贡献**：Linux 主线 3 项；ROS 2/机器人中间件 16 项 PR 合入（登记表见 GitHub 主页，待审与未合入分开列）。

## 内容说明

笔记日期是整理日期。引用外部文章时会保留来源，并尽量用官方文档、上游代码或可运行命令交叉检查。公众号等二手资料只作为线索，不复制原文，也不把未验证的说法写成确定结论。

文章会随实践继续修订，但已有页面的永久链接保持稳定。代码和命令仍需在目标版本、硬件与负载上复测。

GitHub：[Quchaosheng](https://github.com/Quchaosheng)

网站：[quchaosheng.github.io](https://quchaosheng.github.io/)
