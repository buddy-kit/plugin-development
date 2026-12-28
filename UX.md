# Design for review with a controller

The first screen should answer “Which run am I looking at, when am I in it and what changed?” Use the [Buddy native UI contract](https://github.com/buddy-kit/buddy/blob/v0.3.0/docs/plugin-ui.md) for the pinned host. The layout below is a recommended starting point. Adapt it to the game's decisions.

## Start with a replay

```text
Game    History    Saved games    Settings         Device   Help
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

| Action | Controller example | Keyboard example | Check |
| --- | --- | --- | --- |
| Change page | Triggers | Tab with page focus | Preserve each page's selection |
| Change settings section | Bumpers | Page Up / Page Down | Keep section tabs visible |
| Navigate or step | D-pad | Arrow keys | Move once per tap, repeat only intentionally |
| Open choice or confirm | Primary face button | Enter | A held button cannot confirm the next dialog |
| Cancel or return | Back button for the active layout | Escape | Restore the launching control |
| Edit text | Activate field and platform keyboard | Normal text input | Suppress page shortcuts while editing |

Respect host shortcuts and existing game conventions. Prefer one predictable route per action. Keep every action reachable, including rename, forget, help, pairing, picker and recovery from an empty list. Avoid extra focus stops for decorative elements or duplicated shortcut hints. Use visible focus, distinguish selection from hover, and pair icons with accessible names. Display the correct glyph family when available and readable text otherwise.

Focus or a click on a row selects it. Only explicit controls should change a setting. For a finite list, open all choices with the saved value marked, preview the focused choice and commit on confirmation. Cancel restores the old value. Preserve older custom values until an explicit change. For destructive actions show the target and consequence before confirmation.

## Settings and status

- Use the host's shared settings components where supported. Separate General, Connections and game-specific settings. Keep the row layout visible while values load. Disable unavailable actions with a reason. Keep descriptive help near the selected row and shortcut lists in Help.
- Align labels, values, fields and actions. Size pairing fields to the actual code and names to available space. Show online, offline and pending states with text as well as color. Use the same state in the device selector and details. Distinguish a friend from a personal device using [Networking](NETWORKING.md).
- Show the affected device for remote edits. Apply only changed values to the intended target. Explain a restart only when a specific change requires it. Test grant loss while editing and a slow response after switching devices.
- Keep host-owned surfaces functional with no custom assets. In Buddy v0.3.0, optional `buddy-theme.css` beside the manifest supplies a restricted `:root` palette. Supply all seven colors as six-digit RGB values. The footer can use an optional background and proportional body size of 11–14 px. Use the SDK example and test invalid or missing values. Ordinary browser CSS layout rules do not apply.

## Keep the HUD passive

Show the immediate action, object or slot, and one short reason. Wrap a long reason on a new line. Check that it grows away from game controls, stays readable without art and clears on expiry. Distinguish multiple equal choices from one long sentence. Verify reminders across chapter resume and consumption. Avoid covering game menus or duplicating the game's own notifications. A renderer fallback should leave only one live panel.

## Verify the actual host path

1. Launch the staged executable through the SDK protocol. Keep stdout reserved for framed messages. Exercise the negotiated `Window`, `SettingsWindow` and opted-in `NetworkWindow` paths. Check the input adapter is called. Legacy render requests may take a different path.
2. Send focus, resize, a complete page and settings cycle, text entry, held confirm, cancel, device removal and clean exit. Verify the resulting view state and texture updates. In egui, check whether a consumed Tab leaves a pending focus move. Browsing alone must emit no preference writes.
3. Try 640×480, 720×412, a handheld display and 1400×950. Include long translated labels, missing fonts or art, an empty library and a large party. Measure wrapped text with glyph positions. Keep the active selection visible and provide a route back to a collapsed library. Verify scaled text and keyboard-free entry.
4. Use a replay where the actual pick differs from the advice. Step from offer to pick to a checkpoint containing the same pick. Verify exactly one change. Test pointer, keyboard and controller separately. Label synthetic input and physical hardware results independently.
