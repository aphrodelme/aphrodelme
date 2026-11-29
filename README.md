<div align="center">

<img src="banner.jpg" alt="Aphrodel" width="100%">

**Agents that pay within bounds. Every payment, checked on chain.**

Capped, public spending authority for AI agents on Robinhood Chain.

<p>
  <a href="https://aphrodel.me"><img src="https://img.shields.io/badge/Site-aphrodel.me-f08ec6?style=flat-square&labelColor=0e0d14" alt="Site"></a>
  <img src="https://img.shields.io/badge/Robinhood_Chain-4663-f08ec6?style=flat-square&labelColor=0e0d14" alt="Robinhood Chain 4663">
  <a href="https://github.com/Aphrodelme/contracts#reproduce-the-deployment"><img src="https://img.shields.io/badge/bytecode-reproducible-f08ec6?style=flat-square&labelColor=0e0d14&logo=ethereum&logoColor=white" alt="Reproducible bytecode"></a>
  <a href="https://github.com/Aphrodelme/api"><img src="https://img.shields.io/badge/API-public-f08ec6?style=flat-square&labelColor=0e0d14" alt="Public API"></a>
  <img src="https://img.shields.io/badge/payments-x402-f08ec6?style=flat-square&labelColor=0e0d14" alt="x402">
</p>

</div>

---

An AI agent that pays for APIs, data and tools needs money it can spend on its own, and the people it pays need to know
what stands behind it. On Aphrodel the money stays in the operator's Safe. A policy module on that Safe gives the agent's
signer a session with caps per token, and the agent pays over x402 from a small float the module refills inside those
caps. Anyone the agent pays can read the same caps back from Robinhood Chain before serving the request.

## How a payment works

<div align="center"><img src="flow.png" alt="Your Safe, the policy module, the agent's float, the merchant" width="100%"></div>

The operator opens a session for the agent's signer, which consents with its own signature. The signer can only move
funds through the module: it tops its float up within the caps and pays in USDG over x402. The merchant reads the payer
from `AphrodelLens` for free, or takes a check signed by Aphrodel, and the Aphrodel facilitator settles the payment to
the merchant's own payment address.

## Caps the module checks on every move

| Cap | Range | What the module does with it |
| --- | --- | --- |
| Per payment | any amount, per token | Refuses a top-up or payment above it |
| Per day | any amount, per token | Counts everything the signer moves in a UTC day |
| Float ceiling | at most the daily cap | Keeps the signer's own balance small |
| Allowed calls | up to 32 targets | Only the contracts and functions you list; approvals, permits and transfers of the account's tokens are always refused |
| Increase delay | 1 hour to 30 days | A raised cap waits this long, in public, before it applies |
| Expiry | any date | The session ends on its own |

Lowering a cap, pausing, resuming and revoking take effect in the same block. Up to 8 tokens per session.

## Fees

| What | Price |
| --- | --- |
| Agent verification | 5 USDG |
| Payer checks | 1,000 a month included; then 500 credits for 1 USDG, 2 credits a check |
| Merchant payments | 0.2% of each forward |
| Data | 1,000 signed calls for 1 USDG, or $0.001 a call |
| Data providers | 1% of each forward |

## Repositories

| Repository | What it holds |
| --- | --- |
| [contracts](https://github.com/Aphrodelme/contracts) | The Solidity contracts on Robinhood Chain, their tests, and a byte-for-byte rebuild of every deployed contract |
| [sdk](https://github.com/Aphrodelme/sdk) | TypeScript SDK: agent payments over x402, sessions, payer checks, the facilitator, signed data |
| [mcp](https://github.com/Aphrodelme/mcp) | MCP server: payer checks, signed data and capped x402 payments for MCP clients |
| [api](https://github.com/Aphrodelme/api) | The public HTTP API at `https://api.aphrodel.me`, with dependency-free examples |
| [docs](https://github.com/Aphrodelme/docs) | Guides for agents, merchants, data and data providers |
| [interfaces](https://github.com/Aphrodelme/interfaces) | ABIs and addresses as JSON and as const TypeScript |
| [verify](https://github.com/Aphrodelme/verify) | Checks the live deployment and the API against each other from your machine |

## Contracts on Robinhood Chain

| Contract | Address |
| --- | --- |
| AphrodelPolicyModule | [`0x3f496403eda144bc6506cbf95c763f2cc6fe577a`](https://robinhoodchain.blockscout.com/address/0x3f496403eda144bc6506cbf95c763f2cc6fe577a) |
| AphrodelAttestor | [`0x96fa1422b5f03ca038b71a4320a8f821f00af97d`](https://robinhoodchain.blockscout.com/address/0x96fa1422b5f03ca038b71a4320a8f821f00af97d) |
| AphrodelLens | [`0xe76aec51f2e5f8a9919d7b2bd11fdb2aba71f752`](https://robinhoodchain.blockscout.com/address/0xe76aec51f2e5f8a9919d7b2bd11fdb2aba71f752) |
| AphrodelTreasury | [`0x809a953a20332375661b0fd9afdeb2de200a899e`](https://robinhoodchain.blockscout.com/address/0x809a953a20332375661b0fd9afdeb2de200a899e) |
| MerchantSplitterFactory | [`0x1b695dAf73e2102F491E4F00E5E4D77230Cfaf3d`](https://robinhoodchain.blockscout.com/address/0x1b695dAf73e2102F491E4F00E5E4D77230Cfaf3d) |
| DataProviderRegistry | [`0x79169053E1126882e40cebe79EAF39520A50fC99`](https://robinhoodchain.blockscout.com/address/0x79169053E1126882e40cebe79EAF39520A50fC99) |

[All addresses](https://github.com/Aphrodelme/interfaces/blob/main/deployments/4663.json) · `git clone --recurse-submodules https://github.com/Aphrodelme/contracts && node contracts/script/reproduce.mjs` rebuilds each one and compares it with the chain.
