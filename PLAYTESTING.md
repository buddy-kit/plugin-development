# Learn from an uninterrupted run

Let the player play normally. A useful monitoring session produces a timeline of what the collector knew, what arrived late and which observations deserve a regression test. Apply [Telemetry](TELEMETRY.md) to interpret each candidate field.

## Test the packaged recorder without a game

Use this repeatable test before a supervised session. Run it locally first and repeat on a remote test target when available. It exercises the shipping code path without asking the player to start a run.

1. Unpack the exact [native artifact](RELEASING.md#2-build-the-actual-artifact) outside the source tree. Redirect the host profile, plugin data, game input, caches and device registry to disposable locations. Verify resolved paths before writing. Leave real saves, active plugins and pairing untouched.
2. Translate [the room example](examples/room.jsonl) into the smallest valid fixture for the supported source. Feed it at the adapter boundary using the normal parser. Keep generated saves in a test-only location. If injection starts after parsing, report the bypassed stages. Never add a live override to the shipped collector.
3. For a live source, start with a stale checkpoint and no new events. Expect no phantom run. Send a partial frame, then a complete current observation. Close the viewer, deliver the room exit and next entry, then repeat the last event. For an importer, import a complete fixture twice.
4. Reopen offline. Check [the expected stops and health change](RUN_HISTORY.md#replay-a-room), one run and unchanged original bytes. For sparse sources compare two known states. Skip unavailable details and document coverage.
5. For an advisor, add [the shop example](RUN_HISTORY.md#replay-one-shop). Change the eventual pick and repeat from a fresh profile. Confirm the earlier advice stays identical. For personal sync, [verify consent and delivery](NETWORKING.md) to a second isolated viewer. Check the [handheld route](UX.md#steam-deck-acceptance-test) separately. Clean up the temporary profiles.

A successful simulation leaves actual source availability, live timing and physical controls unverified.

## Before launch

- [ ] Agree on the game, authorized source and viewer, test window, reporting cadence and stop condition. Pick one primary question such as “Does the room exit survive a restart?” Keep secondary observations opportunistic. Never require the player to risk a run for coverage.
- [ ] Confirm the installed and running versions. Check the game build, active plugin, recorder owner, file or stream identity, source capabilities and viewer. Preserve saves, settings, pairings and other sessions. Avoid upgrades or restarts during the run.
- [ ] Record a baseline at the hub or first safe moment. Note the last complete event, chapter, run identity, clock and state already visible at attachment. Mark earlier history unknown unless independently verified. An existing checkpoint may be from yesterday.
- [ ] Choose the least intrusive authorized read path. Locally, follow the writer's complete records. Remotely, prefer the existing paired viewer. If permitted, compare a read-only source tail to the viewer to isolate transport delay. Keep raw evidence private and bound polling, storage and duration.
- [ ] Verify data is actually growing. A green indicator, worker heartbeat or new filename alone proves little. If you cannot monitor continuously, give the time range actually observed. Never imply a monitor is still active after it stops.

**Use structured observations only.** No OCR, screenshots as data, capture loops or screen recording. A player may supply a still or comment to check appearance manually. Separate this from the collector and distinguish what the player saw from what the data proves.

## While the player moves

Follow complete records from a saved cursor. Detect rotation, truncation, duplicate delivery, resume and finalization. Retain a short, bounded before/after window around changed decisions and transitions. Keep quiet periods as negative controls. Check the observer's own overhead and missed intervals. If the source stops, record the last good point before investigating the earliest failed stage.

| Moment | Compare | What could fool us? |
| --- | --- | --- |
| New chapter | Last checkpoint, first new room, resources and reminder state | A repeated chapter after reload |
| Menu or shop | First seen offer, reroll, changed rows, purchase, close | Unchanged rows after a valid reroll, discounts or a free purchase |
| Tower or map reveal | IDs before activation, first new marker, arrival, reward, removal | A delayed reveal, an icon swap or a marker outside the sampled area |
| Repeated encounter | Location, stable interaction ID, choices, outcome and inventory delta | Two encounters with the same label or a failed gamble |
| Combat and revival | Per-actor deltas, downed state, rescue, resource balance | A teammate rescue without resource use |
| Save, quit or death | Last gameplay state, terminal event, backup, archive and next startup | A menu reset before the recorder finalizes |

Prioritize perishable evidence. If an unknown encounter appears, record the chapter, relative time, available position, dialogue identifier and before/after state in the private investigation. Do not assign a name from one reward. Ask for a pause only when agreed and a single observation would distinguish competing explanations. Otherwise keep collecting and report the gap.

## Measure latency where it happens

Use a monotonic clock per process for elapsed durations. Record game time for navigation, event sequence for ordering and wall time only for correlation. Estimate clock offset and uncertainty before comparing machines. A paused game clock can give every action the same timestamp. A polling interval bounds the observation precision.

1. Mark the first independent evidence of the interaction, if available.
2. Mark the first candidate, validation and persisted event separately. Include published advice only when present.
3. Mark local presentation if instrumented. A frame queued for display proves less than player confirmation.
4. Mark arrival at the paired cache and the viewer's next refresh independently.
5. Mark the last useful instant, usually a changed offer or accepted action. Count how many decisions had usable evidence before then. Include misses, sample size, median, slow cases and unknown start times.

**Illustrative timing.** If the first candidate arrives at 100 ms, confirmation at 125 ms and a paired read at 2,000 ms on one reference clock, validation took 25 ms. The interval from confirmation to remote observation was 1,875 ms. Neither observation tells you when the local HUD was visible. A marker first seen minutes after an interaction can support historical matching while being useless for live guidance.

## Check the player's experience

At natural breaks, check whether the player can find the last room and explain the change using a controller. For advice, ask if the suggestion arrived before selection. Check whether the HUD covered a price, blocked input or lingered after a reroll. Never infer visibility from an internal renderer event alone.

Before another live test, try [the route replay checks](TELEMETRY.md#test-a-replay-route-without-launching-the-game) or [the two-clock example](RUN_HISTORY.md#test-two-recording-clocks) where applicable. These checks use synthetic data and require no capture permissions.

## Close the loop

1. Stop the observer at the agreed boundary. Restore only temporary changes made for this test. Allow the writer to finish. Verify the archive can be decoded and any requested save backup exists independently.
2. Compare the same completed interval on both sides. For byte-preserving replication compare digests over equivalent decoded bytes. For a filtered projection compare permitted identities, ordering and values. Count the original and its mirrors once.
3. Replay the prefix before a suspected error and the suffix after it. Reduce the case to synthetic events. Keep a negative control and a test for older archives. Re-run the failing example on the proposed build before scheduling more play.
4. Share a short [anonymized report](AGENTS.md#anonymize-every-contribution). State what worked, the first failure with relative time, what remains unobserved, one change justified by the evidence and the next natural checkpoint. If the symptom lacks a discriminating signal, add one bounded diagnostic with a removal condition.

```text
Question | build | observed interval | gaps
Game time + sequence | structured change | player observation if any
Expected result | first mismatch | alternative explanation
Verified locally | verified remotely | unknown
Regression case | next useful observation | observer stopped
```
