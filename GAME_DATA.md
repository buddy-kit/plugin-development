# Build the game's offline catalog

A run might tell you that the player holds item 17. To explain the next offer you also need to know what 17 does, what it replaces and when it works. Build this catalog alongside the [first observation](TELEMETRY.md#1-define-the-decision-and-the-deadline).

## Start with one playable loadout

For the [Playable MVP](BOOTSTRAP.md#mvp-milestones), pick a common starting weapon, character or deck and one recurring decision. Trace two different strategies for it, such as a fast attack build and a defensive build. Cover the starting equipment, goals, competing choices, prerequisites and one fallback for each strategy. Expand coverage after the player can use those builds in [the advisor](RECOMMENDATIONS.md) and [Run History](RUN_HISTORY.md).

| Investigate | Keep in the catalog | Verify against the current run |
| --- | --- | --- |
| Starting kits and progression | Stable IDs, compatible kits, unlock rules | Equipped form, unlocked options and active difficulty |
| Cards, relics, weapons and upgrades | Slots, level curves, rarity, exclusions, replacements | Actual level, rolled values, locked rows and previews |
| Synergies and penalties | Triggers, owner, qualifying actions, duration, stacking group | Active prerequisites, charges, remaining encounters |
| Shops and routes | Currency types, kinds of rewards, ordinary cost rules | Effective prices, available funds and visible exits |
| Encounters | Enemy classes, phases and supported counters | Which encounter is active and which effects applied |

Skip irrelevant categories. Record what you checked and which parts of the game remain unsupported. A complete item list can still lack the effect rules needed for predictions.

## Keep facts separate from observations

1. Check permitted sources and rights using [Bootstrap](BOOTSTRAP.md#2-check-permissions-and-prove-one-useful-observation). Prefer documented data and allowed read-only resources. Parse data without executing game scripts, rolling rewards or invoking shop actions.
2. Use stable game IDs with a namespace when needed. Keep display text, localized aliases and artwork separate. Give each offered instance its own identity within a menu. Two identical cards can have different modifiers or prices.
3. For each rule, keep the source version, units, scope and a small positive and negative test. Determine whether percentages add, multiply, replace or cap each other. Mark unverified interactions unknown. Use processed values for the observed offer when available. Applying rarity twice is a common error.
4. Distinguish prerequisites to **appear**, to **purchase** and to **activate**. A visible relic may be buyable now and inactive until the player collects another tag. The catalog can explain that condition. Only current evidence establishes that it is met.
5. Check references, aliases, mutually exclusive goals and dependency cycles when loading builds. Preserve unresolved IDs in older builds and recordings. Disable affected calculations and explain the missing rule.

### Example of one catalog rule

A synthetic relic grants 10% additive damage to direct hits after two frost tags. The player has one tag. The catalog knows the threshold, the run knows the count, and the menu knows the offered rank. The advisor can say “Needs one more frost tag.” It should predict no immediate gain. Test again with two tags and with a triggered explosion that the effect excludes.

## Make the catalog portable

- Discover installations through platform libraries and user overrides. Handle moved Steam libraries, case-sensitive paths, Proton prefixes and viewers without the game. Keep installation discovery independent from save discovery.
- Where permitted, resolve icons, localized text and fonts locally. Check extraction, local caching, personal transfer and redistribution rights separately. Use readable names, original symbols and licensed fallback fonts on a clean viewer. Keep game content out of plugin packages and replay payloads.
- Key caches by game build, language and extractor version. Bound input sizes, restrict paths to expected roots, validate a new cache before replacing a good one and recover from corruption. Avoid reading large archives on the UI thread.
- Preserve the rule version or the minimal permitted observed values needed to explain an old decision. After a balance patch, flag unsupported rules and label calculations using newer data. Keep recorded advice intact.

## Prove the first slice

Load both strategies offline. Change the UI language and verify IDs and rankings stay stable. Remove artwork, open an old recording without the game installed and load an unknown item. The player should still recognize the run, inspect known choices and see which effect could not be evaluated. Check a changed cost and a higher rank against the actual offer before expanding the catalog.
