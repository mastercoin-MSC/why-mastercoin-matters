# Why the Mastercoin Protocol matters

*The substantive case, with its evidence status tracked in
[CLAIMS.md](CLAIMS.md). Corrections are welcome as pull requests
with sources; factual errors in this repository are corrected in
the open, with the correction noted.*

## 1. The gap it was built to close

Fifteen years after Bitcoin, an ordinary person still cannot send
stable value to another ordinary person, anywhere on Earth,
cheaply, quickly, privately, and without a custodian's permission.
What exists instead: card networks taking percent-level rent,
correspondent banking that takes days, custodial stablecoins that
can be frozen by their issuer, and payment applications that
exclude whole countries.

A frictionless, decentralised medium of exchange is not one
use-case among many. It is the original promise of this field —
and it is still unmet. The measured version, from the first
evidence pass (see `findings/2026-12-14-the-gap-today.md`):
sending $200 across borders costs **6.36% on average** (World
Bank, Q3 2025), more than double the world's own 3%-by-2030
target, and **1.3 billion adults have no account at all**. The
cheap alternatives that do exist are domestic and state-run, or
custodial tokens a single issuer can freeze. Scoped to that —
*no widely used, frictionless, decentralised medium of exchange
exists* — the claim stands. That gap is the importance.
Everything below explains why Mastercoin, specifically, is a
serious answer to it.

## 2. It was first

Mastercoin (J.R. Willett; whitepaper 6 Jan 2012; Exodus launch
August 2013) was the first token protocol on Bitcoin and its
Exodus the first widely recognised initial coin offering. It established design patterns the field
still uses: user-issued assets on a base chain, crowdsale
issuance, managed properties, and a distributed exchange.
Later token systems — on Bitcoin and on other chains — developed
in a world Mastercoin had already demonstrated.

Priority is not nostalgia. A protocol with an unbroken,
replayable history since 2013 holds a legitimacy that no new
launch can manufacture.

## 3. It carried real value, at world scale

USDT — which became the world's dominant stablecoin — was first
issued on Mastercoin (as Omni, property #31, on 6 Oct 2014),
traded on its distributed exchange, and peaked above $3B on this
protocol in mid-2018, as its sole rail for more than three years.
It later migrated to other chains for stated fee and latency
reasons — the bar any revival of this medium of exchange has to
clear, named by the protocol's own history. Stable value on Bitcoin, without a
new chain and without a custodian operating the transfer rail,
is therefore not a theory. It operated, and at scale.

## 4. Its trust model is structural, not cosmetic

Mastercoin state is derived from Bitcoin transactions. Assets
are held at Bitcoin addresses, transferred by Bitcoin
transactions, and exchanged on the protocol's own distributed
exchange. There is no bridge custodian, no separate validator
set, and no organisation in the transfer path. In an era of
bridge failures and custodial collapses, an asset layer that
inherits Bitcoin's settlement — and no one else's trust — is a
structural argument, not a branding one.

## 5. It is still live

The current rule set (v0.12.0.1) is live consensus. Its
properties — beginning with #1 (OMNI) and #31 (USDT) — exist
today, and its state is re-derived from the Bitcoin chain on
every full reparse. Maintaining this protocol is therefore the
maintenance of a running system in which other people hold
value. That is why its compatibility discipline is absolute,
and why its governance is organised for perpetuity rather than
around any individual.

## 6. The counter-case, stated plainly

- Activity, including USDT, largely migrated to chains with
  lower fees or simpler tooling. Those were real advantages,
  not misunderstandings.
- The protocol was largely unmaintained for a decade. Its
  original governance had no working succession, and that is
  part of the reason it stalled.
- Credible competitors for the same goal exist today, each
  with real trade-offs.
- There is, at present, no large economy native to Mastercoin
  itself. The case above rests on the problem, the history, and
  the structure — not on present-day adoption that does not
  exist.

A reader who hears this section from us first has reason to
trust the five sections before it.

## 7. The bar, named by its own history

USDT did not leave this protocol because the idea failed. It
left, on the record, over fees, confirmation latency, and
exchange crediting times (see
`findings/2026-12-14-usdt-on-omni.md`). So the revival's success
condition is not rhetorical; it is a five-item, measurable bar
(worked in `findings/2026-12-14-structure-and-the-bar.md`):
**cost** far below the 6.36% average it competes with, at real
fee levels; **latency** on payment timescales, by layering;
**usability** equal to the custodial applications; **privacy**
by default; and **stable value without a freezable centre** —
the last of these still an open design problem, and described
as one. A version of this protocol that does not clear that bar
does not answer §1, whatever else it achieves.

On cost, the worked comparison (claim 13, filed in
`findings/2026-12-16-transfer-cost.md`): a Mastercoin transfer
costs the Bitcoin fee for one compact transaction — a few
hundred satoshis in a quiet fee market, well under a cent to a
few cents — where the same transfer as an ERC-20 token transfer
on Ethereum L1, at roughly 50–65k gas, typically costs dollars.
The difference is structural: Mastercoin consumes only Bitcoin
block space, with validation as local re-computation by every
node, and no gas-metered execution or on-chain state rent to
pay for. The caveats travel with the claim: in Bitcoin
fee-market congestion — the 2023–24 inscription spikes are the
recent example — that advantage narrows or disappears;
Ethereum L2s are cheaper still in quiet times, but settle on
separate chains under bridges and sequencers; and Mastercoin
offers no general-purpose computation, so the saving exists
because the layer does less, deterministically. The dollar
figures are illustrative at typical fee conditions, not
guarantees — and against the 6.36% intermediary average in §1,
the chain fee was never the large part of the cost anyway.

## 8. On MSC, plainly

The protocol takes no position on MSC's price and promises
nothing to holders. If MSC is to matter beyond provenance, it
will be because it circulated — held and used by many people
for their own reasons — the way Bitcoin itself first became
real by being spent. Any distribution by the project's
stewards would be a gift in the plain sense: no toll, no
pitch, no promised return.
