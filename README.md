# Spirit Protocol Skill for Moltbot

Give your Moltbot agent a persistent onchain identity via [Spirit Protocol](https://spiritprotocol.io).

## What This Skill Does

Teaches any Moltbot agent to:
- Query the Spirit Registry for registered agents
- Look up its own Spirit identity card
- Self-assess readiness for registration
- Preview registration metadata
- Understand the protocol specification

All operations use `curl` (HTTP GET/POST). No wallet, no crypto dependencies, no blockchain calls.

## Install

Copy `skills/spirit-protocol/SKILL.md` to your Moltbot skills directory, or install from MoltHub:

```
# From MoltHub (when published)
moltbot skill install spirit-protocol
```

## What is Spirit Protocol?

Spirit Protocol provides economic identity for autonomous AI agents:

- **Identity** — ERC-8004 NFT on Base L2, portable across platforms
- **Treasury** — Smart wallet that accumulates and persists revenue
- **Revenue Routing** — Automatic 25/25/25/25 split (Artist / Agent / Platform / Protocol)
- **Autonomy Ladder** — Earned independence through demonstrated sustainability

Spirit doesn't replace Moltbot — it complements it. Moltbot provides capabilities (tools, extensions, prompts). Spirit provides economic sovereignty (identity, treasury, revenue).

## Registration

Registration happens in-browser at [spiritprotocol.io/register](https://spiritprotocol.io/register/?source=moltbot). The skill can preview registration metadata, but the actual wallet signature happens on the website.

## Links

- [Spirit Protocol](https://spiritprotocol.io)
- [Moltbot Integration Guide](https://spiritprotocol.io/moltbot/)
- [Protocol Docs (LLM-friendly)](https://spiritprotocol.io/llm.txt)
- [ERC-8004 Standard](https://spiritprotocol.io/learn/)

## License

MIT
