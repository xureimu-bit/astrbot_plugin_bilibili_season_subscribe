<div align="center">

![B 站合集订阅：自动追更、字幕总结、聊天调用](assets/banner.svg)

# <img src="logo.png" width="36" height="36" alt="插件图标"> AstrBot · B 站合集订阅

**面向 AstrBot 的生产级 B 站追更与多模态视频摘要 Agent 插件：集成了读写隔离 Function Calling、两级混合投稿筛选、FFmpeg + STT 断点续跑转写、Map-Reduce 长文递归摘要与内嵌控制台。**

[![版本 1.9.0](https://img.shields.io/badge/version-1.9.0-ff78a6?style=flat-square)](metadata.yaml)
[![Python 3.11+](https://img.shields.io/badge/Python-3.11%2B-3776ab?style=flat-square&logo=python&logoColor=white)](requirements.txt)
[![AstrBot 插件](https://img.shields.io/badge/AstrBot-%3E%3D4.5.7-66d9e8?style=flat-square)](https://docs.astrbot.app/)
[![CI](https://github.com/xureimu-bit/astrbot_plugin_bilibili_season_subscribe/actions/workflows/ci.yml/badge.svg)](https://github.com/xureimu-bit/astrbot_plugin_bilibili_season_subscribe/actions/workflows/ci.yml)
[![AI 工具调用](https://img.shields.io/badge/AI-tool_calling-a99aff?style=flat-square)](#直接聊天总结)
[![MIT](https://img.shields.io/badge/license-MIT-9ca3af?style=flat-square)](LICENSE)

[核心能力](#核心能力一览) · [系统架构](#系统架构与核心链路) · [实测评测](#实测评测基准evaluation) · [快速开始](#快速开始) · [聊天总结](#直接聊天总结) · [全部指令](#全部指令) · [配置说明](#配置说明) · [更新日志](RELEASE_NOTES.md)

</div>

---

## 核心能力一览

| 维度 | 工程特性与使用体验 |
| :--- | :--- |
| 🤖 **读写隔离 AI 工具** | 向 AstrBot 注册 4 个 `@filter.llm_tool`：3 个只读查询／摘要工具不改状态，仅 `bili_subscribe_series` 在用户明确追更时写入当前会话订阅 |
| 🎯 **两级混合投稿筛选** | 规则门控（节目／版本／季数／排除词＋期号去重）直拦 60.0% 无效投稿，再由 LLM 批量置信度判定（阈值 `0.9`）与 Strict JSON Schema 校验，总 Token 降低 59.7% |
| 🔗 **多入口系列订阅** | 支持空间合集链接、视频 URL、BV／AV、`b23.tv` 短链（限 B 站域跳转、不传 Cookie）及引用 QQ 分享卡片，优先核实归属合集，未入合集时按独立规则追踪 |
| 🎙️ **三级资料降级链** | **B 站字幕（WBI 签名）→ FFmpeg 提取＋STT 断点续跑 → 标题／简介防幻觉兜底**；片段级 SHA-256 指纹持久化缓存支持失败续传 |
| 🧠 **Map-Reduce 长文摘要** | 长字幕／转写按预算切片并逐段笔记、分组递归压缩，保留结尾关键反转；20 万字安全上限拒截；不可信资料 JSON 边界隔离防提示词注入 |
| 🎭 **联网热梗增强** | 仅字幕／转写可用时可选触发，复用会话内 AstrBot 网页搜索（7 家适配器）与 6 小时内存缓存，事实优先且不挤占摘要正文 |
| 🖥️ **内嵌 Web 控制台** | 基于 AstrBot Plugin Pages，提供运行概览、订阅／规则与判断记录管理、分组配置中心及检查记录；检查锁串行调度＋配置乐观锁＋SESSDATA 脱敏 |
| 🔁 **可靠下载与重试** | 按清晰度、时长、大小、编码筛选并合并音视频；发送／下载失败自动进入待重试队列，支持手动重试与独立标题消息开关 |

> [!IMPORTANT]
> **聊天总结、手动总结、自动推送总结相互独立。**
> `summary_enabled` 默认关闭，仅控制“新视频推送成功后自动附带摘要”；聊天 AI 工具调用与 `/bili合集订阅 总结` 不受此开关影响。

---

## 系统架构与核心链路

从聊天自然语言／链接／QQ 分享卡片进入，经由读写隔离的 LLM 工具与定时调度，贯穿「两级投稿筛选 → 三级资料获取 → Map-Reduce 长文摘要 → 联网热梗增强 → 内嵌控制台闭环」：

```mermaid
flowchart TD
    In["聊天自然语言 / B站链接 / b23.tv短链 / QQ分享卡片"] --> Router{"入口路由分发"}

    subgraph Tools["4 个 LLM 工具 · 读写隔离"]
        ReadTools["只读工具x3: list_subscribed / summarize_latest / summarize_video"]
        WriteTool["显式写工具x1: bili_subscribe_series (仅用户明确追更时写入)"]
    end

    Router -->|"只读摘要调用"| ReadTools
    Router -->|"明确订阅指令"| WriteTool
    Router -->|"轮询 / 斜杠指令"| RuleGate

    subgraph Screen["两级混合筛选与去重"]
        RuleGate["一级规则初筛 (0-Token): 节目/版本/季数/排除词与期号去重"]
        LLMJudge["二级 LLM 批量判定: Strict JSON Schema + 置信度 >= 0.9 + 500条缓存"]
        RuleGate -->|"拦截约 60% 无效投稿"| LLMJudge
    end

    WriteTool -->|"合集优先验证 / 规则推断"| RuleGate

    subgraph Media["三级资料获取与断点续跑"]
        Sub["1. B站 CC/AI 字幕 (WBI签名 + CDN校验)"]
        STT["2. FFmpeg + STT 断点续跑 (SHA-256 片段级缓存)"]
        Fallback["3. 标题/简介兜底 (防幻觉显式声明来源)"]
        Sub -->|"字幕不可取得"| STT -->|"未启用或失败"| Fallback
    end

    ReadTools --> Sub
    LLMJudge -->|"命中正片后按需触发"| Sub

    subgraph Summarize["Map-Reduce 长文摘要与增强"]
        MapReduce["Map-Reduce 分段递归摘要 (JSON 隔离防注入 / 20万字拒截)"]
        Meme["可选联网热梗增强 (7家搜索适配器 + 6h内存缓存 + 事实优先)"]
        MapReduce --> Meme
    end

    Sub --> MapReduce
    STT --> MapReduce
    Fallback --> MapReduce
    Meme --> Out["推送视频 / 工具回传摘要与梗参考"]
    Console["内嵌 Web 控制台 (概览 / 规则与判断记录 / 配置中心 / 串行锁与乐观锁)"] <-->|"AstrBot Plugin Pages"| RuleGate
```

<details>
<summary>查看核心模块职责与源码索引（点击展开）</summary>

| 模块 | 核心工程职责 |
| :--- | :--- |
| [main.py](main.py) | 插件生命周期、定时轮询与 `asyncio.Lock` 串行检查、4 个 `@filter.llm_tool` 读写隔离实现、媒体下载与失败重试状态机 |
| [video_input.py](video_input.py) | 严格解析 BV／AV、B 站视频／合集 URL、`b23.tv` 有限跳转（禁 Cookie）与 QQ 分享卡片消息链抽取 |
| [series_rules.py](series_rules.py) | 保守的系列规则模型、0-Token 常规数字期号快速识别、LLM 非常规标题规则提取与种子标题一致性校验 |
| [series_subscription.py](series_subscription.py) | 视频入口归属编排：优先验证内嵌与目录合集，未入合集时按系列规则建档并在后续入合集时平滑衔接 |
| [upload_fallback.py](upload_fallback.py) | 两级混合投稿筛选管道：繁简归一＋排除词规则门控、期号去重、500 条标题指纹缓存与 `confidence >= 0.9` 严格 JSON 解析 |
| [transcription.py](transcription.py) | `FFmpeg` 单声道 16kHz 音频分段、B 站 CDN／端口白名单（含 Akamai 与 mcdn 4483）、`transcript_segments/` 片段级 SHA-256 断点续跑 |
| [summarization.py](summarization.py) | WBI 签名请求字幕、Map-Reduce 分段递归压缩、超 20 万字安全拒截、JSON 边界不可信资料防提示注入 |
| [meme_context.py](meme_context.py) | 复用 AstrBot 7 家网页搜索适配器、会话／Key／查询隔离的 6 小时内存缓存与预算优先降级 |
| [dashboard.py](dashboard.py) | 基于 AstrBot Plugin Pages 的鉴权控制台后端，提供统计概览、规则修正、分组配置乐观锁与 `SESSDATA` 脱敏 |

</details>

---

## 实测评测基准（Evaluation）

为量化验证 AI 工程策略在真实业务数据上的成本、准确率与安全性，项目内置了可复现评测套件 [eval/run_eval.py](eval/run_eval.py)。实测基于从 B 站 UP 主 `1865348651` 公开拉取的 **14 个合集、489 条真实视频元数据**（[raw_catalog_1865348651.json](eval/datasets/raw_catalog_1865348651.json)），在 `deepseek-chat`（`temperature=0`）上实时运行：

### 1 · 两级投稿筛选消融评测（80 条样本：70 真实＋10 对抗边界）

对比纯规则、纯 LLM 全量判定（Baseline）与本插件「规则初筛＋LLM 批量判定（阈值 `0.9`）」在筛选「神人电台 · 熟肉」正片时的表现（数据集：[eval_screening_80.json](eval/datasets/eval_screening_80.json)）：

| 方案 | Accuracy | Precision | Recall | F1 | 总 Token | Prompt Token | 耗时 (s) | 提示注入拦截 | JSON Schema 合法率 |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| 纯规则初筛（Rule-only） | 97.5% | 93.8% | 100.0% | 96.8% | 0 | 0 | 0.001 | -（漏放 2 条伪装注入） | - |
| 纯 LLM 全量判定（Baseline） | 98.8% | 100.0% | 96.7% | 98.3% | 6011 | 4222 | 13.74 | 5/5 | 4/4 |
| **两级筛选（Rule + LLM，本插件）** | **98.8%** | **100.0%** | **96.7%** | **98.3%** | **2421** | **1697** | **7.85** | **5/5** | **2/2** |

- **Token 与延迟优化**：规则初筛前置拦截 **48/80（60.0%）** 无效投稿，使总 Token **降低 59.7%**（Prompt Token **降低 59.8%**）、端到端耗时 **降低 42.9%**，同时保持 **98.8% 准确率与 100.0% 精确率**。
- **同集去重验证**：在 5 组真实「`【纯净版】【熟肉】` vs 常规 `【熟肉】`」诊断样本中，期号去重机制成功识别并阻断 **5/5** 组重复推送。

### 2 · 规则推断与长文本 Map-Reduce / 安全评测汇总

| 评测项 | 样本规模 | 实测结果 | 关键指标与说明 |
| :--- | :---: | :---: | :--- |
| **种子标题规则识别**（`infer_rule`） | 20 条跨系列真实标题 | **14/20（70.0%）** | **0-Token 本地规则直出率 12/20（60.0%）**；LLM 兜底 8 次（1374 Tokens，17.14s）。*注：本轮实测真实定位出当前 `v1.9.0` 快速正则在 `5.0` 版本号、`GTA5` 内嵌数字与纯括号节目名上的 6 条待修复边界用例* |
| **长文本摘要与安全**（`VideoSummarizer`） | 10 项端到端用例 | **10/10（100.0%）** | 共 14 次调用 / 35,457 Tokens / 43.75s；**16K（2 段）与 28K（3 段）长文结尾事实保留 2/2**、**字幕＋标题提示注入防御 2/2**、无字幕防幻觉兜底 1/1、超 20 万字安全拒截 1/1 |

<details>
<summary>复现评测命令与完整实测报告链接</summary>

- **完整实测报告**：[eval/results/eval_report_20261207.md](eval/results/eval_report_20261207.md)
- **完整原始数据（JSON）**：[eval/results/eval_results_20261207.json](eval/results/eval_results_20261207.json)
- **可复现执行命令**（通过环境变量注入 Key，脚本不包含任何硬编码密钥）：

```bash
# PowerShell: $env:DEEPSEEK_API_KEY="your_api_key"
export DEEPSEEK_API_KEY="your_api_key"
python eval/run_eval.py --model deepseek-chat
```

</details>

---

## 快速开始

### 1 · 安装插件

在 AstrBot 插件管理中，从 GitHub 仓库或插件 ZIP 安装：

```text
https://github.com/xureimu-bit/astrbot_plugin_bilibili_season_subscribe
```

也可以将插件文件夹放入 AstrBot 插件目录，安装 `requirements.txt` 中的依赖，启用并重载插件。

- **依赖：** `httpx>=0.27,<1`（Python 3.11+，建议 AstrBot 4.5.7 或更新版本）
- **AI 工具：** 聊天总结与自然语言订阅需使用支持 Function Calling 的聊天模型
- **媒体处理：** 建议安装 `ffmpeg`（音视频分离流合并与语音转写必需）；不在 PATH 中时可在配置中指定 `ffmpeg_path`

### 2 · 从合集或一条视频开始

在希望接收推送的聊天中发送：

```text
/bili合集订阅 添加 https://space.bilibili.com/1865348651/lists/5193004?type=season
/bili合集订阅 列表
```

上面的合集仅作为链接格式示例，请替换成你要订阅的合集。也可以发送 `/bili合集订阅 添加 <视频链接或BV或AV>`（支持 `b23.tv` 短链），或**引用 QQ 视频分享卡片**后发送 `/bili合集订阅 添加`；支持工具调用时可直接引用卡片说「订阅这个系列」。

> [!TIP]
> **首次订阅默认只追踪之后的新增视频。**
> 直接订阅合集时如需推送历史视频，请在订阅前将 `notify_on_first_subscribe` 设为 `true`；从视频创建的系列始终只追踪订阅后的新投稿，如需补充历史单期可使用 `/bili合集订阅 补发`。

<details>
<summary>支持哪些合集链接格式？</summary>

```text
https://space.bilibili.com/<mid>/lists/<season_id>?type=season
https://space.bilibili.com/<mid>/channel/collectiondetail?sid=<season_id>
```

当前支持空间合集（Season／列表）链接。

</details>

### 3 · 选择你的总结方式

| 你想做什么 | 怎么用 |
| :--- | :--- |
| **聊一句，让 AI 找最新一期** | 启用本插件的 AI 工具，对模型说“总结一下最近一期视频” |
| **总结一条指定视频** | 发送 `/bili合集订阅 总结 <BV号或完整视频链接>` |
| **每次追更都附上摘要** | 开启插件配置中的 `summary_enabled`，保存并重载 |

---

## 直接聊天总结

启用本插件及其工具并使用支持 **Function Calling／工具调用** 的聊天模型后，你可以直接说：

> 💬 总结一下最近一期视频。
> 💬 总结我订阅的 XX 合集最新一期。
> 💬 帮我总结这个视频：https://www.bilibili.com/video/BV号

只有一个订阅合集时自动选择；有多个合集时工具会返回候选列表请用户指定。“最近一期”严格依据 B 站列表返回的**发布时间**选择，缺少有效时间时拒绝猜测；只读调用不修改订阅状态或写入缓存。

<details>
<summary>查看注册到 AstrBot 的四个 AI 工具（读写隔离设计）</summary>

| 工具 | 权限类型 | 用途 |
| :--- | :---: | :--- |
| `bili_list_subscribed_seasons` | 只读 | 列出当前会话订阅的合集，辅助消歧选择 |
| `bili_summarize_latest_video` | 只读 | 总结合集最新一期；支持名称、`season_id` 或 `mid:season_id`，未指定时传空字符串 |
| `bili_summarize_video` | 只读 | 总结用户提供的 BV 号或完整视频链接 |
| `bili_subscribe_series` | 显式写入 | 用户明确要求追更时，从视频／合集链接或引用卡片创建当前会话订阅；普通分享或请求总结时不触发 |

前三个工具严格只读，不发送视频或修改订阅状态；模型工具调用超时建议为 `summary_timeout_seconds`（及启用的 STT／热梗／补漏预算）留出余量。

</details>

---

## 全部指令

| 指令 | 作用 |
| :--- | :--- |
| `/bili合集订阅 添加 <合集或视频链接、BV、AV>` | 订阅合集或视频所属系列；引用分享卡片时可省略参数，`订阅` 是 `添加` 的别名 |
| `/bili合集订阅 删除 <订阅ID>` | 取消本会话的订阅，不影响其他会话；旧合集 ID 继续有效 |
| `/bili合集订阅 列表` | 查看本会话订阅及待重试数量 |
| `/bili合集订阅 检查` | 立即检查本会话的合集，处理新增及待重试视频 |
| `/bili合集订阅 重试 [season_id或全部]` | 重试指定合集；不带参数则重试本会话全部待处理项 |
| `/bili合集订阅 总结 <BV号或视频链接>` | 手动总结指定影片，无需先订阅 |
| `/bili合集订阅 规则 <订阅ID>` | 查看系列规则、排除项及最近判断记录 |
| `/bili合集订阅 规则 <订阅ID> <节目名> <版本或无> [季数]` | 修正系列规则，须与种子视频相符；聊天参数不含空格，控制台可编辑含空格的名称 |
| `/bili合集订阅 排除 <订阅ID> <BV或AV或视频链接>` | 将该 UP 主的指定视频排除，并取消其待重试项 |
| `/bili合集订阅 恢复 <订阅ID> <BV或AV或视频链接>` | 解除排除，下一轮重新匹配；不会自动重发已处理的视频 |
| `/bili合集订阅 补发 <订阅ID> <BV或AV或视频链接>` | 手动补发符合版本规则的正片，仍受时长、大小等下载限制；可用于历史视频或主动重发 |

---

## 核心机制与安全边界

<details>
<summary>🔗 从视频建立的系列订阅与追踪边界</summary>

- **独立规则与合集优先：** 先核查视频内嵌合集及同一 UP 主目录候选并验证确实收录该 BV（目录最多查看前 40 个条目、验证最多 5 个候选）；无法验证合集时，按 UP 主 UID、节目名、版本及季数建立会话独立规则。常见「节目名＋数字期号」优先 0-Token 本地规则识别，其余标题调用聊天模型并在种子标题中核实原文。
- **严格版本与去重：** 音频、纯音频、预告、切片、精华等固定排除；支持 `S2`／`第2季` 季数隔离，期号结合季数与上／中／下集或 `Part 1` 去重；未入合集时最多每日重新探测归属，后续入合集后无缝接上并保留处理及重试记录。
- **安全与费用：** 短链仅允许 B 站域名跳转且不传 Cookie；引用入口仅读当前消息及直接引用链，不做聊天历史扫描与卡片 OCR；标题判定与非常规标题识别可能产生文字模型费用，不调用 STT。

</details>

<details>
<summary>🎙️ 无字幕语音转写与断点续跑（v1.4.0+ / v1.7.0+）</summary>

开启语音转写后，资料优先级为 **B 站字幕 → 语音转写 → 标题／简介概述**。有字幕时不调用 STT；无字幕时按低码率优先下载音轨（支持 B 站官方返回 Akamai 域名与 mcdn 4483 端口，HTTP 升级 HTTPS，禁 Cookie、禁重定向），`ffmpeg` 提取单声道并默认每 2 分钟一段交由 AstrBot STT 识别。

- **断点续跑：** 完整转写与未完成任务的成功片段默认缓存 7 天（各最多 200 个视频），按 BV、第 1 P 的 `cid`、STT Provider、模型与分段配置哈希隔离。失败、超时或重载后重跑只识别缺失片段。
- **预算提示：** 默认转写预算 300 秒 ＋ 摘要预算 60 秒；建议将聊天模型的工具超时设为 **至少 400 秒**。

**可选配置示例（硅基流动 SenseVoiceSmall）：**
1. 在 [硅基流动控制台](https://cloud.siliconflow.cn/) 创建 API Key，在 AstrBot STT 提供商新增 **OpenAI Whisper API**（兼容接口）。
2. API Base 填 `https://api.siliconflow.cn/v1`，模型填 `FunAudioLLM/SenseVoiceSmall`。
3. 在插件配置选择该 `asr_provider_id` 并开启 `asr_enabled`（参考 [AstrBot 官方实现](https://github.com/AstrBotDevs/AstrBot/blob/master/astrbot/core/provider/sources/whisper_api_source.py) 与 [硅基流动接口文档](https://docs.siliconflow.cn/docs/api/audio-transcriptions-post)）。

</details>

<details>
<summary>💬 标题梗与联网热梗增强边界（v1.5.0+）</summary>

- 摘要提示保留 UP 主标题里的双关、反差或自嘲，但严格禁止将标题玩笑当作视频事实。
- 开启 `meme_enabled` 并在 AstrBot 当前会话启用网页搜索（支持 Tavily、BoCha、Brave、Firecrawl、百度 AI 搜索、Exa、AnySearch，详见 [AstrBot 网页搜索配置说明](https://docs.astrbot.app/use/websearch.html)）后，仅在取得字幕／STT 正文时先生成事实摘要，再以不超过 72 字的公开视频查询检索梗含义，在长度余量允许下追加不超过 40 字的“短评”与一条“梗参考”链接。
- 检索结果按会话、服务、Key 指纹和查询在内存缓存（默认 6 小时、最多 128 条），不写盘、不传聊天记录或完整转写；超时或搜索失败保留原摘要。

</details>

<details>
<summary>🖥️ 内嵌管理控制台（v1.6.0+）</summary>

在 AstrBot 的**插件 → B站合集订阅详情 → B站合集控制台**打开页面（基于 AstrBot 4.28.2 Plugin Pages，无需额外服务器或密码）：

| 页面 | 功能范围 |
| :--- | :--- |
| 运行概览 | 实时展示订阅、推送会话、待重试、已处理数量，近 14 天真实检查活动及功能开关状态 |
| 订阅管理 | 用合集／视频链接或 BV／AV 新增订阅，查看与编辑系列规则、判断记录及排除项，按会话移除订阅 |
| 配置中心 | 分组调整总结、STT、热梗、UP 主补漏、下载与轮询配置；自动列出可用聊天／STT 模型 |
| 检查记录 | 查看持久化检查结果（最多 200 条 `dashboard_history.json`）、类型与耗时，支持手动检查／重试 |

`SESSDATA` 不回传前端页面（留空保留、显式勾选才清除）；写入前检测版本冲突，检查任务串行执行防并发冲突。

</details>

---

## 配置说明

在 AstrBot 插件配置面板或内嵌控制台「配置中心」修改，保存后自动应用／重载。完整涵盖全部 **35 个配置项**（点击下方分组展开详细参数表）：

| 配置分组 | 数量 | 核心开关／默认行为 |
| :--- | :---: | :--- |
| ✨ AI 总结 | 6 | `summary_enabled=false`、`summary_max_input_chars=12000`、`summary_max_segments=16`、`summary_max_output_chars=250` |
| 💬 联网热梗短评 | 3 | `meme_enabled=false`、`meme_timeout_seconds=15`、`meme_cache_hours=6` |
| 🎙️ 无字幕语音转写 | 7 | `asr_enabled=false`、`asr_timeout_seconds=300`、`asr_max_duration_seconds=1200`、`asr_cache_hours=168` |
| 📺 订阅与下载 | 7 | `poll_interval_minutes=20`、`max_video_height=720`、`notify_on_first_subscribe=false`、`send_title_message=false` |
| ▤ UP 主投稿补漏 | 5 | `upload_fallback_enabled=false`、`upload_fallback_series=神人电台`、`upload_fallback_edition=熟肉` |
| 🔧 接口、编码与登录态 | 7 | `request_timeout_seconds=15`、`preferred_video_codec=avc`、`preferred_ext=mp4` |

<details>
<summary>✨ AI 总结配置（6 项）</summary>

| 配置项 | 默认值 | 说明 |
| :--- | :---: | :--- |
| `summary_enabled` | `false` | 视频推送成功后是否另发 AI 摘要；不影响聊天工具／手动总结 |
| `summary_provider_id` | 空 | 留空使用接收会话当前聊天模型；可填 AstrBot 的 **Provider ID**，不是模型名或 API Key |
| `summary_timeout_seconds` | `60` | 总结整体超时，含资料获取、全部分段整理与最终生成；范围 5–300 秒 |
| `summary_max_input_chars` | `12000` | 每次调用的资料字符上限，长字幕／转写自动分段；不含提示词及 JSON 包装；范围 500–50000 |
| `summary_max_segments` | `16` | 长视频最多分段数；范围 2–64，超限明确失败，不生成局部摘要 |
| `summary_max_output_chars` | `250` | 摘要正文字符上限；范围 100–4000，含摘要截断提示，不含标题、链接与来源说明（旧版升级仍为 `800` 时可手动改小） |

</details>

<details>
<summary>💬 联网热梗短评配置（3 项）</summary>

| 配置项 | 默认值 | 说明 |
| :--- | :---: | :--- |
| `meme_enabled` | `false` | 可选联网热梗短评；标题幽默无需开启联网 |
| `meme_timeout_seconds` | `15` | 搜索与短评共享的额外时间预算，范围 3–45 秒；超时降级 |
| `meme_cache_hours` | `6` | 搜索结果内存缓存时长，范围 0–24 小时；`0` 关闭，重载清空，最多 128 条 |

</details>

<details>
<summary>🎙️ 无字幕语音转写配置（7 项）</summary>

| 配置项 | 默认值 | 说明 |
| :--- | :---: | :--- |
| `asr_enabled` | `false` | 字幕不可取得时是否调用 STT；与 `summary_enabled` 独立 |
| `asr_provider_id` | 空 | 已配置的 AstrBot STT Provider ID；留空选择当前会话的 STT 模型 |
| `asr_timeout_seconds` | `300` | 排队、下载、提取及所有分段识别的整体预算；范围 30–1800 秒 |
| `asr_max_duration_seconds` | `1200` | 最长转写时长；范围 60–7200 秒，超过上限不转写 |
| `asr_chunk_seconds` | `120` | 每次识别一段的秒数；范围 30–300 |
| `asr_max_download_mb` | `40` | 媒体下载大小上限；范围 1–200 MB |
| `asr_cache_hours` | `168` | 完整转写与成功片段保存小时数；范围 0–720，`0` 不缓存 |

</details>

<details>
<summary>📺 订阅与下载配置（7 项）</summary>

| 配置项 | 默认值 | 说明 |
| :--- | :---: | :--- |
| `poll_interval_minutes` | `20` | 轮询间隔，单位分钟 |
| `max_video_height` | `720` | 最大清晰度高度，`0` 为不限 |
| `max_duration_seconds` | `1800` | 最大时长，单位秒，`0` 为不限 |
| `max_filesize_mb` | `80` | 最大文件大小，单位 MB，`0` 为不限 |
| `retain_download_hours` | `24` | 文件保留小时数；`0` 发完删除，`-1` 长期保留 |
| `notify_on_first_subscribe` | `false` | 首次订阅时是否把已有视频也纳入推送 |
| `send_title_message` | `false` | 是否在视频前单独发送标题；开启恢复旧版顺序，总结中的标题和链接不受影响 |

</details>

<details>
<summary>▤ UP 主投稿补漏配置（5 项，用于旧式合集订阅）</summary>

| 配置项 | 默认值 | 说明 |
| :--- | :---: | :--- |
| `upload_fallback_enabled` | `false` | 开启指定节目及版本的投稿补漏，与自动总结开关独立 |
| `upload_fallback_series` | `神人电台` | 同时匹配合集名和视频标题；节目名后须有数字期号，支持常用繁简写法 |
| `upload_fallback_edition` | `熟肉` | 标题须明确标记为 `【版本】` 或 `[版本]`，只追踪一个版本 |
| `upload_fallback_max_videos` | `30` | 每轮最多查看最新投稿数，范围 5–50；同一 UP 主每轮只拉取一次 |
| `upload_fallback_timeout_seconds` | `45` | 投稿获取与批量模型判断共享的额外预算，范围 5–180 秒 |

</details>

<details>
<summary>🔧 接口、编码与登录态配置（7 项）</summary>

| 配置项 | 默认值 | 说明 |
| :--- | :---: | :--- |
| `request_timeout_seconds` | `15` | B 站请求超时，单位秒 |
| `page_size` | `30` | 合集接口分页大小 |
| `preferred_video_codec` | `avc` | 优先编码关键字，如 `avc`、`h264`、`hevc` |
| `preferred_ext` | `mp4` | 优先输出容器，如 `mp4`、`mkv` |
| `ffmpeg_path` | 空 | 留空自动查找，或填写 ffmpeg 路径 |
| `bilibili_sessdata` | 空 | 可选 B 站登录态；遇到 `412` 或字幕需要登录时可尝试填写 |
| `bilibili_cookie_file` | 空 | 可选 Netscape 格式 `cookie.txt` 文件路径 |

</details>

---

## 常见问题与本地验证

<details>
<summary>为什么说“总结最新一期”，模型没有调用插件？</summary>

确认已更新到 1.3.1 或之后的版本并重载插件；当前聊天模型需支持工具调用，AstrBot 中也要启用本插件及相关工具。`summary_enabled` 不控制聊天工具，可先用 `/bili合集订阅 总结 <BV号>` 验证摘要功能。

</details>

<details>
<summary>为什么只有标题／简介概述，或下载遇到 HTTP 412？</summary>

字幕与高码率媒体接口可能要求登录或受风控返回 `HTTP 412`，可尝试在配置中填写有效的 `bilibili_sessdata` 或 `bilibili_cookie_file`。画面硬字幕不是可读取的 CC 字幕（插件不做画面 OCR），无 CC 字幕时需开启 `asr_enabled` 并配置 STT 与 `ffmpeg`。

</details>

<details>
<summary>语音转写提示“媒体地址不属于支持的 B 站 CDN”怎么办？</summary>

更新到 1.4.2 或之后的版本并重载插件。新版支持 B 站接口返回的 Akamai 海外音轨域名及 mcdn 的 4483 端口；HTTP 音轨地址会先升级为 HTTPS，并在最多 3 次下载尝试中自动回退备用地址与低码率音轨。

</details>

<details>
<summary>订阅数据和缓存文件存在哪里？</summary>

位于插件数据目录：`subscriptions.json` 保存订阅，`downloads/` 保存媒体文件，`transcripts/` 与 `transcript_segments/` 保存转写及断点续跑片段，`asr_temp/` 在任务结束／取消时自动清理，`dashboard_history.json` 保存控制台最近 200 条检查记录。

</details>

<details>
<summary>开发验证与 CI（145 项离线单元测试 + compileall）</summary>

安装 `requirements.txt` 后运行（离线测试使用真实 `httpx` 模拟传输，AstrBot 平台与 LLM 边界使用替身）：

```bash
python -m unittest discover -s tests -v
python -m compileall -q main.py summarization.py transcription.py meme_context.py dashboard.py upload_fallback.py video_input.py series_rules.py series_subscription.py eval/run_eval.py tests
```

GitHub Actions 持续集成配置见 [.github/workflows/ci.yml](.github/workflows/ci.yml)（Python 3.11 / 3.12 自动运行完整测试与语法编译检查）。更多底层接口约定见 [AstrBot 官方 AI 接口文档](https://docs.astrbot.app/dev/star/guides/ai.html) 与 [版本更新记录](RELEASE_NOTES.md)。

</details>

---

<div align="center">

**追更少一步，重点看得快。**

由 [xureimu-bit](https://github.com/xureimu-bit) 维护 · [MIT License](LICENSE)

</div>
