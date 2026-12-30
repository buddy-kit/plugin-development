# Sharing a build with .buddybuild

**Optional in [Buddy 0.4](https://github.com/buddy-kit/buddy/blob/v0.4.0/docs/plugin-development.md#sharing-a-build).** Buddy provides the envelope, preview and transport. Each plugin defines its own build data and decides how to validate and use it. A first Run History MVP can ship without a planner.

## One file, one plan

Use UTF-8 JSON with the extension **.buddybuild**. A player can recognize a build among downloads. A developer can read it, compare revisions or attach a tiny example to a test. Keep it usable offline without an account or a hosted link. The plugin ID selects the game.

See the [example file](examples/guard.buddybuild) and [JSON Schema for the common fields](schemas/buddybuild-v1.schema.json). The synthetic `demo` plugin connects this example to the [shop exercise](examples/shop.jsonl). With its Guard-first policy the preview should pick slot 2 at event 2. Compare that with slot 3 from the recorded damage plan. Keep the original run unchanged.

| Field | Meaning |
| --- | --- |
| `format` | Always `buddy.build`. Verify the content even if the filename looks correct. |
| `version` | Version of the common file layout. Use 1. |
| `plugin` | Exact game ID from the target's `plugin.json`, such as `ravenswatch` or `hades2`. |
| `build_version` | Positive integer for the plugin's build data layout. Each plugin versions this independently. |
| `name` | Visible title. The recipient can rename a copy. Never use it as an identity or filesystem path. |
| `build` | A game-defined object using stable IDs and ordered arrays where priority matters. |

The two versions describe how to read the file. Neither tracks a player's edits, the installed plugin version or the game patch. If a patch affects interpretation, the plugin can include a rules revision in its own object. Assign a fresh local ID and revision on import.

## Where the boundary goes

- The common reader validates the file, identifies the intended plugin and shows the name. If the plugin is absent, explain which game is needed. Opening a file must never install software or grant permissions.
- The plugin validates the entire game object against the declared build version. Hades II could carry an aspect and ordered boons and hammers. Ravenswatch could carry a hero and prioritized talents and objects. Keep conflicts, unlock rules and scoring in the game plugin. Keep local editors and storage independent of the exchange format.
- Export only the selected strategy. Omit the active selection, private libraries, player or device identifiers, recordings, artwork, executable expressions and credentials. Use the local catalog to resolve translated names. A shared file conveys no sync grants.

## Share from a replay

- Use `buddy_plugin_api::build::Build::parse` with the expected plugin ID. Keep the replay capability in `buddy-share.json`. Use `share::offer` with draft format `buddybuild-v1` for a plan. The file itself uses `buddy.build`.
- Use up to seven preview cells with bounded icons (1 KiB each, 5 KiB total). Supply meaningful labels. The host can resolve sharper artwork locally. Show overflow only if goals are hidden.
- A build may stand alone. To link an existing share, follow the [replay plan contract](https://github.com/buddy-kit/buddy/blob/v0.4.0/docs/plugin-development.md#optional-card-views-and-replay-plans). Never send the recording implicitly. A missing plan must leave replay playback usable.
- Confirm opens the full plan. Import archives a private copy without activating it. Cancel leaves the active plan unchanged.

## Import and verification

1. Limit input to 64 KiB and at most 16 nested objects or arrays. Require one UTF-8 JSON object. Reject duplicate keys, trailing content, invalid numbers and unsupported versions. Use bundled validation rules. Never fetch resources referenced by a file. The schema covers only the common fields. The parser must enforce size, depth and duplicate-key limits.
2. Check the exact plugin ID before decoding the game object. Validate allowed fields, lengths, kit compatibility, order, duplicates and references. For obsolete IDs, explain which goals cannot be resolved and block activation until repaired. Preserve the source file. Do not silently substitute another goal.
3. Preview the kit, ordered priorities and conflicts. Offer **Import** and **Cancel** with a controller. Resolve name collisions without overwriting an existing build. Activate only on explicit selection.
4. Test offline round trips across two languages, preservation of priority order, a wrong game, a future version, invalid goals, repeated imports and cancellation. Verify the same preview for equivalent plans under the same rules. Verify no change to the original plan, current selection, replay bytes or permissions on failure.
