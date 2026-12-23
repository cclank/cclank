<div align="center">
  <img src="./assets/generated/galaxy-header.svg" width="850" alt="Galaxy Header"/>
</div>

## 岚叔 · Lanshu

我在 GitHub 用 **cclank**，做 AI Agent 开源工具，也写调试记录。看一次真实请求，通常比猜十次提示词更有用。

[岚叔的 Agent 工程实验室](https://lanshuagent.com/agent/) · [实验代码与文章](https://github.com/cclank/agent-lab) · [个人站](https://lanshuagent.com/) · [X @lanshu](https://x.com/lanshu)

| 想弄清的问题 | 实测记录 | 配套代码与文档 |
| --- | --- | --- |
| 一句 hi 为什么带上三万多字符？ | [OpenClaw 首轮请求](https://lanshuagent.com/essays/x-2026642519476547588/) | [ModelBox 本地实验](https://github.com/cclank/modelbox/blob/main/examples/context-probe.mjs) |
| Hermes 为什么读了项目里的 AGENTS.md？ | [两次会话的区别](https://lanshuagent.com/essays/x-2044235018567069697/) | [Hermes Wiki · 提示词组装](https://github.com/cclank/Hermes-Wiki/blob/master/concepts/agent-loop-and-prompt-assembly.md) |
| 怎样让 Agent 读取我的 RSS？ | [OPML 实作](https://lanshuagent.com/essays/x-2059634551157350600/) | [自定义订阅示例](https://github.com/cclank/news-aggregator-skill/blob/main/user_sources.opml.example) |
| 编程助手的记忆怎么备份？ | [设计取舍](https://lanshuagent.com/essays/x-2069718995130023936/) | [everos-memory-archive](https://github.com/cclank/everos-memory-archive) |

<br/>

<div align="center">
  <img src="./assets/generated/stats-card.svg" width="850" alt="Mission Telemetry"/>
</div>

<br/>

## Now Shipping

<table>
  <tr>
    <td width="33%" valign="top">
      <h3>AI Presenter Video</h3>
      <p>
        <a href="https://github.com/cclank/lanshu-create-ai-presenter-video"><strong>cclank/lanshu-create-ai-presenter-video</strong></a>
      </p>
      <p>Provider-neutral Codex skill for producing QA-checked presenter videos from a script and an authorized presenter image.</p>
      <p>
        Python
        · FFmpeg
        · digital human
      </p>
    </td>
    <td width="33%" valign="top">
      <h3>DSH Plugin Hub</h3>
      <p>
        <a href="https://github.com/cclank/dsh-plugin-hub"><strong>cclank/dsh-plugin-hub</strong></a>
      </p>
      <p>Searchable DeepSeek Harness plugin registry with commit-pinned install evidence, plugin passports, and transparent risk signals.</p>
      <p>
        <a href="https://dsh.lanshuagent.com/">Live site</a>
        · Cloudflare Workers
        · TypeScript
      </p>
    </td>
    <td width="33%" valign="top">
      <h3>HTML2Video</h3>
      <p>
        <a href="https://github.com/cclank/lanshu-html2video-skill"><strong>cclank/lanshu-html2video-skill</strong></a>
      </p>
      <p>Codex skill that turns web articles into reviewable 1080p videos through a deterministic Remotion pipeline.</p>
      <p>
        TypeScript
        · Remotion
        · article-to-video
      </p>
    </td>
  </tr>
  <tr>
    <td width="33%" valign="top">
      <h3>Tokei 知度</h3>
      <p>
        <a href="https://github.com/cclank/tokei"><strong>cclank/tokei</strong></a>
      </p>
      <p>macOS menu bar app for tracking usage, cost, quota, and performance across 18 AI tools from local logs.</p>
      <p>
        <a href="https://tokei.lanshuagent.com">Official site</a>
        · macOS
        · local logs
      </p>
    </td>
    <td width="33%" valign="top">
      <h3>Animated Architecture Diagram</h3>
      <p>
        <a href="https://github.com/cclank/lanshu-animated-architecture-diagram"><strong>cclank/lanshu-animated-architecture-diagram</strong></a>
      </p>
      <p>Codex skill and local renderer for hand-drawn architecture diagrams with editable Excalidraw, PNG previews, and animated GIFs.</p>
      <p>
        Python
        · Excalidraw
        · animated GIF
      </p>
    </td>
    <td width="33%" valign="top">
      <h3>Cell Architecture Studio</h3>
      <p>
        <a href="https://github.com/cclank/cell-architecture-studio"><strong>cclank/cell-architecture-studio</strong></a>
      </p>
      <p>Interactive 3D cell architecture gallery with GLB models, comparison views, and an AI tutor for visual biology learning.</p>
      <p>
        <a href="https://cell-architecture-studio.lanshuagent.com/">Official site</a>
        · Three.js
        · GLB
      </p>
    </td>
  </tr>
</table>

## Project Map

### AI Agents & Automation

- **[news-aggregator-skill](https://github.com/cclank/news-aggregator-skill)** - Full-article news workflow with 44+ built-in sources, custom OPML feeds, and source-grounded briefings.
- **[Hermes-Wiki](https://github.com/cclank/Hermes-Wiki)** - Hermes agent source plus an LLM-curated wiki for reading the architecture.
- **[lanshu-wiki-skill](https://github.com/cclank/lanshu-wiki-skill)** - Claude Code skill for turning codebases into Karpathy-style LLM Wikis.
- **[lanshu-idea-incubator](https://github.com/cclank/lanshu-idea-incubator)** - Multi-agent debate workflow that turns raw ideas into go / no-go decisions.
- **[feishu-multi-agent](https://github.com/cclank/feishu-multi-agent)** - Wizard for multi-bot and multi-agent routing on Feishu.
- **[flowith-image-skill](https://github.com/cclank/flowith-image-skill)** - Automates image generation on Flowith.

### Memory & Knowledge Systems

- **[everos-memory-archive](https://github.com/cclank/everos-memory-archive)** - Local backup and portable archive for Codex and Claude Code memories.
- **[x-algorithm-wiki](https://github.com/cclank/x-algorithm-wiki)** - Source-backed wiki for the X For You recommendation stack.
- **[lanshu-wiki-web](https://github.com/cclank/lanshu-wiki-web)** - Turn any GitHub wiki repo into a polished, visual reading experience.
- **[formula-decoder-skill](https://github.com/cclank/formula-decoder-skill)** - Decodes math and physics formulas into visual, practical explanations.
- **[NLM2Img](https://github.com/cclank/NLM2Img)** - Stitch NotebookLM PDF exports into single shareable infographics.
- **[hacknews-scraper](https://github.com/cclank/hacknews-scraper)** - Mines Hacker News comments and ships AI-curated digests.

### Creative Media & Visual Tools

- **[lanshu-create-ai-presenter-video](https://github.com/cclank/lanshu-create-ai-presenter-video)** - Provider-neutral Codex skill for presenter video production, lip sync, captions, editing, and QA.
- **[lanshu-html2video-skill](https://github.com/cclank/lanshu-html2video-skill)** - Turns web articles into reviewable 1080p videos with structured storyboards and Remotion.
- **[lanshu-animated-architecture-diagram](https://github.com/cclank/lanshu-animated-architecture-diagram)** - Premium animated architecture diagrams with Excalidraw, PNG, and GIF outputs.
- **[cell-architecture-studio](https://github.com/cclank/cell-architecture-studio)** - Interactive 3D cell gallery with GLB rendering, comparison mode, and an AI Tutor panel.
- **[lanshu-awesome-ai-video-kit](https://github.com/cclank/lanshu-awesome-ai-video-kit)** - AI video production kit with 543 prompts, 15 model guides, 7 Claude Skills, and 21 field-tested SOPs.
- **[lanshu-waytovideo](https://github.com/cclank/lanshu-waytovideo)** - Drives Jianying Cloud plus Seedance 2.0 to produce T2V / I2V / V2V runs on autopilot.

### Developer Tools & Ecosystems

- **[dsh-plugin-hub](https://github.com/cclank/dsh-plugin-hub)** - DeepSeek Harness plugin directory with commit-pinned install evidence, version diffs, and risk signals.
- **[tokei](https://github.com/cclank/tokei)** - macOS menu bar app tracking usage, cost, quota, and performance across 18 AI tools.
- **[modelbox](https://github.com/cclank/modelbox)** - OpenAI-protocol proxy for context debugging: mock, passthrough, and capture payloads.
- **[model-ui-arena](https://github.com/cclank/model-ui-arena)** - Standardized arena for comparing LLM UI outputs side by side under shared constraints.
- **[localsign](https://github.com/cclank/localsign)** - Local-first signature tool for images and PDFs; everything runs in the browser.
