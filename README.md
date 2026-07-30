# $EMBS — How the flywheel works

This repo documents the **money flow** of the $EMBS (Emblem Strategy Token) autonomous buyback-and-burn strategy — published for **transparency**, so anyone can understand exactly how funds move and verify every step on-chain.

> The keeper *implementation* is intentionally kept private. What matters for trust is the money flow and the on-chain proof — both fully public here and on the live dashboard.

**Live dashboard (every action, on-chain):** https://build-d5713ace23d15d66f3d600ce.emblem.build/pub/web_development/embs-strategy/

---

## The flywheel — where the money goes

```
        $EMBS trading fees (SOL)
                 │
                 ▼
        ① buy $EMBLEM
                 │
                 ▼
        ② stake on migrate.fun  ── 360-day / 12× tier (max rewards)
                 │
                 ▼
        ③ claim vested reward campaigns
                 │   (funded by projects migrating on migrate.fun
                 │    + tokens graduating on the Emblem launchpad)
                 ▼
        ④ sell the rewards → SOL
                 │
                 ▼
        ⑤ buy back & burn $EMBS  🔥
                 │
                 └──────────► supply only goes down → repeat
```

No staking or lockups for holders — value accrues to everyone through a permanently shrinking supply.

## Follow the money on-chain (the real transparency)

Every step happens at a fixed, auditable address:

| Step | Address |
|---|---|
| Strategy wallet (fee recipient + keeper) | `549mp8REd3hok9WKz5ERHpjX2k9oXco2hXkBL6m2jLz6` |
| $EMBS mint | `9q9kQ19hZ2yPz9Zw4U1jQMVk8L1Va8gGBV5zR21HxEMB` |
| $EMBLEM (the token that gets staked) | `6HHzBVkxtoz86Bjy2duaUw77hVfJzQkuoLizWeEMBLEM` |
| migrate.fun staking program | `M6eGHRUFPHWxk5K9iZT7B2LTxPomvm8Bd8nxsUSTAKE` |
| Reward vault authority | `Eh6ouVsyj57HkZLiKLvazd5Sz9hDo1rw1Bg3jTLzKRbq` |
| Our 360-day / 12× stake vault | `47nnPDsjKMBRim4W9whFkHQAgg7yBGAw7egfsbp9u9AX` |

The dashboard shows a **live meter** of everything staked and a **live feed** of every claim, buy, stake and burn — each with a Solscan link to verify.

## Safety guarantees (all verifiable on-chain)

- **Fee-only spend** — the strategy only spends SOL it has itself claimed from $EMBS fees. The wallet's base balance is never touched.
- **Sell-only-what-was-claimed** — it can only sell a reward token up to the amount it actually claimed from a campaign, and no other token. Nothing else in the wallet can be sold.
- **Fixed 360-day hard locks** — staked $EMBLEM can't be pulled early.
- **Simulate-before-send** — every transaction is dry-run first; nothing is sent on a failed simulation.
- **Kill switch** — the automation can be halted instantly.
- **Mint & freeze authority renounced** — nobody can print more $EMBS or freeze wallets.

## Honest note

This is a strategy, not a guarantee. The reward flywheel runs while migrate.fun's staking campaign is active; the staking program is operated by migrate.fun / Emblem, not by $EMBS. Nothing here is financial advice.

## License

MIT — see [LICENSE](./LICENSE).
