# Corporate Sandbox — Definitive Design Bible

*A complete, standalone reconstruction. This document requires no prior version to understand — every system is fully specified here.*

---

## SECTION A — Reconstruction Executive Summary

**What changed.** The flagship performance mechanic — a live classifier distinguishing "Drafting" from "Refinement" typing patterns — is retired and replaced by two decoupled systems: **Precision Rating**, a scored signal based on how many test-run attempts a ticket took relative to an authored par, and **Cadence**, an unscored, purely ambient typing-feel layer. This resolves a direct contradiction in the prior design, which called the old mechanic the game's defining originality claim while simultaneously making it non-gating for completion — those two claims can't both be true, and the new system doesn't have to reconcile them because it was never built to be gating in the first place. The primary genre label changes from "real-code puzzle game" to a narrative-systems hybrid, because a direct calculation against the campaign's own stated pacing numbers shows roughly half of total playtime isn't spent solving tickets at all — the label is fixed to match the design, not the other way around. The Debug and Triage ticket families, previously distinguished only by narrative framing over an identical validation pipeline, now have a genuine mechanical difference: Triage tickets carry a second resolution state, Stopgap Success, that Debug structurally cannot have. The Staff-chapter climax has an explicit ten-day sequence, with the two narrative arcs' climaxes linked mechanically rather than simply co-occupying the same chapter. Accessibility is rebuilt around five independent axes, replacing a single bundled setting that lost its function once the old mechanic disappeared. A formal security red-team validation gate is added — a real gap in the prior roadmap despite its own threat model naming the exact risk this gate tests for. Two narrow, carefully-scoped community features (a leaderboard limited to the one ticket family with genuine solution variety, and a shareable campaign-completion stats card) replace a blanket rejection of all such features, arrived at by checking whether genre precedent actually applies to this game's content rather than assuming it does or doesn't.

**What was preserved.** The six-resource economy (AP, Overtime, Burnout, Tech Debt, Crash, Reputation) is untouched in substance, having survived two independent stress-testing passes as the single most load-bearing system in the design. The "no branch is free" narrative principle, the entirely-digital world design, the five-person NPC cast and its trait-consequence system, and the two-arc (not three) narrative structure are all preserved without modification.

**What was removed.** The Calendar app (its function absorbed into existing systems) and the live edit-pattern classifier (the hardest, least-precedented piece of engineering the design previously required).

**Why.** Every change traces to a specific, checkable problem: an unresolved contradiction, a missing worked example, an uncosted risk, a competitive-analysis gap, or an assumption that turned out not to hold under its own arithmetic. Total production scope is reported honestly as flat relative to the prior estimate, not reduced — the schedule savings from retiring the hardest engineering risk were offset by the cost of fixing everything else that needed fixing. That finding is reported plainly in Section F rather than smoothed over.

---

## SECTION B — Design Decisions That Changed

| Old Design | New Design | Reason | Evidence | Risk |
|---|---|---|---|---|
| A single live-classified performance mechanic ("Two-Phase Flow") serving as both the game's central originality claim and a non-gating bonus layer | **Precision Rating** (scored, attempt-count based) + **Cadence** (unscored, ambient) | The dual claim was contradictory, and the classifier was the single hardest, least-precedented engineering problem in the design | Reasoning-level; genre precedent (attempt/cycle-based scoring is well-established; live edit-pattern classification has none) | Trades away the felt, moment-to-moment "being measured on how you type" tension for reliability and thematic coherence — a real, named cost, not a free upgrade |
| Reckless-Commit tax triggered by recency of an active Flow State | Triggered by submitting with fewer test-run attempts than a ticket's Par value | Follows directly from the mechanic change; incidentally more intuitive — "reckless" now means "skipped verification to ship faster" | Direct entailment | Requires Par calibration per ticket, same tuning burden as before, cheaper to test |
| One validation pipeline shared identically by Debug and Triage | Triage gains a second resolution state, **Stopgap Success**, on a critical test subset distinct from the full suite | The two families were mechanically identical, differentiated only by narrative framing | Design-level; the "good enough, stops the bleeding" language already existed but was never built into the mechanism | A poorly-calibrated critical subset could make Stopgap the obvious choice every time, undercutting the intended trade-off |
| "Real-code puzzle game" as the primary genre label | Narrative systems game with real, executable Python at its core | The label's own stated per-ticket time targets, run against the ticket-tier distribution, show roughly half of total campaign time isn't ticket-solving | Direct arithmetic on the design's own numbers | A hybrid genre is a harder single sentence to market than a clean puzzle-game pitch |
| Both narrative arcs converge at Staff tier with no specified sequencing | An explicit ten-day sequence, with the Expense Ring's Day 4 resolution mechanically affecting the Whistleblower arc's Day 6–7 cost and evidence strength | Two major climaxes with no sequencing risk landing as a pile-up rather than a crescendo | Design-level, untested | Commits to a specific ten-day content and pacing budget not previously made explicit |
| A single bundled "Typing Fluency Floor" accessibility axis | Five independent axes: Input Assistance, Reading Aids, Pacing Controls, Visual Accessibility, UI Density | The old axis existed to rescale the retired mechanic; keeping its name while quietly repointing it at different systems would hide what changed | Direct entailment of the mechanic change | New reading-aid content is real, previously uncosted authoring work |
| No adversarial security milestone anywhere in the roadmap | A formal red-team gate, unconditional — blocks release regardless of what else is ready | The threat model itself names disguised-malware submissions as a real risk; nothing tested for it | This is a correction of an omission, not new scope | None — this closes a real gap |
| A blanket rejection of leaderboards, Workshop content, and score comparison | A Refactor-only leaderboard (the one family with genuine multi-solution variety) plus a local, shareable stats card | Checking the actual shape of this game's content against genre precedent shows most ticket families don't support meaningful comparison, but one genuinely does | Reasoning plus verified competitive data | The leaderboard needs real backend infrastructure, initially undercosted |

---

## SECTION C — The Complete Standalone Bible

*Everything below is self-contained. It does not assume the reader has seen any other version of this design.*

### Part 1 — Executive Vision & Design Constitution

**Elevator pitch.** Corporate Sandbox is a narrative workplace dramedy where you write and execute real Python to survive inside a fictional tech company — not a puzzle game with a story attached for flavor, and not a visual novel with occasional coding minigames, but a design that gives its ticket-solving half and its narrative-and-economy half genuinely equal weight, because that's how the player's time actually splits.

**Player fantasy.** You are the engineer who notices what's wrong — with the code in front of you, and with the room you're sitting in. Every instrument the company uses to measure you (a velocity chart, a manager's "great job!") is watching something adjacent to the truth. The fantasy is the private, earned knowledge that you can tell the difference, expressed twice: once when you fix a bug the tests can't fully specify, and once when you choose whether to say something the org chart doesn't want said.

**Genre.** A narrative systems game with real, executable-Python skill content at its core — closer in spirit to *Papers, Please* (a bounded daily loop, real stakes in a shared currency, a job that is also a moral position) than to a pure puzzle box, while requiring genuine programming literacy no *Papers, Please*-adjacent audience would already have.

**Audience.** Primary, and a hard requirement rather than a preference: people who can write real Python — the game cannot be completed without this — who are also drawn to narrative-driven, systems-heavy indie games rather than a pure optimization puzzle box. Secondary: narrative and simulation enthusiasts with some programming exposure, drawn in by the workplace satire first.

**Pillars.**
1. *Real Code, Real Judgment.* The player writes and reasons about actual, executable Python, validated by real hidden tests. Skill is expressed through verification efficiency and code-review judgment — never transcription speed.
2. *Systemic Workplace Risk.* The economy makes every day a real, finite budget and every shortcut a felt trade-off. This is the single most load-bearing pillar in the entire design — more so than Pillar 1 — confirmed by direct testing (Section J).
3. *No Branch Is Free.* Narrative choices are denominated in the same economic currency as gameplay choices. The systemically-rewarded path and the ethically-correct path are never automatically the same.

**Anti-pillars.** Not a live-service game — no dailies, no seasons. Not an exploration or environment game — entirely digital, no spatial navigation. Not a game where typing speed determines completion of anything, ever.

**Differentiation.** The single verifiable, defensible originality claim: this is the only title in its competitive set using a real, unmodified, widely-known programming language rather than an invented assembly-like one (Section H has the full comparison). This claim doesn't depend on any performance mechanic surviving contact with players — it's true regardless.

**Success definition.** *Best case:* critical attention from outlets that cover this specific genre, a Very Positive Steam rating across a few hundred to low-thousands of reviews, real if modest word-of-mouth in programming-adjacent communities. *Base case:* Mostly Positive to Positive, low hundreds of reviews, discovery driven by the developer's own community-building rather than algorithmic discovery, modest commercial return relative to hours invested. *Downside case:* sub-100 reviews, minimal organic discovery — a real possibility given the deliberate absence of genre-standard community infrastructure and a thin marketing plan. None of these are promises.

**Design constitution.**
1. Typing speed never determines ticket completion, at any tier, at any accessibility setting.
2. No system claims to measure something it can't actually observe.
3. No scored feedback may require interpreting an ambiguous, real-time signal — if a score's change can't be explained in one sentence, it doesn't ship.
4. Tech Debt and Burnout are never permanently unrecoverable.
5. No narrative choice is free in every currency it touches.
6. No new ticket family is added without a genuinely different valid-solution-space shape from every existing family — a different theme wrapped around an identical pipeline doesn't count.
7. No mechanic is claimed fun before playtest evidence exists.
8. No security claim is made without adversarial testing against known escape techniques.
9. No scope is added without stating what it costs another system.
10. Accessibility settings change how much friction stands between the player and what's being tested — never what's being tested.
11. No community or replay feature is added because competitors have it — only after checking whether this game's actual content would make it meaningful.
12. If a mechanic uses the same category of measurement the game's own satire criticizes, that must be a deliberate, examined choice.

### Part 2 — Player Experience, Core Loop & Session Architecture

**The six-layer loop hierarchy.**

| Layer | Timescale | Tension | Release |
|---|---|---|---|
| Second-to-second | Seconds | Is this line right? | A test passes locally, or an error resolves |
| Minute-to-minute | 1–15 min | Mounting attempt count, Cadence's ambient shift | Clean Success, Stopgap Success (Triage only), or a Reckless-Commit choice |
| Ticket | Whole ticket | Will this resolve before AP runs out? | Reward reveal, Precision Rating band, Tech Debt/Burnout delta |
| Workday | One in-game day | AP scarcity, Standup choice, looming Clock Out | End Day Transition — Burnout added, Crash Probability rolled, narrative micro-beats land |
| Chapter | One tier | Promotion gate approaching, arc pressure building | Promotion confirmed, chapter-closing beat |
| Campaign | Full playthrough | Two arcs converging | Staff-chapter climax sequence, epilogue |

**Second-to-second and minute-to-minute.** The player reads a ticket spec, writes or edits real Python, and runs it against visible tests as often as they like. Cadence provides a purely cosmetic ambient shift during sustained, fluent typing — no meter, no threshold, nothing to lose. Precision Rating accumulates silently in the background, counting genuine test-run attempts against the ticket's Par value; nothing about it is shown until Clean Success. This is a deliberate break from a moment-to-moment, live-interpreted performance signal: Precision Rating is revealed once, quietly, after the fact.

**The ticket layer.** A ticket resolves exactly one of three ways: **Clean Success** (all hidden tests pass — Precision Rating band revealed), **Stopgap Success** (Triage only — a critical test subset passes, a Follow-Up Debt flag attaches), or a **Reckless-Commit choice** (partial pass with fewer attempts than Par — fix properly at real time/AP cost, or ship at a Tech Debt tax).

**The workday and chapter layers.** A workday spends the day's AP budget (8 base, tuning range 7–9) across 1–3 tickets plus social and app interaction time, opens with a Standup choice (Lie / Refactor / Confront), and closes with an End Day Transition where Burnout Added and Crash Probability are both evaluated once, together. A chapter is a tier (Junior → Mid → Senior → Staff), closing on a promotion gate jointly requiring Reputation and RSU value, plus a narrative beat specific to that chapter's arc progress.

**Pacing.** No more than two consecutive tickets share a Family within a chapter. The Junior chapter is deliberately Build-heavy for onboarding, but Debug appears by ticket 5–6, before repetition fatigue sets in.

**The genre, honestly.** Per-tier time targets (Junior 2–4 min, Mid 5–8, Senior 8–15, Staff 15–25 minutes per ticket) run against the tier distribution (8/9/8/6 tickets) put actual ticket-solving time at roughly 4.9 hours of an 8–12 hour campaign — meaning **roughly half of total playtime is narrative, economy management, and social content, not puzzle-solving.** This is stated here as a design decision, not an accident: the narrative and the economy are, independently, the two strongest systems in this design, and the game is built to give them that share of the player's time deliberately. A player who wants a pure code-puzzle experience with none of that should look elsewhere — this game is not that, and does not pretend to be.

**Session architecture.** Save points exist at ticket boundaries at minimum; mid-ticket pause and resume is fully supported, since the design has no timers and no principled reason to punish a player for stepping away. Typical session length is 30–90 minutes, aligned to 1–3 tickets and their surrounding workday content.

**Emotional curve.** Early game: low stakes, onboarding, a mounting unease rather than acute dread — the economy's consequences are real but always recoverable, and the game's emotional register is calibrated to that honestly rather than oversold. Mid game: economy pressure becomes felt, both arcs begin accumulating. Late game: arc convergence and the Staff-chapter climax sequence (Part 9).

### Part 3 — Core Skill System: Precision Rating & Cadence

**What an expert does better than a novice.** Not type faster. A player who reasons well before submitting — who forms a correct hypothesis, reads the spec carefully, anticipates edge cases — needs fewer test-run attempts to reach a working solution than a player who submits, sees what fails, and iterates blindly. That's the actual skill this system measures: verification efficiency, not transcription speed.

**Alternatives considered.** Raw typing speed measures transcription, which correlates weakly with programming skill at best. Live classification of edit-pattern "shape" (distinguishing exploratory drafting from targeted refinement) can proxy planning quality, but requires inferring intent from surface behavior in real time — a genuinely hard, unprecedented engineering problem, and a step removed from the skill it's trying to measure. Time-to-completion punishes careful, methodical players, which this design specifically avoids. Submission efficiency — how many test-run cycles a solution took relative to an authored par — directly reflects planning and debugging quality, requires no live behavioral inference, and remains meaningful at every difficulty tier by construction, since harder tickets have more room to differentiate attempt counts between skilled and unskilled play.

**Precision Rating (scored).** Every ticket carries an authored **Par** value — the expected number of test-run submissions for a competent solve, calibrated per tier and Family. At Clean Success, the ticket is banded: attempts ≤ Par−1 → **Precise**; attempts = Par → **Solid**; attempts > Par → **Iterative**, which still carries full reward — no penalty, only the absence of a bonus tag. Any Regression during the attempt (a previously-passing test broken by a later submission) demotes the final band by one step regardless of attempt count, since a regression is evidence of not tracking one's own state, independent of how many tries it took. The band is revealed once, quietly, at Clean Success — a small colored tag, never a meter, never something that can be lost mid-ticket.

Attempts only count toward Par if the submitted code differs meaningfully from the player's immediately prior submission (a change-magnitude check against code the sandbox already has to parse for execution). This closes an otherwise-real exploit: padding in throwaway, near-identical submissions purely to inflate the attempt count before shipping something genuinely rushed.

**Cadence (unscored, ambient).** During sustained, fluent typing, the editor's background color temperature shifts by a barely-perceptible amount toward warm, fading back during pauses, paired with a very quiet ambient audio layer gaining one soft harmonic during the same stretches — never a discrete per-keystroke sound, never a particle effect or any motion effect competing for the eye. It has no threshold to cross, no state to lose, no player-facing number, and no interaction with any other system. It exists so that writing real code continues to feel good, honestly scoped as texture rather than smuggled in as substance.

**What this costs.** The felt, spotlighted tension of "I am being measured on how I type, right now" is genuinely absent from this design. That tension was real, and worth naming as a real loss traded away for reliability, thematic coherence (see below), and a validation path that doesn't require unprecedented engineering.

**Why this fits the theme, not just the schedule.** This game's whole premise is that the instruments a workplace uses to measure you are never the same as the truth about you. A live edit-pattern classifier measuring surface typing behavior is, mechanically, the same category of surveillance as the in-fiction dashboards the satire criticizes. Precision Rating measures something closer to what those dashboards can't see — whether the player reasoned correctly — which makes the game's own central mechanic walk the walk of its own thesis rather than quietly contradicting it.

**Reckless-Commit interaction.** A submission that passes some but not all hidden tests, made with fewer attempts than Par, presents a choice: fix it properly — free of any formal tax, but at the real cost of the player's own additional time and AP-equivalent effort — or ship it anyway, at a flat Tech Debt tax (+6, versus +2 for a partial ship that occurs after Par attempts have already been made in good faith).

**Validation.** The pass condition for this system: testers report the revealed band as earned rather than arbitrary, and report that the Iterative band doesn't feel like a punishment. Because this system only requires counting existing events (test-run attempts, regressions), it can be tested inside the very first playable prototype — no purpose-built classification harness is needed first, which is a significant, structural advantage over a live-inference-based alternative.

### Part 4 — Ticket & Software-Work Design

**Taxonomy.** Five families: **Build** (implement new functionality from a spec), **Debug** (isolate and fix a root cause in existing, mostly-correct code, with zero tolerance for regression), **Refactor** (restructure code without changing its behavior — the existing test suite is the ticket's own hidden tests, unmodified), **Review** (a discrete judgment call — Approve, Request Changes, or Block — with no typing at all), and **Triage** (an incident-framed variant of Debug that accepts a "good enough, stops the bleeding" partial resolution as a legitimate, rewarded outcome, distinct from Debug in mechanism, not just tone).

**Ticket resolution states.** Build, Debug, and Refactor resolve as Clean Success or a Reckless-Commit choice, exactly as in Part 3. Review resolves as a binary correct/incorrect judgment, with no submission-count mechanic. Triage alone carries a second, distinct resolution path:

**Stopgap Success.** Each Triage ticket's hidden-test suite is authored with an explicit critical subset — the tests representing "the incident is contained" — separate from the full suite representing "this is properly fixed." Passing the critical subset, even with broader non-critical tests still failing, resolves the ticket as Stopgap Success: full reward is granted, the incident closes, and a lightweight Follow-Up Debt flag attaches, revisitable later for a small Tech Debt reduction or ignorable at a small ongoing cost. Passing the full suite still resolves as an ordinary Clean Success. This is what makes "stops the bleeding" a real trade-off with mechanical teeth, rather than flavor text sitting on top of a pipeline that's secretly identical to Debug's.

**Difficulty bands and Par ranges.** Junior tickets: Par 2. Mid: Par 3. Senior: Par 4. Staff: Par 5, sometimes higher for tickets built around multiple interacting defects.

**Tier distribution across the 31-ticket campaign.** Junior 8 (mostly Build, Debug introduced by ticket 5–6), Mid 9 (Build, Debug, first Refactor and Review appear), Senior 8 (Debug, Refactor, Review, first Triage), Staff 6 (the hardest and most narratively load-bearing tickets of each applicable family).

#### Worked Content — Junior Tier

**JR-BUILD-02 — "Calculate Order Total With Membership Discount Tiers."**
*Spec given to the player:*
```python
def calculate_order_total(items, membership_tier):
    """
    items: list of dicts, each with 'price' (float) and 'quantity' (int)
    membership_tier: str, one of 'standard', 'silver', 'gold'
    Discounts: standard 0%, silver 5%, gold 10%.
    Returns: total cost after discount, rounded to 2 decimal places.
    """
```
*Hidden tests:* empty cart → 0.0; single item; multiple items summed; each discount tier; quantity multiplication; an unrecognized tier string (must not crash, must default sensibly); a two-different-item rounding-order case (verified: sum-then-round gives 19.04 on `{price: 18.12} + {price: 1.92}` at silver tier, while rounding each line before summing gives 19.03 — a genuine, confirmed divergence, not an assumed one).
*Failure categories:* `WrongAnswer`, `Crash` (on the unrecognized-tier case, if implemented as a raw dict index rather than a safe lookup), `RoundingError`.
*Novice mistake:* rounds each line item individually before summing, producing a total off by a cent on multi-item carts.
*Intermediate mistake:* handles discount tiers via nested conditionals but crashes on an unrecognized tier instead of defaulting.
*Expert approach:* a discount lookup with a safe default, sum-then-round-once.
*Why it's fun:* a spec that reads as trivial with two real, independently discoverable traps — calibrated exactly to early-game pacing, where slack still exists but isn't guaranteed.
*Solve time:* 2–4 minutes. *Par:* 2. *Economy/Narrative:* standard, none — a deliberately pure onboarding ticket. *Authoring cost:* baseline (1.0×). *Exploit:* none meaningful.

**JR-DEBUG-02 — "The Pagination Helper Drops the Last Item on Every Page."**
*Faulty code given to the player:*
```python
def get_page_items(items, page_number, page_size):
    start = page_number * page_size
    end = start + page_size - 1
    return items[start:end]
```
*The bug:* Python slicing excludes the end index; subtracting one before slicing double-excludes the last element of every page.
*Fix:* `end = start + page_size`.
*Hidden tests:* full first page; a continuing second page; a partial final page; a page beyond the data range (must return empty, not error); `page_size = 1` (a degenerate case the buggy version breaks especially badly).
*Novice mistake:* patches the symptom by appending one extra item after the slice, which fails on the partial-final-page case.
*Intermediate mistake:* overcorrects to `+ 1`, now including an item from the next page.
*Expert approach:* removes the erroneous adjustment entirely, understanding slice-end semantics rather than pattern-matching a fix.
*Why it's fun:* an extremely common, realistic bug class that rewards understanding *why* the fix works, not just recognizing a shape.
*Solve time:* 2–4 minutes. *Par:* 2. *Authoring cost:* 1.3×.

#### Worked Content — Mid Tier

**MID-DEBUG-02 — "The Nightly Batch Job Silently Drops Records."**
*Faulty code:*
```python
def process_batch(records):
    """
    records: list of dicts with 'id', 'amount', 'status'
    Returns: ids of records with status == 'pending' and amount > 0, no duplicates.
    """
    seen_ids = set()
    processed = []
    for record in records:
        short_id = record['id'][:8]
        if short_id in seen_ids:
            continue
        seen_ids.add(short_id)
        if record['status'] == 'pending' and record['amount'] > 0:
            processed.append(record['id'])
    return processed
```
*The bug:* the dedup key is truncated to the first 8 characters. Two genuinely different records whose IDs share an 8-character prefix collide, and the second is silently dropped.
*Fix:* dedupe on the full ID.
*Hidden tests:* two records with different full IDs but identical 8-character prefixes must both appear if otherwise valid; true duplicates still correctly deduped; status and amount filters still respected; a 200+-record batch with several colliding prefixes checked against an expected count.
*Novice mistake:* assumes the bug is in the status/amount filter and burns attempts rewriting that logic without touching the dedup line.
*Intermediate mistake:* widens the truncation to `[:16]` instead of removing it — passes the basic tests, fails a hidden test built around two IDs identical in their first 16 characters. This is the specific trap that makes the ticket Mid-tier: the shallow fix looks correct.
*Expert approach:* recognizes any truncation at all is wrong for a uniqueness check.
*Solve time:* 5–8 minutes. *Par:* 3. *Authoring cost:* 1.3×.

**MID-REFACTOR-02 — "Untangle the Nested Discount-Calculation Logic."**
*Starting code, correct but poorly structured, behavior must be exactly preserved:*
```python
def calculate_discount(customer_type, order_total, is_holiday):
    if customer_type == 'employee':
        if order_total > 500:
            if is_holiday:
                return order_total * 0.30
            else:
                return order_total * 0.25
        else:
            if is_holiday:
                return order_total * 0.20
            else:
                return order_total * 0.15
    else:
        if customer_type == 'vip':
            if order_total > 500:
                return order_total * 0.20
            else:
                return order_total * 0.10
        else:
            if is_holiday:
                return order_total * 0.05
            else:
                return order_total * 0.0
```
*The hidden trap:* the `vip` branch never checks `is_holiday` — VIP customers get the same discount regardless. Easy to miss, and easy to accidentally "fix" while restructuring, since every other branch does check it. A refactor that makes VIP holiday-sensitive is a behavioral regression, even though it looks like it's making the code more consistent.
*A valid expert refactor* uses a lookup table keyed by `(customer_type, tier, is_holiday)`, with both VIP rows deliberately identical regardless of the holiday key — preserving the quirk, not fixing it.
*Hidden tests:* the full existing behavioral suite across every customer type, order-total tier, and holiday flag, run continuously — this ticket needs no bespoke tests beyond what a correct implementation of the original would already require.
*Novice mistake:* reformats without restructuring — technically passes, scores no structural bonus.
*Intermediate mistake:* builds the lookup table correctly everywhere except silently "corrects" the VIP asymmetry — the single most likely failure mode, by design.
*Expert approach:* preserves the quirk explicitly, resisting the urge to clean up behavior that wasn't asked to change.
*Solve time:* 6–9 minutes. *Par:* 3. *Economy interaction:* reduces Tech Debt by 3–5 points on Clean Success. *Authoring cost:* 1.4×.

#### Worked Content — Senior Tier

**SENIOR-DEBUG-02 — "A Logic Inversion Spanning Two Functions."**
*Faulty code:*
```python
def is_within_business_hours(hour):
    """Returns True if hour (24h int) falls within 9am-5pm business hours."""
    return hour < 9 or hour > 17

def process_refund_request(purchase, current_hour):
    if not is_within_business_hours(current_hour):
        return False, "Refunds can only be processed during business hours."
    if purchase['is_final_sale']:
        return False, "Final sale items are non-refundable."
    return True, "Refund approved."
```
*The bug:* `is_within_business_hours` is inverted — its docstring says it returns True *within* business hours; the implementation returns True *outside* them. The calling function's own logic is internally consistent and reads correctly in isolation — the defect lives one level down, in a function whose name and docstring actively mislead.
*Fix:* `return 9 <= hour <= 17`.
*Hidden tests:* mid-business-hours approval; overnight rejection with the correct failure reason attributed; both exact boundary hours (9 and 17) approved; a boundary hour combined with a final-sale item rejected for the correct reason specifically (testing failure-category attribution, not just pass/fail).
*Novice mistake:* patches the caller with a double-negation instead of touching the broken helper — the symptom disappears, the helper remains wrong for any future caller.
*Intermediate mistake:* fixes the helper but writes `9 < hour < 17`, introducing a new off-by-one that rejects the exact boundary hours.
*Expert approach:* fixes the root-cause function with correct inclusive boundaries.
*Why it's fun:* root-cause tracing, not pattern-matching — the caller looks correct, and a player who trusts the helper's name over its behavior will look in the wrong place first.
*Solve time:* 10–14 minutes. *Par:* 4. *Authoring cost:* 1.3×.

**SENIOR-REVIEW-01 — "Approve, Request Changes, or Block: The Inactive-User Flag."**
*Code presented for review:*
```python
import datetime

def get_inactive_users(users, cutoff_days=90):
    """Returns ids of non-admin users inactive for more than cutoff_days."""
    inactive = []
    today = datetime.date.today()
    for user in users:
        if user['is_admin']:
            continue
        days_since_login = (today - user['last_login']).days
        if days_since_login > cutoff_days:
            inactive.append(user['id'])
    return inactive
```
*Decision options:* **(A) Approve** — the logic reads as correct. **(B) Request changes** — "off-by-one, should be `>=`" (decoy — "more than cutoff_days" genuinely means strictly greater-than). **(C) Request changes** — "calling `datetime.date.today()` inside the function makes it non-deterministic and untestable without injecting the current date" (**correct** — a real, senior-level maintainability critique: the function's output silently depends on wall-clock time, breaking reproducible tests). **(D) Block** — "exposes inactive users' IDs, enabling account enumeration" (decoy — an overreach for an internal utility with no external exposure implied).
*Why it's fun:* demonstrates the "something IS wrong, and it's the subtle one, not the loud one" version of Review, complementing the sometimes-nothing's-wrong version elsewhere in the taxonomy — together these two modes are what make Review a genuine judgment test.
*Solve time:* 8–12 minutes, reading and reasoning only. *Authoring cost:* 0.6×.

#### Worked Content — Staff Tier

**STAFF-DEBUG-02 — "Multiple Interacting Faults in the Retry Queue."**
*Faulty code:*
```python
def enqueue_retry(queue, job, max_attempts=3):
    job['attempts'] = job.get('attempts', 0) + 1
    if job['attempts'] <= max_attempts:
        queue.append(job)
    return queue

def process_retry_queue(queue):
    """Processes each job; failures are re-enqueued for retry. Returns completed ids."""
    completed = []
    for job in queue:
        try:
            job['handler']()
            completed.append(job['id'])
        except Exception:
            enqueue_retry(queue, job)
    return completed
```
*Fault 1:* `queue` is mutated while being iterated in the same loop — retried jobs can re-enter the same processing pass, producing load-dependent, inconsistent behavior.
*Fault 2:* the retried job is the same mutable dict object re-appended, not a copy — its attempt counter is entangled with whichever iteration position the loop happens to reach, compounding Fault 1 rather than existing independently. Fixing either fault alone does not fully resolve the ticket.
*Fix:* iterate over a snapshot; route failures into a separate collection; retried jobs re-enter on the next call, not the current one.
*Hidden tests:* a job failing once then succeeding completes exactly once; a job failing to exhaustion never appears in the completed list; a mixed batch processes without cross-contamination; a 50+-job batch with several failures terminates in bounded time with a deterministic result — the specific test the buggy version fails unpredictably.
*Novice mistake:* fixes only Fault 2, is confused why large-batch behavior is still inconsistent.
*Intermediate mistake:* fixes iteration safety but lets retries spin synchronously within the same call rather than deferring to the next pass — passes correctness tests, fails a behavioral expectation the spec deliberately under-resolves.
*Expert approach:* cleanly separates "this pass" from "next pass," with no mid-iteration mutation of the original queue.
*Why it's fun:* a real, believable production bug pattern that can't be solved by finding "the" bug — the player has to hold two interacting defects in mind at once.
*Solve time:* 18–24 minutes. *Par:* 5. *Authoring cost:* 1.3×.

**STAFF-REVIEW-02 — "The Vendor-Payment Reconciliation Review."**
*Code presented for review:*
```python
def reconcile_vendor_payment(invoice, shipment_records):
    """Returns True if the invoice is justified by a matching, delivered shipment."""
    matches = [s for s in shipment_records if s['po_number'] == invoice['po_number']]
    if not matches:
        return False
    shipment = matches[0]
    if not shipment['delivered']:
        return False
    return abs(shipment['value'] - invoice['amount']) < 0.01
```
*Decision options:* **(A) Approve** — matching, delivery, and amount checks look correct. **(B) Request changes** — "use `matches[-1]` instead of `matches[0]`" (decoy — reordering which arbitrary duplicate gets picked doesn't fix the underlying problem). **(C) Block** — "`matches[0]` silently selects an arbitrary shipment record whenever a PO number appears more than once — a payment could be approved against a shipment that never corresponds to the goods described, with no warning; this needs explicit duplicate-PO handling before shipping" (**correct**). **(D) Approve** — "the 0.01 floating-point tolerance is reasonable" (decoy — true, but not the actual issue).
*Why this is a climax, not just a hard ticket:* choosing C over D is the mechanical enactment of the whole campaign's theme — approving on autopilot is exactly what let a fraud pattern through in the first place; blocking on the real, silent issue is the one skill the entire campaign has built toward. No new system is needed to make this land — it's the existing Review mechanic, authored with real narrative stakes attached (Part 9).
*Solve time:* 10–15 minutes. *Authoring cost:* 0.6×, plus real narrative-integration writing cost.

### Part 5 — Difficulty, Learning Curve & Accessibility

**The line between a barrier and a prerequisite.** No accessibility setting teaches programming, lowers the correctness bar, changes Par, or simplifies hidden-test logic. A player who cannot write working Python is outside this game's addressable audience — that's an intended skill prerequisite, not an accessibility gap. What follows are the genuine, removable barriers.

**Five independent accessibility axes.**
1. *Input Assistance* — optional code-completion and snippet insertion for common boilerplate, reducing raw keystroke burden with zero effect on Par or reward. Pure disability accommodation.
2. *Reading Aids* — adjustable syntax highlighting, optional inline structural annotations on code-heavy tickets (Debug/Refactor/Review/Triage), adjustable code-block font size and spacing.
3. *Pacing Controls* — On-Call incidents (Triage's trigger) become schedulable rather than randomly interrupting a workday, for players who find unpredictable interruptions specifically stressful.
4. *Visual Accessibility* — colorblind-safe palettes on every status indicator, font scaling, high-contrast mode, and a reduced-motion toggle for Cadence's ambient visual shift.
5. *UI Density* — a simplified desktop view reducing simultaneously-visible app icons and widgets, with no loss of required functionality.

None of the five touch hidden-test difficulty, Par values, or programming-knowledge requirements.

**Skill model.**

| Skill | Introduced | Mastered | Tested |
|---|---|---|---|
| Spec reading | Junior Build | Mid | Every Build ticket |
| Reading unfamiliar code | Junior Debug | Senior | Debug/Triage/Review |
| Hypothesis-driven debugging | Mid Debug | Staff | Debug/Triage |
| Behavior-preserving restructuring | Mid Refactor | Senior/Staff | Refactor |
| Code-quality judgment under uncertainty | Mid Review | Staff | Review |
| Root-cause tracing across function boundaries | Senior Debug | Staff | Senior/Staff Debug |
| Holding multiple interacting defects at once | Staff Debug | Staff (only tier it appears) | Staff Debug |
| Verification-efficiency judgment | Ticket 1 | Staff-tier Par targets | Every scored ticket |
| Reckless-Commit risk judgment | ~Mid, once AP scarcity bites | Staff | Every partial-pass |
| Ethical judgment under systemic incentive misalignment | Mid (arcs begin) | Staff climaxes | Narrative choice points |

**Learning curve.** *Introduce:* Junior — Build alone for the first several tickets, Debug by ticket 5–6, never both verbs' full difficulty at once. *Demonstrate:* the first worked example of each verb is single-trap, not compounded. *Practice:* remaining Junior tickets reinforce independently. *Vary:* Mid introduces Refactor and Review as new verbs, not new difficulty on the same verb, and Debug's faults grow subtler. *Combine:* Senior tickets require combining previously-separate skills — root-cause tracing plus code-reading judgment together, not either alone. *Pressure:* Staff tickets combine multiple simultaneous defects and high-stakes narrative judgment under real economic pressure at once. *Mastery:* demonstrated through a Precision Rating trending toward Precise on harder tickets and successful navigation of the linked Staff-chapter climaxes (Part 9) — never declared, only shown.

**Anti-frustration mechanisms.** A hint surfaces after three failed submissions on any ticket. Failure feedback is category-only, never test-leaking. No hard fail state exists anywhere in the campaign. High submission counts never block completion — the Iterative band still carries full reward.

### Part 6 — Economy, Risk, Workload & Tech Debt

**Resources.** AP (a daily budget, 8 base, tuning range 7–9), Overtime (borrowing against tomorrow, converting into Burnout), Burnout Index (a quadratic-growth stat with four tiers — Stable, Fatigued, Burned Out, Critical), Tech Debt (accumulates from Reckless-Commit choices and narrative "Lie" choices; reduced by Refactor tickets and a Standup "Refactor" choice), Cash (ticket rewards, flavor spend), Reputation (ticket rewards and narrative consequences, spent on certain branch costs), RSU (ticket rewards, vests after a flat period, irreversible).

**Crash Probability.** `1 − e^(−TechDebt/100)`, an exponential curve — at Tech Debt 26 this is approximately 23%. This is evaluated once per in-game workday, at the same End Day Transition point Burnout Added is evaluated, giving both spine-stat risks a shared, felt rhythm rather than a hidden per-submission roll the player never sees.

**Reckless-Commit tax.** A partial-pass submission made with fewer test-run attempts than Par presents a choice: fix it properly, free of formal tax but at real time and AP-equivalent cost, or ship it anyway at a flat +6 Tech Debt (versus +2 for a partial ship occurring after Par attempts have already been made in good faith). Attempts only count toward Par if the submitted code differs meaningfully from the immediately prior submission, closing a padding exploit where a player could inflate their attempt count with throwaway resubmissions before shipping something genuinely rushed.

**Dominant-strategy and exploit checks.** No permanently unwinnable state exists for either spine stat: Tech Debt is capped by Crash's automatic reset to zero; Burnout has an unconditional recovery path (any zero-overtime day) and no hard game-over at any tier, only escalating friction. "Fix it properly" is tax-free but not cost-free — it costs the player's own real time and additional attempts, which is what keeps "ship it anyway" a genuine, live choice under real constraints rather than a strictly dominated option nobody would rationally take.

**Worked trajectory.** Modeling a player who ships recklessly on roughly one ticket in three: Tech Debt trends from 0 at campaign start to roughly 18 by the end of the Junior chapter (≈16.5% Crash probability), to roughly 26 by the end of Mid (≈22.9%), to roughly 35 by the end of Senior/Staff (≈29.5%) — a steady upward drift across the campaign, since reckless-ship frequency scales with total ticket count while Refactor availability (the main debt-reduction lever) does not.

### Part 7 — Progression, Mastery & Player Expression

**Identity Threads.** Narratively-legible player identity, derived entirely from data the game already tracks passively, with zero new UI or currency: Precision Rating trend (meticulous vs. iterative-but-thorough), Reckless-Commit choice pattern (conscientious vs. pragmatic), Triage resolution pattern (firefighter vs. uncompromising), Ticket-Family performance lean, and how the two narrative arc climaxes were resolved and how they informed each other. Nothing here is chosen from a menu — everything emerges from how the campaign was actually played, and is reflected back once, in the epilogue.

**Promotion.** Jointly gated by Reputation and RSU value at each of four chapter transitions — a dual gate that specifically prevents promotion from being gameable by grinding ticket volume alone or coasting on narrative Reputation choices alone.

**No skill tree.** A skill tree would compete directly with the promotion gate as the only other progression structure, and more importantly would require modeling player identity as something chosen in advance — directly contradicting the "nothing is chosen from a menu, everything emerges from play" principle Identity Threads exists to embody.

**What mastery looks like.** Not a badge or an unlock — a Precision Rating trend that holds up at Staff tier, successful navigation of Staff-tier multiple-interacting-fault content, and a narrative arc-link (Part 9) that pays off because earlier judgment was sound.

### Part 8 — Corporate World & Systemic Workplace Design

**World design.** Entirely digital — no spatial navigation, no physical environment to explore. Sense of place comes from an org chart, policy emails, and gossip rather than environment art, which costs nothing in workplace-satire texture this genre has ever needed spatial navigation to deliver, and removes an entire cost category a solo developer cannot afford.

**Cast scope.** Five NPCs plus two off-screen figures — a deliberately small cast for an 8–12 hour campaign, where nearly everything routes through the same five relationships. This is a real, accepted trade-off between depth and breadth, not an oversight.

**Systemic satire.** The org's actual incentive structure — velocity metrics, blind approval habits, promotion criteria that reward the wrong things — is expressed through systems the player directly interacts with (Standup choices, the economy, ticket outcomes), not just through dialogue.

### Part 9 — Narrative Architecture & Branching

**Theme and premise.** The instruments a workplace uses to measure you are never the same thing as the truth about you. The player is a new hire climbing from Junior to Staff, while two unrelated-seeming problems — a manager's habit of rubber-stamping code he doesn't read, and a slow-building expense-fraud scheme routed through vendor payments — turn out to share the same root cause: people trusting what looks right instead of checking what is right.

**The two arcs.** *Whistleblower*, built around the manager Chad's blind-approval pattern, escalating to a genuine ethical fork: report what's been noticed, or don't. *Expense Ring*, an investigation where the hidden test case in the relevant tickets *is* the fraud data — the player's growing suspicion is expressed through ticket work, not cutscenes. Both run concurrently from the Mid chapter onward, sharing NPCs and consequences denominated in the same economic ledger as everything else.

**Branch philosophy.** No consequential choice is free in every currency it touches. Staying quiet costs nothing mechanically and is often rewarded with a faster, cleaner promotion track; speaking up costs real Reputation and social standing. The systemically-rewarded choice and the ethically-correct choice are never automatically the same.

**The Staff-chapter climax sequence.**

| Day | Content |
|---|---|
| 1 | Promotion to Staff confirmed. Both arcs' stakes reiterated. First Staff ticket accepted, establishing the tier's baseline before either climax arrives. |
| 2–3 | Expense Ring escalation — investigation-adjacent tickets surface further evidence; Reputation and Tech Debt pressure both mount. |
| 4 | **First climax — Expense Ring.** The vendor-payment reconciliation Review ticket arrives as an ordinary, scheduled part of the workday, not flagged in advance. The Approve/Block decision resolves the arc's climax immediately. |
| 5 | Decompression — a lower-stakes, routine ticket day, giving the Day 4 resolution room to land before the next escalation begins. |
| 6–7 | Whistleblower escalation reaches its head. If the player made the correct call on Day 4, they carry stronger, more specific evidence into this decision, and the Report costs somewhat less Reputation to file credibly; an incorrect Day 4 call makes this path harder and costlier, since the player's own prior judgment is now part of what's under scrutiny. |
| 8 | **Second climax — Whistleblower.** The Report is filed or not; consequences resolve; the ending path is effectively locked in. |
| 9–10 | The Performance Review beat fires, informed by the full accumulated state — both arc outcomes, Ticket-Family lean, Precision Rating pattern. |
| Epilogue | A modular epilogue system selects and composes content based on everything above. |

**Anti-branch-explosion strategy.** Two arcs, not three. Consequences are almost always ledger deltas — Reputation, Tech Debt, relationship scores — rather than branching content trees, which is what keeps two arcs' worth of choice from becoming an unauthorable combinatorial explosion. The Day 4 → Day 6–7 link above is implemented as a modifier on cost and evidence strength, deliberately, rather than as a full content fork, so it doesn't reopen that risk.

### Part 10 — Characters, Relationships & Social Systems

**Personality Vector system.** Every NPC trait is paired with a stated, checkable player-facing consequence — not backend flavor with no verifiable expression. Chad's blind-approval habit is the throughline connecting his daily behavior to the Expense Ring's actual mechanism; he genuinely doesn't see the connection, which reads as worse than if he did. Dennis gatekeeps the player in Review, the same verb the player later performs on someone else — a piece of structural irony built into his role, not just his dialogue. Priya's relationship score is directly penalized by Reckless-Commit choices, tying an economic decision to a felt social cost. Two of the five NPCs (Dennis, Jordan) are written with deliberately minimal private pressure or interior contradiction — flat by design, a real trade-off for a five-person cast on a small budget, not an oversight.

**Voice.** Each NPC has a distinct, checkable written voice in the game's chat app — Chad's messages read chipper, brief, and slightly evasive whenever a conversation nears something he's avoided noticing; Dennis's read precise and clipped, prone to correcting minor details in others' messages before the actual point. This distinctiveness is a binding requirement for content, not optional polish.

### Part 11 — UX, Desktop & Information Architecture

**The desktop.** A simulated OS-style home screen, one app active at a time, icon-based navigation — consistent with the entirely-digital world design. Five apps:
1. **IDE** — where every ticket family is worked. Spec panel, code editor, an on-demand test-run action, category-only failure results. Clean Success surfaces a small, quiet Precision Rating tag inline; Stopgap Success surfaces its own distinct, deliberately less celebratory acknowledgment, making the trade-off legible in the feedback itself.
2. **Status Cluster** — persistent counters for AP, Burnout, Tech Debt, Cash, Reputation, and RSU, plus small icon-badges for On-Call pending status and Follow-Up Debt flags.
3. **Email** — narrative delivery, policy announcements, and any dated narrative beats stated directly as dated messages.
4. **Standup** — the daily Lie/Refactor/Confront modal opening every workday.
5. **Yak** — the chat app carrying reactive social beats and gossip, with distinct written voice per NPC.

There is no separate calendar or scheduling app — anything time-bound is either a Status Cluster indicator or a dated email, which is simpler to build and more diegetic than a dedicated widget.

**Feedback and error states.** Category-only hidden-test failures, never test-leaking. A distinct `Crash` category for unhandled exceptions during a test run, rendered as a plain, legible traceback excerpt rather than a raw stack dump. The Reckless-Commit and Stopgap/Clean choices both render as a single, unhurried modal — no countdown, no urgency cues, since the game's tension comes from stakes, never from a clock the player watches.

**Onboarding.** Diegetic, not a tutorial wall — the first in-game day includes an onboarding email walking through each app once, in the order it will actually be needed.

### Part 12 — Audio, Visual Identity & Game Feel

**Visual direction.** A clean, slightly desaturated corporate-SaaS aesthetic, closer to how real tools like Slack or Notion look than to a stylized "video game UI," because the satire depends on the interface feeling like a real tool the player could plausibly be issued on day one.

**Ambient UI Drift.** The desktop's overall color temperature and visual density shift based on values the game already tracks — Burnout tier shifts ambient contrast and warmth slightly cooler and flatter as it climbs; Tech Debt shifts a "clutter" variable, very slightly busier notification badges and denser layout, as it rises. Both effects are subtle enough to never require active attention, tying the game's visual identity directly to its most load-bearing pillar (the economy) rather than concentrating all visual feedback on the performance layer alone.

**Cadence's feel.** During sustained, fluent typing, the editor's background color temperature shifts by a barely-perceptible amount toward warm, fading during pauses, paired with a very quiet ambient audio layer gaining one soft harmonic during the same stretches. No particle effects and no motion beyond that single slow color drift — a genuinely peripheral effect shouldn't compete for the eye.

**Feedback tone by outcome.** Clean Success: a soft, affirming tone. Stopgap Success: the same sonic family, quieter and flatter, making the trade-off felt in sound design, not just legible in mechanics. A Crash: a single, unhurried negative tone, never punishing in volume or duration.

**Music.** A sparse, low-key ambient direction, layered so instrumentation thins slightly as Burnout tier climbs — a handful of stems layered and muted by tier, not a fully dynamic adaptive score, matching a realistic solo production budget.

**Asset strategy.** Character portraits and music are the correct outsourcing candidates for a solo developer — not because in-house effort couldn't produce them, but because they carry the steepest quality-per-hour curve for a non-specialist. Every visual system specified above is deliberately buildable without specialist art or audio skill: theming layers keyed to existing tracked values, not bespoke asset production.

### Part 13 — Replayability, Endgame & Community

**Why genre-standard replay infrastructure doesn't transfer cleanly.** Leaderboards work in comparable titles because their puzzles have a genuinely rich, continuous optimization space — many valid solutions, meaningfully comparable by a metric that can vary by an order of magnitude between a naive and a clever approach. Most of this game's tickets don't have that shape: Build, Debug, Triage, and Review are much closer to "find the one correct fix or judgment" than "optimize across a wide space of valid approaches." A leaderboard applied across all 31 tickets would be decorating a comparison that isn't actually interesting most of the time.

**Where it does transfer.** Refactor tickets genuinely have the right shape — multiple structurally different, behaviorally identical solutions are the whole point, and an optional structural-complexity heuristic already exists to score them.

**What ships.** A **Refactor-only leaderboard**, covering the small subset of tickets where comparison is genuinely meaningful, reusing the existing heuristic. A **shareable campaign-completion stats card**, generated locally at the epilogue — overall Precision Rating distribution, high-level arc-outcome flavor, and the player's dominant Identity Thread, exportable as an image, at near-zero engineering cost beyond basic score-submission infrastructure for the leaderboard specifically.

**What doesn't.** A full, all-tickets leaderboard system; player-authored content or Workshop support; daily or seeded challenge modes. Most of this game's content doesn't support the comparison culture that makes those features valuable in its closest comparables, and building them anyway would be cost without the payoff that justifies it elsewhere.

**Endgame.** Replay value beyond the two hooks above is narrative-only — different Identity Thread accumulation and arc outcomes produce different epilogue content, not different mechanical content. Post-launch ticket packs are the sanctioned content-expansion vector, not a live-service cadence.

### Part 14 — Technical Architecture, Security & Tooling

**Threat model.** The attacker is not a hypothetical external actor — it's any player's submitted code, treated as untrusted input regardless of intent, because a genuine puzzle solution and disguised malicious code are, to a sandbox, indistinguishable by appearance alone. A MUST/SHOULD split separates hard security requirements (no filesystem access, no subprocess creation, no network access, no import of dangerous modules, bounded resource consumption) from softer defense-in-depth hardening that is never relied upon as the sole protection.

**Sandbox architecture.** A restricted Python execution layer plus OS-level process isolation, defense-in-depth. The sandbox's core dependency is a single third-party library the entire "safe to execute arbitrary player code" premise leans on — a genuine single point of failure, mitigated only through active dependency monitoring and rapid patching, not eliminated by design.

**Security red-team gate.** *Purpose:* confirm the sandbox survives adversarial input, not just well-intentioned puzzle solutions. *Test:* actively attempting known Python sandbox-escape techniques against the actual build — object-graph traversal to reach unrestricted builtins, import-system abuse, subprocess and OS-module access attempts, resource-exhaustion payloads, serialization-based attacks. *Threshold:* zero successful escapes; any successful escape blocks release unconditionally, regardless of what other content is ready.

**Save system and content validation.** Save integrity checks on load. All ticket content — specs, hidden tests, reference solutions — is validated through an authoring-time pipeline before ever reaching a player-facing build, never validated live.

**Platform constraints.** Standard cross-platform desktop targets, no mobile target, no platform-specific sandboxing concerns beyond the above.

### Part 15 — Production Scope, Roadmap & Budget

**Four models.**

| | Model A — Solo MVP | Model B — Solo Recommended | Model C — Small Team (2–4) | Model D — Funded Indie |
|---|---|---|---|---|
| Tickets | ~20 | 31 | 31 | 31+ |
| Arcs | 1 (Expense Ring only) | 2 | 2 | 2+ |
| Art/audio | Placeholder | Outsourced portraits + music | Outsourced, higher budget | In-house or premium |
| Community hooks | None | Both minimal hooks | Both, possibly expanded | Full genre-standard infrastructure |
| Security gate | Self-run only | Self-run, external if budget allows | Paid external review | Full audit |
| Estimated hours | ~450–650 | ~800–1,395 | Parallelized, ~3–4 calendar months at 2–4 people | Scope-dependent |
| Estimated budget | Sweat equity | Sweat equity + modest outsourcing | $25K–70K | Not recommended (Section F) |

**Kill/pivot checkpoints.** A scope-realism checkpoint at the end of the Mid chapter's content — roughly the campaign's structural midpoint — is the recommended point to compare actual elapsed hours against the estimate above and decide whether Model A's reduced scope should be adopted, before sunk-cost pressure makes that decision harder to make honestly.

### Part 16 — Validation Framework, Gates & Canon Ledger

**The ten gates.**

| Gate | Purpose | Threshold | Fallback |
|---|---|---|---|
| 0 — Concept Integrity | Does the game still have a reason to exist? | Every "why does this need to be a game" answer is non-weak | Redesign the weak answer's underlying system |
| 1 — Core Interaction | Does Precision Rating/Cadence feel earned? | Testers report the band as earned, Iterative not punished | Retune Par values first; only reconsider the mechanism if retuning repeatedly fails |
| 2 — Difficulty at Ceiling | Does it stay meaningful at Staff tier? | Measurable submission-count spread across skill levels | Widen Par ranges at high tiers |
| 3 — Content Variety | Do the five Families feel different? | Correct blind identification above chance; Stopgap reported as a real choice | Tighten the critical-subset gap; merge Triage into Debug as a last resort |
| 4 — Economy | Are exploits controlled, is the Crash rhythm right? | No live exploit found; Crash frequency reads as rare and remembered, not routine | Retune the formula's divisor and roll frequency together, never independently |
| 5 — Narrative Integration | Does the Day 4 → Day 6–7 link land? | Unprompted player recognition in post-session interviews | Make the link's effect more visible in-fiction before abandoning it |
| 6 — Accessibility | Do the five axes work independently? | Each toggle changes only its targeted friction | Isolate and fix whichever axis leaks into difficulty |
| 7 — Security | Does the sandbox survive adversarial input? | Zero successful escapes | Blocks release unconditionally — fix and retest, no fallback |
| 8 — Vertical Slice | Does the full loop work for strangers? | Unassisted completion of the first workday | Revise onboarding before revising content |
| 9 — Scope | Is the project still realistically completable? | Elapsed hours within ~25% of estimate at the Mid-chapter checkpoint | Adopt Model A's reduced scope |
| 10 — Release Readiness | Is it worth shipping? | All prior gates passed, positive sentiment across a full-chapter playtest | Do not ship; return to the weakest gate |

Gate 1's failure mode is structurally cheaper than a live-classifier-based alternative would have been: a failure here most likely means Par values are miscalibrated for the actual skill distribution of real players, a fast retune-and-retest cycle, not a mechanism redesign.

**Canon ledger.**

| Decision | Status |
|---|---|
| Precision Rating + Cadence | CANON, pending Gate 1 |
| Stopgap Success for Triage | CANON, pending Gate 3 |
| Crash Probability at End Day Transition | EXPERIMENTAL, pending Gate 4 |
| Genre positioned as narrative-systems hybrid | CANON |
| Day 4 → Day 6–7 evidence-strength link | CANON, pending Gate 5 |
| Five independent accessibility axes | CANON, pending Gate 6 |
| Calendar app | REJECTED |
| Security red-team gate | CANON |
| Refactor-only leaderboard + stats card | CANON |
| Full leaderboard, Workshop, seeded challenges | REJECTED |

---

*Section C ends here. Sections D through M below evaluate the bible above — they are audit and planning material, not part of the game design itself.*

---

## SECTION D — Evidence & Validation Ledger

| Claim | Evidence level | Basis |
|---|---|---|
| Real Python is the differentiator | Level 2 — worked comparison | Verified against the competitive matrix in Section H; not yet market-tested for this specific game |
| Precision Rating will feel meaningful | Level 1 — logical argument | Pending Gate 1 |
| The economy is well-tuned | Level 2 — worked example | The Part 6 trajectory simulation; pending Gate 4 |
| Debug and Triage now feel distinct | Level 1 — logical argument | Pending Gate 3 |
| The Day 4 → Day 6–7 narrative link lands emotionally | Level 1 — logical argument | Pending Gate 5 |
| Total scope ≈ 800–1,395 hours | Level 1 — reasoned estimate | Inherently uncertain until real implementation hours exist |
| Competitor reception figures (SHENZHEN I/O, TIS-100, Opus Magnum, *while True: learn()*) | Level 7 — market evidence, for those titles | Verified via web search |
| What those figures imply about this unbuilt game | Level 1 — inference from Level 7 data | Not the same as evidence about this game specifically |

No claim above Level 2 exists anywhere in this document. That is the correct, honest state for a pre-prototype project, not a gap to apologize for.

---

## SECTION E — Cross-System Consistency Audit

One real inconsistency was found and corrected rather than left standing: the Refactor leaderboard (Part 13) was originally scoped as needing only local storage and a display view. A leaderboard that compares scores *across players* requires actual backend infrastructure — score submission, basic validation against trivial spoofing, a fetch endpoint — which is not free. This is reflected in Section F's hour estimate below (+20 hours) rather than left as a quiet underestimate.

Checked and confirmed clean: no remaining reference anywhere in Section C to the retired live-classifier mechanic, the old Assist-Level-scaled Reckless-Commit window, or the Calendar app past the point each was retired — each retirement's downstream effects (Part 5's accessibility axes, Part 8's event-handling via Email, Part 11's five-app desktop) are consistently applied. The Staff chapter's ten-day sequence (Part 9) was checked against Part 2's session-architecture assumptions (30–90 minute sessions, 1–3 tickets each) and holds — a mostly one-ticket-per-day climax stretch is consistent with Staff-tier tickets running longer per session, not a scheduling conflict.

---

## SECTION F — Scope Audit

**The honest arithmetic.** Retiring the live-classifier mechanic saves an estimated 50–80 hours (the single hardest, least-precedented engineering item in this design). Cutting the Calendar app saves roughly 15–25 hours. Combined savings, midpoint: **~85 hours.**

Against that: Stopgap Success's critical-subset tagging costs roughly 8–15 hours; Ambient UI Drift roughly 10–15; Cadence's reactive feel layer roughly 8–12 (its underlying typing-telemetry data isn't new — only the presentation layer is); Reading Aids accessibility content roughly 10–20; the campaign-completion stats card roughly 8–12; the Staff-chapter narrative link roughly 15–25. Combined additions, midpoint: **~91.5 hours.** Add the Refactor leaderboard's corrected backend cost (Section E): **+20 hours.** Add the security red-team gate — not new scope, but scope that should have existed all along and didn't: **+22.5 hours** at the midpoint.

**Net effect: approximately +49 hours, not a reduction.** Total engineering-plus-content: **~710–1,210 hours** (up slightly from a prior baseline of 695–1,160). Grand total including art and audio: **~800–1,395 hours, midpoint ~1,095.** This should be reported as flat relative to the design this reconstruction started from, not improved — retiring the hardest engineering risk in the project did not make the project smaller, because the hours saved were spent fixing other real problems instead.

**Calendar duration, honestly stated.** At an idealized 15–20 hours/week, this is roughly 14–15 months. At a more realistic 8–12 hours/week — the band that actually applies to a developer balancing this against a full course load and at least one other concurrent, ambitious solo project — this is closer to **25 months, over two years.** That is the single most decision-relevant number in this entire document for whether to proceed at the full recommended scope at all, and it deserves a direct, honest gut-check against actual available time, not just this document's estimate of it.

**Four models.** See Part 15 for the full table. Model B (Solo Recommended, the scope specified throughout this bible) is the realistic ~800–1,395 hour, ~25-month commitment above. Model A (Solo MVP) cuts to roughly 450–650 hours by reducing to ~20 tickets and one narrative arc. Model D (Funded Indie) is listed for completeness but not recommended — see Section L.

---

## SECTION G — Security/Technical Audit

The threat model (Part 14) is sound: untrusted-input framing applied uniformly to all submitted code regardless of apparent intent, a clear MUST/SHOULD split, and an honestly-acknowledged single point of failure in the sandbox's core third-party dependency, mitigated only through engineering discipline (monitoring, rapid patching) rather than eliminated by design — no amount of further design work resolves that risk; only the red-team gate (Part 16, Gate 7) and ongoing maintenance actually test and manage it. That gate was entirely absent from the design this reconstruction started from, despite the threat model itself naming the exact risk — disguised malicious code submitted as a plausible puzzle solution — that it exists to catch. Its addition here is a correction of a real gap, not new scope, and is treated as an unconditional release blocker rather than an optional milestone.

Retiring the live-classifier mechanic (Part 3) is a genuine schedule win but should not be counted as a security improvement — the classifier was never the primary security risk; sandbox execution was and remains that. Two new surfaces introduced elsewhere in this design were checked explicitly rather than assumed safe: Ambient UI Drift and Cadence's feel layer (Part 12) are both purely reactive to already-validated tracked game state, with no new player-input parsing; the submission change-magnitude check (Part 6) reuses code-parsing the sandbox already performs for execution, rather than introducing a new code path for untrusted input.

---

## SECTION H — Competitive/Market Audit

| Game | Core loop | Real typed code? | Replay driver | Community infrastructure | Studio scale at release | Reception (verified) |
|---|---|---|---|---|---|---|
| **SHENZHEN I/O** | Assembly-like code and hardware design at a fictional company | Yes (assembly-like, not a real language) | Leaderboards, Workshop, level editor | Steam Workshop, leaderboards | Zachtronics, ~5–10 staff | ~95% positive (2,200+ reviews); an estimated ~$1.9M gross revenue |
| **TIS-100** | Assembly-like code puzzles | Yes (assembly-like) | Leaderboards by node/instruction/cycle count, explicit return-and-optimize design | Leaderboards | Zachtronics, ~5–10 staff | ~97% positive (2,571 reviews) |
| **Opus Magnum** | Visual programming, chemical automation | No (visual/node-based) | Leaderboards, Workshop, solution GIF export | Steam Workshop, leaderboards | Zachtronics, ~5–10 staff | 97% positive (6,835 reviews); Metascore 90 |
| **while True: learn()** | Visual/node-based ML puzzle | No | Narrative/completionist only | None significant | Small studio | 88–91% positive (~7,000+ reviews); an estimated 500K–1M owners and ~$3.28M gross revenue; its own hardcore-programmer audience segment explicitly criticizes it for not being "a real programming game" |
| **Human Resource Machine / 7 Billion Humans** | Assembly-like / parallel-worker programming, corporate-satire framing | Yes (assembly-like) | Optimization leaderboards | Leaderboards | Tomorrow Corporation | 93% positive (1,800+ reviews); a verified data point worth weighing seriously — under 5% of *7 Billion Humans* players had completed the game as of a 2020 completion-rate check |
| **Corporate Sandbox** | Real, typed Python plus economy plus branching narrative | **Yes — real Python**, the only title on this list using an unmodified, real language | Narrative-only, plus two minimal new hooks (Part 13) | A narrow, Refactor-only leaderboard and a shareable stats card | Solo/part-time | Pre-prototype — no data exists yet |

**What this proves.** The real-Python requirement is a genuinely differentiated, verifiable claim — every comparable title, including the two closest in tone and structure, uses an invented assembly-like language, not a real one.

**What it does not prove.** Every title with strong reception here ships with attempt- or cycle-based leaderboards, and three of five ship Workshop or level-editor support, built by studios that had grown to 5–10 staff by their most successful titles. Corporate Sandbox has neither team scale nor full community infrastructure, by deliberate, cost-justified scope decision. The *7 Billion Humans* completion-rate data point deserves to be taken seriously on its own terms: even a well-regarded, professionally-produced title in this exact genre saw sub-5% completion. Nothing in this design structurally protects against a similar outcome, and there is no minimum-viable leaderboard-driven virality to soften the commercial impact if organic word-of-mouth runs low — a real, named risk, not a hypothetical one.

---

## SECTION I — 20-Parameter Scorecard

*Design Score = what the reasoning deserves on its own logic. Evidence-Adjusted Score = what the project deserves given how little is actually tested. Production Readiness = High / Medium / Low. Confidence = confidence in the Design Score specifically. Four of the twenty categories in the standard template — Combat Design, Exploration, Enemy Design, Boss Design — don't exist in a zero-combat, zero-exploration, no-enemies game; each is replaced below with its closest functional equivalent, named explicitly rather than silently reinterpreted.*

| Parameter | Design | Evidence-Adj. | Prod. Readiness | Confidence |
|---|---|---|---|---|
| Core Game Concept | 7.5 | 4.0 | Medium | High |
| Originality | 7.0 | 5.0 | High | High |
| Gameplay Loop | 7.0 | 3.5 | Medium | Medium |
| Core Performance Mechanic *(replaces Combat Design)* | 7.5 | 3.0 | High | Medium |
| Ticket/Content Variety *(replaces Exploration)* | 8.5 | 4.5 | Medium-High | High |
| Progression | 7.0 | 3.0 | Medium | Medium |
| Player Motivation | 6.5 | 3.5 | Medium | Medium |
| World Design | 7.5 | 5.0 | High | High |
| Narrative Potential | 8.5 | 4.0 | Medium | High |
| Character Design | 7.0 | 4.5 | Medium-High | Medium-High |
| Difficulty Content Design *(replaces Enemy Design)* | 8.0 | 5.5 | High | High |
| Climax/Set-Piece Design *(replaces Boss Design)* | 8.0 | 3.5 | Medium | Medium-High |
| Replayability | 6.5 | 3.0 | Medium | Medium |
| Difficulty & Balance | 6.5 | 3.0 | Medium | Low-Medium |
| Economy & Resources | 8.5 | 4.5 | High | High |
| Technical Feasibility | 7.5 | 4.5 | High | High |
| Scope Management | 7.5 | 5.0 | Medium | High |
| Commercial Potential | 5.0 | 2.5 | Low | Medium |
| Long-Term Retention | 5.0 | 3.0 | Medium | Medium-High |
| Overall Vision | 8.0 | 4.0 | Medium | High |

**Design Score average: 7.2 / 10. Evidence-Adjusted average: 3.9 / 10.**

That gap is the honest headline finding of this entire document. The reasoning is sound — genuinely stronger, category by category, than a more conservative or less adversarial pass would have produced. Almost none of it has been built or tested. Per this project's own epistemic rule, it would be dishonest for either number to read higher than shown: a pre-prototype project cannot carry a proven high score, regardless of how sound its design document is.

**Production Readiness (overall): Medium.** Gates 0, 1, and 8 are cheap and could run within weeks. Gate 7 needs dedicated, focused effort. Gates 3 through 6 need real content built first.

**Commercial Confidence (a confidence level, not a score): Low-to-Medium** that the Base Case in Part 1's success definition is achievable without the marketing and community investment the Downside Case assumes is absent.

---

## SECTION J — Resilience Matrix

| System fails | Player impact | Game impact | Fallback | Scope impact | Identity impact |
|---|---|---|---|---|---|
| Economy | Puzzle-solving with no resource tension | Severe — the single most load-bearing pillar, confirmed by direct testing | None credible | Not touched by this reconstruction | Severe |
| Precision Rating / Cadence | No performance-feel layer; ticket-solving remains fully functional | Moderate — loses a texture layer, not a structural one | Binary Clean/Iterative only, no banding | Small — removes an already-cheap system | Moderate |
| Narrative (both arcs) | Reduces to "a code-puzzle game with real Python and a thin story" | High — loses the game's second-strongest system | None credible at full scope; Model A cuts to one arc | Large | High |
| Stopgap Success | Triage collapses back to a Debug reskin | Moderate — reopens the exact distinctness risk this system exists to close | Merge Triage into Debug | Small | Low |
| Day 4 → Day 6–7 link | The two arcs merely co-occupy the same chapter again | Low-Moderate — loses a genuine improvement, not a load-bearing system | Simplify to unlinked sequencing (still resolves the underlying pacing risk, just without the added integration) | Negligible | Low |
| Refactor leaderboard / stats card | No community hook | Low | Cut both, revert to a purely narrative-only replayability stance | Small (recovers ~30–40 hours) | Negligible |
| Sandbox (core dependency) | Catastrophic if exploited | Severe — the one failure category worse than a bad review | None — this is why the red-team gate is unconditional | Not applicable | Severe, reputational |

---

## SECTION K — Pre-Mortem

**Top reasons this could fail, ranked:**

1. **Developer bandwidth** (High probability, High severity). The realistic ~25-month solo estimate (Section F) competes against known concurrent commitments. *Early sign:* Gate 9's scope checkpoint shows more than ~25% pace slippage by the Mid-chapter midpoint. *Prevention:* commit to Model A's reduced-scope decision point in advance, not under pressure once already invested.
2. **Sandbox exploited post-launch** (Low-Medium probability, Severe consequence). Gate 7 is the only real defense. *Early sign:* any Gate 7 failure, however minor. *Prevention:* run Gate 7 before content production ramps up, not after.
3. **Precision Rating doesn't feel earned even after retuning** (Low-Medium probability, Medium severity). The mechanic's entire rationale depends on this landing. *Early sign:* Gate 1 testers can't articulate why their band changed even after a Par adjustment. *Fallback:* binary Clean/Iterative only, no banding at all.
4. **Commercial reception lands at the Downside Case** (Medium-High probability, Medium severity). No genre-standard community infrastructure at full scale, a thin marketing plan beyond a wishlist page. *Mitigation:* the two minimal hooks in Part 13, and an honest Base Case framing that doesn't promise more than that.
5. **The relabeled genre confuses more players than it clarifies** (Medium probability, Low-Medium severity). A harder single-sentence pitch than a pure puzzle-game label. *Mitigation:* none proposed — a real, accepted cost of the honesty in Part 2's genre discussion.
6. Content-authoring fatigue on the ~23 remaining un-worked tickets beyond the eight demonstrated here.
7. The Day 5 decompression beat (Part 9) reading as a lull rather than a breather.
8. The sandbox's core third-party dependency lapsing in maintenance upstream, outside this project's control.
9. Debug/Triage's distinctness fix (Part 4) proving too generous, making Stopgap Success the obvious choice every time rather than a genuine trade-off.
10. Accessibility axes leaking into difficulty despite Gate 6's isolation testing.
11. The epilogue-writing quality Part 7's entire progression payoff depends on simply not landing at the bar the design assumes.
12. Scope discipline eroding once real production starts and "just one more system" pressure begins.
13. Cadence's calibration reading as either fully invisible or mildly distracting, missing the intended middle.
14. The campaign-completion stats card generating zero actual shares.
15. Developer burnout — the real kind, not the in-fiction resource.

**Critically acclaimed but commercially unsuccessful.** The writing and economy land with the specific press niche that covers this genre, but the absence of genre-standard community infrastructure means acclaim doesn't convert into sustained discovery the way it does for titles with Workshop or leaderboard-driven virality.

**Commercially successful but critically mediocre.** Would most plausibly require either a much broader marketing push than currently planned, or the game succeeding as a curiosity ("a game where you write real Python!") independent of whether its actual best work — the narrative and the economy — lands at all.

**Becomes a cult hit.** The vendor-payment reconciliation Review ticket (Part 4, Part 9) is exactly the kind of specific, describable, screenshot-able moment that drives cult reputation in this genre — a code review where the mechanically correct answer and the ethically correct answer turn out to be the same click is a sentence that could actually spread, in a way a claim about typing feel never quite would.

---

## SECTION L — Production Recommendation

**Conditional Greenlight.**

Not an unconditional Greenlight — Section I's honest 3.9/10 evidence-adjusted average means that would claim more confidence than currently exists. Not Prototype Only in the sense of "return only once a full prototype exists" — Gates 0, 1, and 8 are cheap enough to run in parallel with early content production, not sequential blockers to it.

**The condition: Gates 1 and 7 both pass before any commitment to Model B's full scope.** Everything else in this document is real, load-bearing work, but those two gates are where sound reasoning and actual function are most likely to diverge, and they are also the two cheapest gates to run first. Model D (Funded Indie) is not recommended at any point in this process — the realistic commercial ceiling in Part 1's success definition and Section H's competitive audit doesn't support outside-investment economics, and no evidence gathered in this reconstruction changes that conclusion.

---

## SECTION M — Immediate Next Action

Build the smallest possible Gate 1 prototype: a bare interface implementing exactly **JR-BUILD-02** and **JR-DEBUG-02** (both fully specified in Part 4, code included) with Precision Rating's counting logic — no economy, no narrative, no UI polish beyond what's needed to read a spec and run tests, no Cadence. Put it in front of five to eight real strangers. Watch whether the post-Clean-Success tag reads as earned. This retires the largest single remaining uncertainty in the entire design — whether the mechanic replacing the old flagship system actually works — at close to the lowest possible cost, which is the entire point of leading with the riskiest, highest-information question rather than whatever happens to be easiest to build first.

---

## FINAL DECISION RULE

**1. Is this actually a better game design than the one this reconstruction started from?**
**Yes.** Not because the document is longer or more thorough — because it resolves a real, previously unreconciled contradiction in the flagship mechanic rather than living with it, gives the highest-flagged concrete content risk an actual fix rather than a fallback, and surfaces two genuine gaps (a missing security gate, an undercosted leaderboard) through its own internal consistency checking that a less adversarial pass would have missed.

**2. Did it preserve all genuinely strong systems?**
**Yes.** The economy, "no branch is free," the entirely-digital world design, and the Personality Vector NPC system are unchanged in substance — only systems with an actual, evidenced problem were touched.

**3. Did it solve the biggest prior weaknesses?**

| Prior weakness | Status |
|---|---|
| Flagship mechanic's identity-vs-gating contradiction | SOLVED |
| Live-classifier engineering risk | SOLVED (removed) |
| Genre label contradicted by the design's own arithmetic | SOLVED (relabeled, reasoning shown) |
| Missing competitive comparison to the closest real analog | SOLVED |
| Total scope "roughly a wash" against the design's predecessor | **UNSOLVED** — the same pattern recurred here and is reported honestly rather than hidden |
| Solo security-engineering skill-breadth risk | PARTIALLY SOLVED — now testable via a formal gate, not eliminated |
| Replayability's mechanical-optimization gap | PARTIALLY SOLVED — a narrow, evidence-checked middle position, not full parity with genre comparables |
| Debug/Triage mechanical indistinctness | SOLVED |
| No concretely worked hard-tier content | SOLVED — eight tickets, real code, every tier |
| Overselling recoverable-systems consequences as genuine dread | PARTIALLY SOLVED — reframed in this document's own language, not yet propagated into any shipped in-game copy |

**4. What remains impossible to know without implementation?** Whether Par values feel fair in practice; whether Cadence's calibration actually lands as intended; whether the sandbox survives real adversarial input, not just sound threat-model reasoning on paper.

**5. What remains impossible to know without playtesting?** Whether Stopgap Success reads as a felt trade-off; whether the Day 4 → Day 6–7 link is legible to players without being pointed out; whether onboarding actually works for a genuine stranger with no prior context.

**6. What remains impossible to know without market validation?** Whether the relabeled genre positioning helps or hurts discoverability; whether either minimal community hook generates real word-of-mouth; whether the stated Base Case is actually achievable.

**7. What is the single greatest remaining risk?** Developer bandwidth against a realistic ~25-month solo timeline — not any single mechanic or system.

**8. What is the single strongest part of the design?** The economy — independently confirmed strong across two separate stress-testing passes.

**9. What is the most likely reason players would quit?** The same honesty that improved this document is also a real commercial risk: a player drawn in by the real-Python pitch, expecting a pure code-puzzle game, may not want the roughly half of playtime that isn't ticket-solving.

**10. What is the most likely reason the game could become memorable?** The vendor-payment reconciliation climax — the single moment where the mechanically correct answer and the thematically correct answer are the same click.

**11. What should be built first?** Exactly one thing: the Gate 1 vertical-slice prototype specified in Section M.

**12. If the first prototype fails, what is the correct pivot?** Retune Par values and re-test before touching the mechanism itself. If retuning repeatedly fails, fall back to a binary Clean/Iterative outcome with no banding at all — a named, specific fallback, not an open question deferred to "figure it out later."
