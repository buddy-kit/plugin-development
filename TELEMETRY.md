# Investigate and validate Buddy game telemetry

Use this for the first observation in a new game, a missing field, a misleading recommendation, or a collector migration. Start with one question a player cares about. Stop once the evidence answers it or you can name the smallest test that would resolve it.

Use the available source, build metadata and authorized recordings. If the running build or a live session is unavailable, trace the code and replay a fixture or archive. State which claims still require a live check. If permission is unclear, leave that source out and continue with permitted alternatives.

**Collector policy.** Start with a permitted structured source. Do not install or depend on external mod managers, loaders or game modding SDKs. Do not use screen recording, OCR, image analysis or capture permissions, including as a fallback. Follow the [agent defaults](AGENTS.md#collector-policy-for-agents). The Buddy host SDK is part of the integration.

> Investigate whether a purchase recommendation in this game can arrive before selection. Trace one offer through recording and replay, identify what is only knowable afterwards and design the shortest decisive test.

## 1. Define the decision and the deadline

For history, define the moment, actor and coverage first. Check whether a change is visible by the next checkpoint or only at run end. The [room example](RUN_HISTORY.md#replay-a-room) works without a choice. For live advice, write a claim with a subject, trigger and deadline. For example, “Can the local player afford the second visible offer before choosing?” A receipt can establish a purchase afterwards. Advice also needs the earlier offer, effective price, eligibility, resources and player identity.

- For each required field, record its source, units, clock, scope, identity, earliest availability, reset condition and missing value. Keep zero, false, stale and unknown distinct.
- Separate a direct observation from a derived result. Record the derivation and a plausible alternative explanation. A field named “active” could mean a component is running even while its value is false.
- Decide separately whether the evidence is useful for diagnostics, history, live advice or sharing. Leave unsupported capabilities off. Preserve features with independent evidence.

## 2. Trace the source across versions

1. Identify the running game build, platform, plugin, recorder and SDK. Check the actual launched binaries. An installed update can leave an older collector running.
2. Check documentation, permitted interfaces, terms and redistribution rights. Prefer a supported event feed or structured export. Inspect allowed scripts, logs, saves and replays for timing and gaps. Consider permitted read-only observation only where needed. Keep third-party code and assets out of the plugin unless redistribution is established. Respect protected boundaries.
3. For migrations, compare the last working tag, the first replacement and current code. Follow registration → callback or read → validation → buffer → writer → decoded record → consumer. Inspect real output at each boundary. Count what reached the file. A debug log, an old parser or an upstream function name alone cannot establish current capture.
4. When a reference implementation exists, read its published documentation and relevant call sites without installing it. Check whether it observes a natural event or causes one. Record a pinned source link and any differences in platform or build.

A player's own screenshot can independently corroborate a test. Keep it outside the collector. Never trigger actions, reveal hidden information to the player or modify saves to fill a gap.

### Pick a source by the claim it can support

| Source | Useful evidence | Common mistake |
| --- | --- | --- |
| Built-in structured event feed | Ordered changes for the reported actors | Assuming a missing player was inactive |
| Permitted log or export | A bounded set of events from a known version | Treating a debug message as a durable record |
| Checkpoint or finished replay | A state or outcome at a particular boundary | Reconstructing unseen options from the winner |
| Independent, permitted read-only observer | A transient choice on a verified game build | Carrying an old interpretation across a patch |
| Synthetic fixture | Parser, UI and rule behavior | Calling the integration live |

A checkpoint can precede exit assignment in Hades II. A reward pool then establishes a category at most. In Ravenswatch, a room can exist before its marker is visible. Dota 2 can report cumulative kills even when only part of the kill feed was recorded. Name the evidence that supports each claim.

## 3. Make the smallest observation testable

- Bind each sample to the correct run, chapter or scene generation and player. Check ownership before and after a multi-step read. Discard changed contexts, ambiguous matches and invalid values. Recheck after a load, restart, transformation or disconnect. Keep ephemeral identifiers local to their generation.
- Prefer events for brief transitions and snapshots for context. For a changing list, compare stable reads before publication. Record partial results and rejected counts. Bound work per tick, retries and storage. Prioritize visible decisions over background discovery. On an unsupported build disable unverified readers and retain safe sources.
- Record source time when available, monotonic elapsed time for latency and an ordered sequence for events that share a game timestamp. Measure first useful sample, decision, display and expiry separately. Test while the game clock is paused. Report observed delays and missed windows. A polling interval alone cannot measure latency.
- Track attempts, successful reads, first observation, dropped events, lost watches, skipped entries and failure stage. A late first sighting says nothing about when an object appeared. A missing transition is inconclusive if observation began late or coverage dropped.

### Define the record before the adapter

A compact synthetic example shows the distinction between observation time and game time. This example is a plugin-local schema. Adapt it to the game.

```json
{"schema":1,"run":"sample","chapter":2,"generation":1,"actor":0,"seq":41,"elapsed_ms":8400,"play_ms":5000,"event":"offer","menu":7,"revision":0,"items":["A","B"]}
```

Record the source build and clock units in the stream or its header. A reroll at the same game time needs a later sequence and a new revision. A separate pick must reference the hand actually shown. If the owner changes mid-read, discard the sample. Preserve an explicit gap and begin a new generation when continuity is lost.

For a permitted observer, preserve original arguments and return values, including optional and multiple results. Isolate errors. Accept only expected fields and bounded records. Do not collect unrelated logs. Test the game starting and remaining usable when the observer fails.

## 4. Try to disprove the interpretation

Pick the relevant row. Arrange a short before, action and after comparison, plus a case where the proposed cause is absent. Write the expected result before collecting it.

| Question | Positive check | Counterexample to test |
| --- | --- | --- |
| Which choices are available? | Capture visible ordered slots, effective prices, locks and the local owner. | A possible reward pool, a teammate's menu, or an offer already closed. |
| Was there a reroll or purchase? | Match replacement contents or a confirmed acquisition to the same decision. | A free reroll changes cards without a debit. A debit can precede replacement or pay for another action. |
| Was a location discovered or cleared? | Track placement, display, entry, combat end, reward claim and disappearance independently. | A tower reveals a distant room. Its icon can change after combat and disappear only after pickup. |
| Who dealt damage or spent a life? | Check the reporting player, party membership and authoritative counters within the same interval. | A teammate revive can restore health without spending a feather. A party total cannot identify the attacker. |
| Is this the same run? | Check stable identity and checkpoint history across save, quit, resume and rollover. | Restarting the same chapter can produce a different attempt with the same hero, level and inventory. |

For maps, compare placement and live coordinates against known landmarks before drawing positions. One tile may contain several objects. Distinguish the first displayed sample from an observed hidden → displayed transition. Break comparisons across gaps, recycled IDs and chapter changes. Keep unverified signals out of route advice.

### Combat and resource counters

Start with two adjacent readings for one actor and a known interval. Document what changed, when the counter resets and whether it includes pets, environmental hits, triggered effects or overkill. Keep cumulative values separate from session-only samples. A newly attached observer cannot explain earlier hits.

| Synthetic observation | Safe interpretation | Test that could change it |
| --- | --- | --- |
| 30 incoming, 8 absorbed, 12 HP remaining before a lethal hit | With absorption first and no other mitigation, 12 HP lost and 10 overkill | Check invulnerability, shields, revival, pure costs and order of application |
| HP falls from 70 to 60 while healing 5 and paying 3 HP | If these are all effective changes, combat removed 12 HP | Gross healing can include overheal. Unobserved payments invalidate the calculation |
| Resource cap 100, reserved 30, current 45 | If reservation reduces capacity, show 45 of 70 usable and keep 100 for max-based effects | Verify whether the supplied cap already excludes reservations |
| A weapon fires once, hits twice and triggers a burst | One use, two direct hits and a separate triggered effect | The weapon total may already include the burst |

Before differencing samples, confirm matching owner, scope and continuity. Treat a decreasing cumulative counter as a possible reset. Preserve fractions until display. Compare a known hit with and without protection and a noncombat payment. With missing inputs show the observed balance or nominal counter only. Use validated eligible damage for [marginal estimates](RECOMMENDATIONS.md#estimate-marginal-benefit).

### Infer a purchase without a receipt

Suppose a shop shows two copies priced at 30 and 80. The player has 100. In the next complete view of the same shop, only the 30 copy remains and the balance is 20. Match the retained stock by instance and effective cost, including duplicate counts. If one item disappeared, the rest agree and the debit uniquely matches within a continuous interval, report **likely purchase · 80**. Preserve the evidence and confidence separately from a confirmed purchase.

Repeat with an intervening reroll, a discount, a free item, another debit or a missing sample. Leave the cause unknown when competing explanations remain. A confirmed receipt can support a free acquisition without a debit. Reconcile a later checkpoint with the same transaction in [Run History](RUN_HISTORY.md).

### Worked map investigation

Consider a synthetic example based on Ravenswatch. The player lands inside a room 60 world units from the center. A 40-unit radius misses 50 shards acquired in the corridor. The landing balance is 500, the first central balance 550 and the final interior balance 580. The observed net gain is **80**. Counting from the center yields only 30. Exclude pickups after returning outside.

Use the landing sample only when the transition is unambiguous and a later sample confirms entry. Check an abandoned approach and an adjacent interior. Record a delayed entrance icon separately. A net balance includes spending and losses too. The distances belong to this example. Calibrate each game independently.

For a route replay, retain coordinates with their scene, actor slot and roster epoch. Sample moving peers even when the local player stands still. Break paths at teleports, scene changes, loss of identity, invalid coordinates and long gaps. Verify axis orientation and scale using multiple landmarks. Keep generated but unrevealed locations out of live advice.

### Test a replay route without launching the game

Use a synthetic route with a held position, a moving ally, an interior far from the main area and a return to the entrance. Make one marker visible twice, leave another hidden and reuse a player slot after reconnecting.

- Stop just before the first reveal and check that neither the label nor the viewport exposes the future marker. Step one event at a time with the game clock paused.
- Compare counts for raw samples, unique displayed locations and confirmed visits. A missing marker name may be recovered from an exact, version-compatible resource identifier. A conflicting identifier stays unknown. Repeated display samples cannot prove extra visits.
- Inspect the main route, the interior and the return at handheld and desktop widths. A distant room must remain reachable without compressing the main route into overlapping labels. Verify the legend without hovering.
- Keep a local recording with no coordinates in the test set. Other history features must still work. Record which multiplayer checks used fixtures and which had two independent recordings.

## 5. Verify the recording and its consumers

- Add optional versioned fields and preserve old reads. Store only necessary observations and provenance. Exclude raw addresses, unrelated logs, private paths and account identifiers. Coalesce unchanged heartbeats while retaining changed offers and distinct events. Deduplicate repeated publication windows by event identity within the source and generation.
- Replay a prefix ending immediately before a choice. Change the later pick and verify the recommendation at that prefix stays identical. Keep recorded advice, current re-evaluation and actual outcome separate. Clear stale advice on close, invalidation, disconnect or timeout.
- Check recording gaps, equal timestamps, restarts, invalid inputs, interrupted writes and a live file becoming an archive. Compare the same interval in the source, stored rows, replay and UI. Preserve original recordings during analysis. Count unique captures separately from mirrored files.
- Keep local, ally and shared perspectives distinct. Pairing, permission, delivery and display are separate checks. Test withdrawal of sharing. Avoid double-counting mirrored events or attributing a missing ally sample to zero activity.

Use [Playtesting](PLAYTESTING.md) to measure where a delay enters the pipeline and [Networking](NETWORKING.md) to isolate transfer latency.

## 6. Hand off the result

Record the result privately with source links and anonymized examples. Save only permitted minimal fixtures in the project. Separate what code inspection, fixtures, historical recordings and live tests proved. Scope any live result to the tested builds and platforms. If collection failed, give the earliest failed stage and what would distinguish the remaining explanations.

```txt
Player question and deadline
Game, platform, running recorder and source revisions
Field, owner, units, clock, identity and reset
Before → action → after, with times and coverage gaps
Alternative explanation and negative control
Evidence from code / fixture / replay / live
Allowed use and fallback when unknown
Next shortest test and pass or fail criteria
```

A good handoff might say “The archive confirms the reward was claimed. We first observed the room after the tower fired, so its reveal time is unknown. On the next chapter, establish a hidden baseline before activating one tower.”
