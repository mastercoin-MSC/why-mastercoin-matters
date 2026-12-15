# Governance, organised for perpetuity

The question this document answers is not who controls the
Mastercoin Protocol today. It is how the protocol should be
organised so that it lasts — whoever is, or is not, in the room.

The protocol's own history is the design brief. Mastercoin did
not fail technically in the decade after its launch; it slept.
Its founders moved on, its foundation wound down, its protocol
authorities fell dormant, and no succession mechanism existed.
It survived for one reason: its code and its chain were public,
so it could be picked up again. Perpetuity design means making
that survival deliberate instead of accidental.

## Principles

1. **Offices, not owners.** Every role — lead maintainer,
   maintainer, release builder and signer, protocol
   keyholder — is an office: held by a named person, entered by
   proven work, and replaceable by a published procedure. No
   role is property, and the lead maintainer's role is held in
   stewardship for the protocol and its users.
2. **The specification outlives the implementation.** A
   versioned, implementation-independent specification, with
   test vectors, is maintained alongside the reference
   implementation, so that a future team can re-implement the
   protocol from documents and chain data alone.
3. **Protocol authority is narrow, thresholded, and renewable.**
   Feature activation, deactivation, and alert powers are held
   by threshold multisignature arrangements whose holders are
   active and reachable, checked for liveness on a schedule,
   and rotated by a published ceremony that can be run again
   by the next generation of stewards.
4. **Authority changes are height-gated.** Authorisations are
   part of consensus history: past activations are re-verified
   whenever state is rebuilt. Any rotation of authorised
   senders therefore takes effect at a declared future block
   height — the prior set valid below it, the new set valid
   from it — announced well in advance, so that historical
   replay remains exact and nodes have time to upgrade. A
   direct substitution of authorised addresses would invalidate
   history and is never an acceptable method.
5. **No centre of value to capture.** The protocol has no
   treasury and charges no protocol fee. Any administrative
   organisation (holding a domain, a trademark, or hosting)
   is a servant of the protocol and holds no protocol power;
   its dissolution would take nothing with it.
6. **Reproducibility as insurance.** Releases are built
   reproducibly and attested by multiple independent builders.
   Repositories and archives are mirrored. The standing test
   for every organisational choice: if every current
   participant disappeared for ten years, could a competent
   stranger rebuild the software, replay the chain to its tip,
   verify consensus, and resume?
7. **Changes in the open, by proposal.** Numbered proposals,
   a public discussion period, a reference implementation,
   independent review, and testing on public test networks
   precede any activation, which is itself scheduled far in
   advance. Decisions and their rationales are recorded in the
   open, and factual errors in the record are corrected in the
   open.
8. **Succession is rehearsed.** Deputies are named, ceremonies
   are documented, unreachable holders are rotated out by the
   published procedure after a defined period, and the
   continuity arrangements are reviewed on a schedule — as a
   drill, not a sentiment.
9. **Continuity with the protocol's own lineage.** Other
   implementations and organisations of this same protocol are
   peers. Disagreements are settled in proposals and code, in
   the open — not in contests over names or history.

## Encoding this — and its current, honest status

These principles are encoded in small, versioned artefacts, not
in intentions: a governance record and a maintainers record in
the reference repository, the specification with its test
vectors, and the public evidence record in the companion
repository, [why-mastercoin-matters](https://github.com/mastercoin-MSC/why-mastercoin-matters).
As of December 2026 the evidence record is published and the
specification suite is in the reference repository; a formal
`GOVERNANCE.md` / `MAINTAINERS.md` pair for the reference
repository itself is filed as
[mastercoin-core PR #296](https://github.com/mastercoin-MSC/mastercoin-core/pull/296)
and awaits the lead maintainer's review — until it merges, this
document remains the published statement of the principles.

## What this rules out

A foundation with a treasury as the protocol's centre;
token-holder voting as a governance mechanism (the weights are
neither meaningful nor resistant to capture); a permanent,
irreplaceable office-holder of any kind; governance conducted
in private records instead of the public repository; and any
arrangement whose survival depends on one person, one company,
one account, or one set of keys never being lost.
