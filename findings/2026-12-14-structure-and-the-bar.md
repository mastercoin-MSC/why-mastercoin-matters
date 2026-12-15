# Finding: The structural difference, and the bar a revival has to clear

- **Date filed:** 2026-12-14
- **Filed by:** Muse (second pass, from the protocol's own design record)
- **Claim(s) affected:** 8, 10, 11, 12
- **Evidence level:** Verified (design); claim 12 is an internal derivation, labelled as such

## Evidence — the structure

Mastercoin state is derived state: every balance, offer, and
issuance is recomputed from Bitcoin transactions by the
reference implementation (`mastercoin-MSC/mastercoin-core`).
From that single design fact, three properties follow without
any further trust assumption:

- **No custodian in the transfer path.** To move an asset, its
  holder signs a Bitcoin transaction. No operator can move it,
  block it at a protocol level, or lose it on a user's behalf.
- **No bridge.** The asset never leaves Bitcoin's settlement
  layer, so there is no bridge contract or custodian set whose
  failure becomes the asset's failure.
- **No separate validator set.** Security of ordering and
  finality is Bitcoin's. The protocol adds interpretation
  rules, not a second consensus to trust or to attack.

Contrast, at the level of *who can stop or take the asset*:
a custodial stablecoin can be frozen by its issuer (filed in
`2026-12-14-the-gap-today.md`); a bridged asset depends on the
bridge's operators; a federated model depends on its
functionaries. These are structural differences, not quality
judgements — each model buys something (speed, cost, features)
with the trust it adds.

## The bar (derived from this repository's own findings)

USDT left this protocol for stated reasons: Bitcoin fees,
confirmation latency, and multi-block exchange crediting
(`2026-12-14-usdt-on-omni.md`). A medium of exchange on this
protocol is therefore not credible until it clears, measurably:

1. **Cost** — an ordinary payment must cost a small fraction of
   the 6.36% average it competes with, at Bitcoin fee levels
   that actually occur, not best-case levels.
2. **Latency** — usable confirmation on payment timescales,
   by layering (as the reference implementation's L2 work is
   designed to do), not by asking users to wait for L1 blocks.
3. **Usability** — sending stable value must be no harder than
   the custodial applications it competes with, including
   recovery from ordinary user error.
4. **Privacy** — a public-ledger payment is visible to anyone;
   private-by-default circulation is part of "frictionless,"
   not an optional extra.
5. **Stable value without a freezable centre** — the peg
   designs under review in the reference repository (issue #38)
   are the open problem here, and are described as such.

## Sources

- Reference implementation and design documents —
  https://github.com/mastercoin-MSC/mastercoin-core
  (`doc/mastercoin/` in that repository)
- Findings filed alongside this one in this repository.

## Significance

Gives claim 8 its worked reasoning, and converts the USDT
migration from a talking point into a five-item, measurable
bar — now carried into WHY-IT-MATTERS.md as §7.
