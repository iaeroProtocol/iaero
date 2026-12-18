# LIQ Token Economics

> **Updated December 2026.** Since 12 November 2026, LIQ staking uses `LIQStakingUSDC` (`0xb72e2d351ad60b97542227ccf58cf9846d1866d1`), which pays LIQ stakers their 8% share of protocol voting rewards in **USDC** (streamed over 3 days, with a 7-day staking lock).

## Token Specifications

- **Token Name:** Liquid
- **Symbol:** `LIQ`
- **Network:** Base Mainnet (`0x7ee8964160126081cebC443a42482E95e393e6A8`)
- **Max Supply:** `100,000,000 LIQ` (hard cap)
- **Total Supply Minted (18 December 2026):** `33,853,942.36 LIQ` (`14,047,272.57 LIQ` staked in `LIQStakingUSDC`)
- **Decimals:** 18
- **Token Type:** ERC-20 with Permit (burnable by holders)

## Supply Structure

- **Hard Cap:** `100,000,000 LIQ`
- **Deposit Emissions (Halving Schedule):** Minted alongside AERO / Aero stake deposits via `AeroStakeDeposit v2` (continuing `PermalockVault V5`'s cumulative emission counter). Every user LIQ mint also mints an extra 20% to the treasury.
- **On-Chain Linear Vesting (`LIQLinearVester`):** `20,000,000 LIQ` locked at deployment across two immutable 3-year linear streams (`10,000,000 LIQ` Treasury and `10,000,000 LIQ` Team). See [Vesting Schedule](vesting.md).
- **Circulating Supply:** Computed on the live app as `totalSupply - unvested(LIQLinearVester streams 0 & 1) - treasury vault balance`.

## Deposit Emission Halving Schedule

- **Initial Rate:** `1.0 LIQ` per `1 iAERO` minted to the depositor
- **Halving Interval:** Every `5,000,000 LIQ` minted through deposit emissions
- **Treasury Bonus:** `+20%` of user deposit emissions minted to the treasury (not deducted from the user)
- **Current Rate (18 December 2026):** `0.5 LIQ` per `1 iAERO` minted

| Milestone | Cumulative Deposit LIQ Minted | Emission Rate | LIQ per iAERO |
|---|---|---|---|
| Start | 0 | 1.0x | 1.000 |
| Halving 1 | 5,000,000 | 0.5x | 0.500 (current) |
| Halving 2 | 10,000,000 | 0.25x | 0.250 |
| Halving 3 | 15,000,000 | 0.125x | 0.125 |
| Halving 4 | 20,000,000 | 0.0625x | 0.0625 |

## Value Accrual Mechanisms

### 1. Protocol Revenue Sharing (8% of Total Harvest, Paid in USDC)

Every weekly harvest splits 10% to the **LIQ Treasury Router (v4)** (`0x172e7bf5e0890427bb3bde203f2c6ce143564a4f`):
- **80% of this share (8% of total protocol rewards)** → **LIQ RewardConverter (v4)** (`0xa3181187893a54966e0d14ffbae63d7a16edd88a`), which converts reward tokens to **USDC** and streams it over 3 days to `LIQStakingUSDC` stakers.
- **20% of this share (2% of total protocol rewards)** → Protocol treasury operations.

### 2. Staking Mechanics (`LIQStakingUSDC`)
- **Contract:** `0xb72e2d351ad60b97542227ccf58cf9846d1866d1`
- **Rewards:** USDC streamed continuously over 3 days after each converter funding
- **Lock:** Each new LIQ deposit resets a 7-day lock (`604,800` seconds) on the wallet's staked LIQ position
- **Claims:** Claimable anytime — while locked or after withdrawing LIQ
- **Legacy LIQ:** The previous `LIQ Staking Distributor` (`0xb81efc6be6622Bf4086566210a6aD134cd0CDdA4`) no longer receives new harvests; remaining legacy rewards and withdrawals are available on [app.iaero.finance/legacy](https://app.iaero.finance/legacy)

### 3. Supply Constraints
- **Hard Cap:** 100,000,000 LIQ maximum supply
- **Halving Schedule:** Deposit emissions decline exponentially with each 5M bracket
- **Burnable:** Holders can permanently burn LIQ tokens

## Treasury Allocations

The protocol treasury receives:
- 5% of all iAERO minted on deposits
- An extra 20% of deposit LIQ emissions
- 2% of weekly harvested rewards (20% of the 10% LIQ Treasury Router share)
- Linearly vested LIQ from Stream 0 of `LIQLinearVester` (`10,000,000 LIQ` over 3 years)
