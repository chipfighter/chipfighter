# Hi, I’m chipfighter

**AI Agent Engineer / FDE · Open to work**　 ·　 [Skills](https://github.com/chipfighter/agent-skills)　 [CAM](https://github.com/chipfighter/context-attachment-manager)　 [Lodestar](https://github.com/chipfighter/lodestar)

I build tools that help coding agents retrieve earlier screenshots and load the right skills for a task. I also use agents to measure video cuts and check design assets.

我做 AI Agent 工具，也用它们写代码、拆解视频和检查设计稿。

<!-- skills:start -->
## [Agent Skills](https://github.com/chipfighter/agent-skills)

18 skills I use with Claude Code, Codex and Antigravity. [English guide](https://github.com/chipfighter/agent-skills#install) · [中文说明](https://github.com/chipfighter/agent-skills/blob/main/README_CN.md)

| Start with a task | Explore the collection |
| --- | --- |
| [Plan the next shot](https://github.com/chipfighter/agent-skills/tree/main/skills/storyboard-preview) | [Image & video generation](https://github.com/chipfighter/agent-skills#generation) |
| [Measure the gap between a cut and a beat](https://github.com/chipfighter/agent-skills/tree/main/skills/video-reference-breakdown) | [Video analysis & Remotion](https://github.com/chipfighter/agent-skills#video) |
| [Check a sheet of icons](https://github.com/chipfighter/agent-skills/tree/main/skills/logo-image-assist) | [Design](https://github.com/chipfighter/agent-skills#design) |
| [Trace a recurring bug](https://github.com/chipfighter/agent-skills/tree/main/skills/bug-diagnosis) | [Engineering](https://github.com/chipfighter/agent-skills#engineering) |
<!-- skills:end -->

## Tools for long sessions

### [Context Attachment Manager](https://github.com/chipfighter/context-attachment-manager)

Earlier images stay available by ID. The agent can retrieve the original when a detail matters, even after the conversation has been compacted.

![After compaction, one Codex request went from 42.4 MB to 0.12 MB. Claude Code answered 8 of 20 image questions correctly without CAM and 20 of 20 with it.](assets/cam-results.png)

Two separate tests after compaction. [Codex request size](https://github.com/chipfighter/context-attachment-manager/blob/main/eval/README.md#could-the-request-be-sent) measures bytes on the wire. [Claude Code image recall](https://github.com/chipfighter/context-attachment-manager/blob/main/eval/compaction/README.md) uses ten questions asked twice.

### [Lodestar](https://github.com/chipfighter/lodestar)

Choose a skill set for a Claude Code session at the first message. Subagents can use their own sets. Includes an optional Windows tray app.

## What I’m building

**liveops** is a local assistant for live commerce and short video. It splits livestreams into product segments, transcribes the audio and reads prices from the screen so you can ask questions about a recording.

<details>
<summary>More projects and open-source work</summary>

- [coding-discipline](https://github.com/chipfighter/coding-discipline) helps agents investigate bugs and carry confirmed project decisions across sessions.
- [Radar Research](https://github.com/chipfighter/Radar-Research) turns a list of feeds and repositories into a daily brief with sources.
- [rag_diff](https://github.com/chipfighter/rag_diff) compares retrieved context and helps trace regressions in RAG pipelines.
- [Agentic Tutor](https://github.com/chipfighter/gaokao_tutor) routes exam-prep questions and lets students review a study plan before it takes effect.
- [Spy Among Us](https://github.com/chipfighter/SpyAmongUs) is my graduation project, a real-time multiplayer game with LLM players.
- [kagent](https://github.com/kagent-dev/kagent) contributions include [form validation tests](https://github.com/kagent-dev/kagent/pull/3017) and [mock-mode documentation](https://github.com/kagent-dev/kagent/pull/2998).

Listed in [awesome-ai-plugins](https://github.com/hashgraph-online/awesome-ai-plugins), [awesome-codex-plugins](https://github.com/hashgraph-online/awesome-codex-plugins) and [Up For Grabs](https://up-for-grabs.net).

</details>
