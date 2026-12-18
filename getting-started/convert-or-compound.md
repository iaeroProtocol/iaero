# Rewards Harvesting

How iAERO's voting rewards are collected, converted to USDC and paid to stakers.

> **Updated December 2026.** Both iAERO stakers ([xiAERO](what-is-xiaero.md) / [aXiAERO](what-is-axiaero.md)) and [LIQ stakers](what-is-liq.md) (`LIQStakingUSDC`) now receive rewards automatically converted to **USDC** and streamed over 3 days. The claim-and-convert tools described on earlier versions of this page are still available for rewards from the previous staking systems: see [Legacy rewards](#legacy-rewards-from-the-previous-staking) below.

## The flow at a glance

```
iAERO's stake #1584 votes on Aero
  ├── Base rewards ─────────► AeroRewardForwarder v2 ──────────────────────┐
  └── Rewards on Ethereum, Optimism, Arbitrum, Robinhood, Ink, Elysium     │
        ─► AeroLeafRewardVault on that chain                               │
        ─► sold and sent back to Base as USDC ─────────────────────────────┤
                                                                           ▼
                                 RewardsHarvester (weekly, Thursday 00:01 UTC)
          ┌───────────────────────────────┬────────────────────────────────┴──┐
         80%                             10%                                 10%
          ▼                               ▼                                   ▼
 xiAERO RewardConverter          LIQ Treasury Router                     Peg reserve
 (sells for USDC)                ├── 80% → LIQ RewardConverter (USDC)
          ▼                      │         ▼
 xiAERO USDC stream (3 days)     │   LIQStakingUSDC stream (3 days)
          ▼                      └── 20% → Treasury
 xiAERO holders claim USDC · aXiAERO compounds · LIQ stakers claim USDC
```

## Step by step

### 1. Earning
iAERO's main stake, #1584, votes for pools on Aero. Voters earn the trading fees and incentives paid to the pools they vote for. Because Aero lets one stake vote on several chains, #1584 can earn on **Base, Ethereum, Optimism, Arbitrum, Robinhood, Ink and Elysium**. See [Voting Strategy](../protocol/voting-strategy.md).

### 2. Collecting
- **On Base**, the rewards are claimed by the **AeroRewardForwarder v2** (`0x5ceEF9c4D123c0D0b52311403A30cE115d973884`) and passed straight to the RewardsHarvester.
- **On each other chain**, the rewards are claimed into iAERO's **AeroLeafRewardVault** on that chain (`0xC6bcDf0d212341B4d6fA6Dd94cEed6431E08985B`, the same address on Ethereum, Optimism, Arbitrum, Robinhood, Ink and Elysium). They are then sold, and the proceeds are delivered to the RewardsHarvester on Base in USDC.
- The AeroStakeVault, which holds #1584, only lets rewards be claimed to these addresses. The protocol Safe sets them. On Ethereum, Optimism, Arbitrum, Robinhood, Ink and Elysium, rewards collect in iAERO's leaf reward vault, which is managed by the iAERO team, before they are sold and bridged to Base.

### 3. Splitting
Every week (Thursday, 00:01 UTC) the **RewardsHarvester** (`0x77f90d2dDB15Ffe28fa322aDA351d11da3B8bFe5`) splits what it has collected. The percentages are fixed in the contract. Where each share goes is set by the protocol Safe, which can change the stakers', treasury-router and peg-reserve destinations without a delay:

| Share | Goes to |
|---|---|
| 80% | **iAERO stakers**, through the xiAERO RewardConverter |
| 10% | **LIQ Treasury Router**, which passes 80% of it (8% of total) to the LIQ RewardConverter for LIQ stakers and keeps 20% (2% of total) for the treasury |
| 10% | **Peg reserve** |

### 4. Converting to USDC
The **xiAERO RewardConverter** (`0xA397Ad9f43967b9AE7Ab54E2dDf61CF8c5585bd8`) receives the iAERO stakers' 80% in whatever tokens were earned, and the **LIQ RewardConverter (v4)** (`0xa3181187893a54966e0d14ffbae63d7a16edd88a`) receives the LIQ stakers' 8% share.

- The protocol's keeper sells each token for USDC, in batches of up to 32 tokens, using only swap routes approved in the corresponding SwapPolicy contract.
- Every xiAERO converter sale checks on-chain price references; tokens that cannot be sold at an acceptable price wait in the converter.
- Stakers are only ever paid in USDC. The converters have no way to pay out the raw tokens.
- The protocol Safe decides which tokens the converter handles. It can retire a token at once; from then on the xiAERO converter refuses it, and the harvester sends the stakers' share of that token to the treasury router instead. Any of that token already in the converter can be released two days after it was retired. Un-retiring a token, adding a keeper or funder, loosening a token's price rule and switching off the price-reference requirement also wait two days; freezing a token or tightening a rule takes effect at once.

### 5. Streaming
- Each converter adds the USDC it holds to its reward stream (`xiAERO` or `LIQStakingUSDC`) when USDC arrives from the harvester/router, at the end of conversion batches, or when pushed (subject to the minimum push amount).
- Each addition is paid out over the next **3 days**, together with anything left of the previous stream. Because tokens can be converted in more than one batch, USDC can be added more than once after a harvest.
- **xiAERO holders** claim their USDC whenever they like. The **aXiAERO vault** collects its share and the keeper compounds it into more xiAERO. **LIQ stakers** claim their USDC on the **LIQ** page at any time, even while their LIQ is locked.

xiAERO and LIQ USDC staking both went live with the 12 November 2026 harvest cutover.

## What you need to do

- **xiAERO:** nothing until you want your USDC. Then press **Claim USDC** on **Stake & claim**.
- **aXiAERO:** nothing. Your USDC is compounded for you.
- **LIQ staking:** nothing until you want your USDC. Then press **Claim USDC** on the **LIQ** page.

## Legacy rewards from the previous staking

The previous iAERO staking (stiAERO) and previous LIQ staking (`0xb81efc6be6622Bf4086566210a6aD134cd0CDdA4`) paid rewards in many different tokens. StiAERO's last funding was the 5 November 2026 harvest, and legacy LIQ staking stopped receiving new rewards on 12 November 2026. The intent is that previously funded rewards stay claimable on the app's **Legacy** page (the old contracts are administered by the protocol Safe, which can pause them):

1. Press **Visit Legacy** (or go to [app.iaero.finance/legacy](https://app.iaero.finance/legacy)), then **Find my legacy rewards** (for stiAERO) or **Open legacy LIQ** (for previous LIQ stakes).
2. For stiAERO, press **Find all funded reward weeks** to load every week with rewards and choose **Claim all**, **Claim & convert to USDC**, or **Claim & convert to iAERO**.
3. For legacy LIQ, check and claim any retired-token rewards before changing or fully withdrawing your old LIQ stake.

To convert reward tokens that are already in your wallet, use **Sweep to USDC**, **Convert to liquid iAERO** or **Customise tokens to sweep** on the Legacy page, or use the standalone multi-chain [Token Sweeper](token-sweeper.md) at [sweeper.iaero.finance](https://sweeper.iaero.finance).

The Auto-USDC Vault's last reward week was processed by the 12 November 2026 harvest. See [Auto-USDC Vault (legacy)](auto-usdc-vault.md).

## Contracts

| Contract | Address (Base) |
|---|---|
| RewardsHarvester | `0x77f90d2dDB15Ffe28fa322aDA351d11da3B8bFe5` |
| AeroRewardForwarder v2 | `0x5ceEF9c4D123c0D0b52311403A30cE115d973884` |
| AeroLeafRewardVault (Ethereum, Optimism, Arbitrum, Robinhood, Ink, Elysium) | `0xC6bcDf0d212341B4d6fA6Dd94cEed6431E08985B` |
| xiAERO RewardConverter | `0xA397Ad9f43967b9AE7Ab54E2dDf61CF8c5585bd8` |
| xiAERO SwapPolicy | `0x2F75ae9a734ddDD073E28fDe72E54991E37d28f0` |
| xiAERO | `0x44D8172b95a208082327f58c5b42269d48a34847` |
| LIQ Treasury Router (v4) | `0x172e7bf5e0890427bb3bde203f2c6ce143564a4f` |
| LIQ RewardConverter (v4) | `0xa3181187893a54966e0d14ffbae63d7a16edd88a` |
| LIQ SwapPolicy | `0xa25f83b92b85aa3b27e126db4ef3ae12b5814a5c` |
| LIQStakingUSDC | `0xb72e2d351ad60b97542227ccf58cf9846d1866d1` |
