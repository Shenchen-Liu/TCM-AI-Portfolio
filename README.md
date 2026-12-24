<div align="center">

# 中医多模态智能诊疗系统 · TCM Multimodal AI Platform

### 从软硬一体临床工作站到商业化算法中台的 0→1 全栈落地

<p>
  <img src="https://img.shields.io/badge/Role-核心技术负责人_%7C_AI全栈架构-111827?style=flat-square" alt="Role" />
  <img src="https://img.shields.io/badge/Delivery-3_个月_0→1_上线_v1.0.13-0F766E?style=flat-square" alt="Delivery" />
  <img src="https://img.shields.io/badge/LLM_Agent-问诊提速_83%25_(10.7s→1.82s)-2563EB?style=flat-square" alt="Agent" />
  <img src="https://img.shields.io/badge/CV_Serving-视觉推理提速_85%25_(20s→3s)-0284C7?style=flat-square" alt="Serving" />
  <img src="https://img.shields.io/badge/Impact-ToB_医院试用_%2B_ToC_商业App-7C3AED?style=flat-square" alt="Impact" />
</p>

<p>
  <code>Python · FastAPI</code> ·
  <code>Vue 3 · Electron</code> ·
  <code>Qwen3.5-9B · SGLang</code> ·
  <code>LangGraph</code> ·
  <code>OpenAvatarChat</code> ·
  <code>MediaPipe · 1,590阵元脉诊</code> ·
  <code>Docker · AppImage</code>
</p>

<p>
  <a href="#-项目全景与双端落地"><strong>项目全景</strong></a> ·
  <a href="#-临床四诊交互闭环"><strong>产品交互闭环</strong></a> ·
  <a href="#-核心战役与量化成果star"><strong>核心 STAR 成果</strong></a> ·
  <a href="#-系统架构与全栈能力矩阵"><strong>架构与能力矩阵</strong></a> ·
  <a href="#-深度技术白皮书"><strong>技术白皮书</strong></a>
</p>

<br />

<img src="assets/station.jpg" alt="双屏智能四诊工作站实拍" width="92%" />

<sub>▲ 面向真实临床环境的双屏异显智能诊疗工作站：左屏为医助控制与复核工作台，右屏集成数字孪生交互、云台视觉采集与电子脉诊仪</sub>

</div>

---

## 核心成果速览

| 业务与工程维度 | 核心量化突破 | 印证的个人核心能力 |
| :--- | :--- | :--- |
| **0→1 双端商业交付** | **3 个月**完成原型研发并迭代至 Ubuntu 桌面版 **v1.0.13**；一套底座同时支撑 **ToB 合作医院临床试用** 与 **ToC 商业健康 App** | 产品定义与路线规划、跨算法/硬件团队协同、中台化架构抽象 |
| **低延迟可控问诊 Agent** | 语音识别至下一问开播平均耗时 **10.70s → 1.82s（提速 83%）**；受控对比实验字段状态准确率 **26/33 → 33/33（100%）**，延迟压低 **3.1×** | LLM 应用架构、LangGraph 状态机编排、结构化抽取与评测闭环 |
| **算法工程化与中台复用** | 改造交付 **4 组 FastAPI 微服务、9 个业务接口**；典型舌诊推理耗时 **20s → 3s（提速 85%）**，检测与分析职责解耦 | 科研算法生产化、高吞吐模型服务架构、Docker 容器化治理 |
| **多模态软硬一体全栈** | 打通双屏客户端（WS + SSE）、实时语音数字人、云台视觉追踪与 **1,590 阵元（100Hz）** 电子脉诊算法，跨引擎验收**逐字节一致** | 全栈工程交付、实时音视频交互、传感器信号处理与医疗 UX 设计 |

---

## 01｜项目全景与双端落地

### 系统解决什么问题？
传统中医数字化研发中，面诊/舌诊算法、电子脉诊仪与临床问诊长期处于**孤岛状态**——工具分散、操作门槛高、单次接诊数据无法在同一上下文中对齐归档，难以真正进入医院诊室或走向 C 端消费市场。

### 我的角色与产品架构策略
作为项目**软件与 AI 系统核心负责人**，我主导了从需求抽象、产品交互设计、技术选型、核心代码研发到医院真机联调的全链路落地。我确立了**“核心能力中台化 + 前端多态适配”**的产品架构，让同一套视觉与智能引擎同时驱动两条业务线：

* **ToB · 智能四诊采集工作站**：面向医院临床场景的双屏软硬一体终端。患者在数字人引导下自然完成问诊、面舌拍照与双手脉诊；医助在控制屏实时监看、按需重采、复核确认并一键生成可视化电子病案。
* **ToC · 专业算法服务平台**：面向移动端健康管理产品的标准化 API 中台，对外输出面部、舌面、舌底与综合风险评估服务，已在合作团队商业健康 App 中集成应用。

<table>
  <tr>
    <td align="center" width="33.3%" valign="top">
      <img src="assets/%E5%8C%BB%E9%99%A2%E8%AF%95%E7%94%A8.png" alt="合作医院试用现场" width="100%" /><br />
      <strong>ToB · 合作医院真实试用</strong><br />
      <sub>真机部署于合作医院诊室，跑通完整临床采集与病案归档流</sub>
    </td>
    <td align="center" width="33.3%" valign="top">
      <img src="assets/%E5%95%86%E4%B8%9AAPP.jpg" alt="ToC 商业健康管理 App 集成" width="100%" /><br />
      <strong>ToC · 商业健康 App 底座复用</strong><br />
      <sub>4 组微服务、9 个标准 API 支撑移动端拍照评估与报告生成</sub>
    </td>
    <td align="center" width="33.3%" valign="top">
      <img src="assets/%E5%B7%A5%E4%BD%9C%E7%AB%99%E5%8E%9F%E5%9E%8B%E5%AE%9E%E6%8B%8D%201.jpg" alt="软硬一体双屏工作站原型" width="100%" /><br />
      <strong>软硬一体 · 桌面级交付 v1.0.13</strong><br />
      <sub>集成云台相机、阵列脉诊仪与本地大模型，AppImage 版本化发布</sub>
    </td>
  </tr>
</table>

### 实机端到端演示（2× 加速）

https://github.com/user-attachments/assets/4eb2a0f3-a9b4-4c57-9e02-ff123c23c523

<sub>▲ 真实采集环境全流程演示：涵盖数字人语音问诊、云台自动追踪拍照、脉诊采集与病案生成（备选本地文件：<a href="assets/%E9%87%87%E9%9B%86%E7%B3%BB%E7%BB%9F%E6%BC%94%E7%A4%BA2x.mp4">采集系统演示2x.mp4</a>）</sub>

---

## 02｜临床四诊交互闭环

医疗软件的核心竞争力不止于算法精度，更在于**降低临床认知负担与操作容错成本**。我将复杂的四诊设备与 AI 流程重构为 **6 步低干扰临床 SOP**，实现“患者无感配合、医助可控兜底”：

<table>
  <tr>
    <td width="33.3%" align="center" valign="top">
      <img src="assets/screens/registration.png" alt="01 接诊登记" width="100%" /><br />
      <strong>01 · 智能建档与步态采集</strong><br />
      <sub>支持初诊模板 / 复诊历史一键引用 / 匿名采集；入场自动触发步态录像</sub>
    </td>
    <td width="33.3%" align="center" valign="top">
      <img src="assets/screens/interview.png" alt="02 数字人问诊" width="100%" /><br />
      <strong>02 · 数字人结构化多轮问诊</strong><br />
      <sub>患者自然语音作答，状态机实时抽取字段并仅对遗漏项发起定向补问</sub>
    </td>
    <td width="33.3%" align="center" valign="top">
      <img src="assets/screens/guidance.png" alt="03 面舌拍照引导" width="100%" /><br />
      <strong>03 · 云台自动取景与质检</strong><br />
      <sub>MediaPipe 追踪人像与口部构图，自动完成面部、舌面、舌底三类标准拍摄</sub>
    </td>
  </tr>
  <tr>
    <td width="33.3%" align="center" valign="top">
      <img src="assets/screens/device.png" alt="04 双手阵列脉诊" width="100%" /><br />
      <strong>04 · 双手脉诊实时监看</strong><br />
      <sub>医助屏实时追踪左右手浮/中/沉三档采集进度与串口帧完整性</sub>
    </td>
    <td width="33.3%" align="center" valign="top">
      <img src="assets/screens/review.png" alt="05 审核与定点重采" width="100%" /><br />
      <strong>05 · 审核兜底与原子化重采</strong><br />
      <sub>高密度复核面板支持任意单项重拍/重测，校验通过后安全归档</sub>
    </td>
    <td width="33.3%" align="center" valign="top">
      <img src="assets/screens/case.png" alt="06 电子病案回放" width="100%" /><br />
      <strong>06 · 多模态电子病案回放</strong><br />
      <sub>聚合面舌分析、1,590 阵元空间热力图与三路同步脉搏波形，支持独立只读查阅</sub>
    </td>
  </tr>
</table>

---

## 03｜核心战役与量化成果（STAR）

### 战役一｜AI 应用架构：低延迟可控问诊 Agent 重构
> **关键词**：`LangGraph` · `Qwen3.5-9B / SGLang` · `JSON Schema` · `受控实验评测`

* **S（场景与痛点）**：早期版本采用“大模型全量抽取 + 大模型自由生成下一问”的串行链路，单轮响应耗时高达 **10.70 秒**；同时自然口语中的否定与未知表达（如“没吃药，过敏记不清”）频繁被误判为漏答，导致系统反复追问、临床体验断裂。
* **T（核心目标）**：在单卡本地部署约束下，将交互响应压进 2 秒级自然对话阈值，并实现临床字段抽取的 100% 确定性可控。
* **A（架构与行动）**：
  1. **模型与程序边界切分**：基于 `LangGraph` 构建显式状态机，让本地 `Qwen3.5-9B (SGLang)` 专注做**单次定向字段抽取**，由确定性模板与缺项规则决定下一问，单轮推理调用从 **2 次降至 1 次**。
  2. **三态语义 Schema 建模**：通过 JSON Schema 严格区分**明确否定（写入 `"无"`）**、**明确未知（写入 `null`）**与**遗漏待追问（省略键名）**，并结合 `Silero VAD + Smart Turn` 精准判断语句自然结束。
  3. **数据驱动受控实验**：在同一 `Qwen3.5-9B FP8` 实例上设计 4 组方案 × 15 典型边界样例（60 次请求）回归测试，对比准确率、Token 成本与中位延迟，理性选用“扁平结构 + 改进通用提示词”方案。
* **R（量化成果）**：
  * 端到端交互延迟（语音识别返回 → 下一问开播）由 **10.70s 降至 1.82s（提速 83%）**；
  * 边界样例字段状态判断正确率由 **26/33 提升至 33/33（100%）**，有效值正确率 **13/17 → 17/17（100%）**；
  * 相比显式状态输出方案，在同等 100% 准确率下将中位延迟从 **2,953 ms 压缩至 944 ms（快 3.1×）**，输出 Token 减少 **72%**（53 → 15）。
  * → [详阅《可控问诊 Agent 与受控实验复盘》](docs/llm-workflow.md)

---

### 战役二｜算法工程化与中台：科研脚本服务化与双端复用
> **关键词**：`FastAPI` · `Docker Compose` · `零落盘内存流转` · `读写/检测分析解耦`

* **S（场景与痛点）**：课题组原有的面诊、舌面、舌底算法均为独立科研脚本，每次调用重复加载模型权重、多次磁盘读写预处理，单次舌诊推理耗时约 **20 秒**，既阻塞现场拍照体验，也无法满足商业 App 的并发接入需求。
* **T（核心目标）**：将科研代码升级为高可用、低延迟、多业务线共享的标准化算法服务平台。
* **A（架构与行动）**：
  1. **全链路内存化与实例预热**：基于 `FastAPI` 重构为 **4 组独立微服务（9 个业务接口）**，在服务启动阶段完成模型加载与预热常驻；直接基于 HTTP 上传字节流在内存中解码并复用预处理结果，彻底消除冷启动与磁盘 I/O。
  2. **采集检测与深度分析解耦**：将视觉接口按临床时序拆分为轻量“主体检测（实时拍照毫秒级反馈）”与“深度特征分析（后台异步执行与重算）”，避免重型推理阻塞前端采集节拍。
  3. **双端复用与混合编排**：通过 `Docker Compose` 统一编排 CPU/GPU 依赖与资源隔离，工作站直连 3 组视觉服务，ToC 健康管理 App 接入全套 4 组评估接口。
* **R（量化成果）**：
  * 典型舌诊全链路推理耗时由约 **20s 压缩至 3s（提速 85%）**；
  * 一套算法中台同时支撑 **ToB 医院工作站实时质检** 与 **ToC 商业 App 评估报告**，研发与维护零割裂。
  * → [详阅《算法服务化重构与双端中台架构》](docs/model-serving.md)

---

### 战役三｜软硬一体与信号处理：自动化视觉追踪与 1,590 阵元脉诊算法
> **关键词**：`MediaPipe 云台追踪` · `53×30 柔性传感器阵列` · `频谱投票` · `跨端逐字节一致`

<table>
  <tr>
    <td align="center" width="50%" valign="top">
      <img src="assets/hardware.jpg" alt="云台摄像头与阵列脉诊仪集成" width="100%" /><br />
      <sub>多模态采集硬件集成：云台视觉追踪 + 1,590 阵元电子脉诊仪</sub>
    </td>
    <td align="center" width="50%" valign="top">
      <img src="assets/pulse.png" alt="脉诊空间响应热力图与三路波形" width="100%" /><br />
      <sub>高维脉诊信号解算：空间响应场定位与浮/中/沉三档同步波形回放</sub>
    </td>
  </tr>
</table>

* **S（场景与痛点）**：电子脉诊仪包含 **53×30（1,590 个）** 传感阵元，以 **100 Hz** 采集单手 60 秒浮/中/沉三档数据；患者腕部粗细与摆放偏差会导致固定点位采样失准。同时，一台云台相机需无缝承担入场步态、问诊跟踪与面舌微距拍摄三种任务。
* **T（核心目标）**：实现无人值守级自动化视觉采集，并构建鲁棒的空间自适应脉诊定位与可视化回放核心。
* **A（架构与行动）**：
  1. **视觉与语音闭环协同**：以 `MediaPipe` 驱动云台动态切换人像/口部追踪倍率；将拍照触发精准绑定至数字人“播报结束物理回执”，并将落盘照片与实际质检帧强绑定，根治时序漂移。
  2. **四步空间自适应脉诊算法**：针对 1,590 阵元高频矩阵，设计**“频谱投票定参考周期 → 幅度/周期性/同向相关性构建空间评分场并拟合主轴 → 沿轴搜索三组互不重叠 3×5（15 阵元）最优区域 → 浮/中/沉三档共用坐标对比回放”**核心引擎。
  3. **单核双端一致性验证**：让桌面工作站与独立 CSV 分析工具共享同一套信号处理内核，执行脱离仓库环境的专项盲测验收。
* **R（量化成果）**：
  * 即使腕位偏移也能稳定提取高信噪比三部脉搏波形与空间热力图，并在弱信号场景给出分级质量诊断；
  * 专项验收中，独立分析工具与工作站输出的回放编码实现 **逐字节 100% 一致**。
  * → [详阅《多模态硬件协同与高维阵列脉诊算法》](docs/multimodal.md)

---

### 战役四｜知识底座与演进蓝图：国标临床特征体系与诊断 Agent 架构
> **关键词**：`GB/T 16751.2—2021` · `《证素辨证学》` · `Embedding 召回` · `可控诊断 Agent` · `名医数字孪生`

在扎实交付四诊采集与标准化数据闭环的基础上，我前瞻性构建了面向下一代**临床辅助辨证**的知识工程底座与多智能体架构规划：

* **临床特征标准化建模**：以《证素辨证学》与国家标准 **GB/T 16751.2—2021** 为基准，搭建“大模型术语抽取 + Embedding 同义候选召回 + 原始出处溯源”管线，沉淀 **110 个候选观察维度、510 种参考状态、681 条主检索表达、5,209 条独立扩展检索候选**，解决非结构化口语向临床证素映射的行业难题。
* **为什么坚持“可控 Agent”而非“纯端到端大模型”**：针对医疗场景对可解释性、证据链完整度与低幻觉的刚性要求，设计了基于四诊缺项动态追问、按需调度专业视觉/脉诊算法、输出可追溯候选证候的诊断 Agent 架构，并规划融合名医个体诊疗偏好的数字孪生方案。

<table>
  <tr>
    <td align="center" width="50%" valign="top">
      <img src="assets/Agent%20%E7%B3%BB%E7%BB%9F%E5%AF%B9%E6%AF%94%E7%AB%AF%E5%88%B0%E7%AB%AF%E5%A4%A7%E6%A8%A1%E5%9E%8B.png" alt="Agent 系统对比端到端大模型" width="100%" /><br />
      <sub>技术路线推演：可控多模态 Agent vs 黑盒端到端大模型</sub>
    </td>
    <td align="center" width="50%" valign="top">
      <img src="assets/%E8%AF%8A%E6%96%ADAgent.png" alt="诊断 Agent 目标工作流" width="100%" /><br />
      <sub>诊断 Agent 核心工作流：动态证据收集、算法工具调用与证候推理</sub>
    </td>
  </tr>
</table>

<p align="center">
  <img src="assets/%E4%B8%AA%E6%80%A7%E5%8C%96%E6%95%B0%E5%AD%97%E5%AD%AA%E7%94%9F%E5%8C%BB%E7%94%9F.png" alt="个性化名医数字孪生方案" width="84%" /><br />
  <sub>▲ 演进方向：基于标准化四诊特征底座的个性化名医数字孪生架构</sub>
</p>

---

## 04｜系统架构与全栈能力矩阵

### 双屏协同与中台解耦架构

整个系统以**“单次接诊会话”**作为全局唯一真相源（Single Source of Truth）：医助屏通过 WebSocket 掌控流程控制面，患者屏通过只读 SSE 同步展示与数字人引导，底层挂载本地推理引擎、硬件驱动与独立视觉中台。

```mermaid
flowchart TB
  subgraph Client["双屏异显桌面终端 · Vue 3 + Electron (AppImage v1.0.13)"]
    A["医助控制屏<br/>接诊 / 监看 / 审核 / 病案"]
    P["患者沉浸屏<br/>数字人引导 / 语音作答 / 姿态取景"]
  end

  subgraph Core["会话中枢与可控状态机 · FastAPI + LangGraph"]
    W["会话管理与设备调度中心"]
    G["LangGraph 问诊状态机<br/>SQLite 持久化检查点"]
  end

  subgraph AI["本地推理与实时交互层"]
    Q["Qwen3.5-9B (SGLang)<br/>JSON Schema 确定性抽取"]
    O["OpenAvatarChat<br/>Silero VAD · Smart Turn · SenseVoice · LAM"]
    T["云端百炼 TTS"]
  end

  subgraph Edge["多模态硬件与共享算法中台 · Docker Compose"]
    H["硬件采集层<br/>MediaPipe 云台相机 · 1,590阵元脉诊仪"]
    V["共享视觉微服务 (ToB + ToC 复用)<br/>面部 / 舌面 / 舌底 / 综合评估 · 9 APIs"]
  end

  A <-->|"控制面 · HTTP / WS"| W
  W -->|"只读展示流 · SSE"| P
  P <-->|"实时音视频与口型"| O
  O <-->|"对话事件与播报回执"| W
  O <-->|"语音合成"| T
  W <--> G
  G <--> Q
  W <-->|"指令与帧校验"| H
  W -->|"实时主体检测"| V
  W -->|"原子审核归档"| DB[("标准化采集档案")]
  DB -->|"异步分析 / 独立只读回放"| R["多模态电子病案"]
  R -->|"深度特征分析"| V

  classDef core fill:#EFF6FF,stroke:#2563EB,color:#1E3A8A
  classDef edge fill:#F0FDFA,stroke:#0F766E,color:#134E4A
  classDef result fill:#F5F3FF,stroke:#7C3AED,color:#4C1D95
  class W,G core
  class H,V edge
  class DB,R result
```

### 技术 · 产品 · 全栈三维能力映射

| 能力维度 | 核心实践与代表产出 | 技术栈与工程抓手 |
| :--- | :--- | :--- |
| **产品与业务抽象** | 从科研碎片工具重构出 **ToB 工作站 + ToC 算法中台**双产品形态；设计 6 步临床 SOP 与医助兜底机制，3 个月进入医院真机试用 | 场景拆解、双屏 UX 架构、临床容错设计、技术路线图规划 |
| **AI 应用与算法工程** | 状态机驱动低延迟问诊（10.70s→1.82s）；受控实验压测结构化抽取达 **100%**；科研视觉算法服务化提速 **85%**（20s→3s）；国标特征库构建 | `Qwen3.5-9B`、`SGLang`、`LangGraph`、`FastAPI`、Embedding、Prompt/Schema 工程 |
| **软硬一体与全栈交付** | Vue 3 / Electron 双屏协同桌面端；OpenAvatarChat 实时数字人定制；云台视觉追踪 + 1,590 阵元脉诊信号算法；单卡显存治理与 AppImage 版本化交付 | `Vue 3`、`Electron`、`WebSocket/SSE`、`MediaPipe`、`V4L2/FFmpeg`、串口协议、`Docker`、`Linux` |

---

## 05｜深度技术白皮书

> 主页聚焦全局价值与 STAR 核心成果；以下 6 篇专题文档完整记录架构权衡、实验数据与工程落地细节，供深度技术交流查阅：

| # | 深度专题 | 核心亮点与技术干货 | 推荐关注角色 |
| :-: | :--- | :--- | :--- |
| **01** | [**系统架构与双屏协同**](docs/architecture.md) | 单会话全局上下文、控制面与展示面读写分离、三层数据持久化与部署边界 | 架构师 / 技术总监 |
| **02** | [**可控问诊 Agent 与受控实验**](docs/llm-workflow.md) | 10.70s→1.82s 演进全复盘、三态 JSON Schema、60 次请求四方案量化评测 | AI 应用 / Agent 负责人 |
| **03** | [**多模态硬件与阵列脉诊算法**](docs/multimodal.md) | 云台自动追焦与语音回执同步、1,590 阵元频谱投票与空间定位、逐字节一致验证 | 软硬一体 / 算法工程师 |
| **04** | [**算法服务中台与性能优化**](docs/model-serving.md) | 20s→3s 生产化改造、检测与分析解耦、4 服务 9 接口设计及双端商业复用 | 后端 / 算法工程负责人 |
| **05** | [**核心架构决策记录（ADR）**](docs/design-decisions.md) | 6 项高杠杆技术取舍背后的工程原则 + 国标知识体系与诊断 Agent 路线图 | 高级技术面试官 / 产品总监 |
| **06** | [**高可用架构与现场工程交付**](docs/engineering-cases.md) | 原子化重采事务模型、双屏幂等恢复、单卡混合负载显存治理与 AppImage 发布体系 | 全栈 / 系统架构师 |
