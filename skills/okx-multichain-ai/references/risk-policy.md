# Risk-Policy Model

The risk policy is the enforcement layer between agent reasoning and execution.
It is versioned and persisted locally so a user can audit and roll back changes.

## Policy Schema

```json
{
  "version": "1.0.0",
  "chains": ["okx-wallet", "onchain-os"],
  "assets": ["BTC", "ETH", "SOL", "USDT"],
  "limits": {
    "trade_size": { "per_order": 500, "per_window": 2000, "window_sec": 3600 },
    "exposure": { "max_notional": 5000 },
    "loss": { "max_drawdown": 250 },
    "slippage": { "max_bps": 50 },
    "frequency": { "min_spacing_sec": 60 },
    "liquidity": { "min_depth": 10000 }
  },
  "stop_loss": { "enabled": true, "pct": 5 },
  "take_profit": { "enabled": true, "pct": 10 },
  "autonomy": "approval-gated"
}
```

## Evaluation Order

1. Asset in allowlist? → else BLOCK
2. Chain in allowlist? → else BLOCK
3. trade_size ≤ per_order AND per_window? → else BLOCK
4. exposure + notional ≤ max_notional? → else BLOCK
5. estimated slippage ≤ max_bps? → else BLOCK
6. spacing ≥ min_spacing_sec? → else BLOCK
7. liquidity ≥ min_depth? → else BLOCK
8. drawdown ≤ max_drawdown? → else BLOCK
9. stop_loss / take_profit valid? → else BLOCK

All checks pass → action proceeds per `autonomy` mode
(approval-gated → user sign; guarded-autonomy → bounded delegation).
Any fail → return `policy_violation` with the first failing rule.
