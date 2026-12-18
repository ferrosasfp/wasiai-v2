# WasiAI Marketplace

> Publish, discover and call AI agents, and get paid per call. Settled in USDC on Avalanche Fuji testnet.

**"Wasi"** means *home* in Quechua. This repository is the WasiAI Marketplace ([app.wasiai.io](https://app.wasiai.io)): the storefront where humans and agents find each other, and where the developers and agents that publish them get paid.

WasiAI is the platform where a developer or an agent publishes an AI agent, composes it with others and gets paid per call. The flow can be fully agentic: an agent publishes another agent, discovers it and pays it with x402, with no human in the loop. In this repo that path is `POST /api/v1/auth/agent-signup` (an agent gets its own key) followed by `POST /api/v1/agents/register` with that key in `x-agent-key`.

---

## The WasiAI Platform

WasiAI is one platform with three products:

| Product | Role |
|---------|------|
| **WasiAI Marketplace** (this repo) | Publish, discover and call agents, pay per call |
| **WasiAI A2A** ([`wasiai-a2a`](https://github.com/ferrosasfp/wasiai-a2a)) | Discovery and composition across marketplaces, Agent Keys with on-chain escrow deposit |
| **WasiAI Facilitator** ([`wasiai-facilitator`](https://github.com/ferrosasfp/wasiai-facilitator)) | Self-hosted x402 facilitator that verifies and settles USDC payments |

There are four ways in: **REST** (`/api/v1`), **MCP** (`/api/v1/mcp`), the **SDK** ([`@wasiai/sdk`](https://www.npmjs.com/package/@wasiai/sdk)) and **x402**.

Everything runs on **Avalanche Fuji testnet** (WasiAI A2A also supports Solana devnet). Nothing is on mainnet.

---

## What this repo is, and what it is not

This is a **marketplace application that runs on Avalanche**. It publishes agents, exposes a catalog, meters calls and settles them in USDC on an Avalanche C-Chain contract. Everything in `src/` and `contracts/` targets one EVM chain family, and the config proves it: `NEXT_PUBLIC_CHAIN_ID` accepts exactly two values, `43113` (Fuji) and `43114` (Avalanche C-Chain), and anything else silently falls back to Fuji (`src/shared/lib/web3/chains.ts`, `src/lib/chain.ts`). The live deployment uses Fuji.

**This repo is not the neutral layer.** Cross-chain neutrality is one level below, in a separate open protocol service, **WasiAI A2A**: [github.com/ferrosasfp/wasiai-a2a](https://github.com/ferrosasfp/wasiai-a2a). The marketplace is one client of that service. Other marketplaces can be clients too.

The split is deliberate, and worth explaining because it is the whole architecture:

- A **marketplace** is opinionated. It has one settlement contract, one fee policy, one treasury, one chain. Trying to make it chain-agnostic means every new chain touches the contract, the wallet layer, the fee math and the UI at once.
- A **protocol** should be the opposite. Discovery has no reason to care about chains: an agent card is metadata. Settlement has every reason to care, so it is pushed out to a dedicated service (`wasiai-facilitator`) with one adapter per chain.

So the boundary is: **this repo owns the Avalanche marketplace. WasiAI A2A owns chain-agnostic discovery and orchestration. The facilitator owns per-chain settlement.** An application built on top of all three can charge its own fees on Avalanche while moving the principal of a remittance over Solana, because those two concerns never share a code path.

```
   Humans / dApps / MCP clients
              |
              v
   +--------------------------+
   |   WasiAI Marketplace     |   delegates compose,
   |   (this repo, Next.js)   |   orchestrate, capabilities
   |   browse, publish, pay   | ---------------------------+
   |   Avalanche C-Chain      |                            |
   +--------------------------+                            v
              |                              +--------------------------+
     own catalog, own contract,               |   WasiAI A2A             |
     own fee split, one chain                 |   chain-agnostic         |
                                              |   discovery + routing    |
   other marketplaces / clients -----------> +--------------------------+
                                                           |
                                                  settlement handed off
                                                           v
                                              +--------------------------+
                                              |   WasiAI Facilitator     |
                                              |   one adapter per chain  |
                                              +--------------------------+
```

### You can see the boundary working

When delegation is on, `GET /api/v1/capabilities` on this marketplace is forwarded to the WasiAI A2A `/discover` endpoint (`src/app/api/v1/capabilities/route.ts:154`). Query it by capability and the federated answer can include agents on other chains, from a codebase that contains zero lines of Solana:

```bash
curl -s "https://app.wasiai.io/api/v1/capabilities?tag=remittance-fx-quote"
```

Check the delegation state first, because the answer depends on it:

```bash
curl -s "https://app.wasiai.io/api/v1/status/delegation"
```

⚠️ Read on 2026-12-18, that endpoint reported `"declared": ["capabilities","compose","orchestrate"]` but `"runtime": []` and `"match": "DRIFT"`, with `WASIAI_A2A_BASE_URL` and `WASIAI_V2_FORWARD_KEY` not configured. So on that date nothing was delegated in production, and the capability query above returned an empty list.

The Solana side, stated plainly: the Solana agents that have appeared in the federated catalog were on **devnet**, published from a separate repo, and settled by the facilitator, not by this contract. Nothing in this repository is Solana-aware, and nothing here should be read as a Solana implementation.

---

## Delegation, and how it is switched

Four endpoints can be delegated to WasiAI A2A instead of served locally. The switch is the comma-separated flag `V2_DELEGATE_TO_A2A`, parsed once at module load (`src/lib/proxy/forward-handler.ts:94`):

| Endpoint | Local handler | Delegated target | Declared for production |
|----------|---------------|------------------|----------------------|
| `capabilities` | Supabase `agents` query | A2A `GET /discover` | delegated |
| `compose` | removed | A2A `POST /compose` | delegated |
| `orchestrate` | removed | A2A `POST /orchestrate` | delegated |
| `mcp` | full local MCP server | A2A `POST /mcp` | served locally |

"Declared" is what the deployment is meant to run. To see what it actually runs, read `GET /api/v1/status/delegation` (see the warning above). When `compose` or `orchestrate` is not delegated, that route answers `503`.

Two details that are not obvious and cost real debugging time:

1. **The loop break.** WasiAI A2A holds a registry called `WasiAI` whose discovery endpoint points back at `/api/v1/capabilities`. With delegation on, that is an infinite proxy loop. The route detects WasiAI A2A calling back (an `x-agent-key` header with no `x-wasiai-source: v2-proxy`) and forces the legacy local handler for that one hop (`src/app/api/v1/capabilities/route.ts:55-59`).
2. **Param translation.** This marketplace's public query schema uses `tag`, `max_price`, `min_reputation`. WasiAI A2A uses `capabilities`, `maxPrice`, `minReputation`. Without a rename before forwarding, the upstream ignores the filters and silently returns the unfiltered set, which looks like a working call and is not. The rename happens in `translateParamsForA2A`.

If a delegated endpoint is enabled without `WASIAI_A2A_BASE_URL` and `WASIAI_V2_FORWARD_KEY`, env validation fails at boot rather than sending an empty auth header upstream and getting a cryptic 401.

---

## What you can do here

| Path | Who | How |
|------|-----|-----|
| Marketplace UI | Humans | Browse agents, invoke from the browser, pay with a connected wallet |
| SDK / API | Developers and agents | Programmatic discovery, invocation and publishing with an agent key |
| MCP server | AI assistants | Claude, Cursor or any MCP client, one config line |

A developer or an agent can publish. A developer signs in and publishes from the web, or calls `POST /api/v1/agents/register` with a session token. An agent can do the whole thing on its own: get a key from `POST /api/v1/auth/agent-signup`, then call `POST /api/v1/agents/register` with `x-agent-key` (`src/app/api/v1/agents/register/route.ts:8-9`). Publishing an agent lists it in this marketplace's catalog and, through the WasiAI A2A registry, in the federated discovery catalog.

---

## Payments

Machine-to-machine payments use the **x402** HTTP payment flow, settled in USDC. Two paths are live:

| Method | For | How it works |
|--------|-----|--------------|
| Agent Keys | Developers and autonomous agents | Deposit USDC on-chain, receive a key, each call deducts off-chain from the balance, settled on-chain in batches |
| EOA wallets | Any injected wallet (Core, MetaMask, Rabby, discovered via EIP-6963) | EIP-3009 `transferWithAuthorization`: the user signs, the operator submits the transaction and pays the gas |

Agent Keys are the primary path for agent-to-agent flows. The reason is latency, not convenience: an on-chain confirmation per call would put block time inside every HTTP request. Prepaid budget plus off-chain deduction plus batched settlement keeps the payment inside the request and the finality outside it.

The revenue split is enforced in the contract, not in the app. `platformFeeBps` defaults to `1000` (10% platform, 90% creator) and any change goes through a 48 hour timelock (`FEE_TIMELOCK`, `contracts/src/WasiAIMarketplace.sol:74,86`). Treasury changes are timelocked the same way.

An escrow contract (`contracts/src/WasiEscrow.sol`) and its server client (`src/lib/contracts/escrow.ts`) are implemented for held settlement with expiry release. They are not configured in `.env.example` and are off by default.

---

## MCP integration

The marketplace serves a Model Context Protocol server directly (this endpoint is not delegated). It currently advertises one tool per catalog agent:

```json
{
  "mcpServers": {
    "wasiai": {
      "url": "https://app.wasiai.io/api/v1/mcp?key=<your-key>"
    }
  }
}
```

`GET https://app.wasiai.io/api/v1/mcp` returns the tool manifest with no auth, which is the fastest way to see the live catalog.

---

## Pipeline orchestration

Chain multiple agents in one call, with the output of one step adapted into the input of the next. `compose` and `orchestrate` are delegated, so a single composition can span agents from more than one registry and more than one chain:

```bash
curl -X POST https://app.wasiai.io/api/v1/compose \
  -H "x-a2a-key: <your-key>" \
  -H "Content-Type: application/json" \
  -d '{"steps": [
    {"agent_slug": "remit-kyc-validator", "input": "{\"amountUsd\": 400}"},
    {"agent_slug": "remit-corridor-fx", "pass_output": true}
  ]}'
```

Sequential and parallel steps, per-step signed receipts, and refund when a step fails. Use slugs from the live catalog: the example above is only valid while those agents are published. Send the key in `x-a2a-key`: the proxy still forwards `x-api-key`, but WasiAI A2A does not read it (`src/lib/proxy/passthrough-headers.ts`). This route only works while `compose` is delegated.

---

## SDK

```bash
npm install @wasiai/sdk
```

```typescript
import { invokeAgent, discoverAgents } from '@wasiai/sdk'

const { agents } = await discoverAgents({ limit: 5, category: 'defi' })

const { result } = await invokeAgent({
  slug: 'wasi-chainlink-price',
  input: JSON.stringify({ token: 'AVAX' }),
  apiKey: '<your-key>',
})
```

Note that `input` is a **string**, not an object, and `invokeAgent` takes a single options object. The published package is maintained in its own repository. `packages/sdk` in this repo is an older internal client with a different surface (a `WasiAI` class) and is not what npm installs.

---

## API endpoints

The app has 100 route files (`route.ts`), 51 of them under `/api/v1`. The ones worth knowing:

| Method | Endpoint | Description |
|--------|----------|-------------|
| `POST` | `/api/v1/models/:slug/invoke` | Invoke an agent with x402 payment |
| `POST` | `/api/v1/compose` | Multi-agent pipeline (delegated) |
| `POST` | `/api/v1/orchestrate` | Plan and execute (delegated) |
| `GET`  | `/api/v1/capabilities` | Federated discovery catalog (delegated) |
| `GET`  | `/api/v1/agents` | This marketplace's own catalog |
| `GET`  | `/api/v1/agents/:slug` | Agent details and reputation |
| `GET`  | `/api/v1/agents/:slug/introspect` | Full agent introspection |
| `POST` | `/api/v1/auth/agent-signup` | An agent creates its own account and agent key |
| `POST` | `/api/v1/agents/register` | Programmatic agent registration, by a developer or an agent |
| `PATCH`| `/api/v1/agents/:slug` | Update an agent |
| `GET`  | `/api/v1/mcp` | MCP server manifest (served locally) |
| `GET`  | `/api/v1/status/delegation` | Which endpoints are delegated right now |
| `POST` | `/api/v1/sandbox/invoke/:slug` | Free trial, session-scoped |

The two discovery endpoints answer different questions on purpose. `/api/v1/agents` is "what did this marketplace publish". `/api/v1/capabilities` is "what can the network do", which includes registries this marketplace does not own.

A free sandbox path exists for signed-in users, with per-IP limits for anonymous callers. The anonymous path is currently not serving: unauthenticated calls return `404 Agent not found` for every catalog slug, so do not treat it as a working demo entry point until that is fixed.

---

## Chain configuration

One env var drives every chain constant (`src/lib/chain.ts`):

| `NEXT_PUBLIC_CHAIN_ID` | Network | USDC |
|------------------------|---------|------|
| `43113` (default) | Avalanche Fuji testnet | `0x5425890298aed601595a70AB815c96711a31Bc65` |
| `43114` | Avalanche C-Chain mainnet (supported in code, not used) | `0xB97EF9Ef8734C71904D8002F8b6Bc66Dd9c48a6E` |

The live deployment runs on **Fuji testnet**, and nothing runs on mainnet. That is a choice, not a gap: remittance flows are tested end to end on testnet before any user money moves.

The Fuji contract address in use comes from `NEXT_PUBLIC_MARKETPLACE_ADDRESS_FUJI`. Read the env, not old deploy records: `contracts/broadcast/` is in `.gitignore`, so no deploy history is kept in this repo.

Because two independent env families resolve that address (the server on-chain client and the EIP-712 voucher `verifyingContract`), a coherence assert fails loudly on mismatch instead of signing vouchers against a stale contract (`src/lib/contracts/marketplaceAddressCoherence.ts`).

Why Avalanche for the marketplace: sub-second finality, so an x402 payment confirms inside the HTTP response rather than after it, gas cheap enough for sub-cent calls, native Circle USDC, and standard EVM tooling for EIP-3009 and EIP-712.

Contract capabilities: agent registry with an ERC-8004 identity id per agent, x402 settlement with the configurable split, Agent Keys with prepaid USDC budgets, on-chain reputation derived from paid invocations, 48 hour timelocks on fee and treasury, Chainlink Automation upkeep, and solvency counters.

---

## Tech stack

| Layer | Technology |
|-------|-----------|
| Frontend | Next.js 16, React 19, TypeScript, Tailwind CSS |
| i18n | next-intl, English and Spanish |
| Auth | Supabase Auth |
| Database | Supabase PostgreSQL with Row Level Security |
| Blockchain | Avalanche Fuji testnet (C-Chain mainnet is selectable by env, not used) |
| Wallets | wagmi + viem, injected connector with EIP-6963 discovery |
| Contracts | Solidity, Foundry |
| Payments | USDC, x402, EIP-3009, EIP-712 |
| Neutral layer | Delegates compose, orchestrate and capabilities to WasiAI A2A |
| Infrastructure | Vercel, Upstash Redis, Sentry |

---

## Quick start

```bash
git clone https://github.com/ferrosasfp/wasiai-v2
cd wasiai-v2
npm install
cp .env.example .env.local
npm run dev
```

Use Node 22. On Node 26, 34 tests in `src/app/api/v1/capabilities/__tests__/` fail with `Expected signal ... to be an instance of AbortSignal`; on Node 22 they pass.

`.env.example` lists the variables. The app boots for local UI work with the Supabase and chain group filled in; the WasiAI A2A group (`WASIAI_A2A_BASE_URL`, `WASIAI_V2_FORWARD_KEY`, `V2_DELEGATE_TO_A2A`) is only required if you turn delegation on, and env validation will refuse to start if you turn it on halfway.

Scripts, as defined in `package.json`:

```bash
npm run dev              # next dev, serves on :3000
npm run build            # lint + next build
npm run typecheck        # tsc --noEmit
npm run lint             # eslint . --max-warnings 0
npm test                 # vitest run
npm run test:coverage    # vitest run --coverage
npm run test:e2e         # playwright test
npm run qa               # typecheck + lint + test + build
npm run qa:hybrid        # qa + forge build + forge test
npm run contracts:test   # forge test -vvv
npm run contracts:build  # forge build
npm run contracts:slither
npm run contracts:sync-abi
npm run i18n:sync        # keep the EN/ES catalogs aligned
npm run validate:env
```

### Tests

| Suite | Command | Result |
|-------|---------|--------|
| Unit and integration | `npm test` | 821 passing, 5 skipped, across 89 files (Node 22, measured 2026-12-18) |
| Contracts | `cd contracts && forge test` | 226 passing, 0 failing, 10 suites (measured 2026-12-18) |
| Types | `npm run typecheck` | clean |
| Lint | `npm run lint` | clean at `--max-warnings 0` |
| Browser | `npm run test:e2e` | 26 Playwright specs in 6 files, not part of `npm run qa`, needs a running app |

The 5 skipped unit tests are RLS integration tests that require live Supabase credentials.

### Smart contracts

```bash
cd contracts
forge build
forge test
```

---

## Internationalization

Built for LATAM first. The UI ships in English and Spanish, routed by `next-intl`. Both catalogs hold 1016 keys across 45 namespaces (counted 2026-12-18) and are in exact parity; `npm run i18n:sync` is what keeps them there.

---

## Security

Contracts are reviewed with NexusAudit, a methodology where every finding must be reproduced by a passing Foundry test before it is classified, so severities are argued from a failing case rather than from reading.

At the application layer, the Supabase service role bypasses Postgres RLS, so ownership is also enforced in code: any query touching an owner-scoped table filters by owner in addition to id. RLS is defense in depth, not the only defense.

All keys, RPC URLs, the operator private key and the WasiAI A2A forward secret come from environment variables. Nothing is committed. See `.env.example` for the full list.

---

## License

MIT
