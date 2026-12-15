# The Mastercoin Protocol, in brief

*Orientation, not specification. The authoritative specification
and reference implementation are in
[mastercoin-MSC/mastercoin-core](https://github.com/mastercoin-MSC/mastercoin-core).*

Mastercoin is a token and asset layer whose data lives in Bitcoin
transactions. There is no separate chain and no separate
consensus: Bitcoin is the settlement layer, and Mastercoin state
is derived state, recomputed deterministically from the Bitcoin
chain. The reference implementation, Mastercoin Core, is a
Bitcoin Core derivative running the v0.12.0.1 protocol rules.

## Core concepts

- **Properties.** Numbered, user-issued assets. Property #0 is
  BTC, #1 is OMNI, and #31 is USDT; hundreds of further properties
  have been issued. Issuance may be fixed, by crowdsale, or
  managed (with grant, revoke, and freeze exercised by the
  issuer address recorded on-chain).
- **Transactions.** Simple and multi-recipient sends, send-to-
  owners distributions, decentralised-exchange offers and trades,
  crowdsale participation, issuance and management operations,
  and the protocol's own administrative message types.
- **A distributed exchange.** Sell offers against BTC and
  property-for-property trading, conducted as protocol
  transactions — no exchange operator holds the assets.
- **Feature activation.** New consensus behaviour is deployed
  in an inactive ("parked") state and becomes live only through
  an authorised activation transaction, scheduled a defined
  number of blocks in advance, with a minimum client version
  that outdated nodes enforce. Governance of that authorisation
  is described in [GOVERNANCE.md](GOVERNANCE.md).
- **Checkpoints.** Derived state is pinned by consensus
  checkpoints and hashes. Any change in how history is parsed
  appears as a divergence — which is why historical
  compatibility is treated as absolute.

## Who can stop the asset? — a structural comparison

Not a ranking: each model buys something with the trust it adds.
The question this protocol's design answers differently is who
stands between a holder and their asset.

| Model | Who can freeze / block a transfer | What else must be trusted |
|---|---|---|
| This protocol (derived state on Bitcoin) | No protocol-level party; transfers are Bitcoin transactions signed by the holder | Bitcoin consensus; correct interpretation of the chain by the reference rules |
| Custodial stablecoin | The issuer, at its discretion (and it exercises it) | The issuer's reserves, solvency, and policies |
| Bridged asset | The bridge's operators / contract governance | The bridge's security on two chains |
| Federated / sidechain model | The federation, by threshold | The functionaries' honesty and liveness |
| Domestic instant rails (Pix, UPI) | The account provider and the state operator | An account in good standing, in one jurisdiction |

Worked reasoning: `findings/2026-12-14-structure-and-the-bar.md`
in the companion record,
[why-mastercoin-matters](https://github.com/mastercoin-MSC/why-mastercoin-matters).

## Direction

The maintenance programme keeps the base layer
consensus-compatible while finishing capabilities described in
the protocol's original design documents — a fully usable
distributed exchange, commerce primitives, and private, low-cost
transacting — on an explicitly non-custodial basis: the protocol
takes no custody, charges no protocol fee, and operates no
fee-charging relay. Work that is designed, in progress, or
parked is described as such wherever it is discussed in this
repository; only activated behaviour is described as live.
