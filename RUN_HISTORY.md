# Record a run a player can revisit

A player should be able to close the desktop, keep playing, reopen Buddy and find the same moment. Start with one local run, one selectable event and one reliable change. [Design the handheld view](UX.md) against that recording before expanding the statistics.

## Decide who owns each step

| Responsibility | Default for a roguelite | Check |
| --- | --- | --- |
| Bridge | Observe approved events or checkpoints, maintain the run model, record and optionally present advice | Close the desktop during a run. One writer continues and the game remains usable |
| Desktop plugin | Read history, follow a live run, inspect decisions and edit builds when supported | Reopen with the game closed and the network disconnected |
| Buddy networking | Pair personal devices and deliver permitted records through the pinned SDK | [Test transfer](NETWORKING.md) to a second isolated profile and revoke access |

These are design defaults. A game with only completed exports can import directly into the same history model. Do not start a second recorder in the viewer or make local history depend on an online service.

## Keep a small, durable record

- Establish the game and rules versions, run identity, player, kit, difficulty and starting resources where known. Distinguish a new attempt from a resumed checkpoint. Treat existing saves as context until fresh activity matches or the player explicitly imports them.
- Use ordered events or sparse snapshots. Preserve sequence even when game time freezes. Scope transient IDs to their room or encounter. Keep each sample's coverage and source. Mark gaps when a reader attaches late, loses events or sees a counter reset.
- Record meaningful changes in inventory, combat, resources and progression. Where decisions exist, preserve ordered slots, effective costs, modifiers, locks, alternatives and the active plan revision if available. Store the original result, short reason and rule revision if advice was produced. Link a pick to its offer revision separately.
- End on a confirmed outcome. Distinguish quit, interruption, defeat and victory. Read only complete records. Handle an interrupted final write, retry a changed snapshot and tolerate new optional fields. Keep bookmarks local and preserve selection through live-to-archive rollover. Test opening an older archive after upgrading.

### Replay a room

Use [room.jsonl](examples/room.jsonl) for the first history test. This synthetic run needs no item catalog, build, offer or advisor.

1. Select room 2. At entry the player has 80 health. At exit they have 55. Show **30 seconds · −25 health**. Healing and noncombat costs are unknown, so the net change cannot establish damage taken.
2. Room 3 begins at the same game time as the exit. Step between both events using their sequence. At room 2 entry, hide the future outcome in the cursor view.
3. Reopen offline and verify the same run and order. Reimport the same source and check it still appears once. In a separate stream, stop halfway through writing the exit record and verify an incomplete room never gains a fabricated duration or loss.

### Replay one shop

Use [shop.jsonl](examples/shop.jsonl) as small synthetic input. Map its events into the plugin's own format. It represents one player in a single run and room. Slot numbers are one-based in array order. Each offer replaces the previous hand. A repeat carries the same hand forward. Omitted fields in these partial updates stay unchanged within the example. There is no prescribed Buddy wire format here.

| Sequence | Expected state with the [damage plan](RECOMMENDATIONS.md#worked-choice-with-a-repeatable-test) |
| --- | --- |
| 1 | Checkpoint with 100 coins and no active offer |
| 2–3 | One offer stop. The cheaper Edge in slot 3 leads. The repeat creates no new decision |
| 4 | Same clock, new revision. Slot 3 is locked. Slot 1 leads |
| 5 | Confirmed purchase of Guard from slot 2. Balance is 60. Expire the advice |
| 6–7 | Shop closed. Inventory confirms Guard. Count one purchase and one debit |

At event 4, show the recorded recommendation. In an archived run the player may also ask what they eventually picked. Label that outcome separately. Recalculate from the prefix through event 4 using a different build, then change or delete events 5–7. Neither the original recommendation nor the recalculation at 4 should change. Verify the archive bytes are unchanged after review.

## Link outcomes conservatively

Prefer an explicit decision ID and revision. Otherwise compare run, actor, room, menu kind, previous pick count and ordered identities. Respect swaps, locks and rerolls. A checkpoint between identical samples need not create a new offer. Stop at a changed hand, gap, scene change or conflicting identity. A close can accompany a confirmed pick, but a close alone proves nothing.

If the game promotes an item's rarity on selection, keep the offered and acquired ranks separately. Allow a rank difference only with a verified transformation and an unambiguous match. For two copies with the same name, use instance evidence or leave the selected slot unknown. See [inferred purchases](TELEMETRY.md#infer-a-purchase-without-a-receipt).

## Reveal detail on demand

1. **Run summary.** Show the selected kit, outcome or live status, progress and selected change. Let the player step to the next room or milestone without scanning every combat event.
2. **Event detail.** Show the state before and after the event. For supported decisions include the offered rows in original order, what Buddy suggested and why, and what the player chose if known. Where advice exists, separate an optional recalculation from the original response.
3. **Analysis.** Show resource trends, encounter changes, build progress and damage sources where supported. Bound results to the cursor. Identify partial rooms. Break graphs across unknown intervals. Label damage observed after a pick as a time interval. Other effects can contribute.

Add cross-run summaries only when enough comparable history exists. Show sample count, filters, patch, kit and difficulty. Separate abandoned and incomplete attempts. Count mirrored runs once. An upgrade common in victories may simply be offered late in successful runs. Do not treat correlation or recommendation acceptance as proof of impact.

## Shared co-op review

**Future design, outside the MVP.** After a co-op run, offer **Review together** for that session. A player selects a room or event and shares a timestamp. A friend can jump to the same moment, compare perspectives and return to their own cursor. Following another person's cursor requires an explicit choice. Keep private notes local. Sharing one moment never implies ongoing access.

Start with these two questions.

- **What happened here?** Show one timeline with a row per player. Identify which recorder observed each event. Match by game, reliable session identity and roster, then align clocks using shared events. Preserve uncertainty across pauses, reconnects and missing intervals. Show disagreement instead of summing two observations of the same damage. Without a trusted match, leave the runs separate.
- **What did we play together last month?** From the just-finished run, select a consenting friend and open **Last month together**. Use the previous calendar month in the viewer's time zone and count distinct sessions by start time. Group by game and support a drill-down to permitted runs. Distinguish shared sessions from recorded perspectives. Show the observed coverage if history is incomplete.

Use a confirmed person identity independent of machines, nicknames and in-game aliases. A permitted local roster can establish participation without receiving a friend's whole library. A friend link alone cannot establish participation. Local history must remain useful offline. Follow the [sharing boundaries](NETWORKING.md#future-social-history) before sending anything.

**Synthetic acceptance case.** Two friends finish one game. Both record it and one copy also arrives through a paired device. The result is one session, two perspectives and one entry in their monthly total. A different game with the same friend adds one session. A solo run, an unknown player with the same nickname and a run starting exactly at the next month's boundary add none. A friend who declines sharing keeps their recording private.

### Test two recording clocks

Use [the synthetic perspectives](examples/perspectives.jsonl) to test a proposed viewer offline. Each line is a separate observation. Times are local to the source and segment. For this exercise, assume a trusted game session ID, a verified roster and permission to compare sources A and B. These are fixture assumptions. A common seed, close start times and matching hero choices can help find candidates but cannot establish identity or grant access.

1. Match the gate and exit for room 2. Both put A’s clock **750 ms ahead** of B’s. On A’s timeline, B’s health samples fall at 5,050 and 5,200 ms.
2. At 5,100 ms on A, display 70 from A and the most recent B observation of 75. B’s sample of 70 is still in the future. Preserve the disagreement and the source of each value. Counting both observations as separate damage would invent a hit.
3. B’s clock restarts in segment 2. Stop the comparison there until fresh shared events establish alignment. Removing one of the two room anchors should leave the estimate unverified. If offsets differ, measure that spread and narrow the comparison window.
4. C has an identical opening time and room in another session. Exclude it. A mirrored copy of A adds neither a session nor a perspective. A friend withdrawing access must leave local playback usable.

Compare the overlapping interval before investigating unmatched tails. An idle player, a stopped recorder and a disconnected peer can each leave one perspective shorter. The length difference alone cannot tell you which happened.
