<div align="center">

🌐 [简体中文](./README.md) · **English**

# Video2Draft

### One link in. One publish-ready draft out.
**一条链接，一份能直接发的稿子。**

**Six Platforms** &nbsp;·&nbsp; **Local Whisper** &nbsp;·&nbsp; **3-Layer Glossary** &nbsp;·&nbsp; **One Command**

[![Python 3.10+](https://img.shields.io/badge/Python-3.10%2B-3776AB?style=flat-square&logo=python&logoColor=white)](https://www.python.org/)
[![Whisper](https://img.shields.io/badge/Whisper-local%20%C2%B7%20offline-4A7C59?style=flat-square)](https://github.com/SYSTRAN/faster-whisper)
[![Platforms](https://img.shields.io/badge/platforms-6%20verified-9B3B48?style=flat-square)](#pipeline)
[![Terms](https://img.shields.io/badge/glossary-394%20terms-D96B43?style=flat-square)](#correction)
[![No API Key](https://img.shields.io/badge/API%20keys-none%20in%20repo-6E6A63?style=flat-square)](#privacy)
[![License MIT](https://img.shields.io/badge/license-MIT-6E6A63?style=flat-square)](./LICENSE)

**Transcript tools hand you a wall of text. This hands you a draft you can publish.**<br>
Paste a video link → transcribe locally → repair proper nouns → structure it into "key points + full script"<br>
→ archive Markdown → render a long image → push to WeChat → update the index. Audio never leaves your machine.

[**⚡ Quick start →**](#quick-start)

[Why](#why) · [Pipeline](#pipeline) · [Glossary repair](#correction) · [Boundaries](#boundaries) · [Docs](#docs)

<sub>Python 3.10+ · tested on macOS / adapted for Windows · no API keys in the repo</sub>

</div>

---

> **中文** — 一键成稿把视频链接变成可直接发布的中文稿件：本机 Whisper 转写、确定性专有名词纠错、DeepSeek 结构化整理、Markdown 归档、长图渲染与可选微信推送。已验证六个平台，音频不出本机。仓库是**可读可移植的参考实现**——取流服务、`md2pic`、`wx-send` 需要你自备（见 [Boundaries](#boundaries)）。

## 📸 At a glance

![Video2Draft requirement map: 30 categories and priorities](assets/需求总表-分享版.png)

<p align="center"><sub>30 requirement categories merged from 72 raw items, rewritten as objective statements with internal dates and quotes removed — usable as a portfolio cover. Source: the public edition of <code>docs/10-需求全集（产品设计定义）.md</code>.</sub></p>

---

<a id="why"></a>

## 😮‍💨 Why Video2Draft?

The real work was never "turn speech into text." It is the manual chain after the transcript:

| What people usually do | What Video2Draft does |
| --- | --- |
| **Raw transcript only**: tens of thousands of characters, still needs segmenting, summarizing and layout. | **Publish-ready structure**: 3–5 key points plus the full, untruncated script, written into an archive template. |
| **Proper nouns are wrong**: `Jev` becomes `GV`, `WorkBuddy` becomes `Worker Body`, and the LLM "helpfully" normalizes them into more common words. | **A 394-term deterministic glossary**: hotword bias + reproducible replacement + prompt guard. It fixes errors without breaking correct terms. |
| **Audio uploaded to the cloud**: free-tier limits, privacy and latency are out of your hands. | **Fully local transcription**: faster-whisper / mlx-whisper on your machine; only text leaves. |
| **Five manual round trips**: transcribe → write md → render image → push WeChat → update index, re-deciding at each step. | **One-command loop**: `make_card.py` runs the whole thing and prints JSON at the end. |
| **Every platform a new trap**: short links, anti-scraping, expired page structures. | **Link normalization + fast failure**: expand short links, canonicalize Douyin, fail in 24s with a human-readable reason. |

A 170-second talking-head video takes about **20 seconds** end to end on the author's machine (resolve <1s + download 3–4s + audio extract <1s + transcribe ~9s + structure ~4.5s + render ~3s). The slow part was never the program — it was rethinking the next step five times.

---

<a id="pipeline"></a>

## 🔗 Six platforms, one pipeline

### Support matrix

| Platform | Status | Fetch path | Notes |
| --- | :---: | --- | --- |
| WeChat Channels (视频号) | ✅ Verified | Local resolver + MITM proxy | Most used; needs WeChat desktop online and a self-hosted downloader (not distributed) |
| Douyin | ✅ Verified | Local resolver | Short links are canonicalized to `iesdouyin.com/share/video/<id>/`, otherwise the exit node resets them |
| Xiaohongshu (RED) | ✅ Verified | Bundled `xhs_reply.py` | Parses `__INITIAL_STATE__` from the share page; no resolver needed |
| Bilibili | ✅ Verified | Local resolver | `b23.tv` short links are expanded and normalized to the `BV` id |
| YouTube | ✅ Verified | Local resolver | `youtu.be` short links are expanded |
| X / Twitter | ✅ Verified | Bundled `x_reply.py` | Public syndication endpoint, no login; `yt-dlp` fallback when no direct URL |
| Weibo / TikTok / Kuaishou | ⛔ Retired | — | Domain detection only, so the bot can answer with a clear message instead of wasting a run |

### The chain

```text
Link (WeChat / CLI)
  │
  ├─ 1  Platform detection     platforms.py: multi-TLD variants, decide before parsing
  ├─ 2  Short-link expansion   b23.tv / youtu.be / v.douyin.com / xhslink.com
  ├─ 3  Resolve direct URL     local resolver · bundled RED parser · X public API
  ├─ 4  Download + audio       ffmpeg → 16 kHz mono wav
  ├─ 5  Local transcription    mlx-whisper large-v3-turbo (Apple) → faster-whisper small (CPU fallback)
  ├─ 6  3-layer glossary       L1 hotword bias · L2 deterministic replace · L3 prompt guard
  ├─ 7  Structuring            DeepSeek: 3–5 key points + full script, one video at a time
  └─ 8  Delivery               archive .md → md2pic long image → wx-send push → INDEX update
```

### Design trade-offs

- **Local transcription, cloud structuring**: audio stays home; only text goes to the model. Cost and privacy stay predictable.
- **Deterministic repair beats model cleverness**: proper nouns are fixed by a maintainable table, not by hoping the LLM knows.
- **One command end to end**: five round trips collapsed into one, so orchestration overhead is near zero.
- **No low-yield optimizations**: a resident transcription daemon that saved ~1 second was removed on purpose (default off).

---

<a id="correction"></a>

## 🩺 Three-layer glossary repair

Misheard proper nouns are the most visible flaw in a talking-head transcript. Instead of betting on the model, three layers stack — and there is **exactly one place to maintain them: the `TERMS` table in `tools/fix_terms.py`** (394 entries across 10 domains such as tech, VC and blockchain):

| Layer | What it does | Where | Example |
| --- | --- | --- | --- |
| **L1 Hotword bias** | Feed the glossary into Whisper's `initial_prompt` so decoding already prefers the right spelling | `pipeline.py` | makes `Jev → GV` less likely |
| **L2 Deterministic replace** | Three local passes after transcription: variant table → English case/spacing normalization → fuzzy spelling (similarity ≥ 0.85) | `fix_terms.py` | `GV → Jev`, `Github → GitHub`, `Kubernets → Kubernetes` |
| **L3 Prompt guard** | Restate "these spellings are correct, do not change or flag them" during structuring | `format_doc.py` | stops the model from "fixing" `Jev` into `JEB` |

Two additional cleanups: **loop-hallucination trimming** (Whisper repeats one sentence over outro music) and a **suspicious English word scan** that prints candidates for the next glossary update.

> Chinese text only goes through the L1/L2 variant table — no fuzzy matching. There are too many homophones; fuzzy matching would damage the body text.

---

<a id="quick-start"></a>

## ⚡ Quick start

> **Read this first: cloning the repo is not enough for the full chain.** Fetching, rendering and pushing each have an external piece (table below).
> What the repo gives you is a complete implementation of **orchestration, transcription, correction, structuring and archiving**.

### 0) What you bring

| Piece | Purpose | In repo? |
| --- | --- | :---: |
| Python 3.10+, `ffmpeg` | Transcription and audio extraction | Install yourself (`ffmpeg` is not a pip package) |
| Local resolver at `127.0.0.1:2022` | Direct-URL resolution for Douyin / Bilibili / YouTube / Channels | ❌ No (RED and X do not need it) |
| DeepSeek API key | Structured rewriting | Optional; without it you get "title + raw transcript" |
| `md2pic` (`~/.local/bin/md2pic`) | Markdown → long-image PNG | ❌ No (skip it and keep the `.md`) |
| `wx-send` (`~/.local/bin/wx-send`) | Push to WeChat | ❌ No (`--no-push` skips it) |
| Channels downloader + MITM proxy | WeChat Channels only | ❌ Third-party, not distributed |

### 1) Install

```bash
git clone https://github.com/Melinda-Mel/Video2Draft.git
cd Video2Draft
python3 -m venv .venv && source .venv/bin/activate   # Windows: .venv\Scripts\activate
pip install -r requirements.txt

# Also install ffmpeg (and yt-dlp for the X fallback) and make sure both are on PATH
ffmpeg -version
```

### 2) Configure (optional but recommended)

```bash
cp tools/.sph_config.json.example tools/.sph_config.json
# Replace DEEPSEEK_API_KEY with your own key; the file is gitignored and never committed
```

### 3) Draft

```bash
# End to end: detect → resolve → transcribe → structure → archive → render → push → index
python3 tools/make_card.py "<video link>"

# No WeChat: archive the .md and long image only (best for a first run)
python3 tools/make_card.py "<video link>" --no-push

# Force the platform when detection fails
python3 tools/make_card.py "<link>" --platform 抖音

# Transcript and text only, no finished card
python3 tools/pipeline.py "<video link>"
```

Windows (PowerShell) — the command is `python`, not `python3`:

```powershell
pip install -r requirements.txt
$env:YJCG_LIB = "D:\Video2Draft"       # archive directory
python tools\make_card.py "<video link>" --no-push
```

### 4) Default outputs

```text
~/一键成稿/文案素材/<platform>draft-<author>-YYYYMMDD.md   ← archived source draft
~/一键成稿/文案素材/<same-name>.png                        ← rendered long image
~/一键成稿/INDEX.md                                        ← auto-maintained index
```

<p align="center"><sub>Change the archive root with <code>YJCG_LIB</code>. Temporary video / audio files go to the system temp directory and are deleted after the run.</sub></p>

---

<a id="privacy"></a>

## 🔒 Privacy & credentials

- **Audio never leaves your machine**: transcription uses local `faster-whisper` / `mlx-whisper`; no cloud ASR.
- **Only text goes to the model**: the structuring step sends the transcript to DeepSeek (OpenAI-compatible, standard-library `urllib` only).
- **Zero keys in the repo**: `tools/.sph_config.json` is gitignored; only an `.example` placeholder is committed.
- **Temporary files are disposable**: video and audio live in the system temp directory and are cleaned up by the pipeline.

---

<a id="structure"></a>

## 📁 Repository layout

```text
.
├── README.md                     # Chinese edition
├── README.en.md                  # This file
├── requirements.txt              # faster-whisper only (mlx-whisper optional)
├── assets/需求总表-分享版.png     # requirement overview image
├── docs/                         # 13 engineering documents
│   ├── README.md                 # playbook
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
    ├── make_card.py              # daily entry point: one command end to end
    ├── pipeline.py               # resolve → download → audio → transcribe (@@RESULT@@ JSON)
    ├── format_doc.py             # DeepSeek structuring
    ├── fix_terms.py              # 394-term glossary + 3-layer repair (single source of truth)
    ├── platforms.py              # link → platform detection
    ├── xhs_reply.py              # Xiaohongshu share-page parser
    ├── x_reply.py                # X public-endpoint parser
    └── whisper_server.py         # resident transcription service (off by default)
```

---

<a id="docs"></a>

## 📚 Docs

Half the value of this repo is documentation: **the traps hit, the trade-offs made, and the boundaries verified are all written down.**

| Document | What is inside |
| --- | --- |
| [Playbook](docs/README.md) | How the system runs, its limits and core trade-offs |
| [00 Overview & platform matrix](docs/00-总览与平台矩阵.md) | The chain, supported platforms, current status |
| [01 One link to one draft](docs/01-一条链接一键成稿.md) | Commands, each step, performance math, delivery rules |
| [02 Traps & fixes](docs/02-卡点与解决.md) | What broke and how it was fixed (the most valuable part) |
| [03 Working discipline](docs/03-工作纪律.md) | Dispatch, stop-loss, delivery format, feedback cadence |
| [04 Terms & proper nouns](docs/04-术语与专有名词.md) | Model glossary + the three-layer repair mechanism |
| [05 Project archive](docs/05-项目档案.md) | What each task window did and where outputs live |
| [06 Pre-release checklist](docs/06-发布前检查.md) | Desensitization list: what must not be published |
| [07 Portability split](docs/07-可移植性拆分.md) | What to cut or swap so others can run it |
| [08 Release ledger](docs/08-发布清单与汇总.md) | Asset ledger, desensitization self-check, what is still missing |
| [09 Full flow & PM retro](docs/09-交互全流程与PM复盘.md) | Timeline, key decisions, traps, highlights, improvements |
| [10 Requirement set](docs/10-需求全集（产品设计定义）.md) | 31 categories / 72 requirements with status and dates |
| [tools-README](docs/tools-README.md) | Every custom script and what it is for |

---

<a id="boundaries"></a>

## 🧭 Boundaries (an honest list)

- **The local resolver is not in this repo.** Douyin / Bilibili / YouTube / Channels depend on the fetch service at `127.0.0.1:2022`. RED and X use the bundled parsers.
- **Channels needs third-party pieces**: WeChat desktop online, a self-hosted downloader, and an MITM proxy tied to a login session. Not distributed here.
- **Only one link shape is verified**: the one obtained from "forward → copy link" on a phone. Desktop copy, share cards and re-wrapped short links are untested.
- **Platform adapters expire.** RED and X are reverse-engineered pages / public endpoints; a structure change requires a fix (see `02-卡点与解决.md`).
- **Windows is adapted but untested; Linux is theoretical.** WeChat push is a macOS-local component; use `--no-push` elsewhere.
- **No fixed speed promise**: transcription time depends on hardware, model size and whether the resident service is enabled (off by default).
- **No fact-checking**: the model may rephrase. Verify important drafts against the original video.

> This repo is a **readable, portable reference implementation plus an engineering record** — not a turnkey SaaS.

---

## 🤝 Contributing

- A link shape no longer normalizes, or a frequent misheard term is missing? Open an issue with the link shape and the error.
- Want to add a fetch backend or an archive format? PRs are welcome; keep `docs/` in sync.
- If this chain saved you an evening of layout work, a ⭐️ helps the next creator find it.

## 📄 License

[MIT](./LICENSE) © Video2Draft contributors

<div align="center">
<sub>Use this project only on content you have the right to access; respect each platform's terms and copyright.</sub>
<br><br>
<sub>Made with ☕, ffmpeg, and one too many 170-second videos.</sub>
</div>
