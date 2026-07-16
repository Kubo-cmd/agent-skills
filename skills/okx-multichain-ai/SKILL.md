---
name: okx-multichain-ai
description: "Policy-controlled autonomous trading agent for OKX Wallet and OKX Onchain OS-supported networks. Discovers, evaluates, and executes spot opportunities inside explicit user-owned risk boundaries. Use when the user says: 'build a trading agent', 'autonomous trading agent', 'risk-bounded trading', 'policy-controlled agent', 'multichain trading agent', 'OKX wallet trading agent', 'onchain OS trading', 'spot discovery agent', 'quote validation agent', 'approval-gated execution', 'guarded autonomy trading', 'create a finance copilot', 'trade within risk limits', 'set trading policy limits', 'autonomous multichain AI', 'OKX Agent Control', or wants an agent-native trading service that reasons autonomously but only acts inside user-defined trade-size, exposure, loss, slippage, frequency, liquidity, stop-loss, and take-profit limits."
license: MIT
metadata:
  author: Kubo-cmd
  version: "1.0.0"
  homepage: "https://kubo-cmd.github.io/micro-pm-okx/"
  repo: "https://github.com/Kubo-cmd/micro-pm-okx"
  agent:
    requires:
      bins: ["node"]
    install:
      - id: node
        kind: node
        package: "node@20"
        bins: ["node"]
        label: "Install Node.js 20+"
---

# OKX Autonomous Multichain AI

A policy-controlled trading agent for discovering, evaluating, and executing spot
opportunities across OKX Wallet and OKX Onchain OS-supported networks. The agent
may reason autonomously, but it only acts inside explicit, user-owned risk
boundaries defined by a versioned risk policy.

**Design principle:** the agent may reason freely; it executes only inside the
risk gate. Every action is classified READ (analysis) or WRITE (execution), and
WRITE actions require either explicit user approval or a pre-authorized bounded
delegation that stays within policy limits.

**`{baseDir}`** = the directory containing this SKILL.md file.

## Live Service vs Local

This skill wraps a deployed agent service:

- **Live demo / dashboard:** https://kubo-cmd.github.io/micro-pm-okx/
- **Source / MCP-ready agent:** https://github.com/Kubo-cmd/micro-pm-okx

The dashboard exposes the full agent surface: autonomy-mode switching, risk-policy
configuration, chain/asset allowlists, quote validation, and a simulated execution
path. Real swap signing and autonomous execution require OKX Wallet connection and
are gated behind the user-owned risk policy.

## Prerequisites

- Node.js 20+ (for local runs / contributing):
  ```bash
  node --version   # expect >= 20
  ```
- OKX Wallet (browser extension or mobile) for live execution paths.
- For local development of the agent:
  ```bash
  git clone https://github.com/Kubo-cmd/micro-pm-okx
  cd micro-pm-okx && npm run setup && npm run dev
  # dashboard at http://localhost:3000
  ```

## Autonomy Modes

| Mode | Behavior |
|------|----------|
| `observe` | Read-only. Agent analyzes markets, builds intent, proposes actions. No execution. |
| `approval-gated` | Agent prepares execution; each WRITE requires explicit user approval. |
| `guarded-autonomy` | Agent may execute within pre-authorized bounds (policy limits). Outside bounds → falls back to approval. |

## Risk-Policy Gate (mandatory before any WRITE)

Every WRITE action is checked against the active policy:

- Trade-size limit (per order, per window)
- Exposure limit (max open notional)
- Loss limit (max drawdown)
- Slippage limit (max acceptable slippage)
- Frequency limit (min spacing between actions)
- Liquidity limit (min tradable depth)
- Stop-loss / take-profit levels
- Chain allowlist + asset allowlist

If any limit is exceeded, the action is **blocked** and the agent returns a
policy-violation result instead of executing.

## Skill Routing

**Covers:**
- Autonomous trading-agent orchestration on OKX Wallet + Onchain OS
- Risk-policy definition, validation, and versioning
- Spot opportunity discovery + normalized quote validation
- Approval-gated and guarded-autonomy execution modes

**Does NOT cover (use the official OKX skills instead):**
- Raw market data queries → `okx-cex-market`
- Placing/cancelling orders directly → `okx-cex-trade`
- Account balances/positions → `okx-cex-portfolio`
- Earn / staking → `okx-cex-earn`
- Authentication → `okx-cex-auth`

This skill is the *orchestrator*; it delegates execution to the official OKX
skills / OKX Wallet when a WRITE is approved and within policy.

## Quickstart

1. Open the live dashboard: https://kubo-cmd.github.io/micro-pm-okx/
2. Switch autonomy mode (observe → approval-gated → guarded-autonomy).
3. Configure a risk policy (trade-size, exposure, slippage, stop-loss).
4. Set chain + asset allowlists.
5. Trigger discovery → quote validation → policy gate → (simulated) execution.
6. Review the "simulated data" labels proving the honest safety model.

## Operation Flow (common task: bounded spot trade)

```
User mandate
  ↓
Intent + strategy engine
  ↓
Market + portfolio analysis        (READ)
  ↓
Deterministic risk-policy gate     (BLOCK if over limit)
  ↓
OKX route discovery + quote validation
  ↓
Simulation                         (READ)
  ↓
Wallet approval OR bounded delegated execution
  ↓
Transaction monitoring, accounting, exit management
```

## Command / Capability Index

| Capability | Class | Notes |
|------------|:-----:|-------|
| Observe markets / build intent | READ | No execution |
| Validate quote (envelope + normalized) | READ | Rejects malformed OKX responses |
| Check policy compliance | READ | Blocks over-limit actions |
| Propose execution | WRITE (pending) | Requires approval or bounded delegation |
| Execute (live) | WRITE | Needs OKX Wallet + within policy |
| Simulate execution | READ | Labeled "simulated data" |

## Edge Cases

- **No OKX Wallet connected:** agent stays in `observe`; WRITE blocked.
- **Policy missing/empty:** default-deny — no WRITE permitted until a policy is set.
- **Quote envelope invalid:** reject, do not retry with degraded validation.
- **Limit breach mid-session:** halt WRITEs, surface violation, await user.

## Safety Model

The agent is chain-agnostic by design. Strategy code operates on normalized
assets, quotes, policies, and execution results — never embedding chain-specific
behavior into decision logic. Real signing is never enabled without explicit
user-owned risk boundaries and wallet approval.
