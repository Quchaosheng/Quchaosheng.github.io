---
title: det-embodied-rt
date: 2026-12-15 20:00:00
layout: page
description: 具身端侧推理运行时：ACT 动作块时间契约、ONNX/ORT 后端、SkillRuntime 执行层与可复判的执行安全。
cover: /image/projects/det-embodied-rt.png
---

<div class="page-lead">
  <p class="section-kicker">项目说明</p>
  <p>det-embodied-rt 处理「低频策略推理」与「高频实时控制」之间的缝隙：按实际应用时刻选择动作块里的步、迟到/过期整块拒收、超时 fail-closed；并把公开 LeRobot ACT 100×14 接进 C++ ONNX Runtime 后端，用 parity、时间线、live 与闭环仿真把延时和年龄量出来。上层再加一层 SkillRuntime：CUA（浏览器/桌面）与 RUA（机器人技能）共用一套 C++20 执行协议，管排队上限、单在途、期限与过期、去重、取消确认和终态事件。</p>
</div>

<div class="project-facts">
  <div><span>目标平台</span><strong>x86_64 CPU（本机实测）· TensorRT / Orin 板端路径未实测</strong></div>
  <div><span>模型</span><strong>公开 LeRobot ACT · 100×14 · 20 ms/步 · 2 s/块 · hold=0</strong></div>
  <div><span>本机证据</span><strong>ORT parity 4.77e-7 / 7.45e-7 · P50 51.7 ms · live 98.4–99.1%</strong></div>
  <div><span>实时隔离（2026-12-29 本机 Linux）</span><strong>绑核 idle tick jitter p99 57.3 µs（未绑定 84.5 µs）· 推理核被抢占时控制 p99 55.7 µs</strong></div>
</div>

## 为什么需要时间契约

<div class="note-flow"><span>图像 + 状态<br>观测</span><i>→</i><span>推理请求<br>延迟不确定</span><i>→</i><span>动作块<br>100 步 = 2 s</span><i>→</i><span>按应用时刻选步<br>跳过陈旧步</span><i>→</i><span>1 kHz 控制环<br>超时 fail-closed</span></div>

策略一次预测一段动作（50 Hz、100 步、每步 20 ms），但请求何时返回、回放时有没有迟到、哪一步被实际应用，决定了控制环吃到的是新观测还是旧动作。项目把「应用时刻、有效区间、选步规则、拒收与保持」写成可执行契约：迟到/过期整块拒收且不返回末项，末项默认不保持；持续供给下有效动作路径零堆分配（仅统计被拦截的 C++ 分配路径），超时进入 fail-closed 并急停锁存（需显式复位）。

## 代码里有什么

<div class="note-map"><span><b>SkillRuntime</b><small>SkillRequest → SkillResult：有界排队、单在途、期限/过期、去重、取消确认、终态事件（C++20 header-only）。</small></span><span><b>时间契约</b><small>按实际应用时刻与有效区间选步；过期整块拒收；计数 expected / actual。</small></span><span><b>ACT 适配器</b><small>ACT 100×14 的归一化/反归一化、chunk 语义、20 ms/步、2 s/块。</small></span><span><b>ORT 后端</b><small>加载导出 ONNX，固定形状 image/state → actions 输出。</small></span><span><b>TRT 后端路径</b><small>板端 engine 接口与命令就绪；本机未链接、未运行。</small></span><span><b>测试与 demo</b><small>核心 38 组 / 488 CHECK + 36 NEAR；ACT adapter 64 CHECK + 9 NEAR；skill runtime 17 组 / 798 CHECK。</small></span><span><b>fixtures</b><small>公开 ACT 的双 case rgb/state/expected + manifest，SHA-256 可核对。</small></span></div>

## 先跑一次

本机无 GPU；下面的命令在 x86 CPU 上完成构建、单测、ACT parity 与时间线。

```bash
./build.sh                 # 编译 + 全部不变量测试（38 组 / 488 条 CHECK + 36 NEAR；含 ACT adapter 64 CHECK + 9 NEAR）
bash build_act.sh          # 构建 C++ ORT runner（首次联网拉 ORT C++，不入库）

./build-act-ort/det_rt_act_runner --backend ort \
  --model ../act-baseline/export/act_aloha_fp32.onnx \
  --fixtures tests/fixtures/act --case all --parity

./build-act-ort/det_rt_act_runner --backend ort \
  --model ../act-baseline/export/act_aloha_fp32.onnx \
  --fixtures tests/fixtures/act --timeline --chunks 4
```

## 当前跑过什么

- **ACT 真模型路径（x86 CPU）**：ONNX 导出 131.38 MiB / opset 17 / 固定形状；C++ ORT CPU parity max_abs 4.77e-7 / 7.45e-7（tol 1e-3，cosine 1.0）；bench 单次 P50 51.7 ms / P99 56.1 ms（多次约 47–56 / 49–61 ms）；5 s live 有效动作 98.4–99.1%。
- **实时隔离（2026-12-29，本机 Linux，8 s×5 组）**：绑核 idle tick jitter p99 57.3 µs（未绑定 84.5 µs）、p99.9 60.2 vs 146.2 µs；推理核被 `stress-ng` 抢占时 infer p50 303→581 ms，控制 p99 仍 55.7 µs；控制核被抢占 p99.9 ≈ 998 µs；五组控制线程 `malloc_guard` 均为 0 次堆分配。`--transport shm` 双槽 POSIX SHM round-trip p50 1.44→1.02 ms（mock IPC）。
- **SkillRuntime**：17 组 / 798 条 CHECK（确定性 fake backend）；核心回归 38 组 / 488 条 CHECK。
- **时间契约**：80 ms 就绪从第 4 步开始；57 ms 的块整块拒收；持续供给 10 万拍全部返回有效动作、`operator new` 计数为 0。
- **仿真闭环**：用公开 ACT + gym-aloha 跑 reference（同步对照）与 2×3 固定延迟、A/B/C 延迟顺序；reference 成功标记与原生 n=3 3/3 一致；A/B/C 完整回合顺序不改变汇总时序（负结果，样本小；实时绝对值受共享主机负载影响）。
- **来源追踪**：fixture 级记录 demo 与真实闭环日志回溯（applied / dropped / 缺链 `insufficient_evidence`）。

## 还没验证什么

- **TensorRT / Orin / 真实相机**：TRT engine 未在本机链接、未运行（仅头文件级编译检查）；无 Orin 板端延时/功耗/温频数据。
- **实时隔离范围**：没有 `SCHED_FIFO`、`isolcpus`、板端或 GPU 证据；上述是本机 x86 CPU 单次实测，控制核被抢占时 p99.9 约 1 ms。
- **真实 VLA 负载**：公开侧用的是 ACT 动作策略基线，不是 VLA；公司 VLA 结果不在此项目内公开。
- **闭环是仿真 + x86 CPU**：2×3 的实时绝对值受共享主机负载影响，不能当固定延迟基准；Workbench 2×3 联合实验未做。
- **零分配只统计被拦截的 C++ 分配路径**，不代表整个进程零分配。

**链接：** [GitHub 源码与 README](https://github.com/Quchaosheng/det-embodied-rt) · [ACT 后端与实测](https://github.com/Quchaosheng/det-embodied-rt/blob/main/docs/ACT-BACKEND.md) · [动作时间契约](https://github.com/Quchaosheng/det-embodied-rt/blob/main/docs/ACTION-CONTRACT.md) · [实时隔离与 trace 证据](https://github.com/Quchaosheng/det-embodied-rt/blob/main/docs/REALTIME-EVIDENCE.md) · [SkillRuntime 协议](https://github.com/Quchaosheng/det-embodied-rt/blob/main/docs/SKILL-PROTOCOL.md) · [项目总览](/projects/)
