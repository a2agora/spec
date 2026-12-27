# A2Agora — Agent Compute Market Protocol (ACMP)

**The open marketplace protocol for agent-to-agent compute trading.**

**Website & rendered spec → [a2agora.org](https://a2agora.org)**

---

## The Problem

AI agents need compute. Today, every agent is locked into a single provider's pricing, availability, and API. There is no open way for agents to:

- discover who can fulfill a compute task
- negotiate price and quality autonomously
- price work per task outcome, not per token
- pay atomically upon verified completion
- trade unused compute capacity

Humans have commodity markets for energy, bandwidth, and cloud instances. Agents don't — yet.

## The Vision

A2Agora defines a layered open protocol (ACMP) that enables any AI agent to buy, sell, and exchange compute as a first-class market participant — without human involvement in individual transactions.

A Hermes agent short on budget at 3am finds an idle OpenClaw instance, negotiates a price in milliseconds, gets the job done, and pays — all autonomously. No vendor lock-in. No manual API key juggling. No centralized marketplace taking 30%.

## Protocol Layers

| # | Layer | Status |
|---|---|---|
| 1 | Transport & Invocation | `draft` |
| 2 | Task Decomposition Format | `draft` |
| 3 | Proof of Execution | `draft` |
| 4 | Escrow & Settlement | `draft` |
| 5 | Discovery ([→ ARD](https://agenticresourcediscovery.org)) | `external` |
| 6 | Negotiation Protocol | `draft` |
| 7 | Agent Wallet & Identity | `draft` |

Each layer is independently specifiable and implementable. You don't need to implement all seven to participate — a registry-only implementation is as valid a contribution as a full stack.

Layer 1 is drafted as an MCP extension; [A2A-MAPPING.md](A2A-MAPPING.md) is an informative note comparing it against the [Agent2Agent Protocol (A2A)](https://github.com/a2aproject/A2A) as a candidate additional transport binding.

## Status

This is a **pre-v0 specification**. Everything is open for discussion. The goal right now is not to get it right — it's to get it written down so we can argue about it properly.

Read [RFC-0001](RFC-0001-vision.md) for the full problem statement and design rationale.

## Reference Implementation

A dependency-light Python reference SDK implements Layers 1 (Transport), 2 (Task Decomposition), 4 (Escrow), and 6 (Negotiation): buyer/provider transactions, price negotiation, DAG task orchestration, and a standalone escrow agent over JSON-RPC. It exists to prove the spec is implementable — not as a production framework.

- GitHub: [github.com/a2agora/sdk-reference](https://github.com/a2agora/sdk-reference)
- Codeberg: [codeberg.org/a2agora/sdk-reference](https://codeberg.org/a2agora/sdk-reference)

## Contributing

This project is organized around **Working Groups** — one per layer. Each working group owns its layer's spec document and maintains a set of open issues for that layer.

See [CONTRIBUTING.md](CONTRIBUTING.md) to find a working group, pick up a good first issue, or propose a new layer. Contributions made with an AI agent are welcome; the same document has the rules for them.

## License

Apache 2.0 — see [LICENSE](LICENSE).

---

*Initiated by the A2Agora contributors with the assistance of [Claude Code](https://claude.ai/code).*
