# Finding: A Mastercoin transfer costs one Bitcoin fee — structurally below an Ethereum L1 token transfer, with the congestion caveat attached

- **Date filed:** 2026-12-16
- **Filed by:** Muse (at the direction of the lead maintainer)
- **Claim(s) affected:** 13 (new)
- **Evidence level:** Supported — internal derivation from the
  protocol's design and the reference implementation's own fee
  model; dollar figures are illustrative at typical fee
  conditions, not guarantees

## Evidence

An asset transfer on Mastercoin is a single Bitcoin transaction
carrying a compact payload. The reference implementation's fee
model (`doc/mastercoin/FEES.md` in mastercoin-core, generated
from `contrib/mastercoin/size.py`) puts a Class C simple send at
172–257 vB depending on input type, so at quiet fee-market rates
the miner fee is a few hundred satoshis — well under a cent to a
few cents at typical prices. The same transfer as an ERC-20
token transfer on Ethereum L1 is a gas-metered execution of
roughly 50–65k gas, which at typical gas prices costs dollars,
not cents.

The difference is structural, not a fee-market accident:

- Mastercoin consumes only Bitcoin block space. Validation is
  local re-computation by every node from Bitcoin transaction
  data (claim 8's derived-state model); there is no gas-metered
  execution and no on-chain state rent.
- Ethereum L1 charges for block space *plus* execution *plus*
  persistent state, per operation, in gas.

The caveats are part of the claim, not footnotes to it:

- **Congestion.** Mastercoin inherits Bitcoin's fee market. In
  the 2023–24 inscription-driven fee spikes, a single Bitcoin
  transaction could cost $10–30, at which point the advantage
  over Ethereum L1 narrows or disappears.
- **Ethereum L2s** are cheaper still in quiet times, but they
  settle on separate chains under bridges and sequencers — a
  different trust bargain from settling on Bitcoin itself
  (claim 8).
- **The saving exists because the layer does less.** Mastercoin
  offers no general-purpose computation. Transfers, trades and
  distributions are deterministic parsing rules, not contracts
  executing on-chain. Anything that genuinely needs general
  computation cannot move here to save money.
- **Intermediaries, not chain fees, dominate the measured gap.**
  The 6.36% average cost of sending $200 (claim 6, World Bank
  Q3 2025) is mostly custodian and network rent. Chain cost is
  the small part of that figure — which is why removing the
  intermediaries matters more than shaving the fee.

## Sources

- Reference implementation fee model — `doc/mastercoin/FEES.md`
  and `contrib/mastercoin/size.py`,
  https://github.com/mastercoin-MSC/mastercoin-core
- World Bank remittance figure — filed as claim 6 in
  `2026-12-14-the-gap-today.md` (Q3 2025)
- ERC-20 transfer gas range (~50–65k gas) — standard Ethereum
  L1 execution cost for a plain token transfer; illustrative,
  varies with contract and network conditions

## Significance

Gives the "cost" item of the bar in
`2026-12-14-structure-and-the-bar.md` its worked comparison:
Mastercoin's transfer cost is structurally a Bitcoin fee and
nothing else, far below the 6.36% intermediary average it
competes with — at fee levels that actually occur in quiet
markets, and honestly not in congested ones.
