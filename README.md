<div align="center">
  <img src="frontend/public/solvane-logo.svg" alt="SolVane" width="360" />
  <h3>Autonomous news-sentiment trading agent for Solana</h3>
</div>

SolVane ingests live crypto news, scores its short-term impact on SOL with an
LLM (Claude, with a deterministic fallback), gates every idea through a
transparent risk engine, and routes swaps through **Jupiter** — all visible in
real time on a dark trading terminal.

It runs **live out of the box in `dry-run`** with zero keys: it pulls real
headlines, fetches real Jupiter/Pyth prices, computes real quotes, and records
simulated fills. Add an API key and a funded wallet to go live.

---

## Architecture

```
                 ┌───────────── Off-chain agent (Node/TS) ─────────────┐
  RSS / X  ─────▶│  News  →  Sentiment  →  Price  →  Risk  →  Executor  │────▶ Jupiter Router
  (live feeds)   │  (Claude / lexical)    (Jupiter/Pyth)   (Jupiter API)│      (Orca/Raydium/…)
                 └───────┬───────────────────────────────────┬─────────┘
                         │ SQLite (news · decisions · trades) │
                         │ REST + WebSocket                    │
                 ┌───────▼─────────────────────────────────────▼───────┐
                 │        Next.js dashboard (live terminal UI)          │
                 └──────────────────────────────────────────────────────┘
```

**Every tick** (default 45s): `ingest news → score sentiment → sample price →
risk-gate → maybe execute`. The full reasoning chain for each decision is
persisted and streamed to the UI — no black boxes.

### Risk engine (the LLM proposes, the risk engine disposes)
- **Direction** from sentiment (`bullish→buy`, `bearish→sell`, `neutral→hold`)
- **Confidence gate** — skip trades below `MIN_SENTIMENT_CONFIDENCE`
- **Price-movement gate** — only act when the tape moved > `MIN_PRICE_MOVE_PCT`
- **Cooldown** — rate-limit churn (`TRADE_COOLDOWN_SECONDS`)
- **Position sizing** — notional scales with confidence, capped by `MAX_TRADE_USD`
- **Slippage cap** — `MAX_SLIPPAGE_BPS` passed to Jupiter

## Quick start

```bash
# from the repo root
npm run install:all      # installs backend + frontend
npm run seed             # optional: demo history so the UI isn't empty
npm run dev              # runs backend (:4000) + frontend (:3000) together
```

Open **http://localhost:3000** — the **landing page**. Click **Launch Terminal**
(or go to **/app**) for the live dashboard. The agent auto-starts; press **Tick**
to force an evaluation, **Pause/Start** to toggle the loop.

**Routes:** `/` = landing · `/app` = live trading terminal.

### Wallet (works out of the box)
On first boot the agent **auto-generates and persists** a real Solana keypair to
`backend/data/agent-wallet.json` — so there's always a live wallet with a real
address and on-chain balance. Defaults to **devnet**, where the header's
**Airdrop** button funds it from the faucet (public faucet is often rate-limited;
retry or use faucet.solana.com). Set `AGENT_WALLET_SECRET` to bring your own.

## Going live

Copy `backend/.env.example` → `backend/.env` and set:

| Var | Effect |
| --- | --- |
| `ANTHROPIC_API_KEY` | Enables Claude sentiment (else deterministic lexical scorer) |
| `AGENT_WALLET_SECRET` | Base58 secret key of the agent's trading wallet |
| `EXECUTION_MODE=live` | Broadcasts **real** Jupiter swaps (funds move) |
| `SOLANA_RPC_URL` | Use a Helius/QuickNode endpoint for production |

Without any of these it still runs fully — quotes + decisions are real, fills
are simulated.

## Backend API

| Method | Route | |
| --- | --- | --- |
| `GET` | `/api/status` | agent status |
| `GET` | `/api/config` | non-secret policy config |
| `GET` | `/api/news` · `/api/decisions` · `/api/trades` | history |
| `GET` | `/api/portfolio` | reconstructed book + P&L |
| `POST` | `/api/agent/start` · `/stop` · `/tick` | controls |
| `WS` | `/ws` | live snapshot + event stream |

## Layout

```
backend/   TypeScript agent: services (news, sentiment, price, wallet, executor,
           portfolio) · agent loop + risk engine · SQLite · REST + WebSocket
frontend/  Next.js 14 + Tailwind dashboard · live WS stream · SolVane brand
```

> Demo instrument. LLM-driven trading is inherently noisy — dry-run is the
> default for a reason. Not financial advice.
