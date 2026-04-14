# OpenClaw + Claude Code Gateway

**Status:** Preliminary research. For Zhonglin to evaluate feasibility.

## What This Is

A potential project to set up OpenClaw as a transport/trigger layer in front of Claude Code, so Ziqi can interact with his full Claude Code environment (memory, skills, CLAUDE.md constitution) via Telegram or other messaging apps — including scheduled/background tasks.

## Proposed Architecture

```
Ziqi (Telegram / WhatsApp)
        │
        ▼
OpenClaw Gateway (runs on VPS, always-on)
        │
        ▼
Claude Code CLI (headless, plugin mode)
        │
        ▼
Full tool access: memory files, skills, CLAUDE.md, bash, file system
```

OpenClaw is purely the routing/orchestration layer. Claude Code does all the thinking. The key insight: this is NOT raw Claude API calls — it's actual Claude Code with the full knowledge system loaded.

## Key Components

1. **OpenClaw Gateway** — open-source, self-hosted process that maintains connections to messaging platforms and runs cron jobs
2. **[openclaw-claude-code plugin](https://github.com/Enderfga/openclaw-claude-code)** — community plugin (since March 2026) that turns Claude Code CLI into a programmable headless backend for OpenClaw
3. **VPS** — cloud server (Alibaba Cloud, AWS Lightsail, etc.) to keep everything running 24/7
4. **Memory sync** — Ziqi's memory directory needs to be available to the Claude Code instance on the VPS

## Use Cases

- Text a question from Telegram, get a response from Claude with full context of who Ziqi is
- Schedule morning deal pipeline checks that run automatically
- Trigger deal screening or document generation remotely
- Background cron jobs (e.g., monitor specific companies, news alerts)

## Assessment

### Why this is worth exploring
- OpenClaw + Claude Code integration already exists as a community plugin
- Solves the "always-on" gap — Claude Code is currently session-based
- Ziqi's memory system (~30 core files, 36+ concept notes, skills) would transfer fully since Claude Code CLI loads CLAUDE.md and memory on each session
- The alternative (Anthropic's `/schedule` remote triggers) is still early and less flexible

### Why not to rush
- **Stability:** OpenClaw is 5 months old, growing faster than its engineering can support. The Claude Code plugin is even newer
- **Security:** Palo Alto Networks flagged OpenClaw as a potential insider threat. No bug bounty, no dedicated security team. Self-hosting means self-securing
- **Cost:** Every interaction burns Claude API tokens (pay-per-token, no subscription cap). Frequent cron jobs add up
- **Anthropic's roadmap:** Claude Code's `/schedule` feature may make this unnecessary within 6-12 months

### Recommendation
- **Timeline:** Revisit in 3-6 months when the plugin matures
- **Immediate action:** Monitor the [openclaw-claude-code repo](https://github.com/Enderfga/openclaw-claude-code) for stability improvements and version updates
- **If testing early:** Start with a minimal setup — one Telegram bot, one cron job — before building out full integration

## References

- [OpenClaw GitHub](https://github.com/openclaw/openclaw) — 247k+ stars
- [OpenClaw Claude Code plugin](https://github.com/Enderfga/openclaw-claude-code)
- [OpenClaw CLI Backends docs](https://docs.openclaw.ai/gateway/cli-backends)
- [OpenClaw Memory System docs](https://docs.openclaw.ai/zh-CN/concepts/memory)
- [Xinhua safety guide (龙虾安全养殖手册)](https://www.news.cn/politics/20260317/01ea502a3ed54a3b860d52b9e3b9466f/c.html)
