# Instructions for Buddy plugin work

Read this file and the task-specific guides from the same commit on [main](https://github.com/buddy-kit/plugin-development). At the beginning of each new task, refresh that reference. If offline, use the most recent available copy and report its revision. Keep a single revision for the duration of a test. Refresh again before the next task. A guide update does not upgrade the SDK.

## Choose a starting point

1. Check the target repository's instructions, remotes, working changes, manifest and SDK pin. Find existing work before creating anything. A clean install or a missing checkout may still be an existing plugin.
2. A game title and this repository URL are enough. For a new game or unfinished first build, follow the [MVP milestones](BOOTSTRAP.md#mvp-milestones). A title-only request ends at a tested local Playable MVP for the first playtest. Defer custom editing and personal sync verification to the Complete MVP unless explicitly requested earlier. Use [Development](DEVELOPMENT.md) for existing plugins. A request to change these guides does not itself request a game plugin.
3. For a new roguelite, read [Game data](GAME_DATA.md), [Telemetry](TELEMETRY.md), [Recommendations](RECOMMENDATIONS.md), [Run History](RUN_HISTORY.md) and [UX](UX.md) as you implement those steps. Start with one playable kit. Deliver a controller-first desktop flow with a short default view and deeper analysis on demand.
4. Use [Playtesting](PLAYTESTING.md) for package simulations and supervised sessions, [Networking](NETWORKING.md) for shared devices and [Releasing](RELEASING.md) for packaging and distribution. Test [SteamOS Gaming Mode](UX.md#steam-deck-acceptance-test) separately from desktop and headless checks.
5. Apply only relevant capabilities to other genres and established integrations. Check the actual SDK pin. These workflow defaults do not extend the SDK contract.

## Collector policy for agents

- **Do not implement screen-based telemetry.** No OCR, screenshots, window or desktop capture, video, pixel sampling, visual recognition or recording permissions. No experimental mode, diagnostic loop or optional fallback that reads gameplay from images.
- **Do not introduce a third-party mod manager, loader or game modding SDK.** Do not install one to investigate, make it a prerequisite, automate it or add it as a fallback. Existing projects can be useful references for terminology and test cases. Never assume permission to copy code or assets. Preserve existing behavior during maintenance unless a migration is in scope.
- Use the Buddy SDK for host integration. Prefer authorized structured exports, built-in game feeds, local events and read-only checkpoints. Do not bypass protections, automate play or expose hidden state. An unsupported field stays unknown. Continue independent work with fixtures when necessary.
- These are strong engineering defaults for this workflow. They do not describe what the Buddy executable enforces. Do not silently relax them when blocked.

## Work safely

- Keep builds, profiles, test identities and output separate from active sessions. Do not reset a shared service, overwrite saves, revoke a real pairing or switch another game's active version for convenience.
- Keep sensitive evidence local. A screenshot supplied for manual QA is outside the collector. Never turn it into parser input. Use small synthetic fixtures in public changes.
- Follow the user's scope for commits, review, merging, installation and publication. A successful build grants no additional deployment authority.
- Report the first failing stage and the strongest evidence for each claim. Distinguish a fixture, an archive replay, a real host session and live gameplay. Leave one precise next test if needed.

## Anonymize every contribution

- Use roles such as **local machine**, **remote viewer**, **handheld** and **second player** throughout the guides, examples, reports and review text. Keep public product names and platform targets where they explain compatibility.
- Write synthetic examples from scratch. Use relative times and invented IDs, counts and values. Remove personal names, account handles, machine names, internal domains, network addresses, device IDs, private links, absolute personal paths, pairing data and unique session details. A consistent pseudonym or a renamed real recording can still identify a player.
- Review the entire staged diff, filenames, URLs, embedded metadata, commit messages and attribution before sharing. Keep original evidence private. Describe what was verified locally or remotely and what remains unknown without identifying the setup.

## When editing this repository

Edit the guide that owns the decision. Cross-link it elsewhere. Distinguish SDK requirements from preferred practice and game examples. Check relative links, commands against their stated pin, and staged files including metadata for identifying details. Keep local skills as pointers so a merged edit reaches every reader.
