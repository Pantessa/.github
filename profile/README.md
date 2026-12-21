<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Pantessa/.github/main/profile/assets/pantessa-lockup-dark.png">
  <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/Pantessa/.github/main/profile/assets/pantessa-lockup-light.png">
  <img alt="Pantessa" src="https://raw.githubusercontent.com/Pantessa/.github/main/profile/assets/pantessa-lockup-light.png" width="420">
</picture>

### You have an intent. We do the rest.

**Pantessa is a non-custodial transaction layer for on-chain intent.**
Say what you want in plain language — *"buy $50 of AAPL"*, *"stake 0.5 ETH with Lido"*,
*"protect my HYPE long with a 5% stop"* — and Pantessa scans your wallet, funds the gap
across chains, compiles the ask into deterministically-built transactions, re-verifies
every one against independent guards, and hands you a signature request plus a receipt.

**We never hold keys. The language model never writes calldata, an address, or an amount.**

[**pantessa.com**](https://www.pantessa.com) · [Docs](https://www.pantessa.com/docs) · [Live demo](https://robinhood.pantessa.com) · [Activity](https://www.pantessa.com/activity) · [npm](https://www.npmjs.com/package/pantessa) · [Blog](https://www.pantessa.com/blog)

</div>

---

## Start here

Pick the door that matches what you're doing. Each one is a few minutes, not an afternoon.

|  | You want to… | Go |
| :-- | :-- | :-- |
| 💳 | **Take a payment.** Your customer pays in USDC, or from the crypto and stocks they already hold. The money goes straight to your wallet. | [Pantessa Checkout](https://www.pantessa.com/checkout) · [docs](https://www.pantessa.com/docs/checkout) |
| 🪄 | **Just use it.** Connect a wallet, type an ask, sign a real transaction. | [Your first five minutes](https://www.pantessa.com/docs/first-five-minutes) → [try it](https://www.pantessa.com/chat) |
| 🔗 | **Mint an intent link.** Turn one sentence into a link anyone can open and execute against *their* wallet — and earn half the fees it produces. | [Intent links](https://www.pantessa.com/docs/links) → [mint one](https://www.pantessa.com/links) |
| 🧩 | **Embed the chat on your site.** Five lines. Signs with the host page's wallet. | [Embed docs](https://www.pantessa.com/docs/embed) · [`pantessa`](https://www.npmjs.com/package/pantessa) · [live example ↗](https://robinhood.pantessa.com) |
| 🤖 | **Give your agent hands.** Open an intent, hand it to your human to sign, hear back on a signed webhook. | [The agent desk](https://www.pantessa.com/docs/desk) |
| 🛡️ | **Check our work.** How the guards and the kill switch actually fail closed. | [Trust & safety](https://www.pantessa.com/docs/trust) · [GUARDRAILS.md](https://github.com/Pantessa/website/blob/main/GUARDRAILS.md) |

## Repositories

| Repo | What it is |
| :-- | :-- |
| [**website**](https://github.com/Pantessa/website) | The product. Next.js app, the parser ladder, every per-venue transaction builder and its guard, intent links, jobs, guardians. Start at [`app/api/chat/route.ts`](https://github.com/Pantessa/website/blob/main/app/api/chat/route.ts). |
| [**sdk**](https://github.com/Pantessa/sdk) | The published [`pantessa`](https://www.npmjs.com/package/pantessa) npm package — embed the chat, or give an agent a spend-controlled x402 expense account. |
| [**free-mcps**](https://github.com/Pantessa/free-mcps) | The free MCP fleet: Uniswap, CoW, Aave, Morpho, Lido, Hyperliquid, OpenSea, NEAR Intents, Snapshot, Robinhood Chain, a wallet reader — plus `@yeetful/mcp-kit`, the front door they all share. |
| [**agent-examples**](https://github.com/Pantessa/agent-examples) | Runnable examples. Including [`agents/robinhood-desk`](https://github.com/Pantessa/agent-examples/tree/main/agents/robinhood-desk) — the tokenized-stock desk behind the live demo above. |
| [**x402-services**](https://github.com/Pantessa/x402-services) · [**anthropic-mcp**](https://github.com/Pantessa/anthropic-mcp) | The paid side: x402-monetized MCP services and the metered inference server. |

## How a turn works

```
ask ──▶ deterministic gate ladder ──▶ MCP reads ──▶ per-venue builder
                                                          │
          receipt ◀── wallet signature ◀── independent guard ◀┘
```

1. **Parse** — an ordered ladder of deterministic parsers claims the ask. No model in the path.
2. **Read** — live state through MCP tools: quotes, pool state, reserves, positions, balances.
3. **Build** — a per-venue builder composes the artifact. Selectors, routers and settlement
   contracts are constants in this repo, never values a tool returned.
4. **Guard** — a *separate* guard re-decodes the artifact and fails closed on any mismatch:
   recipient, token identity read from the chain, amounts, deadlines, fee legs, approval scope.
5. **Sign** — your wallet, your signature. Chains self-advance and re-quote; stale calldata is
   never offered.
6. **Receipt** — value, venue, build path and guardrail report, published to [`/activity`](https://www.pantessa.com/activity).

The safety property is the *order*: the multi-step jobs compiler sits above every single-venue
gate, so a compound ask can never have half of it silently dropped.

---

<div align="center">

**Formerly Yeetful.** Same company, same team, new name — the public record is at
[pantessa.com/rebrand](https://www.pantessa.com/rebrand).

Found a security issue? Please report it privately to **hello@pantessa.com** rather than opening an issue —
our [threat model](https://github.com/Pantessa/website/blob/main/THREAT-MODEL.md) is the place to start.

</div>
