# Change an existing Buddy plugin

Start here for a fix, feature, port, SDK migration or release. A new machine or an empty checkout can still be an existing plugin. Use [Bootstrap](BOOTSTRAP.md) only to fill gaps in a first build. Follow the [collector policy](AGENTS.md#collector-policy-for-agents) throughout.

## Recover the version that matters

1. Check the repository instructions, remotes, branch, worktree and last release. Distinguish the active integration from an archived standalone project. Leave unrelated work intact.
2. Record the game's build and platform, host distribution and API, plugin metadata, CI checkout of Buddy, lockfile, enabled features and target. Resolve any local path dependencies. Build against a clean worktree or archive at the intended pin when a sibling SDK is being edited.
3. Compare the package manifest and active version marker to the **running** host, UI, Bridge and network adapter. A running process can retain an earlier image. A library may also contain older recordings with different guarantees. Reopen the chosen version and verify it before attributing a regression to new code.
4. Identify the shortest player action that demonstrates the issue. Keep a private original and extract a small synthetic case with an expected result. Run it against the baseline. Record existing warnings and unsupported targets.

## Locate the first wrong result

| Observation | Check first | Regression test |
| --- | --- | --- |
| Missing advice | Was the complete current offer available before selection? | Open, change, pick, close and expire an offer on a paused clock |
| A run splits on resume | Inspect the writer lock, slot, session boundary and last confirmed state | Restart a chapter twice, then start a different run with the same hero |
| Duplicate pickup | Compare event identity with subsequent inventory and checkpoint observations | Accept once, see it again in a snapshot, then earn the same item again |
| Peer missing or stale | Separate discovery, consent, worker health, transfer and indexing | Follow the [two-profile test](NETWORKING.md) in both directions |
| Controls look correct but do nothing | Inspect the actual host request type and focus owner | Send input across a resize and settings transition via [host IPC](UX.md) |
| The ZIP opens differently | Inspect stage contents, feature flags, resource lookup and notices | Launch from the installed package with the source tree unavailable |

Follow a single observation through the adapter, writer, replay reducer, recommendation and UI. Compare the same input after the patch. Fix the earliest incorrect stage. For unknown fields or new probes, use [Telemetry](TELEMETRY.md) and [Playtesting](PLAYTESTING.md).

## Keep recorded history trustworthy

Use [Run History](RUN_HISTORY.md) for recording ownership, outcome matching and cursor-based analysis. Exercise the [packaged recorder](PLAYTESTING.md#test-the-packaged-recorder-without-a-game) before asking a player for a live session.

- Give each live stream one writer. Treat pre-existing saves as context until new activity matches. Keep explicit imports separate. Handle startup at the title screen, an interrupted last line, stale locks, process loss, hub transitions and a completed run followed by an immediate restart.
- Match on the strongest available run identity. Check slot, chapter or night, player, elapsed time, loadout and ordered picks. Preserve ambiguous segments separately. A restored checkpoint can create a real alternative path. A timestamp or matching hero alone cannot justify merging.
- Make new fields optional. Read a recording from before the change, a new one and a truncated one. Distinguish unknown, unavailable and zero. Preserve event order across equal game times. Rebuild derived views without rewriting original bytes.
- Keep observed damage separate by player and source. Attribute pets or transformations only with reliable ownership. Distinguish downed, rescued, revived and spent resource when the game exposes them. Never assume a teammate revival consumed a feather.
- Tie bookmarks and favorites to stable local identity across live and archived files. Keep them out of shared recordings. For save work, test with disposable copies, verify the destination before a write and exercise rollback. A remote viewer should never silently restore a save.

## Change recommendations deliberately

For balance changes, separate a [catalog correction](GAME_DATA.md) from a change to [advisor policy](RECOMMENDATIONS.md). Hold the other input fixed and replay the same decision to isolate the effect. Compare the earlier and revised answers with the same build and explain which rule changed. Keep alternate game API integrations compatible with their established workflows.

Score only rows visible and eligible at the decision time. Match the current player, build, rank, unlocks, inventory, replacements, resource balance and known discounts. Preserve source order and slot identity through filtering. Treat a free purchase, locked row, unaffordable offer, tie, unknown cost and one remaining exit as different cases. With partial information, explain the known effect or withhold the ranking.

For each rule, keep one case where it improves the result and one where it must stay silent. A synergy that needs a later unlock is a useful negative case. Check a changed offer at the same timestamp and a player who ignores the suggestion. Alter every event **after** the decision and assert the live result stays identical. Keep recorded advice, a hypothetical rescore and the accepted choice distinct in replay.

## Coordinate with the host

Keep game interpretation and presentation in the plugin. Put reusable changes to lifecycle, IPC, transport or shared identity in Buddy. Specify the minimum contract change and the fallback for an older host. Test the released pair, the new host with the current plugin and the proposed pair. Where supported, test the new plugin on the old host too. If incompatible, make that visible before installation.

Keep host and plugin changes independently reviewable. Pin the verified revision in development and CI. A guide update never requires a dependency bump. Preserve plugin IDs, install paths, other games' active versions and user choices.

## Finish the work

Run focused checks first, then locked tests and the affected packaged paths. Repeat the [handheld route](UX.md#steam-deck-acceptance-test) for navigation, layout or input changes. Compare warnings to the baseline. Record the smallest reproduction, versions, before and after results, data compatibility and missing live checks. Update supported behavior and the changelog per repository conventions. Put reusable lessons here, game-specific checks with the plugin and sensitive research in private notes. Follow [Releasing](RELEASING.md) for a requested publication.
