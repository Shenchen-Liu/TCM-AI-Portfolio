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

中医数字化课题组的面舌分析算法与脉诊设备各自独立运行，医助难以集中核对同一次接诊的资料。项目将算法、设备与数字人交互整合为两条产品线。

- **ToB 智能四诊工作站**　数字人引导患者完成问诊、面舌拍照和双手脉诊。医助在另一块屏幕实时监看、复核资料，生成电子病案。
- **ToC 健康管理算法服务**　为移动端提供面部、舌面、舌底分析及综合评估 API。

**个人职责**　主导产品设计、技术选型、软件架构与核心研发，协同算法和硬件团队完成真机联调。约 **3 个月**完成双屏原型，随后在合作医院开展试用，并发布 Ubuntu 桌面版 **v1.0.13**。

<p align="center">
  <img src="assets/station.jpg" alt="双屏工作站实拍，左为医助操作区，右为患者屏、云台摄像头和阵列脉诊仪" width="860">
  <br><sub>工作站原型实拍　｜　左 · 医助操作区　　右 · 患者采集区</sub>
</p>

## 02｜技术栈与系统架构

两块屏幕共享同一次接诊的进度。Qwen 提取问诊字段，LangGraph 根据缺项决定补问或进入下一阶段。

```mermaid
flowchart TD
  P["患者屏"] <-->|语音交互| O["数字人 · OpenAvatarChat"]
  A["医助屏"] <-->|接诊与审核| W["会话管理 · FastAPI"]
  O <-->|回答与引导语| W
  O <-->|语音合成| T["云端百炼"]
  W <--> G["流程编排 · LangGraph"]
  G <-->|字段抽取| Q["本机 Qwen3.5-9B"]
  W <-->|设备控制| H["云台相机与脉诊仪"]
  W <-->|照片检测与分析| V["本机视觉 API"]
  W -->|审核归档| F[("采集记录")]
  F -->|按需生成| R["电子病案"]
  classDef core fill:#e8f1ff,stroke:#5482b8,color:#163b65
  classDef result fill:#e3f5ed,stroke:#429579,color:#164c3c
  class W,G core
  class F,R result
```

<details>
<summary><strong>各模块技术选型</strong></summary>

| 技术模块 | 技术栈与实现 |
| --- | --- |
| 双屏交互 | Vue 3 / Electron，医助屏通过 WebSocket 同步操作状态，患者屏通过 SSE 订阅进度 |
| 语音与数字人 | Silero VAD 检测停顿，Smart Turn 判断语义结束，SenseVoice 识别语音，LAM 同步口型 |
| 智能问诊 | SGLang 部署 Qwen3.5-9B，JSON Schema 约束抽取结果，SQLite 保存流程检查点 |
| 多模态采集 | MediaPipe 驱动云台追踪，V4L2 / FFmpeg 采集影像，串口接收脉诊数据并校验帧序号和 CRC |
| 桌面交付 | AppImage 按版本发布，支持启动自检、独立测试与版本回退 |

</details>

## 03｜产品功能与交付成果

### ToB 智能四诊工作站

初诊按预设模板采集，复诊可调取历史信息，由医助逐项确认。

<table>
  <tr>
    <td width="50%" align="center" valign="top">
      <strong>01　接诊登记</strong><br>
      <img src="assets/screens/registration.png" alt="登记入口与设备确认" width="420"><br>
      <sub>医助登记后，系统录制患者入场步态。</sub>
    </td>
    <td width="50%" align="center" valign="top">
      <strong>02　数字人问诊</strong><br>
      <img src="assets/screens/interview.png" alt="患者屏上的主诉提问与回答示例" width="420"><br>
      <sub>患者语音作答，系统提取主诉、病史并追问缺项。</sub>
    </td>
  </tr>
  <tr>
    <td width="50%" align="center" valign="top">
      <strong>03　面舌拍照</strong><br>
      <img src="assets/screens/guidance.png" alt="患者屏上的取景框、姿势提示与倒计时" width="420"><br>
      <sub>云台相机自动取景，依次拍摄面部、舌面和舌底。</sub>
    </td>
    <td width="50%" align="center" valign="top">
      <strong>04　双手脉诊</strong><br>
      <img src="assets/screens/device.png" alt="医助屏显示左手采集进度和右手待采状态" width="420"><br>
      <sub>患者依次放入左右手，医助确认并监看采集进度。</sub>
    </td>
  </tr>
  <tr>
    <td width="50%" align="center" valign="top">
      <strong>05　审核归档</strong><br>
      <img src="assets/screens/review.png" alt="按项目重采与审核确认" width="420"><br>
      <sub>医助核对缺项，可单独重拍或重测，确认后归档。</sub>
    </td>
    <td width="50%" align="center" valign="top">
      <strong>06　电子病案</strong><br>
      <img src="assets/screens/case.png" alt="电子病案中同一时刻的阵列热力图与三路波形" width="420"><br>
      <sub>医助从采集记录生成病案，回看影像与脉搏波形。</sub>
    </td>
  </tr>
</table>

<details>
<summary><strong>合作医院试用现场与早期原型演示</strong></summary>

<p align="center">
  <img src="assets/%E5%8C%BB%E9%99%A2%E8%AF%95%E7%94%A8.png" alt="四诊工作站合作医院试用现场" width="760" />
</p>
<p align="center"><sub>合作医院试用现场 · 双屏工作站与采集环境</sub></p>

**采集系统演示（早期版本，2× 加速）**

https://github.com/user-attachments/assets/4eb2a0f3-a9b4-4c57-9e02-ff123c23c523

</details>

### ToC 专业算法服务

将独立算法脚本改造为 **4 组 FastAPI 服务、9 个业务接口**，通过 Docker Compose 统一部署。移动端按需调用健康评估接口，工作站复用其中 3 组视觉服务完成拍照检测和病案分析。

<p align="center">
  <img src="assets/%E5%95%86%E4%B8%9AAPP.jpg" alt="移动端健康评估应用场景与报告界面示意" width="580" />
</p>
<p align="center"><sub>合作团队开发的健康管理 App 与评估报告</sub></p>

<details>
<summary><strong>临床特征标准化与标签检索 · 前期离线建模</strong></summary>

基于《证素辨证学》和 GB/T 16751.2—2021，使用大模型辅助抽取术语，通过 Embedding 召回同义候选，保留原始表达和出处。

| 候选观察维度 | 参考状态 | 主检索表达 | 独立扩展检索候选 |
| :---: | :---: | :---: | :---: |
| **110** | **510** | **681** | **5,209** |

</details>

<details>
<summary><strong>辅助诊断 Agent 与名医数字孪生 · 后续架构</strong></summary>

以标准化四诊特征为基础，结合医生关注的证据与当前缺项，设计动态追问、专业算法调用和候选证候分析流程。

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
| 问诊等待时间长 | 模型定向抽取，程序按缺项选题，单轮调用 **2 → 1 次** | 识别返回至下一问开播平均 **10.70 → 1.82 秒** |
| “没有”“记不清”被当作漏答 | 优化抽取提示词，用 JSON Schema 约束字段输出 | 15 个样例中，字段状态判断正确数 **26/33 → 33/33** |
| 腕位变化，采样点偏移 | 从 1,590 个阵元中按周期性与空间相关性筛选三个区域 | 浮、中、沉三档共用取样位置，可对照回放 |
| 重复加载模型与磁盘读写 | 预热并复用模型实例，在内存中传递图像 | 典型舌诊任务约 **20 → 3 秒** |

<details>
<summary><strong>问诊实测与追问示例</strong></summary>

问及用药和过敏史时，患者回答“没吃药，过敏记不清”，系统分别记录为“无”和“未知”，继续下一组。若只回答“没吃药”，则只补问过敏史。

| 真机记录 | 识别返回至下一问开播的平均耗时 |
| --- | ---: |
| 11 月 23 日 · 串行抽取与生成 | 约 10.70 秒 |
| 11 月 30 日 · 19 轮 | 2.25 秒 |
| 12 月 3 日 · 6 轮 | 1.82 秒 |

12 月 18 日在同一 Qwen3.5-9B FP8 实例上对比四种方案。改进提示词与显式输出状态均判对 33 个字段状态，前者请求耗时中位数为 944 毫秒，后者为 2,953 毫秒，最终采用改进提示词方案。

</details>
