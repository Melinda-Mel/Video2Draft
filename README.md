<div align="center">

🌐 **简体中文** · [English](./README.en.md)

# 一键成稿 · Video2Draft

### 一条链接，一份能直接发的稿子。
**One link in. One publish-ready draft out.**

**六平台 · Six Platforms** &nbsp;·&nbsp; **本机转写 · Local Whisper** &nbsp;·&nbsp; **三层纠错 · 3-Layer Glossary** &nbsp;·&nbsp; **一条命令 · One Command**

[![Python 3.10+](https://img.shields.io/badge/Python-3.10%2B-3776AB?style=flat-square&logo=python&logoColor=white)](https://www.python.org/)
[![Whisper](https://img.shields.io/badge/Whisper-local%20%C2%B7%20offline-4A7C59?style=flat-square)](https://github.com/SYSTRAN/faster-whisper)
[![Platforms](https://img.shields.io/badge/platforms-6%20verified-9B3B48?style=flat-square)](#pipeline)
[![Terms](https://img.shields.io/badge/glossary-394%20terms-D96B43?style=flat-square)](#correction)
[![No API Key](https://img.shields.io/badge/API%20keys-none%20in%20repo-6E6A63?style=flat-square)](#privacy)
[![License MIT](https://img.shields.io/badge/license-MIT-6E6A63?style=flat-square)](./LICENSE)

**视频转文字工具只给你一坨转写稿；这里给你一份能发的稿子。**<br>
粘贴一条视频链接 → 本机离线转写 → 专有名词自动纠错 → DeepSeek 整理成「关键要点 + 完整文案」<br>
→ 归档 Markdown → 渲染长图 → 推送微信 → 更新索引。音频全程不出本机。

[**⚡ 30 秒上手 →**](#quick-start)

[为什么是一键成稿](#why) · [六平台链路](#pipeline) · [三层纠错](#correction) · [能力边界](#boundaries) · [工程文档](#docs)

<sub>Python 3.10+ · macOS 实测 / Windows 已适配 · 仓库不含任何 API Key</sub>

</div>

---

> **EN** — Video2Draft turns a video link into a publish-ready Chinese draft: local Whisper transcription, deterministic proper-noun repair, DeepSeek-structured notes, Markdown archive, a long image, and an optional WeChat push. Six platforms are verified; audio never leaves your machine. The repo is a working reference implementation — the scraper, `md2pic` and `wx-send` are external pieces you bring yourself (see [Boundaries](#boundaries)).

## 📸 一眼看懂 / At a glance

![国内外主流视频一键成稿：30 类需求与优先级](assets/需求总表-分享版.png)

<p align="center"><sub>30 类需求合并自 72 条原始需求，说明改成客观陈述、去掉内部日期与原话，可直接当作品集封面页。图源：<code>docs/10-需求全集（产品设计定义）.md</code> 的对外可读版。</sub></p>

---

<a id="why"></a>

## 😮‍💨 为什么是一键成稿？ / Why Video2Draft

真正的工作量从来不是「把语音转成字」，而是转完之后那一长串手工活：

| 常见做法 | 一键成稿的解法 |
| --- | --- |
| **只有转写稿**：一段几万字的流水账，还得自己分段、提炼、排版。 | **直接给可发布结构**：3–5 条关键要点 + 完整不截断的正文，按归档模板落盘。 |
| **专有名词全错**：`Jev` 听成 `GV`、`WorkBuddy` 听成 `Worker Body`，模型还会「顺手纠正」成更常见的词。 | **394 条词表的确定性纠错**：热词偏置 + 可复现替换 + 提示词兜底，改错不改对。 |
| **音频上传云端**：免费额度、隐私、等待时间全都不在自己手里。 | **本机离线转写**：faster-whisper / mlx-whisper 本地跑，只有文字出门。 |
| **五轮手工调用**：转写 → 写 md → 出图 → 推微信 → 改索引，每轮都要重新想。 | **一条命令闭环**：`make_card.py` 一次跑完，收尾打印 JSON 给调用方。 |
| **每个平台一套坑**：短链、反爬、页面结构过期，换个平台就换一套报错。 | **链接归一化 + 快速失败**：短链先展开，抖音归一到 iesdouyin，24 秒不成就给人话报错。 |

170 秒的口播视频，在作者机器上端到端约 **20 秒**（解析 <1s + 下载 3–4s + 提音频 <1s + 转写 ~9s + 整理 ~4.5s + 出图 ~3s）。慢的从来不是程序，而是每完成一步都要重新思考一轮。

---

<a id="pipeline"></a>

## 🔗 六平台与完整链路 / Six platforms, one pipeline

### 支持矩阵

| 平台 | 状态 | 取流方式 | 备注 |
| --- | :---: | --- | --- |
| 视频号 | ✅ 已验证 | 本地解析服务 + MITM 代理 | 最常用；需微信 PC 在线与自建下载器（仓库不分发） |
| 抖音 | ✅ 已验证 | 本地解析服务 | 短链先归一化成 `iesdouyin.com/share/video/<id>/`，否则会被出口 reset |
| 小红书 | ✅ 已验证 | 仓库自带 `xhs_reply.py` | 直接解析分享页 `__INITIAL_STATE__`，不依赖解析服务 |
| B站 | ✅ 已验证 | 本地解析服务 | `b23.tv` 短链自动展开并归一化成 `BV` 号 |
| YouTube | ✅ 已验证 | 本地解析服务 | `youtu.be` 短链自动展开 |
| X / Twitter | ✅ 已验证 | 仓库自带 `x_reply.py` | 公开 syndication 接口免登录；无直链时用 `yt-dlp` 兜底 |
| 微博 / TikTok / 快手 | ⛔ 已下线 | — | 只保留域名识别，命中后直接回一句人话说明，不会白跑 |

### 链路

```text
链接（微信 / 命令行）
  │
  ├─ ① 平台识别            platforms.py：多 TLD 变体，先认平台再谈解析
  ├─ ② 短链归一化          b23.tv / youtu.be / v.douyin.com / xhslink.com
  ├─ ③ 解析取直链          本地解析服务 · 小红书自解析 · X 公开接口
  ├─ ④ 下载 + 提音频       ffmpeg → 16kHz 单声道 wav
  ├─ ⑤ 本机转写            mlx-whisper large-v3-turbo（Apple）→ faster-whisper small（CPU 兜底）
  ├─ ⑥ 三层专有名词纠错    L1 热词偏置 · L2 确定性替换 · L3 提示词兜底
  ├─ ⑦ 结构化整理          DeepSeek：3–5 条要点 + 完整文案，单条讲单条
  └─ ⑧ 交付              归档 .md → md2pic 长图 → wx-send 推微信 → INDEX 更新
```

### 核心设计取舍

- **本地转写、云上整理**：音频不出机器，只把文字发给模型，成本与隐私都可控。
- **确定性纠错优先于模型纠错**：专有名词靠一张可维护的替换表，不靠模型「聪明」。
- **一条命令端到端**：把五轮往返压成一轮，编排开销基本归零。
- **不做低收益优化**：只省 1 秒却要多背一个后台进程的方案，明确砍掉（常驻转写服务默认关闭）。

---

<a id="correction"></a>

## 🩺 三层专有名词纠错 / Three-layer glossary repair

转写错专有名词，是口播稿最刺眼的瑕疵。这里不押注模型，而是三层叠加，**唯一维护点是 `tools/fix_terms.py` 的 `TERMS` 表**（394 条，覆盖科技 / 创投 / 区块链等 10 个领域）：

| 层 | 做什么 | 在哪实现 | 例子 |
| --- | --- | --- | --- |
| **L1 热词偏置** | 把词表喂给 Whisper 的 `initial_prompt`，让它解码时就倾向正确写法 | `pipeline.py` | 降低 `Jev → GV` 的概率 |
| **L2 确定性替换** | 转写完立刻三趟本地替换：变体表 → 英文大小写/空格归位 → 近似拼写（相似度 ≥0.85） | `fix_terms.py` | `GV → Jev`、`Github → GitHub`、`Kubernets → Kubernetes` |
| **L3 提示词兜底** | 整理时再声明一遍「这些是正确写法，禁止改动或标注疑似」 | `format_doc.py` | 防止模型把 `Jev` 改成 `JEB` |

另外还有两道清理：**复读幻觉清理**（结尾纯音乐上 Whisper 会连吐同一句）与**可疑英文词巡检**（打印待确认词，方便继续补词表）。

> 中文只走 L1/L2 的变体表，不做模糊匹配——同音词太多，模糊匹配必然误伤正文。

---

<a id="quick-start"></a>

## ⚡ 30 秒上手 / Quick start

> **先说清楚：这不是一个 clone 完就能跑通全链路的仓库。** 取流、出图、推送各有一个外部件（见下表）。
> 仓库给你的是**编排、转写、纠错、整理、归档**这几段完整实现。

### 0）先确认你自备了什么

| 部件 | 用途 | 仓库里 |
| --- | --- | :---: |
| Python 3.10+、`ffmpeg` | 转写与提音频 | 需自装（`ffmpeg` 不在 pip 里） |
| 本地解析服务 `127.0.0.1:2022` | 抖音 / B站 / YouTube / 视频号的直链解析 | ❌ 不含（小红书与 X 不需要它） |
| DeepSeek API Key | 结构化整理 | 可选；不配则退化为「标题 + 原始转写稿」 |
| `md2pic`（`~/.local/bin/md2pic`） | Markdown → 长图 PNG | ❌ 不含（可跳过，只要 `.md`） |
| `wx-send`（`~/.local/bin/wx-send`） | 推送到微信 | ❌ 不含（`--no-push` 可跳过） |
| 视频号下载器 + MITM 代理 | 仅视频号 | ❌ 第三方组件，仓库不分发 |

### 1）安装

```bash
git clone https://github.com/Melinda-Mel/Video2Draft.git
cd Video2Draft
python3 -m venv .venv && source .venv/bin/activate   # Windows: .venv\Scripts\activate
pip install -r requirements.txt

# 另需系统安装 ffmpeg（以及 X 直链兜底用的 yt-dlp），并确保在 PATH 中
ffmpeg -version
```

### 2）配置（可选，但强烈建议）

```bash
cp tools/.sph_config.json.example tools/.sph_config.json
# 把 DEEPSEEK_API_KEY 换成你自己的 Key；该文件已在 .gitignore 里，不会被提交
```

### 3）出稿

```bash
# 端到端：识别 → 解析 → 转写 → 整理 → 归档 → 出图 → 推送 → 索引
python3 tools/make_card.py "<视频链接>"

# 不接微信：只归档 .md + 长图（自查 / 首次跑推荐）
python3 tools/make_card.py "<视频链接>" --no-push

# 平台识别失败时手动指定
python3 tools/make_card.py "<链接>" --platform 抖音

# 只要转写与文字稿，不要成品
python3 tools/pipeline.py "<视频链接>"
```

Windows（PowerShell）对应写法——命令是 `python` 不是 `python3`：

```powershell
pip install -r requirements.txt
$env:YJCG_LIB = "D:\一键成稿"          # 归档目录，按需修改
python tools\make_card.py "<视频链接>" --no-push
```

### 4）默认产出

```text
~/一键成稿/文案素材/<平台>文案-<作者>-YYYYMMDD.md    ← 归档源稿
~/一键成稿/文案素材/同名.png                         ← 排版长图
~/一键成稿/INDEX.md                                  ← 自动维护的索引
```

<p align="center"><sub>归档目录可用 <code>YJCG_LIB</code> 改；临时视频 / 音频落在系统临时目录，跑完即删。</sub></p>

---

<a id="privacy"></a>

## 🔒 隐私与凭据 / Privacy & credentials

- **音频不出本机**：转写走本地 `faster-whisper` / `mlx-whisper`，不调任何云端 ASR。
- **只有文字发给模型**：整理阶段把转写文本发给 DeepSeek（OpenAI 兼容接口，仅用标准库 `urllib`）。
- **仓库零密钥**：`tools/.sph_config.json` 在 `.gitignore` 里，仓库只提交 `.example` 占位。
- **临时文件即用即删**：视频 / 音频落在系统临时目录，主流程结束自动清理。

---

<a id="structure"></a>

## 📁 项目结构 / Repository layout

```text
.
├── README.md                     # 本文件
├── README.en.md                  # English edition
├── requirements.txt              # 仅 faster-whisper（mlx-whisper 可选）
├── assets/需求总表-分享版.png     # 需求总览图
├── docs/                         # 13 份工程文档（总览 / 卡点 / 纪律 / 发布 / 复盘）
│   ├── README.md                 # 工作手册（Playbook）
│   ├── 00-总览与平台矩阵.md
│   ├── 01-一条链接一键成稿.md
│   ├── 02-卡点与解决.md
│   ├── 03-工作纪律.md
│   ├── 04-术语与专有名词.md
│   ├── 05-项目档案.md
│   ├── 06-发布前检查.md
│   ├── 07-可移植性拆分.md
│   ├── 08-发布清单与汇总.md
│   ├── 09-交互全流程与PM复盘.md
│   ├── 10-需求全集（产品设计定义）.md
│   └── tools-README.md
└── tools/
    ├── make_card.py              # 日常入口：一条命令端到端
    ├── pipeline.py               # 解析 → 下载 → 提音频 → 转写（输出 @@RESULT@@ JSON）
    ├── format_doc.py             # DeepSeek 结构化整理
    ├── fix_terms.py              # 394 条词表 + 三层纠错（唯一维护点）
    ├── platforms.py              # 链接 → 平台识别
    ├── xhs_reply.py              # 小红书分享页自解析
    ├── x_reply.py                # X 公开接口自解析
    └── whisper_server.py         # 常驻转写服务（默认不启用）
```

---

<a id="docs"></a>

## 📚 工程文档 / Docs

这个仓库有一半价值在文档：**踩过的坑、做出的取舍、验证过的边界，都写在里面**。

| 文档 | 内容 |
| --- | --- |
| [工作手册 Playbook](docs/README.md) | 整套系统怎么跑起来、限制与核心取舍 |
| [00 总览与平台矩阵](docs/00-总览与平台矩阵.md) | 整体链路、支持哪些平台、当前状态 |
| [01 一条链接一键成稿](docs/01-一条链接一键成稿.md) | 命令、每一步做什么、性能账、交付规范 |
| [02 卡点与解决](docs/02-卡点与解决.md) | 踩过的坑 + 怎么修的（最有价值的部分） |
| [03 工作纪律](docs/03-工作纪律.md) | 调度、止损、交付格式、反馈节奏 |
| [04 术语与专有名词](docs/04-术语与专有名词.md) | 模型名词表 + 三层纠错机制 |
| [05 项目档案](docs/05-项目档案.md) | 各任务窗口做过什么、产出在哪 |
| [06 发布前检查](docs/06-发布前检查.md) | 脱敏清单：哪些不能公开 |
| [07 可移植性拆分](docs/07-可移植性拆分.md) | 想让别人也能用，哪些要砍、哪些要换 |
| [08 发布清单与汇总](docs/08-发布清单与汇总.md) | 资产总账 + 脱敏自检 + 发布前还缺什么 |
| [09 交互全流程与 PM 复盘](docs/09-交互全流程与PM复盘.md) | 时间线、关键点、踩坑、亮点、优化建议 |
| [10 需求全集](docs/10-需求全集（产品设计定义）.md) | 31 类 / 72 条需求（合并同类项，含状态与日期） |
| [tools-README](docs/tools-README.md) | 自制脚本清单与用途 |

---

<a id="boundaries"></a>

## 🧭 能力边界（诚实版） / Boundaries

- **本地解析服务不在仓库里**。抖音 / B站 / YouTube / 视频号都依赖 `127.0.0.1:2022` 的取流服务；小红书与 X 由仓库自带解析器完成。
- **视频号依赖第三方组件**。需要微信 PC 在线 + 自建下载器 + MITM 代理，涉及登录态，仓库不分发。
- **链接形态只验证过一种**：手机端「转发 → 复制链接」拿到的那条。桌面端复制、分享卡片、短链二次包装均未验证。
- **平台适配会过期**。小红书、X 均为逆向页面 / 公开接口，结构一变就要修（见 `02-卡点与解决.md`）。
- **Windows 已适配但未实测**，Linux 理论可用未实测；微信推送是 macOS 本地组件，其他系统 `--no-push`。
- **不承诺速度恒定**：转写耗时取决于硬件、模型档位与是否启用常驻服务（默认关闭）。
- **不替你判断内容对错**：模型整理可能改变措辞，重要稿件请核对原视频。

> 这个仓库的定位是**一套可读、可移植、可复用的参考实现 + 工程记录**，不是开箱即用的 SaaS。

---

## 🤝 Contributing

- 发现某个平台的链接归一化失效、或词表里缺了高频错词？开 Issue，附链接形态与报错。
- 想接新的取流实现或新的归档格式？PR 直接来，改动请同步 `docs/`。
- 如果这套链路帮你省下了一晚上的排版时间，点一个 ⭐️ 会让下一位内容创作者更容易找到它。

## 📄 License

[MIT](./LICENSE) © Video2Draft contributors

<div align="center">
<sub>本项目仅用于处理你有权访问的内容；请遵守各平台的服务条款与版权规定。</sub>
<br><br>
<sub>Made with ☕, ffmpeg, and one too many 170-second videos.</sub>
</div>
