# LIQ Vesting Schedule

## Overview

`20,000,000 LIQ` (20% of the 100,000,000 LIQ maximum supply) is locked in the immutable **LIQLinearVester** contract on Base (`0xF1d25F4ee64988Afad0f1612cc3d540725F319Db`) across **two 3-year linear streams**.

## On-Chain Vesting Streams

### Stream 0: Treasury
- **Beneficiary:** Protocol Safe (`0x1039CB48254a3150fC604d4B9ea08F66f4739D37`)
- **Amount:** `10,000,000 LIQ`
- **Duration:** 3 years (1,095 days)
- **Daily Release:** ~`9,132.42 LIQ` / day
- **Purpose:** Protocol development, audits, liquidity, and operations

### Stream 1: Team
- **Beneficiary:** `0xe6E7d3C6379ad80De02F26CCC72605d0F70d5201`
- **Amount:** `10,000,000 LIQ`
- **Duration:** 3 years (1,095 days)
- **Daily Release:** ~`9,132.42 LIQ` / day
- **Purpose:** Long-term team incentive alignment

## Vesting Mechanics

### Linear Release
Tokens vest linearly per second from the stream start timestamp until the end timestamp:

```text
Vested(t) = Total × (t - start) / duration
```

### Claiming
- **Pull Model:** Claims send vested tokens directly to each stream's immutable beneficiary.
- **No Admin Control:** Stream amounts, schedules, and beneficiaries cannot be modified or paused once deployed.

## Contract Details

- **Contract:** `LIQLinearVester` (`0xF1d25F4ee64988Afad0f1612cc3d540725F319Db` on Base)
- Holds `20,000,000 LIQ` at deployment across streams `0` and `1`
- Immutable beneficiaries and schedules; no pause or edit functions
- Rescue function applies only to non-LIQ tokens sent by mistake

See [Vesting Chart](vesting-chart.md) for the milestone breakdown.
