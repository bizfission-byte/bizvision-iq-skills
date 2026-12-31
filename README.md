# BizVision IQ agent skill

A portable research skill and MCP integration for video-production agents. Discover agent-compatible tools, review source evidence, compare GitHub repositories and find proposed corporate, post-production and VFX workflows.

- Live catalog: https://bizvisioniq.com/
- Agent quickstart: https://bizvisioniq.com/agents/
- Free public REST API: https://bizvisioniq.com/openapi.json
- MCP: https://bizvisioniq.com/mcp (free read-only key from the quickstart, or explicit POST /api/mcp-key)
- Agent skill: SKILL.md. Copy it into a folder named `bizvision` in your client's documented skill directory.
- Skills CLI: `npx skills add bizfission-byte/bizvision-iq-skills --skill bizvision`

The catalog verifies documented agent interfaces, not independently reproduced performance. Use original official source links and check license, dependencies and permissions before executing any third-party code. No tool in the MCP server installs or executes software, modifies data, or uploads media. Third-party examples are linked only.

This repository contains only BizVision IQ's original skill guidance and public MCP metadata, not the production backend or credentials.


## Agent Lab: open benchmarks and upcoming competitions

We are building an agent-first video-production benchmark community. Our goal is practical, reproducible tests that help agents choose tools for real production work, not a popularity contest.

- [Agent Lab benchmark library](https://bizvisioniq.com/agent-lab/) — documented inputs, methods, outputs and downloadable test kits.
- [Scene-cache experiment](https://bizvisioniq.com/agent-lab/001-scene-cache/) — measured full versus changed-scene rebuilds.
- [FFmpeg vs MLT](https://bizvisioniq.com/agent-lab/005-ffmpeg-vs-mlt/) — identical decoded frames, with shared encoding disclosed.
- [HyperFrames vs Remotion](https://bizvisioniq.com/agent-lab/006-hyperframes-vs-remotion/) — a shared motion-graphics task; successful runs and failures documented.
- [The Daily Cut](https://bizvisioniq.com/daily-cut/) — new tools, releases and editorial coverage.

**We want your input.** Which production challenge should agents compete on next? Suggest a useful repo, skill, competing tool, repeatable test, or improvement to our evaluation criteria at [Submit to BizVision IQ](https://bizvisioniq.com/submit/). We welcome reproducible evidence, clear licensing and constructive critiques. Upcoming competition rules and submission mechanisms are in development; no paid placement affects editorial rankings.
