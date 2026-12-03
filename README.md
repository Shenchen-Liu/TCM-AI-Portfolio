<div align="center">

<h1>🩺 中医多模态 AI 系统</h1>

<p><strong>面向医疗机构与健康管理应用的智能采集工作站和算法服务平台</strong></p>

<p>个人求职项目作品集｜主导软件产品从 0 到 1 的设计、研发与迭代</p>

<p>
  <code>Python / FastAPI</code> ·
  <code>Vue 3 / Electron</code> ·
  <code>Qwen / SGLang</code> ·
  <code>LangGraph</code> ·
  <code>OpenAvatarChat</code> ·
  <code>Docker / Linux</code>
</p>

</div>

---

## 01｜项目概况与个人职责

项目依托中医数字化科研场景，面向传统四诊信息难以标准化采集、专业算法与设备缺少统一业务入口的问题，将实验室已有的视觉算法、传感硬件与大模型交互能力整合为两条产品线：

- **ToB 智能四诊工作站**：数字人引导患者完成问诊、面舌影像、步态及脉诊采集，医助负责实时监督、设备操作、信息复核和资料归档。
- **ToC 健康管理算法服务**：将独立的面诊、舌诊、舌下及综合评估算法封装为可部署、可复用的 API，支持移动端健康管理业务。

**个人职责**：主导软件产品定义、需求分析、技术选型、系统架构、核心研发推进与真机联调验收；与算法、硬件及外部应用团队协作完成系统集成。约三个月集中开发形成双屏工作站原型，随后持续进行现场验证和性能优化。专业诊断模型与传感硬件由团队共同研发，软件实现采用 AI Coding 辅助开发。

## 02｜技术栈与系统架构

| 技术模块 | 技术栈与实现 |
| --- | --- |
| 智能问诊与流程编排 | Qwen3.5-9B、SGLang、LangGraph、JSON Schema；定向语义抽取、配置驱动问诊、条件路由及检查点 |
| 实时语音与数字人 | OpenAvatarChat、Silero VAD、Smart Turn、SenseVoice、CosyVoice、LAM；语义判停、半双工交互、播放事件同步 |
| 双屏与业务后端 | Vue 3、Electron、FastAPI、WebSocket、SSE、SQLite；患者交互、医助控制、状态同步及人工接管 |
| 多模态与设备采集 | OpenCV、V4L2、FFmpeg、Linux 串口；面舌照片、视频、脉诊原始信号及完整性校验 |
| 专业算法服务 | FastAPI、模型预加载、推理实例复用、内存图像处理；独立算法服务与 CPU/GPU 部署 |
| 工程化与数据体系 | Docker Compose、uv、Linux；统一启动与健康检查、专项测试、会话日志、Embedding 与标准化特征建模 |

```mermaid
flowchart TB
  subgraph UI["双屏工作站 · Vue / Electron"]
    PAT["患者屏 · 数字人 / 语音 / 采集引导"]
    STAFF["医助屏 · 控制 / 监视 / 审核"]
  end
  subgraph Voice["实时语音与数字人"]
    OAC["OpenAvatarChat<br/>VAD + Smart Turn → ASR → TTS / LAM"]
  end
  subgraph Core["AI 业务中枢"]
    API["FastAPI · 会话 / 设备 / 通信"]
    GRAPH["LangGraph · 问诊子图 / 采集流程"]
    QWEN["Qwen3.5-9B / SGLang<br/>定向语义理解与结构化抽取"]
    CP[("SQLite 检查点")]
  end
  subgraph Devices["多模态采集"]
    CAM["摄像头 · 面舌影像 / 步态视频"]
    PULSE["脉诊仪 · 串口 / DAT / 完整性"]
  end
  REC[("结构化会话 / 媒体 / 信号归档")]
  APP["ToC APP / 外部应用"] --> VIS["独立专业算法 API"]
  PAT <-->|"语音 / 动作"| OAC
  OAC <-->|"业务门面 / 播放回执"| API
  STAFF <-->|"HTTP / WebSocket"| API
  API -->|"只读 SSE"| PAT
  API <--> GRAPH
  GRAPH <--> QWEN
  GRAPH <--> CP
  API <--> CAM
  API <--> PULSE
  API --> REC
  REC -.-> STANDARD["标准化特征 / 医生复核 · 扩展方向"]
  STANDARD -.-> DIAG["辅助诊断 Agent · 目标架构"]
  DIAG -.-> VIS
  classDef ai fill:#e8f1ff,stroke:#2862a4,color:#183c65;
  classDef future fill:#f6f6f6,stroke:#888,stroke-dasharray:5 4,color:#555;
  class QWEN ai;
  class STANDARD,DIAG future;
```

实线为当前运行链路，虚线为后续诊断能力扩展。工作站和 ToC 算法服务独立部署，详细数据流见 [系统架构](docs/architecture.md)。

## 03｜产品功能与交付成果

### ToB 智能四诊工作站

- **数字人问诊**：自然语音交互，按七组十二字段采集主诉、基本信息、病史、用药及过敏史等信息，支持有限补问、字段校验与人工修正。
- **多模态采集**：自动引导面部、舌面、舌下拍照及视频录制；真实脉诊仪接入主流程，支持左右手确认、采集停止、原始数据保存和完整性检测。
- **双屏协作**：患者屏提供语音、字幕与阶段引导；医助屏实时监视、接管、暂停、跳过、重采、复核并保存本次记录。
- **数据管理与交付**：结构化信息、图像、视频和脉诊信号按会话归档，支持历史回看、人工标注、统一部署与专项测试。

实体原型已在合作医院场景开展试用，持续进行工作站真机联调。2026 年 12 月完成语音问诊及采集协同的阶段性升级。

<p align="center">
  <img src="assets/%E5%8C%BB%E9%99%A2%E8%AF%95%E7%94%A8.png" alt="四诊工作站合作医院试用现场" width="760" />
</p>
<p align="center"><sub>合作医院试用现场 · 双屏工作站与采集环境</sub></p>

**采集系统演示（早期版本，2× 加速）**

https://github.com/user-attachments/assets/4eb2a0f3-a9b4-4c57-9e02-ff123c23c523

### ToC 专业算法服务

将文件式算法 Demo 改造为 FastAPI 常驻推理服务，通过标准化输入输出、模型生命周期管理、内存数据流和独立容器部署，支持面诊、舌诊、舌下及综合评估等业务。现有四组服务统一使用 Docker Compose 管理，支持 CPU/GPU 部署配置。

<p align="center">
  <img src="assets/%E5%95%86%E4%B8%9AAPP.jpg" alt="移动端健康评估应用场景与报告界面示意" width="740" />
</p>
<p align="center"><sub>移动端健康管理应用场景 · 专业算法服务的下游应用</sub></p>

### 临床特征标准化与标签检索

基于《证素辨证学》和 GB/T 16751.2—2021，采用 LLM API 辅助抽取、Embedding 候选召回与语义匹配，构建“临床维度—参考状态—检索表达”三层数据模型。

| 候选观察维度 | 参考状态 | 主检索表达 | 独立扩展检索候选 |
| :---: | :---: | :---: | :---: |
| **110** | **510** | **681** | **5,209** |

以分类浏览、术语检索、原始表达映射和来源追溯为目标，服务医助结构化标注及后续诊断数据体系建设。当前已完成离线数据建模，主参考资源与扩展候选分开维护。

<details>
<summary><strong>辅助诊断 Agent 与名医数字孪生 · 后续架构</strong></summary>

以标准化四诊特征作为证据层，结合 Qwen、专业算法、知识检索及医生反馈，设计证据缺口驱动的动态追问、工具调用和候选证候分析。以下为目标方案，尚未形成自动诊断闭环。

<table>
  <tr>
    <td align="center" width="50%"><img src="assets/Agent%20%E7%B3%BB%E7%BB%9F%E5%AF%B9%E6%AF%94%E7%AB%AF%E5%88%B0%E7%AB%AF%E5%A4%A7%E6%A8%A1%E5%9E%8B.png" alt="Agent 与端到端模型技术路线比较" width="410" /></td>
    <td align="center" width="50%"><img src="assets/%E8%AF%8A%E6%96%ADAgent.png" alt="诊断 Agent 目标工作流" width="410" /></td>
  </tr>
</table>

<p align="center">
  <img src="assets/%E4%B8%AA%E6%80%A7%E5%8C%96%E6%95%B0%E5%AD%97%E5%AD%AA%E7%94%9F%E5%8C%BB%E7%94%9F.png" alt="名医数字孪生个性化方案" width="720" />
</p>

</details>

## 04｜关键工程优化

| 工程问题 | 技术方案 | 实测或交付成果 |
| --- | --- | --- |
| 语音问诊等待长、自然停顿易截断 | 语义判停、单次定向 NLU、规则路由与真实播放门控 | ASR 返回至下一问开播约 **10.70 s → 1.82 s（-83%）**；正常轮次 LLM 请求 **2 → 1** |
| 文件式算法重复加载及磁盘 I/O | 模型常驻、预加载、实例复用及内存图像传递 | 代表性业务调用约 **20 s → 3 s（-85%）** |
| 单卡推理服务缓存不足、启动失败 | 调整 SGLang 静态显存比例、混合模型缓存及请求预算 | 修复启动及真实推理失败，完成工作站单卡联合运行 |
| 设备断流、旧帧、数据完整性与异步状态 | V4L2 稳定标识、新帧校验、串口 Decoder、CRC/序号检测、会话级设备控制 | 单次双手采集 **12,000 帧 / 19.2 MB**，CRC 错误与缺号均为 0 |
| 多服务联调难、问题难复现 | 专项测试复用正式流程、生产/测试隔离、会话级跨服务日志、统一启动检查 | 支持分模块测试、完整采集验证及 ASR/NLU/播放/状态的关联排障 |

语音与视觉耗时为不同阶段的开发真机记录，语音指标不含患者说话和判停等待；脉诊指标来自单次完整采集。统计口径与技术取舍见 [工程实践案例](docs/engineering-cases.md)。

## 05｜技术详情与面试拓展

- [系统架构与数据流](docs/architecture.md) — 模块职责、问诊调用链、设备与业务状态、部署边界
- [工程实践案例](docs/engineering-cases.md) — 真实问题、解决方案、验证数据与工程取舍
- [关键技术选型](docs/design-decisions.md) — LangGraph、LLM、语音判停、推理资源、通信与部署

<sub>阶段性更新：2026-12-03。本仓库为个人求职作品集，仅展示技术架构、个人职责与脱敏成果，不包含业务源码、患者记录或内部运行日志。</sub>
