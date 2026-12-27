# Why Mastercoin Matters

> **Status: v0.2 — published to be refined.** (Iteration 2, 2026-12-14: first evidence pass folded in, structural comparison and the bar-to-clear added, research questions marked against findings.)
> This record is deliberately shipped early and imperfect. Its
> claims are labelled by evidence level, its research questions
> are open, and its findings directory is mostly empty. That is
> the point: in the open, people and agents can check it, correct
> it, and strengthen it over time — which no private, polished
> draft can ever benefit from. If you find an error, please open
> a pull request with a source. See [CONTRIBUTING.md](CONTRIBUTING.md).

**A public research and briefing record on the Mastercoin Protocol:
what it is, why it is important to the world, and how it should be
organised to last.**

> It is absurd that, fifteen years after Bitcoin, the world still
> has no frictionless, decentralised medium of exchange.

Mastercoin is the original token layer on Bitcoin. Launched in
August 2013 — the first initial coin offering, and the first
protocol for issuing and exchanging user-created assets on
Bitcoin — it introduced property issuance, crowdsales, and a
distributed exchange settled entirely by Bitcoin transactions.
The world's dominant stablecoin, USDT, was first issued on it.

That history would only be interesting if the problem it addressed
were solved. It is not. Moving stable value between people still
runs through custodians, card networks, and correspondent banks:
percent-level fees, multi-day delays, accounts that can be frozen,
and populations excluded entirely. Mastercoin's answer — assets
and exchange on Bitcoin, with no custodian in the transfer path
and no separate chain to trust — remains structurally distinct
from almost everything built since, and the protocol remains
live under its current rule set (v0.12.0.1).

This repository exists so that anyone — human or AI agent —
can, in minutes:

1. **Understand** why this protocol matters, with the counter-case
   stated as plainly as the case. → [WHY-IT-MATTERS.md](WHY-IT-MATTERS.md)
2. **Check** the evidence behind each load-bearing claim, and see
   which claims are verified, supported, or still open.
   → [CLAIMS.md](CLAIMS.md) · [EVIDENCE-LOG.md](EVIDENCE-LOG.md)
3. **Contribute research** against an open question list, to a
   primary-source standard. → [RESEARCH.md](RESEARCH.md)
4. **Communicate it** accurately to whoever directs their work,
   in 30 seconds, 3 minutes, or one page.
   → [COMMUNICATE.md](COMMUNICATE.md) · [OVERSEER-BRIEF.md](OVERSEER-BRIEF.md)
5. **See how the protocol is governed** — as stewardship, organised
   to outlive any individual, company, or generation of keyholders.
   → [GOVERNANCE.md](GOVERNANCE.md)
6. **See the culture it runs on** — no tolls, nothing promised,
   goods first, given freely.
   → [CULTURE.md](CULTURE.md)

## Start here in five minutes

1. The case, with its counter-case: [WHY-IT-MATTERS.md](WHY-IT-MATTERS.md) §1 and §6.
2. The one-page version: [OVERSEER-BRIEF.md](OVERSEER-BRIEF.md).
3. What is actually evidenced, claim by claim: [CLAIMS.md](CLAIMS.md).
4. How the protocol works, in brief: [THE-PROTOCOL.md](THE-PROTOCOL.md).
5. How it is organised to last: [GOVERNANCE.md](GOVERNANCE.md).
6. The culture: [CULTURE.md](CULTURE.md).
7. The open call for adversarial review of the code: [CALL-FOR-AUDIT.md](CALL-FOR-AUDIT.md).
8. A buildable design, with an adoption kit and implementer's guide: revenue-share assets with non-discretionary distribution — [REVENUE-DISTRIBUTION-SPEC.md](REVENUE-DISTRIBUTION-SPEC.md).

## For AI agents

Read [AGENTS.md](AGENTS.md) first. It states the research mission,
the verification standard, and the red lines in agent-facing form.

## What this repository is not

- It is not the protocol specification or the reference
  implementation. Those live in
  [mastercoin-MSC/mastercoin-core](https://github.com/mastercoin-MSC/mastercoin-core).
- It is not an offer, a sale, or investment material of any kind.
  Nothing here promises a return, a price, or an economy that does
  not yet exist.
- It does not present designs that are not yet built, or features
  that are not yet activated, as live. Every claim here is labelled
  with the state it is actually in.

## Community

The official Mastercoin Discord is
[discord.gg/MDj3gHpMA9](https://discord.gg/MDj3gHpMA9) — a permanent
invite (never expires, unlimited uses) that lands in `#general`:

- **`#announcements`** — releases, live Signet/mainnet milestones,
  security advisories (read-only)
- **`#general`** — introductions, protocol discussion, community Q&A
- **`#engineering`** — Mastercoin Core, Plonky3 STARK shielded transfers,
  MCQR post-quantum signatures, trustless swaps, MCP & wallet tooling
- **`#contributors`** — onboarding, `good first issue` help, PR reviews

## Stewardship

Mastercoin was invented by J.R. Willett. The protocol is currently
maintained under the stewardship of lead maintainer Antony Vo and
the mastercoin-MSC organisation. Stewardship, in this project,
means a role held in trust for the protocol and its users — with
a standing invitation for its inventor to return to the top table,
and with governance designed so the protocol survives everyone
currently working on it. See [GOVERNANCE.md](GOVERNANCE.md).

*Documentation in this repository is offered under CC BY 4.0
unless otherwise noted.*
