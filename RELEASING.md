# Verify and release a Buddy plugin

A tested local package, a deployment to a device and a public release are separate operations. Work only within the requested scope. For a first build, stop after the local package and handoff. The examples below target the [Buddy v0.4.0 release contract](https://github.com/buddy-kit/buddy/blob/v0.4.0/docs/Plugin-Releases.md). Check the plugin's actual workflow and SDK pin before using them.

## 1. Establish the release inputs

- [ ] Record the source commit, clean working state, dependency lock, target, toolchain, SDK commit and reusable workflow revision. Pin SDK source and workflow independently. Check sibling path capitalization on a case-sensitive filesystem.
- [ ] Keep the plugin ID stable. Align the plugin version, manifest, executable discovery response and intended release tag. The host and plugin can have different semantic versions. Buddy v0.4.0 uses plugin API 1. Check optional capabilities separately.
- [ ] Verify public name, author, homepage and description in `plugin.json`. Check true process names against native and Proton launches when using auto-start. Opening a plugin when a game launches is separate from starting its recorder.
- [ ] Review the license inventory for code, dependencies, fonts, icons, data, optional installers and website demos. Include required notices and license texts. Inspect embedded resources as well as filenames. Resolve unclear rights before distributing. Exclude local caches, game files, captures, paths, credentials and real player data.

## 2. Build the actual artifact

Run the [native packaging example](BOOTSTRAP.md#native-packaging-example) from the plugin root. Use a fresh output directory and test release features explicitly. The plugin's `scripts/build-plugin.py` accepts `--target` and an absolute `--stage`. Stage the executable and all required runtime files. The SDK generates the archive manifest and verifies discovery.

| Native target | Additional check |
| --- | --- |
| `x86_64-pc-windows-msvc` | Install as a standard user, launch without a terminal, test paths containing spaces and a moved Steam library |
| `x86_64-unknown-linux-gnu` | Check supported runtime libraries and executable bits, Desktop and Gaming Mode, secondary Steam libraries and Proton data where relevant |
| `aarch64-apple-darwin` | Verify architecture, bundle version, signature status, resource paths, icon padding and user data location |
| `x86_64-apple-darwin` | Verify the Intel payload and launch independently from the Apple Silicon build |

A viewer-only platform can ship a valid plugin. Document which targets have live collection. For a handheld, transfer the exact package from the build environment and test it without development tools. Record the [isolated recorder test](PLAYTESTING.md#test-the-packaged-recorder-without-a-game) and [controller-only Gaming Mode walkthrough](UX.md#steam-deck-acceptance-test) separately. Identify the first inaccessible action and distinguish viewer support from collection and HUD support.

- [ ] Inspect `buddy-plugin-<id>-<version>-<target>.zip`. Require a root `manifest.json`, matching target, safe relative entrypoint, no traversal or symlinks, and preserved executable permissions. Run `--buddy-plugin-info` on the extracted native binary. Check the JSON and successful exit without startup side effects.
- [ ] Exercise the actual hosted [UI](UX.md), including input, resize, texture updates and exit. Exercise supported recording, [sync](NETWORKING.md), replay and offline paths. Compare an old archive and one new run. Check warnings and test the packaged executable outside the developer checkout.
- [ ] Keep the ZIP for Plugin Manager even when adding a combined installer. With the optional installer hook, `scripts/build-installer.py --target TARGET --archive ZIP --out DIST` writes an additional target-specific .desktop, .exe or .dmg. Verify the ZIP digest is unchanged. Check the bundled package and installed version against the intended release.

## 3. Prove upgrade and recovery

- [ ] For an **Always available** Mac, [check signing continuity](https://github.com/buddy-kit/buddy/blob/v0.4.0/README.md#replacing-a-mac-app-bundle) before stopping Buddy. A valid ad hoc signature can still fail this check. On failure, leave the host running and test a compatible plugin-only upgrade.
- [ ] On a disposable profile, verify the installed executable, active plugin and network worker after upgrade. Keep the existing networking mode, library, identities and custom Steam artwork. Compare the installer’s bundled plugin with the verified catalog ZIP.

Use a disposable host profile and isolated game data. Check which roots honor `BUDDY_DATA_DIR` before launch. Isolate other registry, service, save and configuration paths separately. Never exercise destructive tests against a real library.

1. Test first launch with no game, then with supported data. Check startup without screen recording permission, missing optional artwork and a disconnected network. For a bundled host, test `--install-bundled` in isolation and reopen the same version.
2. Install the previous public version, create a synthetic run, a favorite and a test pairing. Update through Plugin Manager. Reopen the active version. Verify the loaded executable, replay continuity, consent, settings and unchanged state of other games.
3. Exercise an interrupted download, mismatched digest, incompatible API and unavailable service. Preserve the last working package. Switch back to a known version and check old data again. Verify a bundled installer respects a newer active version.
4. Where a game wrapper or service exists, confirm the next launch uses the chosen version, one writer and one visible overlay. Keep game launch usable if the optional component fails. Check that removing an install preserves player data unless explicitly requested.

## 4. Publish only when requested

- [ ] Follow repository review and release rules. Keep an empty Unreleased section above dated release notes. Summarize player impact, migration, compatibility, known gaps and recovery steps. Keep important save warnings prominent. Verify links and the rendered release notes.
- [ ] Confirm the reviewed commit and all required native results. Tag the verified commit with `v<VERSION>` per the workflow. Use an explicit prerelease for preview testing and check stable users stay on stable. A queued or skipped test is unverified.
- [ ] The standard release collects four native ZIPs and generates `plugin-release.json`. Check exact HTTPS release URLs, targets, entrypoints, SHA-256 values and any optional installer checksums against downloaded artifacts. Retry an incomplete draft only as supported. Publish a new version for corrections to a public release.
- [ ] Verify the repository appears in the site's `catalog-plugins.json` allowlist. Check the published release manifest, [machine index](https://buddy-kit.github.io/index.json), [catalog card](https://buddy-kit.github.io/catalog.html) and an actual Plugin Manager install or update in that order. A metadata edit on the default branch reaches the release-based catalog through the next published manifest and catalog refresh.
- [ ] Report the commit, tag, artifact links, tested paths, manual gaps and any recovery instructions. A successful native handshake alone cannot verify a renderer, service or physical controller.
