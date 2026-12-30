# Use Buddy networking across games

A player who paired two devices in one game should recognize both in the next. The second game still needs its own sharing decisions. Start with the [Buddy sync contract](https://github.com/buddy-kit/buddy/blob/v0.4.0/docs/plugin-sync.md) and check the exact SDK revision built into each process.

## Separate identity from access

| Question | Authority | Check |
| --- | --- | --- |
| Is this the same machine? | Shared device identity and confirmed trust | A rename or an identical nickname leaves identity intact |
| Is it available now? | Recent authenticated activity for the relevant service | A machine can be trusted and offline |
| May this game share or follow recordings? | Game protocol and directional grants on each endpoint | Both sides must consent to the requested path |
| Can it read backups or edit settings? | Explicit capability grants on the owning device | Read access never implies write access |
| Is this a friend? | Social identity and game-specific grants | A social invite cannot create private device trust |

Use a stable endpoint ID internally and an announced short name or local alias in the UI. A Steam profile may help label a person. It cannot authorize a device. Pairing A with B and C grants no connection between B and C. Keep live social telemetry, completed replay sharing and private device sync independent. Advertise only supported capabilities.

## Connect a plugin

1. Use the SDK's shared `DeviceStore` and a distinct stable library protocol per game. Use `DeviceStore::at` for isolated tests. Inspect both the host registry path and game data root before testing. Keep keys local. On conflicting legacy identities stop migration and report the conflict. Never union unrelated grants.
2. Use the SDK's invitation flow and explicit confirmation on the receiving device. Show pending, rejected and expired states. In a second game read `trusted_devices` and offer the existing machine once. Call `enable_trusted` only with local consent at each end. Browsing devices must never grant access.
3. [Buddy #15](https://github.com/buddy-kit/buddy/pull/15) added discovery of older confirmed pairs missing from the shared registry after v0.3.0. If two plugins disagree, compare their SDK pins, data roots and identity before changing a pairing. Test legacy discovery on a revision containing the fix. Never repair trust by manually copying files.
4. Distinguish forgetting one game's grants from forgetting the device across games. Explain which cached history remains. Check the owning device's current permissions on every request. Revocation must stop new access even when the viewer still has a control enabled.

## Choose one networking owner

In Buddy v0.4.0, opting into shared settings and hosted networking uses `shared_settings` and `network_host_v1` in `buddy-window.json`. The desktop owns the mode chooser. A plugin can request it through `open_network(ctx)`. Respect disabled, embedded and service modes. Check availability on the target. An installed service may still be stopped.

- With `BUDDY_NETWORK_HOST=1`, handle `NetworkWindow` and use `buddy_net::local::Client` in the game's private control directory. Avoid starting another listener. The headless `--buddy-network-v1` path runs `buddy_net::local::adapter` with that directory and the same replica. Reserve stdin for owner lifetime and stdout for health. Keep local control secrets private.
- The separate `bridge_v1` opt-in forwards `buddy --bridge --game ID -- ...` to the active plugin's `play -- ...`. Verify game launch, recording, networking and UI independently. Test watching a run remotely with the source desktop closed when service mode is supported.
- This SDK generation serializes replica ownership for a shared identity. A waiting worker can take over after the owner exits. Never assume concurrent listeners for different games. Verify the active worker and game protocol without stopping another live session.

## Move the minimum data

**Recordings.** Use `recordings::Library` and opt into `Live` where supported. Export allowlisted local originals only. Exclude saves, secrets, notes, unrelated logs and previously downloaded copies. Validate paths, length, format and decompression bounds before committing bytes. Keep peer caches separate. Database-backed games should publish a sanitized projection with stable source IDs. Avoid copying a live database or its write-ahead log.

**Live history.** For newline streams publish only complete validated prefixes. Check the previous boundary before appending after reconnect. Keep the last valid prefix on failure. Verify the final archive before replacing the live cache. Display one run and preserve a paused cursor. Support completed archives when the peer lacks live capability.

**Assets.** Check distribution rights for the intended use first. Where allowed, register a bounded logical allowlist through `Replica::with_assets` with catalog confirmation. Resolve an installed original first, then a single per-plugin cache shared across peers. A viewer can request a logical ID without owning an original. Request only missing assets and serialize competing pulls. Validate size, format and digest before atomic replacement. Never re-export cached bytes. Change logical IDs when bytes become incompatible. Missing art must leave playback usable.

**Friends.** Filter a separate, explicitly enabled projection. Keep origin, player and session attribution. Do not mix an ally observed locally with an authoritative peer recording without a reliable match. Test denial and withdrawal for each capability. Exclude private devices, private settings and saves.

## Two-profile acceptance test

Use disposable endpoints with distinct keys, synthetic recordings and separate data roots. Save evidence for each step.

1. Before pairing, reject a read. Exercise denial and expiry, then accept once. Restart and confirm identity survives.
2. Pair in game A, open game B and see the same device once with sharing disabled. Check a legacy pair, a pending request and two equal display names. Ensure selection makes no writes.
3. Enable one authorized recording path. Read a complete record, withhold a partial line, complete it, interrupt, reconnect and finalize. Confirm one playable entry and unchanged local originals. Verify the reverse path stays denied until granted.
4. Keep a second plugin and a friend outside the grant. Reject unrelated reads and settings changes. Check asset reuse with a second authorized source. Verify the second source sends no already-cached payload.
5. Exercise the supported hosting modes, including a closed desktop, a disconnected peer and service unavailability. Revoke during transfer and reconnect. Verify new data stops, local files remain intact and the other game's grants follow the chosen forget scope.

For failures, report the earliest failed step from identity → discovery → authorization → worker → transfer → validation → indexing → presentation. A healthy local socket only verifies one part of that path.

## Future social history

For [co-op review and monthly history](RUN_HISTORY.md#shared-co-op-review), separate the person's identity from their devices. Treat sharing a specific replay, broadcasting live events, following a cursor and disclosing a cross-game summary as independent permissions. Default to private. A shared review should work with one permitted recording when the other player has none.

Keep game-specific event meanings in the plugin. A future host could group minimal session summaries across games using confirmed participants, source attribution and reliable session identifiers. Compute from permitted local history first. Avoid requesting a friend's full activity log. Exclude unrelated players and sessions. Explain what remains locally after revocation and test that no new remote data arrives. These are design goals, outside the current sync contract.


## Social and history in Buddy 0.4

Route a clicked notification to a currently confirmed friend ID. Never infer identity from a name or portrait. Buddy can share a 32×32 portrait from the controlling device’s Steam cache even when Steam name sync is off. Check local overrides, missing art, removal and offline peers. Rust fixtures constructing `buddy_net::social::Friend` can use `..Default::default()` for unused fields.

For plugins opting into shared retention, test an offline device marking a run as a favorite before another device requests cleanup. Wait for favorites to converge before pruning. Only a confirmed deletion on the recording device should remove a matching cached copy. Warn about permanent deletion before changing limits. Test with disposable recordings.
