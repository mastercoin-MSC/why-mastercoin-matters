# Design: Revenue-Share Assets with Protocol-Enforced Distribution

**Status:** Draft for maintainer review. Design discussion only; nothing in this document authorizes implementation, issuance, or any live transaction.
**Scope:** A Mastercoin-layer asset class whose holders receive a defined share of an issuer's sales revenue, distributed by protocol rule rather than by issuer decision.
**Revision:** v4. v2 designed the two mechanisms v1 left as open questions. (1) Distribution enforcement is now specified in two tiers: Tier A (convention plus witnessed default, no consensus change) and Tier B (settlement funds locked at the layer level, releasable only by the epoch distribution, triggerable by anyone — §3.4). (2) Shielded holders are now served by a claim-based distribution model (§3.5) instead of being an afterthought to the public flow. Both mechanisms were then red-teamed; the attacks that still land are recorded honestly in §3.6, and the open-questions list (§8) now contains only what is genuinely still open. v3 adds §7, the plug-and-play adoption kit — an issuer checklist, a fill-in-the-blanks issuance template with recommended defaults, a worked example, and a migration playbook — so an issuer can adopt the design end to end without designing anything. Two of the kit's defaults propose answers to questions §8 reserves for the maintainer (epoch length: monthly, §8.2; claim window: 90 days, §8.6); they are recommendations to issuers, and the maintainer decisions remain open as recorded there. v4 adds §9, the implementer's layer: numbered integration interfaces for an issuer's existing systems, and a phased builder's sequence (Tier A on existing machinery; Tier B as feature-branch consensus work; shielded claims last, gated on §8.7) with the test evidence each phase must produce — so an issuer, a developer, or a reviewer can pick the document up and start.

---

## 1. Why this exists

Tokenized revenue sharing has already been tried, and the attempt is instructive. In April and May 2025, two Reg CF digital tokens were issued on the tZERO platform: **'O'**, against the Overstock brand's intellectual property, and **'BABY'**, against buybuy BABY's. Each promises holders 1% of the brand site's net sales as a dividend — but only *if declared*. The payment is, in the end, a promise the issuer may keep or not, at its own discretion.

The precedent for how that ends sits in the same platform's history. tZERO's own TZROP token (2018) promised holders 10% of adjusted gross revenue as a dividend. The dividend never materialized, and in April 2026 holders voted to convert TZROP into ordinary equity. The token worked; the discretion is what failed the holders.

This spec exists to remove the discretion. The design goal is narrow and testable:

> **If revenue has settled on-chain into the distribution flow, its distribution to holders must be a protocol rule — executable by anyone, auditable by anyone, and not subject to an issuer vote, board declaration, or change of heart.**

What the protocol cannot do is stated just as plainly in §3.3, and this spec does not pretend otherwise.

## 2. What already exists to build on

Nothing here requires a new chain or a new platform. The Mastercoin layer on Bitcoin already provides:

- **Permissionless asset issuance** — any issuer can create a property with a fixed or managed supply, under its own name and terms.
- **Send-to-Many** — a single transaction type that distributes an asset pro-rata to all holders of another property. This is the distribution engine; it has existed in the protocol for years.
- **Pegged-currency machinery** (issue #38 design; Types 57–62, epoch settlement) — a decentralised stable-value asset on the layer, suitable as the settlement asset so distributions are not denominated in a volatile unit.
- **The shielded pool** — holders may hold and receive in shielded form (encrypted notes) rather than in the clear, at their option.
- **Hash-based claim tools (MCQR)** — claim constructions already on main: a party proves entitlement against a published commitment and reveals a nullifier to prevent double-claiming, without revealing which committed entry is theirs. §3.5 builds shielded distribution on this pattern.
- **Escrow and lock patterns, and feature activation gating** — the layer already has escrow/lock constructions and activates new consensus behaviour behind feature flags with activation blocks (the FEATURE_PEGGED pattern). §3.4's Tier B is expressed in this vocabulary; it is nonetheless new consensus work, and §3.4 says so plainly.
- **Atomic swaps** — peer-to-peer exchange of layer assets against BTC and each other, with no venue in the middle.

The revenue-share asset is an issuance convention plus a settlement discipline on top of this machinery, not a new subsystem.

## 3. The mechanism

### 3.1 What the issuer commits to at issuance

At issuance, the issuer publishes — in the property's issuance record, on-chain, immutable in the ways the layer makes issuance records immutable — the following terms:

1. **Distribution rate.** The percentage of net sales revenue owed to holders (e.g. 1%). This is the number the whole instrument is sold on; it must be a term of the asset, not a press release.
2. **Settlement asset.** The Mastercoin-layer asset in which revenue settles and distributions are paid (expected: the pegged asset; see Open Questions).
3. **Distribution epoch.** The cadence — e.g. weekly or monthly epochs — at the close of which settled revenue is distributed.
4. **Revenue definition.** What counts as "net sales" for the brand or business unit the token is issued against, stated as precisely as the issuer's own accounting allows. The protocol cannot audit a definition into existence; it can require that the definition be fixed, public, and changed only by a new issuance, never silently.
5. **Enforcement tier.** Tier A (convention: settled funds sit at the distribution address and distribution is a witnessed obligation — §3.2) or Tier B (locked settlement: settled funds are non-spendable except by the epoch distribution — §3.4). The tier is a term of the asset; an issuer may not quietly downgrade it.
6. **Snapshot rule.** The holder set and balances for an epoch are those at the epoch-close block. Distributions are computed against that snapshot and no other.
7. **Supply recommendation.** Revenue-share properties should be fixed-supply. A managed-supply property lets the issuer mint into its own hands ahead of a snapshot and dilute every other holder's share; the minting is visible on-chain, but visibility is a weaker defence than impossibility. Issuers who choose managed supply should expect the market to price the difference (see §3.6).

Changing any of these terms after issuance is not a parameter update. It is a new instrument, and holders of the old one keep the old terms for as long as they hold it.

### 3.2 The settlement and distribution flow (Tier A)

This is **Tier A**: the enforcement available today, with no consensus change. Its strength is transparency with a timestamp — every input to the distribution is public before the distribution is due, so performance and default are equally undeniable. Its limit is stated in step 4 and §3.3: between settlement and distribution, the issuer's key still controls the funds. Tier B (§3.4) removes exactly that window.

1. **Sales settle on-chain.** Revenue for the epoch is settled into the settlement asset and moved to the distribution address (or addresses) named in the issuance record. This is the step that makes everything else enforceable: money that is on-chain and in the flow is money the protocol rules can reach.
2. **Epoch closes.** At the epoch boundary, the balance earmarked for distribution is a public, verifiable number — anyone can read the chain and compute what each holder is owed: `holder_balance / total_outstanding × epoch_amount`, at the committed rate.
3. **Distribution executes by Send-to-Many.** The distribution transaction pays every holder pro-rata in the settlement asset. Because the expected amount is publicly computable *before* the transaction exists, a distribution that is short, late, or selective is visible to every holder immediately — not discoverable in a filing a quarter later.
4. **Anyone can check; no one can quietly stop it.** The issuer still signs the distribution transaction in the ordinary course (see §3.3 for the limit this implies). But the terms, the settled amount, and the expected payout are all public in advance, so non-performance is a witnessed default the moment the epoch closes, not a discretionary outcome holders must accept as a business decision. Sharpened for v2: the witnessed default is not merely reputational. Because the expected payout per holder is computable from public data, a holder's claim in any dispute — commercial, contractual, or legal — is a number they can prove from the chain alone, without discovery into the issuer's books. Tier A turns non-payment from "the board chose not to declare" into a documented, quantified default by a named party on a known date. That is the strongest position a convention can create, and issuers who want the stronger, mechanical guarantee issue at Tier B instead.

### 3.3 Enforceable vs. issuer honesty — the precise line

This spec's credibility depends on stating this exactly:

- **The protocol enforces:** the asset's terms as issued; pro-rata distribution accounting for whatever funds are placed in the distribution flow; transferability of the asset peer-to-peer; the public verifiability of balances, settlements, and payouts. Under Tier B it enforces one thing more, and it is the important one: funds settled into the lock can move on exactly one path — the epoch distribution — so pro-rata distribution stops being an accounting rule the issuer is trusted to execute and becomes the only thing the settled money can do.
- **The protocol cannot enforce:** that off-chain revenue ever comes on-chain. If a brand sells goods for dollars in a bank account, no blockchain can compel the issuer to settle that revenue into the flow. That step remains issuer honesty — supported by the issuer's legal obligations as a securities issuer (see §5), by the commercial fact that settlement is publicly visible epoch by epoch, and by the market's ability to price an issuer who stops settling. A token whose issuer stops settling should trade like what it is: a claim on a defaulting issuer. What this design removes is the *middle* failure — revenue that arrived, was announced, and then was withheld or redirected by discretion, which is the TZROP failure. Once revenue is in the flow, discretion is over.

### 3.4 Tier B — locked settlement (feature-gated)

Tier B closes the one window Tier A leaves open: the interval between settlement and distribution, during which the issuer's key controls settled funds. Under Tier B, settlement deposits for a property land in an issuance-bound **locked state** at the layer level — a balance tagged to (property, epoch, settlement asset) whose only valid release path is that epoch's distribution. For a Tier B property, settlement *means* deposit into the lock: funds the issuer parks at an ordinary address, or in any other asset than the committed settlement asset, are not settlement under the terms, and their absence from the lock is publicly visible as such. The construction uses the layer's existing escrow/lock vocabulary, but the validity rule is new: a locked balance is non-spendable on every path except a distribution transaction that (a) is computed against the epoch snapshot, (b) pays the transparent holder set pro-rata by Send-to-Many, and (c) moves the shielded holders' aggregate share to the epoch claim pool (§3.5). Any other spend of locked funds is simply an invalid transaction, whoever signs it — including the issuer.

Plainly stated costs and requirements:

- **Tier B needs a new feature flag and consensus work on a feature branch, not main** — activation in the FEATURE_PEGGED pattern: a named feature (working name FEATURE_LOCKED_DISTRIBUTION), an activation block, and properties opting in at issuance. Nothing in this section is live by virtue of being written here.
- **Permissionless trigger.** The distribution transaction's validity is fully deterministic — snapshot, amounts, and destinations are all computable from chain state — so it needs no issuer key. Once the epoch-close block has passed, *anyone* may broadcast it: a holder, the issuer, a third party. Whoever does pays the Bitcoin transaction fee, which is a legitimate block-space cost (§4.1), and gains nothing by paying it except that the distribution happens. There is no privileged distributor and no way to grief the trigger: an early trigger fails the height check, a wrong-amounts trigger fails validation, and duplicate triggers find an already-released lock.
- **Partial settlement.** The lock holds whatever actually settled — no more. If the issuer settles half the epoch's expected revenue, half is locked and half is what distributes. The lock cannot manufacture the missing half; under-settlement remains the §3.3 honesty problem, fully visible per epoch. Distributions execute once, after epoch close, over the total settled for that epoch; settlements arriving after the close belong to the next epoch.
- **Issuer insolvency mid-epoch.** Locked funds are not spendable by the issuer, which is precisely the point at insolvency: the issuer's estate, creditors, or a successor operator cannot redirect them to anything but the distribution, and the permissionless trigger means the distribution does not depend on the insolvent party's cooperation. What a bankruptcy court would make of layer-level non-spendability is a legal question this spec does not answer; what the layer guarantees is narrower and real — no key the issuer or its estate controls can move the money elsewhere.
- **Never triggered.** If no one ever broadcasts the distribution, the funds stay locked. There is deliberately **no expiry sweep and no return-to-issuer path**: any such path reintroduces a diversion route and an incentive to wait it out. The permissionless trigger makes "never" a strong assumption — any single holder can release the whole epoch's distribution unilaterally — and holders should still understand that a locked distribution nobody triggers is a distribution nobody receives.
- **Dust.** Snapshot shares below the layer's dust threshold are not paid as separate outputs; they remain in the lock and roll into the next epoch's distribution for the same property, accumulating until they clear the threshold. No dust is burned and none returns to the issuer.

### 3.5 Shielded holders — claim-based distribution

Send-to-Many pays public balances. A holder whose balance is shielded cannot be paid by that path without being unshielded by it, which would make §4.4's optional privacy meaningless at exactly the moment it matters — receiving income. So shielded holders are served by a **claim model**, modelled on the MCQR hash-based claim tools already on main:

1. **Epoch commitment.** At epoch close, the epoch's distribution commitment is fixed: a Merkle root over the shielded holder set, where each leaf is a commitment to (holder secret, share amount), plus the epoch's total distribution and the shielded aggregate. The root is a **deterministic function of the shielded note commitments on-chain at the snapshot block** — anyone can recompute it, and a commitment that does not match the recomputation is invalid. This matters: if the root were merely published by the issuer (or any single party), that party could silently omit a holder's leaf and the omission would be undetectable to everyone else. Leaves are ordered by commitment hash, not by deposit or snapshot order, so a leaf's position in the tree reveals nothing about whose it is or when they arrived.
2. **Claiming.** A shielded holder claims by publishing a claim that (a) proves their leaf is in the committed root and opens to their amount, (b) reveals a **nullifier** — a one-way value derived from the holder's secret and this epoch's identifier, domain-separated per epoch — which is recorded in a spent set so the same share cannot be claimed twice, and (c) binds the payout destination into the nullifier derivation, so a claim observed in transit cannot be copied and redirected to someone else's address. The payout may be taken to a fresh transparent address or into a fresh shielded note.
3. **Claim window and unclaimed funds.** Claims open at epoch close and remain open for a window set at issuance. **Recommended default: unclaimed amounts roll forward into the next epoch's distribution pool for the same property** — the holder class as a whole does not lose the money, no one has to police stragglers, and nothing ever flows back to the issuer (a return-to-issuer rule would pay the issuer for its holders' inattention). Issuance terms may instead specify burning; what they may not specify is recapture by the issuer. A holder who misses the window loses their specific claim to that epoch — that is the honest cost of the window, and it is why the window should be generous.
4. **Coexistence in one epoch.** One epoch has one settled total. The distribution transaction pays the transparent set directly and moves the shielded aggregate — total settled minus transparent payouts, a publicly checkable subtraction — into the epoch claim pool. Transparent holders are never delayed by shielded claims, and shielded holders draw only from a pool whose size was fixed at the same snapshot.
5. **What privacy is actually preserved.** A claim reveals: that some leaf in the epoch's shielded set claimed, the amount claimed, and the claim's timing. It does not reveal: which leaf, which address or note the share belonged to, the holder's total balance, or any link to the same holder's claims in other epochs (per-epoch domain separation makes nullifiers unlinkable across epochs). Amounts are therefore **not** private at claim time, and claim timing correlates loosely with the epoch — a holder who wants to weaken that correlation can claim at a time of their choosing within the window, to a fresh destination. This spec does not claim more privacy than that.

### 3.6 Remaining weaknesses (red-team notes)

These attacks were run against §§3.4–3.5 in drafting. Where an attack broke something, the design above already carries the fix (destination-bound nullifiers, hash-ordered leaves, deterministic holder-set roots, no expiry sweep). What follows is what still lands:

- **Snapshot gaming is legal and stays legal.** Anyone — including the issuer — may buy the asset just before an epoch-close snapshot and sell after, capturing a distribution they did no long-term holding to earn. This is dividend capture, identical in kind to equity markets; the protocol does not prevent it and this spec does not pretend to. The managed-supply variant is worse — an issuer minting to itself pre-snapshot dilutes holders — and the only defences are the fixed-supply recommendation in §3.1 and the visibility of the mint. For managed-supply properties, this weakness is real and priced, not solved.
- **Tier B strands funds if the trigger ecosystem fails.** The no-sweep rule means a distribution that literally nobody ever triggers — because the asset was abandoned, the holder set dispersed, or the amounts are beneath anyone's fee cost — stays locked forever. The design accepts permanent lockup of abandoned epochs as the price of having no diversion path. Issuers and holders should weigh that against Tier A, where an abandoned distribution address is merely an ordinary (if encumbered) balance.
- **Claim-window griefing is bounded but not zero.** Invalid claims cost their broadcaster fees and are rejected independently; they cannot block, delay, or dilute valid claims, because claims draw against committed amounts rather than racing for a shared pot. The residual grief is fee-market noise, not a correctness risk.
- **Claim amounts and timing leak.** §3.5.5 states the leak plainly: per-claim amounts are public and timing correlates with epochs. A holder population with one dominant holder makes the shielded set's anonymity set small in practice, and no construction in this spec fixes a small anonymity set.
- **Tier B concentrates risk in new consensus code.** A validation bug in the lock rules could strand locked funds permanently — the same no-escape-hatch property that stops diversion stops recovery. This is the strongest argument for Tier B's feature-gated, opt-in, feature-branch path, and against ever making it the only tier.

## 4. Guardrails (non-negotiable)

These are the maintainer's standing protocol philosophies. A revenue-share design that violates any of them is a different design and should not carry this one's name.

1. **No protocol tax.** The layer takes nothing from issuance, transfer, or distribution beyond Bitcoin transaction fees and the cost of block space. (One precise exception exists in the base protocol: the legacy Send-To-Owners transaction burns 0.00000001 MSC per recipient from its sender, credited to no one, as an anti-spam cost on that one transaction type. It is not a fee paid to anyone and this design does not use it.) Fees in this ecosystem are legitimate only when they pay for a real service, pay for broadcast/block space, or take the form of a returnable bond that disciplines behaviour. FEATURE_FEES stays parked off. Nobody — including this protocol's maintainers — skims the distribution on its way to holders.
2. **Permissionless issuance and transfer.** No gatekeeper, no listing committee, no application. An issuer issues; a holder holds; any two parties may trade, including by atomic swap. There is no account to freeze, no venue that can delist the asset into worthlessness, and no platform whose bankruptcy strands the instrument.
3. **Holder self-custody.** Holders hold at their own keys. The issuer never custodies the asset or the distributions, and neither does anyone else on the issuer's behalf.
4. **Optional privacy.** Holding and receiving through the shielded pool is a holder's choice, available on equal terms; the public-flow mechanics above are the default, not a surveillance requirement. Receiving while shielded is served by the claim model in §3.5, so choosing privacy never means choosing to be skipped by a distribution — within the limits §3.5.5 states honestly.
5. **No new intermediary.** This design must not create a fee-charging intermediary, a custodian, or a relay between issuer and holder. The protocol is open-source, non-custodial code and specifications only — it never holds funds, never takes a fee for passage, and never stands in a position where its operator's permission is required. (This is also the FinCEN boundary the project works within: protocol code and specs, never custody, never a fee-charging service.)

## 5. Honest caveats

- **Securities law applies on any ledger.** A token that promises holders a share of revenue is a security whether it is issued on tZERO, on Mastercoin, or on paper. This design changes custody, gatekeeping, and payout discretion. It does not change the issuer's legal duties — registration or exemption, disclosure, and honest accounting are the issuer's obligations exactly as before, and §3.3's honesty step leans on them.
- **Permissionlessness does not manufacture liquidity.** A freely tradable asset can still trade thinly. What this design guarantees is that the asset is never *stranded* — it can trade anywhere, including venues and counterparties that do not exist yet, and it does not die when a platform does. It does not guarantee a buyer at a good price.
- **On-chain settlement is a real operational cost.** The issuer must actually run its revenue through the settlement flow, epoch after epoch. That is treasury work the discretionary model lets an issuer skip. It is also the entire point: the cost is what makes the commitment credible.

## 6. For issuers who have already tried this: adoption

*This section is addressed to a company in Beyond, Inc. / Neighborhood Intelligence's position: you have already issued tokenized revenue shares ('O', 'BABY'), you already believe in the instrument, and your holders are carrying the discretionary-dividend risk described in §1. Here is the honest trade.*

**What you keep.** Your brands, your businesses, your customer relationships, and your economics. The distribution rate is yours to set at issuance — 1% was your number, and it can stay your number. You keep every legitimate revenue line: you may charge for real services, sell real products, and run your business exactly as before. Nothing in this design asks you to give up being a business.

**What changes.** Three things, all of which are costs to you only if you intended to use them:

1. **Discretionary payout control.** Once revenue settles into the flow, paying holders is a rule, not a declaration. You give up the option TZROP's holders discovered — the option to simply not pay. In exchange, your token stops trading at a "will they actually pay?" discount, because that question no longer exists for settled revenue. At Tier B (§3.4) the removal is mechanical rather than promissory: settled funds cannot be spent on anything but the distribution, and anyone — including a single holder — can trigger it.
2. **Gatekeeping rent.** Your holders' asset does not live on your platform, does not need your venue to trade, and cannot be delisted by anyone. You give up being the toll booth for your own instrument — and your holders gain an asset that survives any single company, including yours.
3. **Holder data.** Holders may hold shielded. You give up visibility into who holds your token and what they receive. In exchange, holders who would never accept a data-harvesting instrument can own yours.

**Migration path.** An existing 'O'- or 'BABY'-style token migrates as a new issuance on the Mastercoin layer with the same rate and revenue definition, offered to existing holders as a swap (atomic swap or a simple burn-and-reissue window administered by the issuer, publicly accounted). Holders who swap hold the same economic claim with the discretion removed; holders who decline keep the original instrument and its original terms. The migration is an offer, not a forced conversion — forcing it would repeat, at the migration step, exactly the kind of unilateral move this design exists to prevent (cf. TZROP's conversion vote). The step-by-step version is the playbook in §7.4.

**Why your holders are strictly better off.** Same rate, same underlying revenue, same issuer — with payout discretion removed for settled funds, custody in their own hands, transferability no venue can revoke, and a public, per-epoch record of what was settled and what was paid. Every protection is structural rather than promised. An issuer who intends to pay its holders loses nothing by adopting this; the design only removes options whose value depends on holders not being paid, not being able to leave, or not being able to check.

## 7. The plug-and-play kit

Everything above is the design. This section is the kit: the design reduced to a checklist, a template, an example, and a migration playbook, so that an issuer who wants the instrument does not have to design anything. Every choice the design leaves to the issuer has a recommended default, and the defaults are chosen so that the path of least resistance is the recommended one. The kit lowers the work of joining; it does not lower the obligations. The caveats in §5 apply to kit users exactly as written, and the checklist repeats them at the steps where they bite.

### 7.1 Issuer checklist: zero to first distribution

1. **Fill in the template (§7.2).** Issuer. An afternoon of decisions; the defaults are there if you want them.
2. **Put the offering on a legal footing.** Issuer's counsel. Registration or an exemption, disclosure documents, tax treatment — unchanged from issuing any revenue token, on any ledger (§5). This is the long pole in the schedule; everything after it is days, not months.
3. **Issue the property.** Issuer. One issuance transaction on the layer, with the template values as the issuance record (§3.1). Minutes, plus the Bitcoin transaction fee.
4. **Publish the terms where holders already look.** Issuer. Mirror the issuance record in your offering documents and holder communications; the on-chain record is the authoritative copy. An hour.
5. **Build the settlement path.** Issuer's treasury. A wallet and a repeatable procedure that turns an epoch's revenue into the settlement asset and moves the committed share to the distribution address (Tier A) or into the lock (Tier B). A few days the first time. This is the ongoing operational cost named in §5, and the next step is where the §3.3 line sits: the protocol can enforce everything after settlement; settlement itself is your act.
6. **Run the first epoch.** Issuer. Sell as usual. At epoch end, settle the committed rate of the epoch's net sales into the flow. One treasury operation per epoch.
7. **Close the epoch.** Automatic. The snapshot is the holder set at the epoch-close block (§3.1); expected payouts are computable by anyone from public data.
8. **Distribute.** Tier A: the issuer signs the Send-to-Many distribution (§3.2). Tier B: anyone may broadcast the deterministic distribution transaction, and the shielded aggregate moves to the claim pool in the same step (§3.4). One transaction.
9. **Shielded holders claim.** Holders, individually, within the claim window (§3.5). One claim transaction each. Transparent holders do nothing — they were paid in step 8.
10. **Repeat each epoch, and say so.** Issuer. One short public note per epoch — amount settled, amount distributed — which any holder can verify against the chain in minutes. The note is a courtesy; the chain is the record.

### 7.2 Issuance template: fill in the blanks

| Parameter | Your choice | Recommended default | Why |
|---|---|---|---|
| Distribution rate | ___ % of net sales | 1% | The rate 'O' and 'BABY' holders already bought; continuity is worth more than novelty. |
| Settlement asset | ___ | The pegged asset (§2) | Holders are owed a stable unit; denominating distributions in a volatile asset quietly rewrites the rate. |
| Epoch length | ___ | Monthly | Matches ordinary accounting cadence and keeps distribution costs low; go weekly only if you want non-settlement visible sooner (§8.2). |
| Revenue definition | ___ | The net-sales figure you already report for the brand, as defined in your offering documents | Use a number that already exists, is already audited, and is already published — a bespoke definition invites bespoke disputes. It must be fixed at issuance and changeable only by a new issuance (§3.1). |
| Enforcement tier | ___ | Tier B if FEATURE_LOCKED_DISTRIBUTION is active at your issuance; otherwise Tier A | The tier is fixed for the life of the instrument — take the strongest one live when you issue (§§3.2, 3.4). |
| Claim window (shielded holders) | ___ days | 90 days | Long enough that no ordinary holder plausibly misses it; short enough that epochs close cleanly (§8.6). |
| Unclaimed amounts | ___ | Roll forward into the next epoch's pool | The holder class keeps the money and stragglers cost nobody anything. Issuer recapture is not an available choice (§3.5). |
| Supply | ___ | Fixed | Managed supply lets the issuer mint into its own hands before a snapshot; fixed supply makes that impossible rather than merely visible (§§3.1, 3.6). |

### 7.3 Worked example

A brand site issues 1,000,000 fixed-supply tokens at a 1% rate, monthly epochs, pegged-asset settlement, Tier B — the 'O' structure with the discretion removed.

- **The epoch.** Net sales for the month: $10,000,000. Committed rate 1% → $100,000 owed to holders. The issuer settles 100,000 units of the pegged asset into the lock before epoch close.
- **The snapshot.** At the epoch-close block, transparent holders hold 900,000 tokens; the shielded set holds 100,000. Per-token entitlement: $100,000 ÷ 1,000,000 = $0.10.
- **The distribution.** Anyone broadcasts the distribution transaction. Transparent holders are paid $90,000 pro-rata by Send-to-Many; the remaining $10,000 — the shielded aggregate, a publicly checkable subtraction — moves to the epoch claim pool.
- **Holder A (transparent, 25,000 tokens)** receives $2,500 in the distribution transaction. Nothing to do, nothing to claim.
- **Holder B (shielded, 40,000 tokens)** claims $4,000 from the pool within the 90-day window, revealing a nullifier and taking the payout into a fresh shielded note. The claim shows the amount and the timing; it does not show that it was B (§3.5). If B never claims, the $4,000 rolls into next epoch's pool for all holders — it does not return to the issuer.
- **Holder C (transparent, 3 tokens)** is owed $0.30 — below the dust threshold, so no separate output is created. The $0.30 stays in the lock and rolls into next epoch's distribution, accumulating until C's entitlement clears the threshold (§3.4). At Tier A the same roll-forward is the recommended convention; the Tier A dust rule itself remains open (§8.3).

Total paid or claimable: $90,000 + $10,000 = $100,000 — every unit of the settled amount accounted for, in public.

### 7.4 Migration mini-playbook: an existing token's holders

For an issuer with a live 'O'- or 'BABY'-style token (§6), migration is a voluntary swap offer. Holders who do nothing are not migrated, converted, or diluted — they keep the original instrument, on its original platform, on its original terms, discretionary dividend and all.

1. **Issue the new property** on the layer, copying the old instrument's rate and revenue definition into the template (§7.2). Same economics; new enforcement.
2. **Announce the offer.** The ratio (recommended: 1 new for 1 old), the window's opening and closing dates, the surrender procedure — and, in the same announcement, what happens to holders who decline: nothing. They keep the old token.
3. **Open the window.** A holder who accepts surrenders or burns the old token through the announced procedure, gives an address at their own keys, and receives the new asset 1:1. No holder is asked to custody anything with the issuer beyond the surrender itself.
4. **Account in public.** Publish running totals — old tokens surrendered, new tokens issued — as the window runs. The new side is verifiable on-chain; the surrender side is the issuer's published record, and the two must reconcile to the unit.
5. **Close the window** on the announced date. Recommended: leave a standing 1:1 offer open afterwards for latecomers; it costs nothing and removes deadline pressure from a decision holders should make calmly.
6. **Run both obligations while both instruments live.** The old token's distributions continue on its old terms for holders who stayed; the new asset's run by the checklist (§7.1). The cost of migration is running two flows until the old instrument winds down — and that cost belongs to the issuer, not to holders on either side.

## 8. Open questions

Left open deliberately; these are maintainer decisions, not details to be settled by this draft.

1. **Settlement asset.** The pegged asset from the #38 design is the natural candidate, but whether distributions should be restricted to it, or any layer asset the issuer names at issuance, is open.
2. **Epoch length.** Shorter epochs (weekly) make non-settlement visible sooner; longer epochs (monthly/quarterly) match ordinary accounting cadence and reduce distribution transaction costs. §7.2 proposes monthly as the kit default, pending the maintainer decision recorded here.
3. **Dust and small holders (Tier A).** Send-to-Many to a very large holder set pays some holders amounts below any reasonable transfer threshold. Tier B's rule is set in §3.4 (sub-threshold shares stay in the lock and roll forward); the Tier A convention is open: minimum-payout thresholds with roll-forward to the next epoch, vs. pay-everyone-always, vs. holder-elected accumulation addresses.
4. **Attestation of sales.** How does settled revenue get credibly connected to actual sales — issuer's own published accounts, third-party attestation, point-of-sale integration? The protocol can verify settlement, not sales; the attestation layer is a design space of its own.
5. **Tier B activation parameters.** §3.4 specifies FEATURE_LOCKED_DISTRIBUTION's shape, not its activation: the activation process and threshold, and whether Tier B terms may be issued against a not-yet-active feature, are maintainer decisions for the feature-branch work.
6. **Claim window length.** §3.5 fixes the unclaimed-funds rule (roll-forward by default; never issuer recapture) but not the window's length: long enough that an ordinary holder cannot plausibly miss it, definite enough that epochs close cleanly. §7.2 proposes 90 days as the kit default, pending the maintainer decision recorded here.
7. **Claim construction details.** §3.5 fixes the claim model's shape — deterministic commitment root, per-epoch domain-separated nullifier, destination binding — but the concrete proof construction instantiated from the MCQR tools needs its own technical treatment before any implementation.

## 9. The implementer's layer

§§1–8 are the design and its terms. This section is for the people who would build it. Readiness, stated in the terms §3.4 already uses: **Tier A is a convention implementable now**, on machinery that exists. **Tier B and the shielded claim construction are design-complete, code-zero** — specified here and in §§3.4–3.5, built nowhere, and live on no branch. Nothing in this section changes that; it exists so that when someone starts, they start from the design rather than from a summary of it.

> **Start here.**
> - **Issuer integrating** (you run a business and want the instrument): §7 (the kit) end to end, then §9.1 for the systems work. You do not need §3.4–3.5 unless your counsel or your holders ask how enforcement works — then read §3.3 first.
> - **Developer implementing** (you would build the protocol side): §3 (the mechanism) and §4 (the guardrails), then §9.2 in phase order. Do not start at Phase 2.
> - **Reviewer auditing** (you are checking whether the claims hold): §3.3 (the enforceable/honesty line), §3.6 (what still lands), §5 (caveats), then §9.2's per-phase exclusions — what a phase does *not* do is where overclaiming would hide.

### 9.1 Integration guide: the issuer's existing systems

An issuer adopting this design already has the hard parts: a sales ledger, a reported net-sales figure, a treasury function, and holders with wallets. Integration is the five interfaces below, numbered so an engineering team can ticket against them. None of them touches the issuer's sales systems themselves; the layer is fed from reporting the issuer already produces.

**INT-1 — Sales attestation (per epoch).**
- *Source:* the net-sales figure the issuer already reports for the brand or unit, under the revenue definition fixed at issuance (§3.1). No new accounting is created for this design; if the figure does not already exist in the issuer's reporting, that is a §5 problem, not an integration detail.
- *Interface:* inputs are (property, epoch identifier, net-sales figure, reference to the source report the figure came from). The output is a signed attestation record binding those four values, signed by the attestation key named in the issuance record, published where holders already look, with its hash carried in or alongside the epoch's settlement transaction (INT-2) so the attested figure and the settled amount are permanently linked on-chain.
- *Cadence:* once per epoch, before settlement. A figure revised after attestation is a new attestation for the next epoch, never a quiet edit — the original stays published.
- *Honesty note:* the interface is fixed here; the credibility of what flows through it is §8.4, still open. An attestation proves the issuer *stated* the figure under its own key. It does not prove the figure true (§3.3).

**INT-2 — Settlement deposit (per epoch).**
- *Interface:* inputs are (attested figure from INT-1, committed rate, settlement asset). The output is one transaction: Tier A, a transfer of `rate × figure` in the settlement asset to the distribution address named at issuance; Tier B, a deposit of the same amount into the epoch lock (§3.4). Anything else — a different asset, a different address, a smaller amount — is not settlement under the terms, and is visible as such.
- *Treasury operation:* a settlement wallet holding the settlement asset plus enough BTC for fees, separate from the issuance/master key (which should stay cold; the settlement key is an operational key and should be replaceable without touching the instrument's terms). Acquiring the settlement asset is the issuer's treasury business — exchange purchase, pegged-asset issuance against reserves, or revenue received in the asset directly — and is deliberately outside this interface.

**INT-3 — Epoch close (per epoch, automatable end to end).**
- *Interface:* at the epoch-close block, the snapshot (§3.1) is fixed by the chain, not by the issuer. The issuer's automation — a scheduled job, not a person with a spreadsheet — performs: read the attested figure (INT-1), verify the settled balance matches it (INT-2), compute the expected payout per holder from the snapshot, and publish the epoch note (§7.1 step 10). Every one of those outputs is recomputable by any holder from public data; the automation exists for reliability, not authority.
- *Failure behaviour:* if the settled balance is short of the attested expectation, the automation's job is to say so in the epoch note, in those words — not to smooth it. The witnessed-default property of Tier A (§3.2) depends on the shortfall being named by the issuer's own pipeline before a holder has to find it.

**INT-4 — Distribution trigger (per epoch).**
- *Interface:* inputs are (snapshot, settled total). Tier A: the issuer's operations key signs the Send-to-Many distribution (§3.2) — one transaction, paying the transparent set and, where shielded holders exist, moving the shielded aggregate to the claim pool. Tier B: the transaction is deterministic and keyless; the issuer's automation broadcasts it as a courtesy, and any holder's wallet can do the same if the issuer's does not (§3.4). Output is the distribution transaction id, carried in the epoch note.

**INT-5 — Shielded claim (per epoch, holder-side).**
- *Interface:* inputs are the holder's (leaf opening, epoch identifier, destination). Output is one claim transaction revealing the epoch nullifier and binding the destination (§3.5). This is the only interface a shielded holder ever touches, and it is a wallet function, not an issuer system.
- *Wallet requirements, holders generally:* a wallet that can hold layer assets and receive Send-to-Many outputs needs nothing special for the transparent path — payouts arrive as ordinary balance increases. A wallet supporting shielded holders must additionally: manage shielded notes, construct the §3.5 claim (leaf proof against the published root, per-epoch nullifier derivation), and generate fresh destinations (transparent address or shielded note) for claim payouts. Wallets that cannot do the last three simply serve transparent holders until they can; that is a wallet limitation, not an exclusion from the instrument.

### 9.2 Builder's sequence: the protocol side

Three phases, in dependency order. Each phase names its deliverable, the regtest evidence that would prove it, and what is explicitly not in it. A phase is done when its evidence exists, not when its code compiles.

**Phase 1 — Tier A end to end (existing machinery only).**
- *Builds on:* permissionless issuance, Send-to-Many, and the pegged asset (§2) — all present on the layer today. The work is convention and tooling, not consensus: a reference issuance following §3.1's terms, the INT-1–INT-4 automation as a reference implementation an issuer can copy, and the epoch-note format.
- *Deliverable:* one complete epoch, run by the reference tooling, for a test property with transparent holders.
- *Test evidence (regtest):* issue the property with §3.1 terms; settle a known amount to the distribution address; close the epoch; distribute by Send-to-Many; assert every holder's balance delta equals `holder_balance / total_outstanding × settled_amount` to the unit, computed from chain data alone. Second scenario: settle short, and assert the shortfall is exactly computable by a third party who has only the chain and the attestation — the witnessed-default property, demonstrated rather than asserted.
- *Not in this phase:* any consensus change; the lock (Phase 2); shielded distribution — shielded holders in a Phase 1 epoch can only be paid by unshielding, which is precisely the §3.5 problem Phase 3 exists to solve, and Phase 1 documentation must say so rather than quietly treating shielded balances as out of scope.

**Phase 2 — Tier B locked settlement (feature-branch consensus work).**
- *Ordered work items:* (a) FEATURE_LOCKED_DISTRIBUTION definition and activation gating in the FEATURE_PEGGED pattern — no dependencies, and the activation parameters themselves remain the maintainer's §8.5 decision; (b) the locked balance state and the lock-deposit transaction (INT-2's Tier B form) — depends on (a); (c) the distribution validity rule: consensus computation of the snapshot payout, the single release path, and the shielded-aggregate carve-out to the claim pool — depends on (b); (d) dust roll-forward accounting inside the lock — depends on (c); (e) wallet and relay support for the permissionless trigger (INT-4's Tier B form) — depends on (c), non-consensus.
- *Deliverable:* a feature branch on which a Tier B property runs a complete epoch with no issuer key involved after settlement.
- *Test evidence (regtest):* a spend of locked funds signed by the issuer's own key on any non-distribution path is rejected as invalid; a distribution broadcast by an unrelated third party succeeds after the close block and fails before it; a partial settlement distributes exactly the settled amount, pro-rata; with the issuer's keys destroyed after settlement (the insolvency scenario), the epoch still distributes in full; a second trigger against a released lock is a no-op, not a double payment.
- *Not in this phase:* shielded claims — the claim pool receives its aggregate under (c) but no claim can be made against it until Phase 3; activation on main, which is a maintainer decision (§8.5), not a deliverable of the branch; any change to Tier A, which continues to exist for issuers who issue before the feature activates (§7.2).

**Phase 3 — Shielded claims.**
- *Depends on:* §8.7 — the concrete proof construction instantiated from the MCQR claim tools. That question is genuinely open, and this phase does not begin, even as a prototype against main, until it has its own technical treatment. The dependency is the point: §3.5 fixes the model's shape, and a construction chosen casually here would be the one the whole privacy story rests on.
- *Ordered work items, once §8.7 is answered:* (a) deterministic epoch root computation from on-chain note commitments at the snapshot block; (b) the claim transaction and its validation (leaf opening, amount, destination binding); (c) the per-epoch nullifier spent set; (d) wallet support for INT-5.
- *Deliverable:* a shielded holder claims a correct share from a Phase 2 epoch's claim pool, end to end.
- *Test evidence (regtest):* a valid claim pays the committed amount to the bound destination; a second claim with the same nullifier is rejected; a copied claim redirected to a different destination is invalid; a root that omits a leaf present in the snapshot's note commitments fails recomputation and the epoch's claims halt rather than proceed against a wrong root; an unclaimed share rolls into the next epoch's pool and is never payable to the issuer.
- *Not in this phase:* any privacy property beyond §3.5.5 — claimed amounts and claim timing remain public, anonymity sets remain whatever the holder population makes them, and no work item here pretends otherwise; Tier A shielded distribution, which would need the same construction without the lock and is a separate decision, not a by-product.

---

*Draft prepared for maintainer review. Companion specs in this series (self-custodied title/asset records; commodity receipts and settlement) are scoped but not yet drafted.*
