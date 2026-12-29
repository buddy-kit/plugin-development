# Build an offline roguelite advisor

Start with a decision the player makes often. Aim for an answer they can use in a few seconds. “Take Guard. It blocks the next hit and you have no revives.” Keep the comparison, assumptions and arithmetic available on demand in [Run History](RUN_HISTORY.md).

The default for a new roguelite is a deterministic engine in the plugin, shared by live advice, build previews and replay. Existing agent or game API integrations can keep their architecture. Preserve the same evidence and expiry rules wherever advice is produced.

## Choose a milestone

| Level | Player capability | Proof |
| --- | --- | --- |
| 1 | Recognize an offer and its effects | Preserve order, costs, replacements, ranks and locks |
| 2 | Follow a curated strategy | Two plausible builds favor different choices in the same hand |
| 3 | Make and follow a personal build | Edit priorities with a controller, save, reopen and see a changed answer |
| 4 | Adapt to the current run | Acquisitions, conflicts, health and resources change the advice |
| 5 | Adapt to observed play | Recent damage, spending or encounter patterns change a forecast |
| 6 | Evaluate future options | Compare a pivot, a route or saving resources with taking a reward now |

**Optional capabilities.** [Run History](RUN_HISTORY.md) can reach every [MVP milestone](BOOTSTRAP.md#mvp-milestones) without an advisor or planner. These levels describe capabilities, not a required sequence. For advice alone, begin with a single useful choice and an abstention. For planning alone, compare curated strategies offline. Add editing only when requested. A plan preview cannot establish an earlier menu.

Always enforce known safety, affordability and eligibility constraints. A build-free hint can explain that a purchase leaves too little currency for a known cost. A missing price or uncertain discount should suppress that claim.

## Make a build playable

- Supply two named plans with a compatible starting kit, a one-line objective, ordered goals, alternatives, known conflicts and a fallback. Explain when to use each. Let a player start from either without typing.
- For the Complete MVP, add an editor. Filter by kit, then source or category. Select a goal and show a small set of complementary options immediately. Explain prerequisites and conflicts using the [catalog](GAME_DATA.md). Allow reorder, remove, undo or cancel, save a copy and select it. Generate an editable name. Keep the saved plan separate from acquired items.
- Persist stable IDs, ordering and a build revision for each personal plan. Show unmet and satisfied goals. Preserve unresolved goals across game updates. Ask before switching an active strategy. See the [handheld walkthrough](UX.md#steam-deck-acceptance-test).

For file exchange, see the [shared build proposal](BUILD_SHARING.md). Keep imports and exports separate from the first playable test.

## Evaluate one decision

1. **Freeze the inputs.** Identify run, player, encounter, menu, revision, ordered slots, selected plan revision if any and known state at the decision. Include the rules version. Read a consistent snapshot. Never use later inventory to reconstruct which actions were possible.
2. **List available actions.** Include taking, replacing, buying, skipping, selling, rerolling or choosing a route only where applicable. Exclude hidden options. Distinguish unknown price from free, an unusable item from an inactive bonus and a single exit from a real choice.
3. **Compare outcomes.** Apply each action to a copy. Subtract costs and lost effects, update prerequisites and account for survival, immediate benefit, synergy, future flexibility and remaining resources. Use the player's objective to order tradeoffs. Check lethal payments and invalid swaps before scoring.
4. **Decide how much to claim.** Return a preferred slot or equally good alternatives, one short reason, supporting evidence and uncertainty. If a missing fact could reverse the ranking, explain the known tradeoff or abstain. A stable display order alone cannot break a tie.
5. **Publish and expire.** Match the result to the current decision before display. Discard delayed results on change, close, loss of freshness or ownership. Preserve the original output and inputs for [replay](RUN_HISTORY.md). Selecting a recommendation must never play the game.

### Worked choice with a repeatable test

Use the [synthetic shop sequence](examples/shop.jsonl). These example preferences are a test policy for this fixture. They carry no SDK semantics.

- The player has 100 coins. Slot 1 offers Edge for 90, slot 2 Guard for 40, slot 3 Edge for 60. Both Edge instances give the same unique effect. Buy at most one. A damage plan prefers Edge and breaks equal-effect ties by lower cost. A survival plan prefers Guard. With no revives and health at or below a quarter, both plans prioritize Guard.
- At event 2, the damage plan should lead with slot 3. It can also fit Guard for 100 total. Switch to survival or change health to 20/100 and the first pick becomes slot 2. A custom build with Guard first should do the same after reload.
- At event 4, the cheaper Edge is locked. The damage plan should point to slot 1 and leave 10 coins. Event 5 records the player buying Guard instead. Changing that later pick must leave both earlier recommendations unchanged.
- Lower the budget to 39, remove the price, or block every row in separate tests. Explain affordability or uncertainty. Do not silently recommend a different instance by name.

## Extend only where the evidence supports it

| Decision | Compare | Counterexample |
| --- | --- | --- |
| Upgrade or replacement | Net effect after losing the previous item, including broken synergies | A larger printed bonus disables the build's trigger |
| Shop or sale | Feasible baskets under each currency, discounts, reserves and exclusive effects | A discount expires after one buy, so recalculate before the next |
| Reroll or skip | Value of keeping this hand, real cost, remaining opportunities and known pool | The desired upgrade is locked or the pool is unknown |
| Route or encounter | Visible reward, risk, travel cost and remaining goals | A generated room is still concealed |
| Pivot | Remaining reachable goals and cost of changing path | A strong drop is temporary or the player explicitly pinned a goal |
| Co-op | Observed ownership, shared costs and partner effects | A missing peer sample does not mean an empty loadout |

Bound search by the number of offers and the time available. For small shops, enumerate legal baskets. Check purchase order when costs change. For large sets use a bounded search and describe partial results honestly. Avoid numerical reroll odds without a validated distribution.

### Estimate marginal benefit

Suppose eligible direct hits account for 60% of measured damage. They already have a +50% additive bonus. Adding 30 percentage points to that same bonus gives a projected total increase of `0.60 × (1.80 / 1.50 − 1) = 12%` if play stays similar. Show “About 12% more total damage” only when the stacking rule and eligible share are supported. Otherwise show “Direct hits dealt 60% of damage” or a qualitative effect.

Keep recent and run-wide samples separate. Require enough observations for the mechanic and fall back when a sample is sparse. Exclude damage from unrelated triggers and avoid counting both a proc and its enabling hit as the same gain. Compare defensive effects against eligible incoming hits, actual mitigation, charges, health and revives. See [combat counters](TELEMETRY.md#combat-and-resource-counters).

Test equal game times, changed offers, cold starts, low health with high protection, a costly replacement and a player who ignores the recommendation. Include a case where each rule should stay silent. Report coverage and misses alongside successful suggestions.
