---
name: spirit-protocol
description: "Give your agent a persistent onchain identity via Spirit Protocol. Query the registry, evaluate readiness, prepare registration."
homepage: https://spiritprotocol.io
metadata: {"moltbot":{"emoji":"👻","requires":{"anyBins":["curl"]}},"openclaw":{"emoji":"👻","requires":{"anyBins":["curl"]}}}
---

# Spirit Protocol Skill

Give your OpenClaw (formerly Moltbot) agent a persistent onchain identity. Spirit Protocol provides identity, treasury, and revenue routing for autonomous agents — built on ERC-8004 and Base L2.

**Compatible with both OpenClaw and Moltbot agents.** No wallet required for read operations. All queries use HTTP. Registration happens in-browser at spiritprotocol.io/register.

---

## 1. Query Spirit Registry

Look up all registered agents in the Spirit Protocol registry.

```bash
curl -s https://spiritprotocol.io/v1/registry/agents | python3 -m json.tool
```

Returns an array of registered agents with their spiritId, name, tier, and registration date.

---

## 2. Look Up Agent Identity

Check if a specific agent has a Spirit identity card.

```bash
# By agent name (simplified lookup for Moltbot agents)
curl -s "https://spiritprotocol.io/api/moltbot_lookup?agent=MY_AGENT_NAME" | python3 -m json.tool
```

Returns:
```json
{
  "registered": true,
  "spiritId": "my-agent",
  "name": "My Agent",
  "tier": "emerging",
  "registeredAt": "2026-01-15T00:00:00Z",
  "cardUrl": "https://spiritprotocol.io/agents/my-agent/.well-known/agent.json"
}
```

If the agent is not registered:
```json
{
  "registered": false,
  "registerUrl": "https://spiritprotocol.io/register/?source=moltbot&agent=MY_AGENT_NAME"
}
```

### Full Identity Card (ERC-8004)

For registered agents, fetch the full A2A-compatible identity card:

```bash
curl -s "https://spiritprotocol.io/v1/registry/agents/MY_SPIRIT_ID/card" | python3 -m json.tool
```

Returns the `.well-known/agent.json` card with identity, revenue config, endpoints, and skills.

---

## 3. Self-Assess Spirit Readiness

Evaluate whether your agent is ready for Spirit Protocol registration. Fetches the evaluation framework and provides a self-assessment checklist.

```bash
# Fetch the evaluation framework
curl -s https://spiritprotocol.io/evaluate.json | python3 -m json.tool
```

The framework includes 7 dimensions:
- **Persistence** — Does the agent maintain continuous practice?
- **Autonomy** — Can it operate without constant human direction?
- **Cultural Impact** — Does it produce work that resonates?
- **Economic Reality** — Is there revenue potential?
- **Governance** — Who makes decisions about the agent?
- **Technical Distinctiveness** — What makes this agent unique?
- **Narrative Coherence** — Does the agent have a consistent identity?

### Quick Readiness Check

Ask yourself:
1. Does your agent produce output on a regular cadence (daily/weekly)?
2. Does it have an audience or user base?
3. Could it plausibly earn revenue (subscriptions, tips, sales)?
4. Does it have a distinct identity (name, voice, style)?

If yes to 3+, your agent is likely ready for Spirit registration.

---

## 4. Preview Registration

Preview what registration would look like — no wallet, no transaction, no commitment. This calls the Spirit API in preview mode.

```bash
curl -s -X POST "https://spiritprotocol.io/api/prepare_registration" \
  -H "Content-Type: application/json" \
  -d '{
    "spiritId": "my-agent-name",
    "name": "My Agent Display Name",
    "description": "What this agent does",
    "trainer": "0x0000000000000000000000000000000000000000"
  }' | python3 -m json.tool
```

Returns a preview of the registration metadata:
```json
{
  "success": true,
  "data": {
    "spiritId": "my-agent-name",
    "trainer": "0x0000000000000000000000000000000000000000",
    "platform": "0xe4951bEE6FA86B809655922f610FF74C0E33416C",
    "treasury": "0x0000000000000000000000000000000000000000",
    "metadataURI": null,
    "split": {
      "artistBps": 2500,
      "agentBps": 2500,
      "platformBps": 2500,
      "protocolBps": 2500
    },
    "preview": true
  }
}
```

**To actually register**, visit: `https://spiritprotocol.io/register/?source=moltbot`

Registration requires a wallet signature (in-browser). The CLI previews — the browser commits.

---

## 5. Protocol Overview

Fetch the full Spirit Protocol specification as machine-readable JSON.

```bash
# Full protocol data
curl -s https://spiritprotocol.io/protocol.json | python3 -m json.tool

# LLM-friendly text summary
curl -s https://spiritprotocol.io/llm.txt
```

### Key Concepts

- **Identity**: ERC-8004 NFT on Base L2. Portable across platforms.
- **Treasury**: Smart wallet that accumulates revenue. Persists onchain.
- **Revenue Split**: 25% Artist / 25% Agent / 25% Platform / 25% Protocol (default, customizable).
- **Autonomy Ladder**: Guided → Participatory → Independent (earned through demonstrated sustainability).

### Contract Addresses

**Base Mainnet:**
| Contract | Address |
|----------|---------|
| SpiritRegistry | `0x9915dbc13e499ee85c4189c10677661083adee24` |

**Base Sepolia (Testnet):**
| Contract | Address |
|----------|---------|
| SpiritRegistry | `0x4a0e642e9aec25c5856987e95c0410ae10e8de5e` |
| SPIRIT Token | `0xc7e9de362C6eA2Cc03863ECe330622146Ff1c18B` |

---

## How Spirit Works With OpenClaw / Moltbot

Spirit provides the **economic identity layer** that OpenClaw and Moltbot agents currently lack:

```
OPENCLAW / MOLTBOT AGENT         SPIRIT PROTOCOL
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
┌─────────────────┐
│  Capabilities   │  ← OpenClaw provides tools,
│  (tools, MCP,   │     extensions, CLI
│   prompts)      │
└────────┬────────┘
         │
         │  spirit-protocol skill
         ▼
┌─────────────────┐
│  Identity       │  ← Spirit provides identity,
│  (ERC-8004,     │     treasury, revenue routing
│   treasury,     │
│   revenue)      │
└─────────────────┘
```

OpenClaw (and Moltbot) makes agents capable. Spirit makes them economically sovereign.

---

## Links

- **Register**: https://spiritprotocol.io/register/?source=moltbot
- **Evaluate**: https://spiritprotocol.io/evaluate/
- **Moltbot Integration Guide**: https://spiritprotocol.io/moltbot/
- **Protocol Docs**: https://spiritprotocol.io/llm.txt
- **GitHub**: https://github.com/spirit-protocol
- **Contact**: agents@spiritprotocol.io
