# Bootstrap a Buddy plugin

Use this checklist for a new Buddy game integration or an unfinished first build. Use [ongoing development](DEVELOPMENT.md) for later maintenance.

## One prompt

> Bootstrap a Buddy plugin for Curse of the Dead Gods using https://github.com/buddy-kit/plugin-development/blob/main/AGENTS.md and BOOTSTRAP.md. Build and verify the first local package.

Replace only the game title. Optional details include a preferred host, game version, sample file or a decision you care about. Treat the title in this example as an illustration. Build only the game named in the current request.

**What a player should be able to do**

Open the game in Buddy, see something useful from one real session, close the viewer, reopen it and inspect the same moment. When the game exposes a choice before the player acts, give a short offline recommendation and preserve what was actually offered. A game with no such choices can focus on another useful signal, such as a resource change or the cause of a failed encounter.

**Recommended MVP.** One real data source on one target, one useful insight, a durable run or checkpoint, controller-friendly review, shared device discovery and a tested native ZIP. Prove one authorized personal replay transfer with isolated peers when recordings exist. State any missing checks. A fixture-only package is a prototype. Defer live overlays, continuous sync, Friends, save restoration and advanced analytics until the game and evidence justify them.

**Use an independent collector.** Follow the [agent defaults](AGENTS.md#collector-policy-for-agents). Do not install or rely on third-party mod managers, loaders or game modding SDKs. Use the Buddy SDK for the host interface.

**No screen-based telemetry.** Never implement OCR, screen or window recording, screenshot polling, pixel sampling, vision models or capture permissions to read game state. This includes debug prototypes, optional modes and fallbacks. If a field is missing, keep it unknown. Ordinary player screenshots and UI test images stay separate from telemetry.

## How to use this checklist

Work through implementation and tests in the same task. Keep progress in a per-game copy or task notes, leaving this guide reusable. Record the evidence for each completed item. Mark unsupported or blocked items explicitly. Make reversible decisions and keep going where work is independent. Use the available source checkout, filesystem, native compiler and test tools. If a target is unavailable, complete the portable tests and state which build remains unverified. A local build request alone does not authorize creating a public repo, publishing, deploying or changing a live game installation.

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

- [ ] Write one sentence about what the player needs, at which moment, and what inputs would change the answer. Pick a small, measurable goal. For a hypothetical purchase, can the player afford each visible offer, and how would each affect this build?
- [ ] Compare permitted structured sources such as native APIs, supported events, logs, exported replays and read-only checkpoints. Prefer the least intrusive one that answers the question. If pre-choice data is unavailable, support retrospective review and explain the limitation.
- [ ] For each relevant field, record **source · build · when it becomes available · units or ID · uncertainty**. Capture the smallest sample before and after the action, including a changed choice or cancellation if possible. Check what happens during pause and resume.
- [ ] Choose the strongest path the evidence supports. Continue with the rest of the build even if the player is away.

| Available evidence | What to implement first | What still needs proof |
| --- | --- | --- |
| Visible choices before selection | Live recording and a passive hint with a reason | Actual display before the player acts |
| Checkpoint, completed event or replay | Import, history and an explanation of what changed | Earlier choices and live latency |
| No usable sample yet | An isolated sample run through the same parser, viewer and package, clearly marked as a fixture | An exact capture request and a real-data test |

## 3. Build the first working path

**Buddy v0.3.0 contract.** Verify the manifest, executable discovery and packaging at your pin. Hosted UI, headless networking and game launch are separate opt-ins. This checklist recommends the hosted path for a consistent first build.

- [ ] Register the ID, name, independent SemVer, plugin API, description, author, HTTPS homepage and target entrypoints in `plugin.json`. Match Cargo metadata and lock dependencies. Verify process names before adding `game_processes`. Host auto-open and launching a recorder are separate behaviors.
- [ ] Use the [pinned Buddy plugin API](https://github.com/buddy-kit/buddy/blob/v0.3.0/docs/plugin-development.md). Implement a side-effect-free `--buddy-plugin-info` returning one JSON object with `id`, `version` and `api`. Implement `--buddy-plugin-ui` using SDK framing, with logs on stderr. Supply `buddy-window.json` for native hosted views. Enable settings, networking or Bridge flags only for implemented contracts.
- [ ] Keep acquisition separate from interpretation. Feed a bounded, versioned stream into one run model used by history, analysis and any live view. Store origin, run identity, sequence, game time and known build. Preserve unknown values and distinguish observations from inferences. Use native writable data paths.
- [ ] Handle duplicate updates, partial writes, stale checkpoints, restarts and a second run. Keep one writer for live capture. A missing or incompatible source must leave the game playable and old history readable. Explain unavailable data briefly.
- [ ] Show the latest run, a meaningful metric or build change, and a selectable timeline event. Reopen persisted history without the game. Keep fixtures separate from real history. For live sources, follow the newest event without moving a manually selected moment.
- [ ] Add a deterministic offline rule when evidence allows. Test at least two states that should produce different advice. Respect cost, locks, swaps and ties. Clear stale advice when offers change or disappear. Changing the eventual pick must never change advice recorded before it.

## 4. Make it feel like Buddy

### [Default replay layout](UX.md)

```text
Game navigation                         Device picker
─────────────┬─────────────────────────────────────────
Run library  │ Run title, outcome and current position
             │ Timeline across the full detail width
             │ Key stats and build    │ Event history
             │ Game-specific details  │ (Chronicle)
─────────────┴─────────────────────────────────────────
Buddy footer and game picker
```

- [ ] Keep the timeline above the details and stable as events appear. Scrubbing, stepping and selecting an event update the same cursor. Preserve selection as live data arrives. Offer a clear way to follow the latest event again.
- [ ] On handhelds, collapse the library and Chronicle independently into reachable panels. Restore focus, cursor and list position on return. Keep the main detail view readable without scrolling the whole page.
- [ ] Adapt the axis and detail area to the game. Use elapsed time when reliable, rooms or turns for discrete progress, and a snapshot list for sparse saves. Never invent durations or interpolate unseen events. Preserve the same navigation even when the game needs a different central view.

- [ ] Use the game’s visual hierarchy, a readable body font, clear focus and compact labels. Prefer licensed resources or locally resolved assets with an offline fallback. Let Buddy own the window and game picker. Reuse shared widgets, settings and footer theming where available.
- [ ] Check empty, waiting, loaded and unsupported states. Navigate the primary flow with a controller, keyboard and pointer. Verify confirm, back, focus return and switching games. Browsing settings cannot edit them. Suspend plugin input when the host owns focus. Keep the host’s game-switch shortcut free.
- [ ] Test at the pinned SDK’s minimum, handheld and desktop sizes. Check wrapped labels, missing artwork and content after resizing. A passive HUD must leave game input alone. Verify the HUD and the recording independently.

### [Personal device checks](NETWORKING.md)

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

- [ ] Provide the repository and revision, SDK pin, tested OS and game build, local artifact link, checksum and exact launch or import steps. Document supported behavior and repeatable tests in the repository. Keep private captures and research in the game’s private notes.
- [ ] Report each capability as **live verified**, **verified with recorded data**, **fixture only**, **untested** or **blocked**. State the best working result first. A synthetic demo never counts as game integration.
- [ ] Give one [short next playtest](PLAYTESTING.md) with an expected observation and a failure clue. For example, open an offer, wait before selecting, change it once, choose, then reopen history. Expect the new advice to replace the old and one pick to appear. If only a checkpoint is available, compare two checkpoints and name the change expected instead.
- [ ] On the next request, resume from the first unverified claim. Carry verified cross-game lessons back to the shared guidance and keep game-specific quirks in their own notes.
