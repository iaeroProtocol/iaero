# Reward Distribution

> **Updated December 2026.** Both iAERO stakers ([xiAERO](../getting-started/what-is-xiaero.md) / [aXiAERO](../getting-started/what-is-axiaero.md)) and [LIQ stakers](../getting-started/what-is-liq.md) (`LIQStakingUSDC`) are paid in **USDC**, converted automatically and streamed over 3 days. The 80 / 10 / 10 harvest split and the 80 / 20 treasury-router split are unchanged.

## Sources of Rewards

**Aero voting rewards**, earned by iAERO's stake #1584 on every chain where it votes (**Base, Ethereum, Optimism, Arbitrum, Robinhood, Ink and Elysium**):
- incentives (bribes) that protocols pay to the voters of their pools;
- trading fees from the pools voted for.

## Distribution Flow

The RewardsHarvester splits every weekly harvest. The percentages are fixed in the contracts. Where each share goes is set by the protocol Safe, and the Safe decides which tokens the RewardConverter handles: if it retires a token, the stakers' share of that token goes to the LIQ Treasury Router instead.

```
Weekly harvest (RewardsHarvester)
├── 80% → iAERO stakers: sold for USDC by the xiAERO RewardConverter, streamed to xiAERO (3 days)
├── 10% → LIQ Treasury Router (v4)
│         ├── 80% of this (8% of total) → sold for USDC by the LIQ RewardConverter (v4), streamed to LIQStakingUSDC (3 days)
│         └── 20% of this (2% of total) → treasury
└── 10% → peg reserve
```

## Claiming Process

### For iAERO stakers

1. Stake iAERO as **xiAERO** (or **aXiAERO** to compound). See [Staking iAERO](../getting-started/guides/staking-iaero.md).
2. After each weekly harvest, the stakers' share is sold for USDC and streamed to xiAERO holders over 3 days.
3. Claim your USDC at any time with **Claim USDC** (no lock). aXiAERO compounds instead.

### For LIQ stakers

1. Stake LIQ on the app's **LIQ** page ([app.iaero.finance/liq](https://app.iaero.finance/liq)). Each new LIQ deposit resets a 7-day lock on your staked LIQ.
2. After each weekly harvest, the LIQ stakers' 8% share is sold for USDC by the LIQ RewardConverter and streamed to `LIQStakingUSDC` over 3 days.
3. Claim your USDC at any time with **Claim USDC** — including while your LIQ is locked or after a full withdrawal. See [What is LIQ?](../getting-started/what-is-liq.md).

### Reward tokens

- **iAERO stakers (xiAERO / aXiAERO):** USDC only (compounded into xiAERO for aXiAERO).
- **LIQ stakers (LIQStakingUSDC):** USDC only.

## How Protocol Yield & Realised USDC Are Reported

The live app at [app.iaero.finance](https://app.iaero.finance) reports two distinct figures so stakers can see both current earning pace and realised USDC cashflows:

- **7-day Protocol APY / APR (`earned-token-growth-v3-iaero-window-end`):** A scheduled recorder reads finalized voting rewards for #1584 every 5 minutes across all seven Aero chains (Base, Ethereum, Optimism, Arbitrum, Robinhood, Ink and Elysium). Seven-day earned reward growth is valued using DefiLlama and on-chain Aero pool prices against the window-end `iAERO` market value. The app displays both the **protocol gross** rate (over total iAERO supply) and the **xiAERO stakers' 80% net** rate (over staked `xiAERO`), plus **LIQ staking APR** from the 8% protocol share over staked `LIQ` market value.
- **Realised Staking USDC (7 days):** Separately counts actual USDC received by the canonical `xiAERO` and `LIQ` staking converters (swap proceeds plus direct USDC receipts, excluding internal pushes and stream notifications), alongside any unsold converter token inventory valued on-chain via registered Aero pools.

## Rewards From Before November 2026

The previous iAERO staking (`stiAERO`), Auto-USDC Vault, and legacy LIQ staking (`0xb81efc6be6622Bf4086566210a6aD134cd0CDdA4`) paid rewards differently and no longer receive new harvests (`stiAERO`'s last harvest was 5 November 2026; Auto-USDC Vault processed its final week on 12 November 2026; legacy LIQ switched over on 12 November 2026). Previously funded rewards remain claimable on the app's **Legacy** page; those contracts are administered by the protocol Safe, which can pause them. See [Moving from stiAERO or the Auto-USDC Vault](../getting-started/guides/moving-from-stiaero.md).

More detail on each step: [Rewards Harvesting](../getting-started/convert-or-compound.md).
