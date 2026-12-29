# Sharing a build with .buddybuild

**Proposal for review.** This describes a portable file for one player-created strategy. Import and export are optional future work outside the [MVP milestones](BOOTSTRAP.md#mvp-milestones). No SDK support or game implementation is implied.

## One file, one plan

Use UTF-8 JSON with the extension **.buddybuild**. A player can recognize a build among downloads. A developer can read it, compare revisions or attach a tiny example to a test. Keep it usable offline without an account or a hosted link. A future host can route the same file type to different games.

See the [example file](examples/guard.buddybuild) and [JSON Schema for the common fields](schemas/buddybuild-v1.schema.json). The synthetic `demo` plugin connects this example to the [shop exercise](examples/shop.jsonl). With its Guard-first policy the preview should pick slot 2 at event 2. Compare that with slot 3 from the recorded damage plan. Keep the original run unchanged.

| Field | Meaning |
| --- | --- |
| `format` | Always `buddy.build`. Verify the content even if the filename looks correct. |
| `version` | Version of the common file layout. Proposed value 1. |
| `plugin` | Exact game ID from the target's `plugin.json`, such as `ravenswatch` or `hades2`. |
| `build_version` | Positive integer for the plugin's build data layout. Each plugin versions this independently. |
| `name` | Visible title. The recipient can rename a copy. Never use it as an identity or filesystem path. |
| `build` | A game-defined object using stable IDs and ordered arrays where priority matters. |

The two versions describe how to read the file. Neither tracks a player's edits, the installed plugin version or the game patch. If a patch affects interpretation, the plugin can include a rules revision in its own object. Assign a fresh local ID and revision on import.

## Where the boundary goes

- The common reader validates the file, identifies the intended plugin and shows the name. If the plugin is absent, explain which game is needed. Opening a file must never install software or grant permissions.
- The plugin validates the entire game object against the declared build version. Hades II could carry an aspect and ordered boons and hammers. Ravenswatch could carry a hero and prioritized talents and objects. Keep conflicts, unlock rules and scoring in the game plugin. Keep local editors and storage independent of the exchange format.
- Export only the selected strategy. Omit the active selection, private libraries, player or device identifiers, recordings, artwork, executable expressions and credentials. Use the local catalog to resolve translated names. A shared file conveys no sync grants.

## Import and verification

1. Limit input to 64 KiB and at most 16 nested objects or arrays. Require one UTF-8 JSON object. Reject duplicate keys, trailing content, invalid numbers and unsupported versions. Use bundled validation rules. Never fetch resources referenced by a file. The schema covers only the common fields. The parser must enforce size, depth and duplicate-key limits.
2. Check the exact plugin ID before decoding the game object. Validate allowed fields, lengths, kit compatibility, order, duplicates and references. For obsolete IDs, explain which goals cannot be resolved and block activation until repaired. Preserve the source file. Do not silently substitute another goal.
3. Preview the kit, ordered priorities and conflicts. Offer **Save a copy** and **Cancel** with a controller. Resolve name collisions without overwriting an existing build. Activate only on explicit selection.
4. Test offline round trips across two languages, preservation of priority order, a wrong game, a future version, invalid goals, repeated imports and cancellation. Verify the same preview for equivalent plans under the same rules. Verify no change to the original plan, current selection, replay bytes or permissions on failure.
