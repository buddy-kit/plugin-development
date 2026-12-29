# Bootstrap a Buddy plugin

Use this checklist for a new Buddy game integration or an unfinished first build. Use [ongoing development](DEVELOPMENT.md) for later maintenance.

## One prompt

> Let's add a Buddy plugin for Curse of the Dead Gods. Follow the bootstrapping checklist here: https://github.com/buddy-kit/plugin-development

Replace only the title. Read [AGENTS.md](AGENTS.md) at the same revision. Work through the checklist to a runnable, tested local package. Build only the requested game. The example title supplies no assumptions about its mechanics or data sources.

## MVP milestones

For a title-only request, **deliver the Playable MVP and stop for a playtest**. Test the prototype along the way. A request for a prototype or the Complete MVP sets a different stopping point. Existing plugins keep their working features.

| Stage | What the player can do | Evidence to collect before advancing |
| --- | --- | --- |
| 1 · Prototype | Open one run, see one meaningful change, close Buddy and find it again | A permitted observation survives a round trip through the parser, storage and viewer. Label synthetic-only work **fixture prototype** until real evidence arrives. |
| 2 · Playable MVP | Find a real run, step between meaningful moments with a controller and see what changed | Install a local native ZIP in isolation. Reopen offline with the game closed, verify the same history and test the empty state. Hand off this package for the first playtest. |
| 3 · Complete MVP | Trust history across restarts, updates and personal devices | Repeat stage 2. Verify interrupted capture or import, duplicate prevention, old archive playback and upgrade. Test one permitted replay transfer and revocation where the source allows personal sync. |

**Scope the checklist to the selected stage.** Start permissions, privacy and collector checks at stage 1. Stage 2 adds a controller route, packaging and handoff. Stage 3 adds resilience and personal device checks. Use Buddy's existing identity and networking boundaries from the outset.

**Match the promise to the source.** Show only observed events or changes between known checkpoints. One final snapshot can support a summary. Document the lack of earlier coverage. With synthetic data only, exercise the remaining path, report what prevents a real test and keep the prototype label.

**History alone can complete every stage.** Planning, advice and an in-game HUD are separate options. A game can have a plan editor without timely offers, an occasional resource hint without builds, or neither. Skip unsupported features and empty tabs. Preserve working integrations. Defer friend sharing, advanced analytics and save restoration until requested.

**Use an independent collector.** Follow the [agent defaults](AGENTS.md#collector-policy-for-agents). Do not install or rely on third-party mod managers, loaders or game modding SDKs. Use the Buddy SDK for the host interface.

**No screen-based telemetry.** Never implement OCR, screen or window recording, screenshot polling, pixel sampling, vision models or capture permissions to read game state. This includes debug prototypes, optional modes and fallbacks. If a field is missing, keep it unknown. Ordinary player screenshots and UI test images stay separate from telemetry.

## How to use this checklist

Implement and test the requested stage in the same task. Reduce coverage before adding features that delay the first playtest. Keep progress in a per-game copy or task notes, leaving this guide reusable. Record the evidence for each completed item. Mark unsupported or blocked items explicitly. Make reversible decisions and keep going where work is independent. Use the available source checkout, filesystem, native compiler and test tools. If a target is unavailable, complete the portable tests and state which build remains unverified. A local build request alone does not authorize creating a public repo, publishing, deploying or changing a live game installation.

## 1. Identify the game and protect existing work

- [ ] Search local checkouts, configured remotes, the [Buddy organization](https://github.com/buddy-kit) and its catalog for the game, alternate spellings and existing work. Resume an existing prototype in place. Never overwrite another agent’s branch or duplicate an integration.
- [ ] For a new game, choose a stable plugin ID and a separate local `mod-<game>` repository. Record the title, store ID if confirmed, build, actual executable names, supported systems and one preferred test target. Treat native macOS, Windows, Proton and a viewer without the game as distinct cases.
- [ ] Pin the requested Buddy revision or latest compatible stable release. Inspect its actual code, README, plugin development, UI, sync and release docs. Use a private sibling `Buddy` checkout if a shared one is busy. Record host version, SDK commit and plugin API separately.
- [ ] Isolate the build, host profile, plugin data, fixtures and device registry. Keep other games, real saves, Steam settings, pairings and services untouched. Use existing conventions for private outputs. Keep licensed game content and personal data out of source control and packages.

**Choose one reference implementation.** Start with [Ravenswatch](https://github.com/buddy-kit/mod-ravenswatch) for run history and personal devices, [Hades II](https://github.com/buddy-kit/mod-hades-2) for checkpoints with an optional event stream, or [Dota](https://github.com/buddy-kit/mod-dota) for continuous feeds. Recheck each assumption against this game.

## 2. Check permissions and prove one useful observation

Use the [telemetry investigation guide](TELEMETRY.md) to choose one player question, verify when its evidence arrives and identify a counterexample.

- [ ] Before choosing an adapter, check the current game EULA, official modding rules, platform and multiplayer restrictions, and API or export terms. Record links, scope, revision or date checked and open questions. If permission is unclear, leave that integration out and continue with permitted sources or synthetic fixtures.
- [ ] Identify the project’s own license and the terms for SDK code, borrowed implementations, dependencies, fonts, icons, extracted assets and datasets. Track source, version, permitted uses, redistribution and required attribution separately. Check private use, syncing to another device, public packages and website demos independently. Keep uncertain material out and use an original or cleared fallback. Flag unresolved licensing decisions for the maintainers before publication.

- [ ] Identify a moment the player would want to revisit. For example, can they see how much health they had entering a room and how much remained at its end? Verify the two observations before attributing a cause.
- [ ] Compare permitted structured sources such as native APIs, supported events, logs, exported replays and read-only checkpoints. Prefer the least intrusive one that answers the question. If pre-choice data is unavailable, support retrospective review and explain the limitation.
- [ ] For each relevant field, record **source · build · when it becomes available · units or ID · uncertainty**. Capture the smallest sample before and after the action, including a changed choice or cancellation if possible. Check what happens during pause and resume.
- [ ] Choose the strongest path the evidence supports. Continue with the rest of the build even if the player is away.

| Available evidence | What to implement first | What still needs proof |
| --- | --- | --- |
| Visible choices before selection | Preserve the offer and any confirmed outcome in history | Advice timing only if guidance is in scope |
| Checkpoint, completed event or replay | Import, history and an explanation of what changed | Earlier choices and live latency |
| No usable sample yet | An isolated sample run through the same parser, viewer and package, clearly marked as a fixture | An exact capture request and a real-data test |

### Choose the first replay moment

- [ ] Follow [one room](RUN_HISTORY.md#replay-a-room) or an equivalent event from source to a selectable history entry. Verify the run, actor, order and scope. Check a gap or restart.
- [ ] Resolve only the [game data](GAME_DATA.md) needed to label this moment. Record coverage and rights for names, icons and fonts.
- [ ] Only when requested, scope [planning or advice](RECOMMENDATIONS.md) independently. Neither can delay the first history test.

## 3. Build the first working path

### Default architecture

For an event-capable roguelite, prefer a Rust Bridge launched alongside the game. A completed export can use an importer instead.

```text
Bridge or importer → validated observations → one writer → Run History
                                                            ├─ desktop
                                                            └─ permitted personal sync
```

Recording and review work offline. A live recorder keeps working with the viewer closed. If an advisor exists, feed it validated observations and preserve its original response through the same writer. A delayed or failed advisor must never block recording. Reuse Buddy for hosting, shared identity and transport.

**Buddy v0.3.0 contract.** Verify the manifest, executable discovery and packaging at your pin. Hosted UI, headless networking and game launch are separate opt-ins. This checklist recommends the hosted path for a consistent first build.

- [ ] Register the ID, name, independent SemVer, plugin API, description, author, HTTPS homepage and target entrypoints in `plugin.json`. Match Cargo metadata and lock dependencies. Verify process names before adding `game_processes`. Host auto-open and launching a recorder are separate behaviors.
- [ ] Use the [pinned Buddy plugin API](https://github.com/buddy-kit/buddy/blob/v0.3.0/docs/plugin-development.md). Implement a side-effect-free `--buddy-plugin-info` returning one JSON object with `id`, `version` and `api`. Implement `--buddy-plugin-ui` using SDK framing, with logs on stderr. Supply `buddy-window.json` for native hosted views. Enable settings, networking or Bridge flags only for implemented contracts.
- [ ] Keep acquisition separate from interpretation. Feed a bounded, versioned stream into one run model used by history, analysis and any live view. Store origin, run identity, sequence, game time and known build. Preserve unknown values and distinguish observations from inferences. Use native writable data paths.
- [ ] Handle duplicate updates, partial writes, stale checkpoints, restarts and a second run. Keep one writer for live capture. A missing or incompatible source must leave the game playable and old history readable. Explain unavailable data briefly.
- [ ] Follow [Run History](RUN_HISTORY.md) from first event to archive. For a live source verify the Bridge starts with the game, records with the viewer closed and finishes on exit. Test a failed collector without interrupting the game. Verify the supported launch path with the pinned SDK before proposing Steam launch options.
- [ ] Show the latest run, a meaningful metric or build change, and a selectable timeline event. Reopen persisted history without the game. Keep fixtures separate from real history. For live sources, follow the newest event without moving a manually selected moment.
- [ ] If advice is in scope, test a reversal and an abstention. Expire stale hints and verify later events cannot affect earlier advice. Independently test editing and persistence when a planner is supported.

## 4. Make it feel like Buddy

### [Default replay layout](UX.md)

```text
Run History                Settings       Device picker
─────────────┬─────────────────────────────────────────
Run library  │ Run title, outcome and current position
             │ Timeline across the full detail width
             │ Selected change        │ Events
             │ Details                │
─────────────┴─────────────────────────────────────────
Buddy footer and game picker
```

- [ ] Keep the timeline above the details and stable as events appear. Scrubbing, stepping and selecting an event update the same cursor. Preserve selection as live data arrives. Offer a clear way to follow the latest event again.
- [ ] Start with the [handheld layout](UX.md#handheld-layout). Collapse the library and event list independently into reachable panels. Restore focus, cursor and list position on return. Keep the main detail view readable without scrolling the whole page.
- [ ] Adapt the axis and detail area to the game. Use elapsed time when reliable, rooms or turns for discrete progress, and a snapshot list for sparse saves. Never invent durations or interpolate unseen events. Preserve the same navigation even when the game needs a different central view.

- [ ] Use the game’s visual hierarchy, a readable body font, clear focus and compact labels. Prefer licensed resources or locally resolved assets with an offline fallback. Let Buddy own the window and game picker. Reuse shared widgets, settings and footer theming where available.
- [ ] Check empty, waiting, loaded and unsupported states. Navigate the primary flow with a controller, keyboard and pointer. Verify confirm, back, focus return and switching games. Browsing settings cannot edit them. Suspend plugin input when the host owns focus. Keep the host’s game-switch shortcut free.
- [ ] On Steam Deck, open the desktop plugin inside Buddy in **SteamOS Gaming Mode**. Follow the [controller-only acceptance test](UX.md#steam-deck-acceptance-test), including empty history, custom build editing, nested panels, focus handoff and recovery. No main action may require a mouse, touch or typing. If hardware is unavailable, exercise the same route with simulated input and list the physical checks as outstanding.
- [ ] Test at the pinned SDK’s minimum, handheld and desktop sizes. Check wrapped labels, missing artwork and content after resizing. A passive HUD must leave game input alone. Verify the HUD and the recording independently.

### [Personal device checks](NETWORKING.md) · Stage 3

- [ ] Reuse Buddy’s device identity, names, pairing, transport and networking modes through the pinned SDK. Use a distinct protocol and storage per game. List confirmed devices before the first transfer, even offline. Include peers with existing directional grants and show those permissions accurately. Keep Friends separate.
- [ ] Pair in game A, then open game B. Test a normal pair and an older confirmed pair missing from the shared index. Both should appear once by stable ID with the same shared nickname unless locally overridden. Show game B sharing as off by default. Pending requests, nicknames and cached files cannot confer trust. Selecting a device must leave every grant unchanged.
- [ ] In isolated profiles, enable recording access only for game B, transfer one replay, reconnect and revoke. Verify no private saves or other games’ recordings cross over, no re-pairing is required and game A still works. Check the reverse direction too. Test live growth and archive rollover only when supported.
- [ ] Check the actual SDK revision linked into the plugin. [Buddy #15](https://github.com/buddy-kit/buddy/pull/15) added cross-game discovery of older confirmed pairs after v0.3.0. Use a compatible release or reviewed pin containing that fix. Keep the regression test even after upgrading. Avoid independent discovery logic and manual trust-file repairs.

## 5. Prove the package works

- [ ] Inspect the dependency tree, permission prompts, platform declarations and runtime behavior for prohibited capture paths. With screen recording unavailable, launch, import or observe a supported source, review the run and confirm no capture permission is requested.
- [ ] Compare the final archive against the licensing inventory. Check the executable’s bundled resources too. Include applicable license texts and notices. Report any remaining distribution blockers separately from local test results.

- [ ] Run locked tests and inspect warnings. Verify a known fixture end to end, then malformed input, equal timestamps, duplicate events, an interrupted write and restart. For a live source measure time from event to visible UI. Label simulated timing separately.
- [ ] Exercise the built UI process with the SDK’s actual negotiated frame type, a resize, input and clean exit. Verify visible content and a meaningful state change. A successful discovery handshake only proves the host can identify the plugin.
- [ ] Implement `scripts/build-plugin.py --target … --stage …` and use the pinned SDK packager. Stage the executable, required resources and license notices. Let the packager generate the manifest. Inspect the final ZIP for missing dependencies, private data and accidental game assets.
- [ ] Run the [packaged recorder exercise](PLAYTESTING.md#test-the-packaged-recorder-without-a-game). Repeat against permitted real data. Measure live visibility separately when supported.
- [ ] Install or stage the exact native ZIP in a disposable profile. Use the real host when available. Check discovery, open, first-run state, import or capture, history after relaunch and return to the game picker. Confirm other plugins and real data are unchanged. Report which steps were automated and which actually ran on hardware.
- [ ] Preserve the Plugin Manager ZIP path. Defer public catalog registration, native installers, multi-platform release, save restoration and advanced social features until requested. A local target build can be useful before the full release matrix passes.

### Native packaging example

See [Releasing](RELEASING.md) for staging checks and upgrade tests.

With [Buddy v0.3.0](https://github.com/buddy-kit/buddy/blob/v0.3.0/docs/Plugin-Releases.md) and Python 3.12, run from the plugin root in an isolated test environment. Set `OUTPUT` to a new artifact directory. Check the command against the selected SDK on later versions.

```bash
set -euo pipefail
: "${OUTPUT:?Set OUTPUT to the artifact directory}"
id=$(python3.12 -c 'import json; print(json.load(open("plugin.json"))["id"])')
target=$(rustc -vV | sed -n 's/^host: //p')
cargo test --locked --all-targets
python3.12 -B ../Buddy/scripts/plugin_release.py build \
  --plugin-id "$id" --target "$target" --metadata plugin.json \
  --build-script scripts/build-plugin.py --output "$OUTPUT"
```

Include the plugin’s release features in the tests if they differ from defaults. Check that the selected target is in the manifest and that the build script expects the same sibling directory name. On Buddy v0.3.0 the host uses API 1. Its public release workflow needs all four native ZIPs, even if some platforms support only viewing.

## 6. Hand off a playable test

Name the highest demonstrated stage and list any checks still pending. Open with **what the player can do now** and the shortest controller path to try it. State the observed change, coverage and fallback. Separate local and remote results. Use the [anonymization checklist](AGENTS.md#anonymize-every-contribution) for shared findings.

- [ ] Provide the repository and revision, SDK pin, tested OS and game build, local artifact link, checksum and exact launch or import steps. Document supported behavior and repeatable tests in the repository. Keep private captures and research in the game’s private notes.
- [ ] Report each capability as **live verified**, **verified with recorded data**, **fixture only**, **untested** or **blocked**. State the best working result first. A synthetic demo never counts as game integration.
- [ ] Give one [short next playtest](PLAYTESTING.md) with an expected observation and a failure clue. For example, finish a room, reopen history and verify one change. A duplicated room after restart suggests a resume or identity problem.
- [ ] On the next request, resume from the first unverified claim. Carry verified cross-game lessons back to the shared guidance and keep game-specific quirks in their own notes.
