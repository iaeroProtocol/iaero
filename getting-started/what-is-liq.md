# What is LIQ?

> **Updated December 2026.** Since **12 November 2026**, LIQ staking pays rewards in **USDC** through `LIQStakingUSDC` (`0xb72e2d351ad60b97542227ccf58cf9846d1866d1`). If you staked in the previous LIQ staking contract (`0xb81efc6be6622Bf4086566210a6aD134cd0CDdA4`), manage your legacy rewards and withdrawal on the app's **Legacy** page ([app.iaero.finance/legacy](https://app.iaero.finance/legacy)).

## The Governance and Revenue-Sharing Token of iAERO

**LIQ** (Liquid) is the bonus, governance, and revenue-sharing token of the iAERO protocol (`0x7ee8964160126081cebC443a42482E95e393e6A8` on Base). It has a hard maximum supply of **100,000,000 LIQ**.

## What LIQ Does

### 1. Protocol Revenue Sharing (Paid in USDC)
LIQ stakers receive **8% of all protocol voting rewards** (80% of the 10% share sent to the LIQ Treasury Router). Each weekly harvest's LIQ share is sold for **USDC** by the LIQ RewardConverter (`0xa3181187893a54966e0d14ffbae63d7a16edd88a`) and streamed continuously over 3 days to `LIQStakingUSDC` stakers.

### 2. Governance and Long-Term Alignment
LIQ aligns early depositors and long-term holders with protocol growth. Deposit emissions halve every 5,000,000 LIQ minted, rewarding earlier depositors with higher LIQ bonuses.

## How to Earn LIQ

### Deposit Mining Rewards
When you deposit AERO or an Aero stake via [AeroStakeDeposit v2](guides/deposit-aero.md) (`0xc9B2D05873a3c49a4142a04a2DCBda81aCC2570D`), you receive LIQ on top of your iAERO:
- **Starting rate:** 1.0 LIQ per 1 iAERO minted
- **Halving schedule:** emission rate halves every 5,000,000 LIQ minted (continuing PermalockVault V5's counter)
- **Treasury share:** the treasury receives an extra 20% of the LIQ minted to you (not deducted from your bonus)
- **Current rate (18 December 2026):** **0.5 LIQ per iAERO** minted

**Example deposit at the 0.5 rate:**
- Deposit: 1,000 AERO
- You receive: **950 iAERO** (after 5% protocol fee) + **475 LIQ**
- Treasury receives: 50 iAERO + 95 LIQ

### Buy on the Market
- **Aero DEX (Base):** LIQ/USDC pool `0xE4553d8d7284192ab84346A9C9FFdb69dCE30C71` on [app.aero.xyz](https://app.aero.xyz/swap)
- **Aggregators:** 0x / Matcha, 1inch, and other Base DEX aggregators

## Staking LIQ for USDC (`LIQStakingUSDC`)

1. Open [app.iaero.finance/liq](https://app.iaero.finance/liq), connect your wallet, and switch to Base.
2. Enter the amount of LIQ to stake and press **Review LIQ stake**.
3. Approve the exact LIQ amount in your wallet (first time or when raising allowance), then confirm the stake transaction.

### Key Staking Rules
- **Reward token:** **USDC**, streamed over **3 days** after each converter push.
- **7-day lock (`LOCK_PERIOD` = 604,800 seconds):** every new LIQ deposit starts or resets a 7-day lock on your entire staked LIQ position. Partial withdrawals after unlock keep the unlocked state.
- **Claim anytime:** you can claim earned USDC at any time — **including while your LIQ is locked** and **after a full LIQ withdrawal**. Claiming USDC never withdraws your LIQ or extends its lock.
- **Separate exit path:** once your lock expires, LIQ principal withdrawal is independent of USDC claim availability and remains open even if new stakes are paused.
- **No protocol staking fee:** there is no fee to stake, claim USDC, or withdraw unlocked LIQ.

### Moving from Legacy LIQ Staking
The previous `LIQ Staking Distributor` (`0xb81efc6be6622Bf4086566210a6aD134cd0CDdA4`) paid original mixed reward tokens and stopped receiving new harvests at the 12 November 2026 cutover. To migrate:
1. Open **Legacy** ([app.iaero.finance/legacy](https://app.iaero.finance/legacy)) → **Open legacy LIQ**.
2. **Check and claim retired-token and pending original rewards before changing or fully withdrawing your old LIQ stake** (a full withdrawal in the legacy contract can remove access to certain pending retired-token rewards).
3. Withdraw your unlocked legacy LIQ, then stake it in the active USDC pool on [app.iaero.finance/liq](https://app.iaero.finance/liq).

## LIQ Supply and Halving Schedule

- **Maximum supply:** `100,000,000 LIQ` (hard cap, ERC-20 with Permit, burnable by holders)
- **Total supply minted (18 December 2026):** ~`33,853,942 LIQ` (including ~`14,047,273 LIQ` staked in `LIQStakingUSDC`)
- **On-chain linear vesting (`LIQLinearVester`):** `20,000,000 LIQ` across two immutable 3-year linear streams (`10,000,000 LIQ` Treasury + `10,000,000 LIQ` Team). See [Vesting Schedule](../tokenomics/vesting.md).

| Deposit Emissions Bracket | Multiplier | LIQ per iAERO |
|---|---|---|
| 0 – 5,000,000 LIQ | 1.0x | 1.000 |
| 5,000,000 – 10,000,000 LIQ | 0.5x | 0.500 (current) |
| 10,000,000 – 15,000,000 LIQ | 0.25x | 0.250 |
| 15,000,000 – 20,000,000 LIQ | 0.125x | 0.125 |
| 20,000,000 – 25,000,000 LIQ | 0.0625x | 0.0625 |

## LIQ vs iAERO

| Aspect | iAERO | LIQ |
|---|---|---|
| **Represents** | Liquid claim on permanently locked AERO rewards | Protocol bonus, governance, and fee-share token |
| **Supply** | Minted 1:1 with AERO deposits (uncapped) | Hard cap of 100,000,000 |
| **Revenue share** | 80% of protocol voting rewards (paid in USDC via xiAERO / aXiAERO) | 8% of protocol voting rewards (paid in USDC via LIQStakingUSDC) |
| **Staking lock** | None (withdraw xiAERO / redeem aXiAERO anytime) | 7-day lock reset on each new LIQ deposit |
| **Price driver** | Tied to AERO and voting yield | Protocol growth, fee share, and market demand |

## Contracts (Base)

| Contract | Address |
|---|---|
| LIQ token | `0x7ee8964160126081cebC443a42482E95e393e6A8` |
| LIQStakingUSDC (active USDC staking) | `0xb72e2d351ad60b97542227ccf58cf9846d1866d1` |
| LIQ RewardConverter (v4) | `0xa3181187893a54966e0d14ffbae63d7a16edd88a` |
| LIQ Treasury Router (v4) | `0x172e7bf5e0890427bb3bde203f2c6ce143564a4f` |
| LIQ SwapPolicy | `0xa25f83b92b85aa3b27e126db4ef3ae12b5814a5c` |
| LIQ Linear Vester | `0xF1d25F4ee64988Afad0f1612cc3d540725F319Db` |
| Legacy LIQ Staking Distributor (claims / withdrawals only) | `0xb81efc6be6622Bf4086566210a6aD134cd0CDdA4` |

See [LIQ Token Economics](../tokenomics/liq-token.md) and [Contract Addresses](../technical-documentation/contract-addresses.md) for full details.
