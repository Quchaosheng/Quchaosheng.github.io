---
title: RoboTraceOpt
date: 2026-07-30 15:10:00
layout: page
description: 机器人/智能体跨层性能分析与诊断：Agent 阶段时间线、7 跳因果 DAG 与证据不足门禁。
cover: /image/projects/robotraceopt.png
---

<div class="page-lead">
  <p class="section-kicker">项目说明</p>
  <p>RoboTraceOpt 把一次执行拆开，回答“时间花在哪一段”。Agent 阶段从 NDJSON 读 plan / validate / dispatch / execute / observe / verify 的阶段边界，用 run_id / step_id / action_id / observation_id 对齐，缺阶段标 <code>missing</code> 不补零；旧的 7 跳控制链、因果 DAG 与证据门禁保留，证据不全时返回 <code>InsufficientEvidence</code>，不硬给根因。</p>
</div>

<div class="project-facts">
  <div><span>当前主线</span><strong>C++20，零第三方依赖 · main 即 v3（原 v3-causal-gate）</strong></div>
  <div><span>数据接口</span><strong>Agent 阶段 NDJSON · /proc 调度采集 · 7 跳 trace</strong></div>
  <div><span>本机验证</span><strong>40 项断言 / 9 组 · CLI 自检 13/13 · /proc 4/4 · 转换 2/2</strong></div>
</div>

## 用来查什么问题

机器人或 Agent 出现超时、抖动或“慢一步”时，只看一份日志很难知道问题在规划、校验、派发、执行、观测还是验证。RoboTraceOpt 把这些阶段按统一身份关联成一条时间线；记录对不上或不够时，它会保留“暂时无法判断”，不会硬给一个根因。

<div class="note-flow"><span>Agent 阶段<br>NDJSON 边界</span><i>→</i><span>按 run/step<br>配对</span><i>→</i><span>缺阶段标 missing<br>不补零</span><i>→</i><span>阶段聚合<br>异常步 / 慢步 Top-N</span><i>→</i><span>Perfetto 导出<br>保留边界</span></div>

## 处理时会看什么

<div class="note-map"><span><b>Agent 阶段时间线</b><small>plan / validate / dispatch / execute / observe / verify，缺哪个标 missing，只对真实出现的边界算耗时。</small></span><span><b>7 跳因果 DAG</b><small>cam_sof → dma_sync → gpu_prefill → gpu_action → shm_swap → rt_wakeup → can_ack。</small></span><span><b>证据门禁</b><small>P99.99 次序统计量要求至少 29956 个独立窗口；样本不足、丢事件、跨钟源残差超限返回 InsufficientEvidence。</small></span><span><b>无 root 采集</b><small>只读 /proc schedstat/status/stat，输出每线程 NDJSON 与 Perfetto 计数器。</small></span><span><b>Perfetto 导出</b><small>切片、因果连线、计数器、瞬时事件四种。</small></span><span><b>det 真实 trace</b><small>把 det --export-trace 的 1 kHz 控制/推理事件转成 Agent 阶段输入。</small></span></div>

## 仓库里有什么

| 模块 | 当前公开内容 | 作用 |
| --- | --- | --- |
| `agent_trace.hpp` | Agent 阶段 NDJSON 解析、配对、阶段聚合、异常步/慢步 Top-N | 回答“时间花在哪一段” |
| `causal_dag.hpp` | 7 跳单帧路径、乱序重排、缺跳/倒序判 incomplete | 旧控制链关联 |
| `admission_gate.hpp` / `clock_regress.hpp` | 次序统计量门禁 + 来源标记 + 跨钟源回归 | 证据不足时拒绝下结论 |
| `trace_json.hpp` | Perfetto 兼容 JSON | 可视化导出 |
| `bpf/`、`tools/perf_collector.c` | eBPF CO-RE / PMU 采集器 | 需 root 或 CAP_BPF 的增强源 |
| `tools/linux_proc_collector.py` | 无 root /proc 调度采集 | OS 调度层证据 |
| `tools/det_trace_to_agent_events.py` | det trace → agent-events 转换 | 真实 1 kHz 控制/推理样本 |

## 先跑一次

```bash
./build.sh                                        # 编译三个二进制 + 40 项断言
./build/rtopt_cli --agent-events tests/fixtures/agent_trace.ndjson --trace /tmp/agent_trace.json
python3 tests/test_agent_trace_cli.py             # Agent 阶段 CLI 自检 13/13
python3 tests/test_linux_proc_collector.py        # 无 root /proc 采集器 4/4
python3 tests/test_det_trace_converter.py         # det trace 转换 2/2
```

输入必须显式指定：`rtopt_cli` 无参数打印 usage 并返回 64；`--synthetic` 必须显式给出。

## 现在能说明什么

- C++20 主路径零第三方依赖，40 项断言 / 9 组通过；Agent 阶段 CLI 自检 13/13（格式 fixture，含阶段聚合）。
- 无 root `/proc` 调度采集器 4/4，真实 `det_rt_demo` 2.5 s 样本产出 80 行 NDJSON 与 Perfetto 83 个事件（OS 调度证据，不是 GPU/DMA/CAN 证据）。
- det `--export-trace` 的真实 1 kHz 控制/推理 trace 转换 2/2：bound_idle 5718 条 / bound_stress_infer 5422 条，Perfetto JSON 9733 / 9431 个事件；只覆盖 plan/execute/observe，validate/dispatch/verify 全为 missing。
- 7 跳合成 profile 分支、诊断正确性矩阵 9/9 自检、CSV 缺来源判定、Perfetto 导出、用户态探针均可复跑。

## 还没验证什么

- **真实采集**：eBPF 加载与 `perf_event_open` 在本机无 root 下被 EPERM 阻塞；GPU 硬件时钟对时未实测；7 跳真实内核短链未跑通。
- **Agent 采集**：Agent 阶段目前是数据接口 + 格式 fixture + det 真实 trace 转换，不是真实 LLM/工具/机器人 agent 调用的采集器，也不做自动因果归因。
- **无 root `/proc` 采集**只证明 OS 调度层，不是 GPU/DMA/CAN 证据，也不冒充 7 跳 trace。
- 旧 Python / ROS 2 Humble 的跨层诊断流程保留在仓库历史与 `v2-legacy` 分支，不再作为主线。

**入口：** [GitHub 源码与运行说明](https://github.com/Quchaosheng/RoboTraceOpt) · [Agent 阶段时间线](https://github.com/Quchaosheng/RoboTraceOpt/blob/main/docs/AGENT-TRACE.md) · [项目总览](/projects/) · [学习路径](/paths/)
