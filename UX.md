# Design for review with a controller

The first screen should answer “Which run am I looking at, when am I in it and what changed?” Use the [Buddy native UI contract](https://github.com/buddy-kit/buddy/blob/v0.3.0/docs/plugin-ui.md) for the pinned host. The layout below is a recommended starting point. Adapt it to the game's decisions.

## Keep the first view small

Open **Run History** by default. Keep **Builds** and **Settings** one page change away. Add **Statistics** when comparable runs support useful conclusions. Keep the device picker in a predictable place. Use the same names across controllers and window sizes.

| Surface | Immediately visible | Open on demand |
| --- | --- | --- |
| Empty history | What Buddy can observe and one useful next action | Source setup, import details and diagnostics |
| Selected run | Kit, outcome or live status, position and the selected change | Events, full inventory and room breakdown |
| Offer | Leading action and one reason, with the accepted choice labeled when known | Compare alternatives, costs, conflicts, uncertainty and calculations |
| Builds | Active kit, selected strategy and next unmet goal | Filters, substitutions, custom priorities and conflicts |
| Settings | Selected section, focused setting and current value | Explanation, advanced options and recovery |

A first launch with no game data should still let the player choose a plan or open a clearly separate example. Give waiting, unsupported and disconnected states different messages. Hide empty charts and unsupported controls. Keep the reason for an unavailable expected action close to it.

### Handheld layout

Use the host's available content area after scaling and footer layout. At narrow widths, replace columns with separate panels before reducing text size. Keep the summary, current decision and the way back in view. Let long lists scroll within their panel. Do not depend on hover, horizontal scrolling, precise pointer movement or a touch keyboard for the main path.

```text
Run History      Builds      Settings           Device
Runs     Shield · Room 2                         Live
                  ─────◆──────◆───●────────
Shop · 100 coins
Take Edge · slot 3                 Compare
Same effect as slot 1, costs 30 less.
Events                             Analysis
               [Buddy footer and game picker]
```

This example shows the first offer in [the synthetic shop](examples/shop.jsonl) with the damage plan active. **Compare** opens the ordered offer at this moment. **Analysis** opens supporting trends and the [recorded and recalculated advice](RUN_HISTORY.md#reveal-detail-on-demand). Back restores the same focused control, selected event and scroll position. A live update cannot dismiss a comparison or move the player to a different decision.

### Let the game inform the appearance

Identify the game's hierarchy for rewards, rarity, costs and danger. Choose a small palette, a legible body face and a distinctive heading treatment. Reserve the strongest accent for the focused action. Distinguish focus, equipped, suggested and taken with text or shapes too. Use [locally resolved art](GAME_DATA.md#make-the-catalog-portable) where allowed. Check small icons at their actual display size, including a transparent or missing asset. Keep the host shell familiar across games.

## Start with a replay

```text
Game    Run History    Builds    Settings         Device   Help
Library          Hero or team · outcome · source
Search           Elapsed / total   ──◆──◆───●──◆──────
Recent runs      Chapter · level · resources      Events
                 Damage or key metric             04:10  Room
                 Talents     Objects              04:10  Offer
                 Offer and recorded advice        04:12  Pick
```

- Keep the selected run and current time visible. Omit unsupported actions. Use a room sequence for checkpoint-only games, a match clock for Dota 2 and chapters for Ravenswatch. Label missing coverage. Avoid interpolating a choice or movement across a gap.
- Give equal timestamps separate navigation stops in event order. Selecting a row, moving the scrubber or stepping with a controller should produce the same state. Collapse unchanged menu repeats in navigation while preserving distinct rerolls, changes and raw events.
- Keep primary statistics and build panels stationary. Measure the offer at its real width and dock it below the build when it fits. If it takes more than half the remaining height, place it in the scrollable content. A changing offer should never move the next action under the pointer.
- In live mode follow the latest event until the user moves back. Keep the chosen moment on refresh, reorder, reconnect and archive replacement. Make returning to live explicit. Store favorites and bookmarks locally without changing the source file.
- For co-op label the active player and observation source. Use hero art only for a confirmed identity. Give unknown abilities a readable fallback. A missing ally build should never display the local player's inventory.

## Make input predictable

Use **bumpers for pages** and **triggers for the current page** across Buddy roguelites. Bumpers are L1/R1, LB/RB or L/R. Triggers are L2/R2, LT/RT or ZL/ZR. Keep the action consistent across controller families, help text, fallback labels and button art.

In Settings the triggers switch sections. In Hades II history they browse runs. Ravenswatch uses them for the device picker while the D-pad browses runs and events. Keep the page action global within the plugin when no dialog owns input. Never carry a simultaneous trigger press or confirm into the new page. Check hold, release, simultaneous presses and focus changes. Preserve keyboard equivalents.

| Action | Controller example | Keyboard example | Check |
| --- | --- | --- | --- |
| Change page | Bumpers | Tab with page focus | Preserve each page's selection |
| Navigate within a page | Triggers | Page Up / Page Down | Show the current action in Help |
| Navigate or step | D-pad | Arrow keys | Move once per tap, repeat only intentionally |
| Open choice or confirm | Primary face button | Enter | A held button cannot confirm the next dialog |
| Cancel or return | Back button for the active layout | Escape | Restore the launching control |
| Edit text | Activate field and platform keyboard | Normal text input | Suppress page shortcuts while editing |

Use a real focus path. Map directions to visible neighbors, scroll the focused item into view and skip decorative elements. Where the timeline owns focus, left and right can step events and up and down can jump between offers. Provide a visible route out. Open one panel at a time and let Back dismiss the innermost layer first. A virtual cursor can supplement this path.

Respect host shortcuts and existing game conventions. Prefer one predictable route per action. Keep every action reachable, including rename, forget, help, pairing, picker and recovery from an empty list. Avoid extra focus stops for decorative elements or duplicated shortcut hints. Use visible focus, distinguish selection from hover, and pair icons with accessible names. Display the correct glyph family when available and readable text otherwise.

Focus or a click on a row selects it. Only explicit controls should change a setting. For a finite list, open all choices with the saved value marked, preview the focused choice and commit on confirmation. Cancel restores the old value. Preserve older custom values until an explicit change. For destructive actions show the target and consequence before confirmation.

## Settings and status

- Use the host's shared settings components where supported. Separate General, Connections and game-specific settings. Keep the row layout visible while values load. Disable unavailable actions with a reason. Keep descriptive help near the selected row and shortcut lists in Help.
- Align labels, values, fields and actions. Size pairing fields to the actual code and names to available space. Show online, offline and pending states with text as well as color. Use the same state in the device selector and details. Distinguish a friend from a personal device using [Networking](NETWORKING.md).
- Show the affected device for remote edits. Apply only changed values to the intended target. Explain a restart only when a specific change requires it. Test grant loss while editing and a slow response after switching devices.
- Keep host-owned surfaces functional with no custom assets. In Buddy v0.3.0, optional `buddy-theme.css` beside the manifest supplies a restricted `:root` palette. Supply all seven colors as six-digit RGB values. The footer can use an optional background and proportional body size of 11–14 px. Use the SDK example and test invalid or missing values. Ordinary browser CSS layout rules do not apply.

## Keep the HUD passive

Show the immediate action, object or slot, and one short reason. Wrap a long reason on a new line. Check that it grows away from game controls, stays readable without art and clears on expiry. Distinguish multiple equal choices from one long sentence. Verify reminders across chapter resume and consumption. Avoid covering game menus or duplicating the game's own notifications. A renderer fallback should leave only one live panel.

## Steam Deck acceptance test

Match the route to the [MVP milestone](BOOTSTRAP.md#mvp-milestones). For a prototype, open and revisit a recorded change. For the Playable MVP, run all applicable steps with the two presets. For the Complete MVP, include editing and personal device checks. Repeat the relevant steps on existing plugins without requiring unsupported features.

Run this route on the **packaged desktop plugin inside Buddy**, independent of the in-game overlay. Use an isolated profile. Target SteamOS Gaming Mode on Steam Deck from the first layout pass. Also test the desktop window. The route should work with the built-in controller alone, with touch, trackpad, mouse and physical keyboard unused.

1. **Enter.** Open Buddy from the handheld's normal Gaming Mode launch path. Use the host game picker to open the plugin. Verify initial focus, readable body text and an unobscured footer at 1280×800. Check the actual content area with increased UI scale. Repeat at a constrained 16:9 size.
2. **Plan.** From empty history use a bumper to open Builds. Pick each preset on the same kit and confirm a relevant preview changes. For the Complete MVP, save a copy with a generated name, add a goal from the graphical list, move it and select the build. Test text editing and cancellation separately with the available on-screen keyboard. Reopen to check persistence.
3. **Review.** Open a recorded or explicitly labeled sample run. Step across two decisions at the same game time. Inspect alternatives, open Analysis, scroll to the last row and back out. Confirm the selected run, event and focused row survive. While following a live run, seek back, receive another event and explicitly return to live.
4. **Recover.** Use a bumper to reach Settings and a trigger to switch sections. Where supported, open the device picker. Browse, cancel and confirm that no values or permissions changed. Open the host menu while holding a direction or confirm. The plugin must stop responding, release held inputs and resume without repeating an action. Check the Steam overlay, suspend and resume, and reconnect a controller where supported. Look for duplicate actions from translated and native inputs.
5. **Leave.** Return to Buddy's picker, switch games and return. Reopen the plugin offline. With a game running, check separately that returning focus to play causes no in-game input from the viewer and the passive HUD never takes focus.

For each step record the expected state change and observed result. A clipped cost, invisible focus, trapped panel, duplicate press, required external keyboard or inaccessible Back action fails that step. Mark unavailable features explicitly. If a failure belongs to the host, report the smallest reproducer and continue plugin tests.

**State the evidence separately** for automated layout checks, simulated controller input through the host protocol, a physical controller in Desktop Mode and the packaged app in Gaming Mode. A Linux command-line run cannot establish handheld usability. When hardware is unavailable, ship the tested local artifact with this route and the remaining physical checks clearly marked.

## Verify the actual host path

1. Launch the staged executable through the SDK protocol. Keep stdout reserved for framed messages. Exercise the negotiated `Window`, `SettingsWindow` and opted-in `NetworkWindow` paths. Check the input adapter is called. Legacy render requests may take a different path.
2. Send focus, resize, a complete page and settings cycle, text entry, held confirm, cancel, device removal and clean exit. Verify the resulting view state and texture updates. In egui, check whether a consumed Tab leaves a pending focus move. Browsing alone must emit no preference writes.
3. Try 640×480, 720×412, a handheld display and 1400×950. Include long translated labels, missing fonts or art, an empty library and a large party. Measure wrapped text with glyph positions. Keep the active selection visible and provide a route back to a collapsed library. Verify scaled text and keyboard-free entry.
4. Use a replay where the actual pick differs from the advice. Step from offer to pick to a checkpoint containing the same pick. Verify exactly one change. Test pointer, keyboard and controller separately. Label synthetic input and physical hardware results independently.
