<div align="center">

# Hi, I'm chipfighter 👋

**Making AI agents remember more, drift less, and dig deeper.**

I build plugins, skills and harnesses for coding agents like **Claude Code** and **Codex**,<br>and AIGC workflows that turn image and video generation into something you can direct.

<sub>专注 AI Agent 工具链：让 Agent 记得更多、跑偏更少、挖得更深。</sub>

</div>

---

### ⭐ Featured

<table>
  <tr>
    <td width="50%" valign="top">
      <a href="https://github.com/chipfighter/context-attachment-manager"><img src="https://raw.githubusercontent.com/chipfighter/context-attachment-manager/HEAD/plugin/assets/logo.png" width="40" height="40" alt=""></a><br>
      <a href="https://github.com/chipfighter/context-attachment-manager"><b>Context Attachment Manager</b></a><br>
      <sub>Codex · Claude Code plugin</sub>
      <br><br>
      Keeps long, image-heavy Codex and Claude Code chats fast. Earlier images fold into ID placeholders the model fetches back on demand, even after compaction.
      <br><br>
      <sub><b>42.4 MB → 0.12 MB</b> in one Codex request · <b>20/20</b> image questions right after compaction</sub>
    </td>
    <td width="50%" valign="top">
      <a href="https://github.com/chipfighter/lodestar"><picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/chipfighter/lodestar/HEAD/docs/logo-dark.svg"><img src="https://raw.githubusercontent.com/chipfighter/lodestar/HEAD/docs/logo.svg" width="40" height="40" alt=""></picture></a><br>
      <a href="https://github.com/chipfighter/lodestar"><b>Lodestar</b></a><br>
      <sub>Claude Code plugin · Windows client</sub>
      <br><br>
      Choose which skills each Claude Code session loads, and only those. Pick a skill set at the first message; subagents get their own.
      <br><br>
      <sub>Also works with Codex · 中文 / English</sub>
    </td>
  </tr>
</table>

### 🚧 Building now

**[liveops](https://github.com/chipfighter/liveops)** — a local-first, open-source assistant for live-commerce and short-video operations, built around an agent. It records live streams, transcribes them, splits them into per-product segments, reads on-screen prices and offers, and answers operations questions with tools. No account, no backend: your own model and key, on 127.0.0.1.
<br><sub>Early stage · Douyin live pipeline works end to end · TypeScript server and agent · Python workers (Whisper, RapidOCR) · pnpm + uv monorepo</sub>

### 🧰 Agent tooling

- **[coding-discipline](https://github.com/chipfighter/coding-discipline)** — guardrails for AI coding agents: traces bugs with unclear causes and keeps confirmed project decisions across sessions
- **[Radar-Research](https://github.com/chipfighter/Radar-Research)** — a local research agent that reads *every* source in a list you curate (RSS, arXiv, GitHub, HN, Reddit) and cites each line
- **[rag_diff](https://github.com/chipfighter/rag_diff)** — regression testing and debugging CLI for RAG pipelines: context diffing, cached LLM judges, root-cause triage

<!-- skills:start -->
### 🎞️ Skills

The agent skills I use every day in Claude Code and Codex, in four repos by type. <sub>(docs in Chinese)</sub>

- **[aigc-skills](https://github.com/chipfighter/aigc-skills)** — direct AI image and video work, from *what the audience should feel* to storyboards, prompts, image checks and sound
  <br><sub>[long-video-workflow](https://github.com/chipfighter/aigc-skills/tree/main/skills/long-video-workflow) · [aigc-learning-skill](https://github.com/chipfighter/aigc-skills/tree/main/skills/aigc-learning-skill) · [storyboard-preview](https://github.com/chipfighter/aigc-skills/tree/main/skills/storyboard-preview) · [white-model-animation](https://github.com/chipfighter/aigc-skills/tree/main/skills/white-model-animation) · [natural-emotional-performance](https://github.com/chipfighter/aigc-skills/tree/main/skills/natural-emotional-performance) · [image-prompt](https://github.com/chipfighter/aigc-skills/tree/main/skills/image-prompt) · [video-prompt](https://github.com/chipfighter/aigc-skills/tree/main/skills/video-prompt) · [image-spec-check](https://github.com/chipfighter/aigc-skills/tree/main/skills/image-spec-check) · [post-production-sound](https://github.com/chipfighter/aigc-skills/tree/main/skills/post-production-sound)</sub>
- **[video-skills](https://github.com/chipfighter/video-skills)** — stylized short videos made with code (Remotion): recipe cards measured from real work, and scripted breakdowns of reference videos
  <br><sub>[video-style-recipes](https://github.com/chipfighter/video-skills/tree/main/skills/video-style-recipes) · [video-reference-breakdown](https://github.com/chipfighter/video-skills/tree/main/skills/video-reference-breakdown)</sub>
- **[design-skills](https://github.com/chipfighter/design-skills)** — web and app UI with scripted screenshot checks, and logos and icon sets explored with image models, then rebuilt as clean SVG
  <br><sub>[ui-design-direction](https://github.com/chipfighter/design-skills/tree/main/skills/ui-design-direction) · [logo-image-assist](https://github.com/chipfighter/design-skills/tree/main/skills/logo-image-assist)</sub>
- **[coding-skills](https://github.com/chipfighter/coding-skills)** — engineering basics for coding agents: grill the spec before any code, test first, debug from a command that reproduces the bug, keep the codebase maintainable for the next session, and turn your feedback into rules
  <br><sub>[spec-grill](https://github.com/chipfighter/coding-skills/tree/main/skills/spec-grill) · [test-first](https://github.com/chipfighter/coding-skills/tree/main/skills/test-first) · [bug-diagnosis](https://github.com/chipfighter/coding-skills/tree/main/skills/bug-diagnosis) · [arch-review](https://github.com/chipfighter/coding-skills/tree/main/skills/arch-review) · [session-retro](https://github.com/chipfighter/coding-skills/tree/main/skills/session-retro) · [agent-doc-writing](https://github.com/chipfighter/coding-skills/tree/main/skills/agent-doc-writing) · [engineering-autonomy](https://github.com/chipfighter/coding-skills/tree/main/skills/engineering-autonomy)</sub>

<!-- skills:end -->

### 🧩 Full-stack agent apps

- **[Agentic Tutor](https://github.com/chipfighter/gaokao_tutor)** — a multi-agent exam-prep assistant. A small router model hands each question to a tutoring, planning or emotional-support agent; study plans go through a drafter-vs-reviewers loop, then pause for the student to approve or edit.
  <br><sub>Next.js · Tailwind · React Flow ⇄ SSE ⇄ FastAPI · LangGraph · Docker Compose</sub>
- **[Spy Among Us](https://github.com/chipfighter/SpyAmongUs)** — a real-time multiplayer party game with LLM players that speak, vote and bluff. Rooms, timed rounds, voting, a private spy channel and an admin panel. My graduation project.
  <br><sub>Vue 3 · Pinia · Vite ⇄ WebSocket ⇄ FastAPI · Redis · MongoDB · JWT</sub>

### 🤝 Open source

- **[kagent-dev/kagent](https://github.com/kagent-dev/kagent)** (cloud-native agentic AI) — UI form-validation tests ([#3017](https://github.com/kagent-dev/kagent/pull/3017)) and mock-mode docs ([#2998](https://github.com/kagent-dev/kagent/pull/2998))
- Listed in [awesome-ai-plugins](https://github.com/hashgraph-online/awesome-ai-plugins), [awesome-codex-plugins](https://github.com/hashgraph-online/awesome-codex-plugins) and [up-for-grabs.net](https://github.com/up-for-grabs/up-for-grabs.net)
