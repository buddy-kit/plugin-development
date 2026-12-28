# Instructions for Buddy plugin work

Read this file and the task-specific guides from the same commit on [main](https://github.com/buddy-kit/plugin-development). At the beginning of each new task, refresh that reference. If offline, use the most recent available copy and report its revision. Keep a single revision for the duration of a test. Refresh again before the next task. A guide update does not upgrade the SDK.

## Choose a starting point

1. Check the target repository's instructions, remotes, working changes, manifest and SDK pin. Find existing work before creating anything. A clean install or a missing checkout may still be an existing plugin.
2. Use [BOOTSTRAP.md](BOOTSTRAP.md) only for new games and unfinished first builds. Otherwise start with [DEVELOPMENT.md](DEVELOPMENT.md).
3. For field research, ingestion, scoring or migrations read [TELEMETRY.md](TELEMETRY.md). For an actual session add [PLAYTESTING.md](PLAYTESTING.md).
4. Read [UX.md](UX.md), [NETWORKING.md](NETWORKING.md) or [RELEASING.md](RELEASING.md) when touching the corresponding boundary. Use the actual pinned SDK and game code to resolve version differences.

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

## When editing this repository

Edit the guide that owns the decision. Cross-link it elsewhere. Distinguish SDK requirements from preferred practice and game examples. Check relative links, commands against their stated pin, and staged files including metadata for identifying details. Keep local skills as pointers so a merged edit reaches every reader.
