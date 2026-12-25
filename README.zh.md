<div align="center">

# DeepSeek 官方动态追踪

**有来源可查的 DeepSeek 动态：Harness 桌面端与 CLI、模型发布、API 变化，以及明确标注的媒体、社区与疑似消息。**

[![Track](https://github.com/awesome-deepseekharness/deepseek-official-tracker/actions/workflows/track.yml/badge.svg)](https://github.com/awesome-deepseekharness/deepseek-official-tracker/actions/workflows/track.yml)
[![Discover](https://github.com/awesome-deepseekharness/deepseek-official-tracker/actions/workflows/discover.yml/badge.svg)](https://github.com/awesome-deepseekharness/deepseek-official-tracker/actions/workflows/discover.yml)
[![Pages](https://github.com/awesome-deepseekharness/deepseek-official-tracker/actions/workflows/pages.yml/badge.svg)](https://github.com/awesome-deepseekharness/deepseek-official-tracker/actions/workflows/pages.yml)
[![Last Update](https://img.shields.io/github/last-commit/awesome-deepseekharness/deepseek-official-tracker?label=%E6%9C%80%E5%90%8E%E6%9B%B4%E6%96%B0&color=0abf5b)](https://github.com/awesome-deepseekharness/deepseek-official-tracker/commits/main)
[![FEED](https://img.shields.io/badge/FEED-%E8%87%AA%E5%8A%A8%E6%9B%B4%E6%96%B0-blue?logo=rss)](FEED.md)
[![License: CC0](https://img.shields.io/badge/License-CC0--1.0-lightgrey.svg)](LICENSE)
[![DeepSeek](https://img.shields.io/badge/DeepSeek-V4.1%20%7C%20V4%20%7C%20V3.2-4B82E6)](https://www.deepseek.com)

*每 6 小时检查官方渠道与产品页。公共消息标注来源和可信度，AI 研究稿经独立来源审核后通过 PR 发布。本项目由社区维护，与 DeepSeek 官方无隶属关系。*

[中文](README.zh.md) | [English](README.md) · [📡 FEED.md](FEED.md) · [📰 官网新闻](website-news.md) · [🤗 HuggingFace](huggingface.md) · [🤖 Insights](insights.md) · [🌐 Pages](https://awesome-deepseekharness.github.io/deepseek-official-tracker/)

**友链：** [Awesome DeepSeek Harness](https://github.com/awesome-deepseekharness/awesome-deepseek-harness) — 精选 `dsh` 插件与生态合集 · **官方：** [platform.deepseek.com](https://platform.deepseek.com) | [api-docs.deepseek.com](https://api-docs.deepseek.com) | [deepseek.com](https://www.deepseek.com)

</div>

---

## TL;DR

> 在[网站](https://awesome-deepseekharness.github.io/deepseek-official-tracker/zh/)查看最新 DeepSeek 消息。`FEED.md` 聚合 **API 变更日志、API 新闻、官网博客、GitHub Releases/Tags、npm、HuggingFace 模型**；[产品页观测](product-news.md)单独追踪 Harness 桌面端，[SIGNALS.md](SIGNALS.md)补充媒体、社区与未证实线索。采集每六小时运行，实际更新受上游可用性和 GitHub Actions 调度影响。

**适合：** 关注 DeepSeek 最新消息和 Harness 桌面端的读者 · 追踪计费与弃用通知的 API 用户 · 关注模型权重的研究者 · 关注 CLI 发布与插件生态的开发者。

## 🔥 最新 — Search API now supports image search (2026-12-25)

**官方更新** · [Search API now supports image search](https://api-docs.deepseek.com/updates#date-2026-12-25)

The Search API now supports image search, powered by DeepSeek's in-house search engine: search images with text, or find similar images with a query image, optionally with a text description and a region of the image to search. Results contain images and text, and image search is billed at the same rate as text search.

- **Harness:** 2026-12-23 · [deepseek-ai/deepseek-harness release dsh-v0.3.0-rc.5](https://github.com/deepseek-ai/deepseek-harness/releases/tag/dsh-v0.3.0-rc.5) · 预发布 / 候选版
- **最近模型 / API 公告:** 2026-12-25 · [Search API now supports image search](https://api-docs.deepseek.com/updates#date-2026-12-25)
- **完整官方记录:** [FEED.md](FEED.md) · [GitHub releases](releases.md) · [npm](npm.md)
- **媒体、社区与疑似消息（非官方）:** [SIGNALS.md](SIGNALS.md) · [Insights](insights.md)

<details>
<summary>近期官方更新</summary>

- **2026-12-25** [Search API now supports image search](https://api-docs.deepseek.com/updates#date-2026-12-25)
- **2026-12-23** [deepseek-ai/deepseek-harness release dsh-v0.3.0-rc.5](https://github.com/deepseek-ai/deepseek-harness/releases/tag/dsh-v0.3.0-rc.5)
- **2026-12-23** [deepseek-ai/deepseek-harness release dsh-v0.4.0-alpha.1](https://github.com/deepseek-ai/deepseek-harness/releases/tag/dsh-v0.4.0-alpha.1)
- **2026-12-23** [v0.3.0-rc.5](https://www.npmjs.com/package/@deepseek-ai/dsh/v/0.3.0-rc.5)
- **2026-12-23** [v0.4.0-alpha.1](https://www.npmjs.com/package/@deepseek-ai/dsh/v/0.4.0-alpha.1)
- **2026-12-17** [deepseek-ai/deepseek-harness release dsh-v0.3.0-rc.4](https://github.com/deepseek-ai/deepseek-harness/releases/tag/dsh-v0.3.0-rc.4)
- **2026-12-17** [v0.3.0-rc.4](https://www.npmjs.com/package/@deepseek-ai/dsh/v/0.3.0-rc.4)
- **2026-12-16** [deepseek-ai/deepseek-harness release dsh-v0.3.0-rc.3](https://github.com/deepseek-ai/deepseek-harness/releases/tag/dsh-v0.3.0-rc.3)
</details>

## Harness 桌面端、版本发布与社区动态

持续追踪 **DeepSeek Harness 桌面端（Windows/macOS）**、`dsh` CLI、DeepSeek 模型、API 更新和模型权重。除 GitHub、npm、HuggingFace 与官方新闻外，直接监测 [Harness 官网](https://www.deepseek.com/harness/)。[产品动态](product-news.md) 明确区分首次观测日期与发布日期。

媒体、社区讨论与**疑似 / 未证实传闻**见 [SIGNALS.md](SIGNALS.md)，独立审查后的研究见 [insights.md](insights.md)，均不冒充官方发布。

- [中文网站](https://awesome-deepseekharness.github.io/deepseek-official-tracker/zh/) · [English](https://awesome-deepseekharness.github.io/deepseek-official-tracker/)：支持跟随系统、浅色、深色。
- [采集与自动 PR 审查机制](AUTOMATION.md)：免费模型重试、免密钥 Exa/Firecrawl 与 Kitesurf。
- [AI 阅读与引用指南](llms.txt)：数据入口、可信度与日期解释。



---

## 📑 目录

- [跟踪源](#-跟踪源--6-大官方渠道)
- [原理与差异](#-原理与差异)
- [订阅与使用](#-订阅与使用)
- [自动化与可靠性](#️-自动化与可靠性)
- [手动运行](#-手动运行)
- [FAQ](#-faq)
- [关键词 / SEO](#-关键词--seo)
- [贡献与相关](#-贡献与相关)
- [License](#-license)

## 📡 跟踪源 — 6 大官方渠道

> **设计原则：** 只追官方。不追二手新闻、Twitter 谣言、AI 改写。每条以 `[Source]` 结尾，一键可验证。参考了 `ai-news-radar`（10+ 源）、`deeptrend`（14+ 源）、`daily-hot-tracker` 等优秀追踪器的实践，但我们更重 **准确性而非数量**。

| # | 来源 | 覆盖 | 输出 | 频率 |
|---|------|------|------|------|
| 1 | [DeepSeek API 变更日志](https://api-docs.deepseek.com/updates) | 模型 GA/beta、计费、弃用、API 特性开关 | [api-changelog.md](api-changelog.md) | 6h |
| 2 | [DeepSeek API 官方新闻](https://api-docs.deepseek.com/news) | 长篇官方新闻（`news260813` 等） | [NEWS.md](NEWS.md) | 6h |
| 3 | [DeepSeek 官网博客](https://www.deepseek.com/en/news/) | 研究博客与开源发布（V4-Preview、V3.2、Terminus…）——**常比 API 文档早 1-2 天** | [website-news.md](website-news.md) | 6h |
| 4 | [GitHub `deepseek-ai/*` Releases & Tags](https://github.com/deepseek-ai) | 36 个仓库：`DeepSeek-V3`/`R1`/`OCR`/`VL2`/`Coder-V2`/`Math-V2`/`Prover-V2`、`FlashMLA`/`DeepEP`/`DeepGEMM`/`3FS`/`smallpond`、`deepseek-harness`… | [releases.md](releases.md) | 6h |
| 5 | [Hugging Face `deepseek-ai`](https://huggingface.co/deepseek-ai) | 新权重与 checkpoint（`V4-Pro-0813`、`V4-Flash-0731`…）、likes/downloads | [huggingface.md](huggingface.md) | 6h |
| 6 | [npm `@deepseek-ai/dsh`](https://www.npmjs.com/package/@deepseek-ai/dsh) | `dsh` CLI 版本（`0.1.1-rc.2` 等） | [npm.md](npm.md) | 6h |
| — | **综合时间线（最新在前，已去重）** | — | **[FEED.md](FEED.md)** | 6h |

**为什么从 4 源扩到 6 源？** 之前仅看 API 文档会漏：官网博客常提前于 API 文档（如 V3.2），HuggingFace 权重常在博客前数小时上线。单一源必然漏报。

## 🧭 工作原理

```
api-docs.deepseek.com/updates ─┐
api-docs.deepseek.com/news    ─┤
www.deepseek.com/en/news      ─┼─► scripts/track.mjs ─► 追加写入 *.md ─► FEED.md + README 最新区（自动）
github.com/deepseek-ai/*      ─┤         ▲                         │
huggingface.co/deepseek-ai    ─┤         │ state.json（已见ID）    └─► git commit & push（重试+rebase）
registry.npmjs.org/@deepseek… ─┘         └─ 带重试/超时的 fetch、日期校验、n/a 兜底
```

| 阶段 | 行为 |
| --- | --- |
| 官方采集 | 六类发布渠道，加上独立的 Harness 产品页观测；保留原文标题与来源链接 |
| 公共消息 | 媒体、社区和传闻保留出处及不确定性标注 |
| 研究审核 | 免费模型生成 PR，独立来源审核与网站检查通过后合并 |
| 调度 | 每六小时采集、每日研究、每小时重试待审稿；服务故障可能延迟更新 |
| 依赖 | Node.js 采集脚本、工作流 GitHub token、免密钥搜索服务及当前可用的 OpenCode 免费模型 |

## 🔔 订阅与使用

**1. 关注研究讨论：** GitHub → `Watch` → `Custom` → `Pull requests`，跟进研究稿与审核活动。通知方式由你的 GitHub 设置决定；Watch 不会为每次动态文件提交发送邮件。

**2. 收藏 FEED：** 单文件 [`FEED.md`](FEED.md) 最新在前、80 条、带合法 `YYYY-MM-DD` 日期（仅 GitHub tag 无时间戳时为 `n/a`），适合快速扫视。

**3. 当数据消费：**

```bash
# 时间线
curl -s https://raw.githubusercontent.com/awesome-deepseekharness/deepseek-official-tracker/main/FEED.md

# 机器可读状态
curl -s https://raw.githubusercontent.com/awesome-deepseekharness/deepseek-official-tracker/main/data/state.json | jq .
```

**4. 接入自己的机器人：** 直接复用 `scripts/track.mjs`——设置 `GITHUB_TOKEN` 可提额，`HF_TOKEN` 可更激进地镜像 HF。

## ⚙️ 自动化与可靠性

- **调度：** `cron: 0 */6 * * *`（每 6h）+ `workflow_dispatch` + `scripts/**` 变更时 push 触发（修复后立即重抓）。
- **历史失败：** 早期 `2026-08-15 09:1x UTC` 有 2 次 `rejected`（并发 `git push` 竞态）。**已修复：** `fetch-depth:0`、`pull --rebase --autostash` 3 次重试（`scripts/track.mjs:fetchText` 亦 3 次重试、15s 超时）。修复后持续成功（见 Actions 页）。
- **状态：** `data/state.json` 记录已见 ID（实时数量见文件）。异常条目自动自愈（日期校验 `YYYY-MM-DD`、tag/release 去重）。
- **README 展示区：** `🔥 最新` + 往期重点由 `scripts/track.mjs:syncReadmes` 从官方渠道与产品页观测自动同步（原文标题+摘录，零 LLM）——无需手动更新。
- **无时间戳抖动：** `FEED.md` 头部仅 `last update:` 的 ISO 时间会变，不会产生无意义空提交。

## 🛠️ 手动运行

```bash
git clone https://github.com/awesome-deepseekharness/deepseek-official-tracker
cd deepseek-official-tracker
node scripts/track.mjs          # 需 Node 22+，零依赖
# 可选：GITHUB_TOKEN=ghp_xxx node scripts/track.mjs  # 解除 GitHub 60 次/小时限制
```

文件为追加模式；无新上游时重复运行为 no-op（README 最新区同步幂等）。

## ❓ FAQ

**Q: 是否官方仓库？** 否。数据归各自来源所有（DeepSeek、GitHub、npm、Hugging Face），本仓仅做镜像整理，`CC0-1.0`。

**Q: 为什么追 npm `@deepseek-ai/dsh` 而不是 PyPI？** DeepSeek 官方 `dsh` 当前经 npm 分发。PyPI（`deepseek-ai` 组织）可按需补充——欢迎提 issue。

**Q: 会用 AI 改写标题吗？** 不会。保留官方原文标题（实体解码）+ 变更日志 600 字符摘要，带 `[Source]`。流水线零 LLM。

**Q: GitHub tag 为什么显示 `n/a`？** GitHub `tags` API 无时间戳（仅 `releases` 有）。我们保留 `n/a` 并在 `FEED.md` 中排最后，避免伪造 `2012-26-` 式错误（已于 2026-08-27 修复）。

**Q: 如何即时通知？** 用 GitHub `Watch` → `Custom` → 全选。或订阅 atom：`https://github.com/awesome-deepseekharness/deepseek-official-tracker/commits/main.atom`。

**Q: 能否新增 deepseek-ai 仓库？** 可以，改 `scripts/track.mjs:OFFICIAL_REPOS`（目前 36 个）后提 PR，我们只追活跃仓，归档 fork 不计。

**Q: HuggingFace 的 `likes`/`downloads` 是实时的吗？** 是，取自 `huggingface.co/api/models?author=deepseek-ai`，按 `lastModified` 排序。

## 🔍 关键词 / SEO

`deepseek` `deepseek api` `deepseek 官方` `deepseek 追踪` `deepseek 新闻` `deepseek 变更日志` `deepseek v4` `deepseek v4.1` `deepseek v4.1 flash` `deepseek v4 pro` `deepseek v4 flash` `deepseek v3.2` `deepseek v3.2 exp` `deepseek r1` `deepseek r1 0528` `deepseek v3` `deepseek harness` `dsh deepseek` `deepseek github` `deepseek huggingface` `deepseek npm` `deepseek 计费` `deepseek context caching` `deepseek 1m 上下文` `deepseek api docs`

## 🤝 贡献与相关

- **欢迎 PR：** 修 slug、加仓库、提升 `fetchText` 健壮性。脚本为纯 Node.js（零依赖）便于审计。
- **提 Issue：** 发现漏掉的官方渠道——我们的目标是任何 `deepseek-ai` 或 `deepseek.com` 发布后 6h 内收录。
- **相关：**
  - [awesome-deepseek-harness](https://github.com/awesome-deepseekharness/awesome-deepseek-harness) — 精选 `dsh` 插件与 Agent
  - [deepseek-ai/awesome-deepseek-integration](https://github.com/deepseek-ai/awesome-deepseek-integration) — 官方集成目录

## 📄 License

[CC0-1.0](LICENSE) — 数据归各自来源所有；本仓库仅做自动镜像整理。与 DeepSeek 无隶属关系。

---

<div align="center">
<sub>为 DeepSeek 社区用 ❤️ 构建。点 Star ⭐ 让更多人通过 GitHub 趋势发现本追踪器。</sub>
</div>
