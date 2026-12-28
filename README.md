# Buddy plugin development

Build a game companion that can answer one useful question, record what happened and show the same moment again after the game closes.

**[Start a new plugin](BOOTSTRAP.md)** · **[Work on an existing game](DEVELOPMENT.md)** · **[Monitor a playtest](PLAYTESTING.md)**

## Give an agent a game title

> Add a Buddy plugin for Curse of the Dead Gods. Read https://github.com/buddy-kit/plugin-development/blob/main/AGENTS.md and follow BOOTSTRAP.md through a tested local package. Use a permitted structured source and tell me what still needs a live check.

Replace the title with the game you want. If a plugin already exists, resume it. A useful first result might be a single checkpoint comparison. Live recommendations require evidence available before the player acts.

## Find the right guide

| I want to… | Start here | Bring back |
| --- | --- | --- |
| Add a game | [Bootstrap](BOOTSTRAP.md) | A tested local ZIP, evidence and one short test |
| Fix a regression or migrate the SDK | [Development](DEVELOPMENT.md) | The failing example, fix and compatibility checks |
| Establish what a field means | [Telemetry](TELEMETRY.md) | A source, timing, counterexample and fallback |
| Learn from uninterrupted gameplay | [Playtesting](PLAYTESTING.md) | A chronological report and reproducible cases |
| Design replay, controls or a HUD | [User experience](UX.md) | A controller path and layout checks |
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

This repository is the shared source of development practice. Keep versioned protocol details in the SDK and game-specific behavior in the plugin. When a test changes a recommendation, edit the applicable guide and give a reproducible check or counterexample. Keep raw recordings, screenshots, personal identifiers, device inventories and private research outside this repository. Use synthetic values in public examples.
