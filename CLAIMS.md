# Claims and their evidence status

The load-bearing claims made in this repository, and how well
each is currently evidenced. Status key: **Verified** (primary
source filed) · **Supported** (two or more independent secondary
sources) · **Unverified** · **Contested** · **Refuted** (to be
removed from every document in this repository at once).

| # | Claim | Status |
|---|---|---|
| 1 | The Exodus launch (August 2013) was the first widely recognised initial coin offering, and the first public token crowdsale of the modern type on Bitcoin | Verified — institutional histories filed, see findings/2026-12-14-origins.md |
| 2 | The protocol's whitepaper was published in January 2012 (6 Jan 2012) | Verified — see findings/2026-12-14-origins.md |
| 3 | USDT was first issued on this protocol, as property #31, on 6 Oct 2014, and peaked above $3B on it in mid-2018 | Verified — see findings/2026-12-14-usdt-on-omni.md |
| 4 | The protocol shipped property issuance, crowdsale issuance, and distributed-exchange functionality in 2014, before ERC-20 (proposed Nov 2015); near-contemporaries existed and no "only" claim is made | Supported — see findings/2026-12-14-origins.md |
| 5 | The 2014 MaidSafeCoin crowdsale was conducted on this protocol (22 Apr 2014; ~$5.5m realisable, not the $6–7m headline) | Supported — see findings/2026-12-14-origins.md |
| 6 | The global average cost of sending $200 remains 6.36% (World Bank, Q3 2025), against a 3%-by-2030 target; 1.3bn adults are unbanked (Findex 2025) | Verified — see findings/2026-12-14-the-gap-today.md |
| 7 | Custodial stablecoin issuers can, and do, freeze addresses — Tether's terms reserve freezing at its sole discretion; it reports >$4.4bn frozen | Verified — see findings/2026-12-14-the-gap-today.md |
| 8 | Transfers on this protocol require no custodian, bridge, or separate validator set | Verified — by the protocol's design as implemented |
| 9 | The v0.12.0.1 rule set is live consensus, and properties #1 and #31 are extant | Verified — reference implementation and chain state |
| 10 | No frictionless, decentralised medium of exchange exists at scale today | Contested by design — this is the thesis the research programme tests |

| 11 | USDT's migration away from this protocol was for stated fee, latency, and crediting reasons — not a failure of the asset model | Verified — see findings/2026-12-14-usdt-on-omni.md |
| 12 | A credible medium of exchange on this protocol must clear a five-item bar: cost, latency, usability, privacy, and stable value without a freezable centre | Internal derivation from findings — labelled as analysis, not external fact; see findings/2026-12-14-structure-and-the-bar.md |
| 13 | An asset transfer on this protocol costs the Bitcoin fee for one compact transaction (a few hundred satoshis in a quiet fee market — well under a cent to a few cents), structurally below an Ethereum L1 ERC-20 transfer (~50–65k gas, typically dollars), because the protocol consumes only Bitcoin block space: no gas-metered execution, no on-chain state rent. Caveats, inseparable from the claim: in Bitcoin fee congestion (e.g. the 2023–24 inscription spikes) the advantage narrows or disappears; Ethereum L2s are cheaper still in quiet times but settle on separate chains under bridges and sequencers; and the protocol offers no general-purpose computation — the saving exists because the layer does less, deterministically. Dollar figures are illustrative at typical fee conditions, not guarantees | Supported — internal derivation from the protocol design and the reference implementation's fee model, labelled as analysis; see findings/2026-12-16-transfer-cost.md |

Claims move status only through findings filed under
[RESEARCH.md](RESEARCH.md).
