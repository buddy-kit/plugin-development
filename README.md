# Buddy plugin development

Build a roguelite companion a player can use from the couch. **Run History is the core.** Find a run, revisit a moment and understand what changed, even after the game closes.

**[Start a new plugin](BOOTSTRAP.md)** · **[Work on an existing game](DEVELOPMENT.md)** · **[Monitor a playtest](PLAYTESTING.md)**

## Give an agent a game title

> Let's add a Buddy plugin for Curse of the Dead Gods. Follow the bootstrapping checklist here: https://github.com/buddy-kit/plugin-development

Replace only the title. **Agents given this repository URL** should read [AGENTS.md](AGENTS.md), then work through [Bootstrap](BOOTSTRAP.md) to a tested local package. Resume existing work. No local skill or extra prompt is needed.

Follow the [three MVP milestones](BOOTSTRAP.md#mvp-milestones). Prove one observation and replay in a **Prototype**. For a title-only request, deliver a **Playable MVP** with a tested local package and controller-friendly Run History. Stop for a playtest. The **Complete MVP** hardens history across interruptions, upgrades and personal devices.

Build planning and recommendations are independent options. A game can support either, both or neither. Add them when they help the player. Keep [shared co-op review](RUN_HISTORY.md#shared-co-op-review) as a future direction.

Start with the [checkpoint example](RUN_HISTORY.md#replay-a-room). For games with decisions, try the [shop example](examples/shop.jsonl) across the [advisor](RECOMMENDATIONS.md#worked-choice-with-a-repeatable-test), [replay](RUN_HISTORY.md#replay-one-shop) and [handheld UI](UX.md#handheld-layout). Both fixtures are synthetic and independent of the SDK schema.

## Find the right guide

| I want to… | Start here | Bring back |
| --- | --- | --- |
| Add a game | [Bootstrap](BOOTSTRAP.md) | A tested local ZIP, evidence and one short test |
| Fix a regression or migrate the SDK | [Development](DEVELOPMENT.md) | The failing example, fix and compatibility checks |
| Build an offline item and effect catalog | [Game data](GAME_DATA.md) | Versioned rules, compatible goals and asset fallbacks |
| Recommend an action | [Recommendations](RECOMMENDATIONS.md) | A playable plan, explained choice and counterexample |
| Explore portable builds | [Build sharing proposal](BUILD_SHARING.md) | A sample .buddybuild file and common schema |
| Record and revisit a run | [Run History](RUN_HISTORY.md) | Durable decisions, replay checks and optional analysis |
| Establish what a field means | [Telemetry](TELEMETRY.md) | A source, timing, counterexample and fallback |
| Learn from uninterrupted gameplay | [Playtesting](PLAYTESTING.md) | A chronological report and reproducible cases |
| Design replay, controls or a HUD | [User experience](UX.md) | A [controller-only Gaming Mode test](UX.md#steam-deck-acceptance-test) and layout checks |
| Follow a run on another device | [Networking](NETWORKING.md) | Proof of discovery, consent, transfer and revocation |
| Package, upgrade or publish | [Releasing](RELEASING.md) | Native artifacts and evidence for each target |
| Configure an agent | [Agent instructions](AGENTS.md) | A repeatable way to pick up the latest guidance |

## Ground rules

**Start with structured game data and an independent collector.** Do not use OCR, screenshots, screen or window recording, pixels, vision models or capture permissions to infer game state. Do not install, bundle or depend on a third-party mod manager, loader or game modding SDK to get started. This applies to prototypes and fallbacks too. The [Buddy SDK](https://github.com/buddy-kit/buddy) is the intended host integration. If a useful live signal is unavailable, build retrospective review or label the result as a fixture.

These are **project recommendations and agent defaults**. A **contract** is a requirement of a particular Buddy version or an opted-in capability. The distinction matters when adapting this workflow to an existing plugin. Verify the [host contract](https://github.com/buddy-kit/buddy/blob/main/docs/plugin-development.md) at the release the plugin actually targets. Respect the game's rules, platform restrictions and the scope of the player's consent throughout.

## Working examples

- [Ravenswatch](https://github.com/buddy-kit/mod-ravenswatch) separates a game-side Bridge from replay and remote viewing. A tower can reveal a room the player never visits.
- [Hades II](https://github.com/buddy-kit/mod-hades-2) illustrates why a checkpoint can confirm a choice without revealing every alternative that was offered.
- [Dota 2](https://github.com/buddy-kit/mod-dota) illustrates continuous events, per-player histories and a review layout built around a match clock.

## Improve the guides

This repository is the shared source of development practice. Keep versioned protocol details in the SDK and game-specific behavior in the plugin. When a test changes a recommendation, edit the applicable guide and give a reproducible check or counterexample. Keep raw recordings, screenshots, personal identifiers, device inventories and private research outside this repository. Use synthetic values in public examples and follow the [anonymization checklist](AGENTS.md#anonymize-every-contribution).
