# Vesting Chart

## On-Chain Linear Vesting (`LIQLinearVester`)

Contract on Base: `0xF1d25F4ee64988Afad0f1612cc3d540725F319Db` (`20,000,000 LIQ` total across two immutable 3-year linear streams).

| Stream | Allocation | Amount | Vesting Period | Release Schedule |
|---|---|---|---|---|
| **Stream 0** | **Treasury** | `10,000,000 LIQ` | 3 years (1,095 days) | Continuous linear (~`9,132 LIQ`/day) |
| **Stream 1** | **Team** | `10,000,000 LIQ` | 3 years (1,095 days) | Continuous linear (~`9,132 LIQ`/day) |

## Cumulative Vesting Timeline

| Milestone | Total Vested | Breakdown |
|---|---|---|
| **Month 0** | `0 LIQ` | Fully locked |
| **Month 12** | ~`6,666,667 LIQ` | Treasury: ~`3.33M` · Team: ~`3.33M` |
| **Month 24** | ~`13,333,333 LIQ` | Treasury: ~`6.67M` · Team: ~`6.67M` |
| **Month 36** | `20,000,000 LIQ` | Treasury: `10M` · Team: `10M` (fully vested) |

## Contract Verification Functions

| Function | Description |
|---|---|
| `streams(streamId)` | Returns beneficiary, total allocation, claimed amount, start, and end timestamps (`streamId` `0` or `1`) |
| `vested(streamId)` | Cumulative LIQ vested to date for a stream |
| `releasable(streamId)` | Claimable uncollected LIQ for a stream |
| `claim(streamId)` / `claimAll()` | Releases vested LIQ directly to the immutable beneficiary |
