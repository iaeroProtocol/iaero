# iAERO Token

**iAERO** is the liquid staking token of the iAERO protocol on Base (`0x81034Fb34009115F215f5d5F564AAc9FfA46a1Dc`). It represents AERO permanently locked into Aero stakes held by the protocol's **AeroStakeVault**.

## Token Specifications

- **Name / Symbol:** `iAERO`
- **Network:** Base Mainnet (Chain ID 8453)
- **Contract:** `0x81034Fb34009115F215f5d5F564AAc9FfA46a1Dc`
- **Standard:** ERC-20 with Permit (18 decimals)
- **Supply Cap:** Uncapped — new iAERO is minted only when AERO or an Aero stake is deposited through [AeroStakeDeposit v2](../getting-started/guides/deposit-aero.md) (`0xc9B2D05873a3c49a4142a04a2DCBda81aCC2570D`)
- **Total Supply (18 December 2026):** `5,624,139.64 iAERO` (`4,925,298.65 iAERO`, or ~87.6%, staked in `xiAERO` / `aXiAERO`)

## Minting and Fee Split

Every deposit of AERO (or an eligible Aero stake NFT of at least 5,000 AERO) mints iAERO 1:1 with the deposited AERO:
- **95%** minted directly to the depositor (plus a LIQ bonus)
- **5%** minted to the protocol treasury (`0x1039CB48254a3150fC604d4B9ea08F66f4739D37`)

Deposits are **one-way**: iAERO cannot be redeemed for underlying AERO. Holders exit by selling iAERO on secondary markets.

## Utility

1. **Earn USDC via [xiAERO](../getting-started/what-is-xiaero.md):** Stake iAERO 1:1 into `StakedIAERO` (`0x44D8172b95a208082327f58c5b42269d48a34847`) with no lock or cooldown to earn 80% of protocol voting rewards streamed in USDC.
2. **Auto-Compound via [aXiAERO](../getting-started/what-is-axiaero.md):** Wrap iAERO / xiAERO into `CompoundingVault` (`0xa00FeB9AA79612f380D523894321F52AD34EB416`) so earned USDC is automatically swapped into more staked iAERO.
3. **Trade & Provide Liquidity:** Swap or LP in the Aero pools on Base:
   - **AERO/iAERO v2 (volatile):** `0x72Decb30DFE4F6Cf7Db3ba1D58411dDda5ed903b`
   - **AERO/iAERO CL (tick spacing 100):** `0x361D728c97E591Ef47A68CAe2DC5C8ef475608EB`

## Peg Dynamics

Because iAERO is not directly redeemable for AERO, it trades at a market price relative to AERO (the **iAERO/AERO peg**). By protocol policy (not an on-chain contract guarantee), 10% of weekly harvested rewards flows to the peg reserve to opportunistically acquire iAERO when trading below target levels.

## Roles & Administration

- The protocol Safe (3-of-4 multisig, `0x1039CB48254a3150fC604d4B9ea08F66f4739D37`) holds the admin role on the `iAERO` ERC-20 contract and controls `MINTER_ROLE` and `BURNER_ROLE`.
- `AeroStakeDeposit v2` has no admin mint function; it mints only in direct proportion to verified AERO or Aero stake deposits sent into `AeroStakeVault`.
