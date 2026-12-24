# ModelMule vs Antseed: attribution case, receipts

## Timeline (public, verifiable)

| Date | Event | Evidence |
|---|---|---|
| 2026-05-25 | ModelMule repo last pushed to main: local control panel, provider routing, local key storage, per-tool profiles, usage/failback view | github.com/meinzeug/modelmule, commit 50ee1a6 |
| 2026-12-24 | Antseed gateway docs live: local gateway :8379, API keys, budgets, routing policies, console, request log | antseed.com/docs/gateway, skill.md |

## Overlap (the gateway layer)

| Feature | ModelMule (May) | Antseed gateway (Dec) |
|---|---|---|
| Local loopback control panel | README, 127.0.0.1:43110 | 127.0.0.1:8379 console |
| OpenAI-compatible local endpoint | /v1 | /v1 |
| API keys managed locally, not shown in plaintext | README bullet | key create, budgets |
| Route between providers by profile | core feature | routing policies + presets |
| Per-tool configuration (Codex, Claude Code, etc.) | core feature | integrations pages |
| Usage and fallback visibility | core feature | request log |

## Not claimed as ours

- P2P seller discovery (DHT), USDC payment channels, on-chain settlement,
  seller reputation, ANTS rewards. These are Antseed's own work.

## Request

If the gateway's shape was informed by ModelMule (public since May 2026),
we ask for a one-line attribution in the gateway docs. No other claim is made.
