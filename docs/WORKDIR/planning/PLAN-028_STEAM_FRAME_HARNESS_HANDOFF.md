# PLAN-028: Steam Frame port, harness handoff

**Prepared:** 2026-11-30 for a receiving harness that continues the Steam Frame
port. No device was connected and nothing was built, installed or published
while preparing this document. The device facts below come from the owner's
2026-11-01 session (see `docs/DEV_BLOG/2026-11-DIARY.md`).

**Re-checked 2026-12-09:** no changes since 2026-11-30.
- No new commits on `main` or this branch.
- No signed APK, release or pull request.
- The Frame reset state described below is presumably unchanged.

## Desired outcome and exact starting point

Generals: Zero Hour XR runs on Valve's Steam Frame from the **same APK** as on
Meta Quest 3. On the Frame it runs through Lepton (the Frame's Android layer)
and SteamVR's Android OpenXR runtime. Quest behavior stays unchanged. Frame
work reaches `main` through reviewed pull requests, so both platforms share
fixes.

- Repository: `Cesarus85/Generals-Zero-Hour-XR` (private).
- Branch: `claude/steam-frame-probe`, pushed. It contains the commits below on
  top of `main` `50845bb` (published 1.2.36). `main` has not moved since.
  - `01579df` OpenXR 1.0 fallback and probe logs
  - `b7e782b` Frame run with runtime-composited passthrough
  - `d491bea` Lepton navigation-bar inset fix, alpha notes
  - the commit that adds this handoff document
- Work only in the dedicated Steam Frame worktree, which is checked out on this
  branch. The owner gives you its path. A separate Quest harness works in the
  main clone of the repository: **never switch branches, build or commit
  there.**
- No pull request exists for this branch yet. No 1.2.37 release is published;
  GitHub Latest is still `v1.2.36-xr-preview`.

## Read order

1. `AGENTS.md` (repository rules, code annotation format, commit format).
2. This file.
3. `docs/DEV_BLOG/2026-11-DIARY.md` and `docs/DEV_BLOG/2026-10-DIARY.md`:
   the Frame bring-up record.
4. `docs/WORKDIR/audit/RELEASE_NOTES_XR_1.2.37_FRAME_ALPHA.md`: the prepared,
   unpublished alpha notes, including the known limitations.
5. `docs/WORKDIR/planning/XR_CURRENT_STATUS.md`: Quest roadmap and baseline.
   It does not mention the Frame yet (last updated 2026-09-26).
6. `docs/WORKDIR/audit/RELEASE_PREPARATION_XR.md`: release and signing flow.
7. `docs/WORKDIR/planning/PLAN-026_QUEST_ZOOM_PERFORMANCE.md` (profile, change
   record and the `gx_shroud_twopass.txt` rollback for fog and trees) and
   `PLAN-027_QUEST_LAN_VOICE_CHAT.md` (voice chat).
8. The actual diff: `git diff 50845bb..HEAD`. Code beats documents.

## Owner rules for this port

- **Quest must not regress.** Meta-specific extensions (FB/META passthrough,
  keyboard, scene, render model) stay optional behind runtime checks. Steam
  Frame code stays isolated and leaves the Quest paths unchanged.
- **No platform changes to gameplay or simulation code.** Differences belong in
  the XR and platform layer (`GeneralsMD/Code/Main/Xr*`, the Android shell,
  `d3d8gles`). LAN depends on bit-identical simulation: keep
  `SAGE_USE_DETERMINISTIC_MATH` and `GX_XR_LAN_PREVIEW` on in `android-vulkan`.
  Quest <-> PC/Steam is still incompatible (PLAN-025B); do not claim otherwise.
- Shared features and fixes go to `main` via pull request from a feature
  branch. Do not push to `main` directly.
- Before any merge, run the Quest tests: `scripts/qa/xr-workspace-test.sh`,
  `xr-panel-text-test.sh`, `xr-ground-observer-test.sh`,
  `xr-shadow-scope-test.sh`, `lan-snapshot-test.sh`, `lan-crc-*-test.sh`, the
  menu and routing tests, and `xr-loading-presenter-test.sh` (it covers the
  Frame blend-mode helper). The `android-vulkan` build must still pass.
- **Signing is done only by the owner**, with the command in
  RELEASE_PREPARATION_XR.md. Never read, print or export keystores,
  passwords or Keychain entries. Never publish a release unless the owner asks.
- Keep `docs/DEV_BLOG/YYYY-MM-DIARY.md` and the status documents current with
  every relevant change. Docs, comments and commits are English only; the game
  UI stays German and English.

## Verified on a real Steam Frame (owner session, 2026-11-01)

| Area | Result |
|---|---|
| Platform | Lepton is LineageOS 18.1 / Android 11 (API 30) with Mesa: Freedreno GLES 3.1 and Turnip Vulkan |
| OpenXR runtime | SteamVR (`vrclient.so`) via `/vendor/etc/openxr/1/active_runtime.json`; the static Khronos loader finds it unchanged |
| API version | The runtime rejects OpenXR 1.1; the 1.0 fallback works |
| Extensions (49) | Present: `XR_KHR_opengl_es_enable`, `XR_KHR_android_create_instance`, `XR_FB_display_refresh_rate`, `XR_FB_foveation*`, `XR_VALVE_frame_controller_interaction`, `XR_EXT_hand_tracking`. Missing: `XR_FB_passthrough`, `XR_META_virtual_keyboard`, FB scene extensions |
| Rendering | The GLES renderer works unchanged; multiview is used. Recommended view 1728x1728 |
| Passthrough | ALPHA_BLEND is offered. Frames end with ALPHA_BLEND when FB passthrough is missing; Ground View stays OPAQUE |
| Input | Both hands bind `/interaction_profiles/oculus/touch_controller`; selection and orders work |
| Performance | Engine boot about 2 s; about 70-72 fps in a match on High (1920x1920 per eye), against about 46 fps at Balanced on Quest 3 |
| Game-data setup | The assistant and folder picker run as Lepton windows; the picker buttons needed the `InsetUtil` fix (`d491bea`) |

## What the branch changes

| Commit | Files | Change | Quest impact |
|---|---|---|---|
| `01579df` | `XrHello.cpp` | Retry `xrCreateInstance` with 1.0 on `XR_ERROR_API_VERSION_UNSUPPORTED`; log extensions, blend modes and bound interaction profiles | None (Quest accepts 1.1) |
| `b7e782b` | `XrHello.cpp`, `AndroidManifest.xml` | `xrFrameBlendMode`: ALPHA_BLEND only without FB passthrough and outside Ground View; `org.khronos.openxr.intent.category.IMMERSIVE_HMD` category | Should be none; **not re-tested on Quest** |
| `d491bea` | `InsetUtil.java`, loading-presenter test | Rebuild the bottom inset for multi-window activities when a navigation bar overlays the display and the framework reported none | Gated; **not re-tested on Quest** |

## Release state

- `RELEASE_NOTES_XR_1.2.37_FRAME_ALPHA.md` is prepared; `SHA256_PENDING` still
  needs the final hash. The plan was a GitHub **pre-release**, with Quest
  1.2.36 staying Latest.
- An **unsigned** release APK `1.2.37-frame-alpha.1` (versionCode 10237) and a
  matching debug APK exist only as local Gradle outputs in the worktree. They
  are not signed, not published and not recorded in RELEASE_PREPARATION_XR.md.
  The owner signs them. Rebuild before release if anything changes.
- The older local debug APK `build/apk/Generals-Zero-Hour-XR.apk` is
  `1.2.36-frame-probe.3` and predates the `InsetUtil` fix.
- **The `InsetUtil` picker fix is not verified on the device.** The alpha
  notes already list it as fixed. Verify it before publishing, or reword the
  notes.
- **The owner's Frame is in a reset state.** During the first-run test:
  - the app data was cleared;
  - the `MANAGE_EXTERNAL_STORAGE` appop was reset to `default`;
  - `/sdcard/.generalszh_gamepath.txt` was renamed to `.bak`.

  The Frame went to standby before anything was restored. The backup (marker
  files, setup prefs, language, XR layout) is in the worktree's untracked
  `logs/frame-backup/`.

## Local companion note

A second, untracked handoff note `HANDOFF_STEAM_FRAME_ALPHA.md` (same
directory) was written by the previous session on 2026-11-30. It contains
machine-specific operational detail that must not be committed:
- the owner's signing command;
- the exact verify-and-restore procedure for the Frame (debug APK, `run-as`);
- the pre-release publication steps;
- remaining Quest housekeeping.

Read it after this file. Do not commit it.

## Host test status (re-checked 2026-11-30)

`xr-loading-presenter-test.sh` passes (176 checks). The 2026-11-01 logs in the
worktree's `logs/` show passes for workspace (820), shadow scope (449), ground
observer (75), scene, LAN snapshot, CRC detector and trace, and the bridge
tests. These logs are environmental, not code, failures:
- the `*-device-test` and stereo/uniform/world-copy scripts need `CXX` set to the
  NDK compiler;
- `game-data-validator-test` needs real game data;
- the branding test hit a zip I/O error.

Re-run the full list before opening the PR rather than trusting these logs.

## Build and device workflow

- The worktree has its own `build/android-vulkan`. Required environment:
  `ANDROID_NDK_HOME` (NDK 27.0.12077973 in the Android SDK), `VCPKG_ROOT`,
  `ANDROID_HOME`, `JAVA_HOME` (OpenJDK 17). Set `GX_GRADLE_CMD` to a Gradle 8.x
  binary, because `android/` has no wrapper.
- Build: `./scripts/build/android/build-android-zh.sh`, then
  `GX_FLAVORS=xr GX_ANDROID_VERSION_NAME=<name> ./scripts/build/android/package-android-zh.sh`
  (debug). `--release` needs the owner's signing environment; do not run it
  yourself.
- Frame: Developer Mode, start **Lepton Development**, then
  `adb connect frame:5555`. Owner's data-push setup over USB:
  `adb forward tcp:5556 tcp:5555`. Game data goes to
  `/sdcard/Download/Command & Conquer Generals - Zero Hour` (base Generals in a
  subfolder). If file access fails:
  `adb shell appops set com.generalsx.zerohour.xr MANAGE_EXTERNAL_STORAGE allow`.
- Logs: `adb logcat -s gx-xr` and
  `/sdcard/Android/data/com.generalsx.zerohour.xr/files/generals-xr-stderr.log`.
- A debug-signed APK cannot update-install over the owner's release-signed
  Quest install. Ask the owner before uninstalling anything on a headset.

## Open items, in suggested order

1. **Quest non-regression and PR.** Run the Quest test list and the
   `android-vulkan` build. Ask the owner for a short Quest 3 smoke test of a
   branch APK: passthrough layer, Ground View, Meta keyboard, the folder
   picker, and a LAN lobby. Then open a PR to `main`. Do not merge without the
   owner's OK.
2. **Frame alpha release:** see the first assignment below.
3. **Text entry without the Meta keyboard.** Direct Connect IP, player names and
   chat cannot be typed on the Frame. An in-app XR keyboard is needed, used only
   when `XR_META_virtual_keyboard` is missing. The old custom controller
   keyboard is in git history at `36571c3` (`xrTextKeyboardLayout`,
   `XrGameBoot_DirectConnectText*`). Agree the design with the owner first.
4. **Refresh rate and foveation.** `XR_FB_display_refresh_rate` and
   `XR_FB_foveation*` exist on the Frame. Valve documents only the Vulkan
   foveation variant, so check whether GLES foveation is effective. Relate this
   to PR #28 / P26-3 instead of duplicating it.
5. **LAN and voice.** Test Frame vs Quest and Frame vs Frame with the same
   build: lobby discovery through Lepton's network, CRC agreement, and voice
   on UDP 8094.
6. **Optional:** a suggested binding for
   `/interaction_profiles/valve/frame_controller_valve` next to Touch; Frame
   performance profiling.
7. **Docs:** add a Steam Frame section and roadmap entry to
   XR_CURRENT_STATUS.md.

## First assignment to the receiving harness

Finish the alpha that the owner already agreed to (details in the local
companion note):

1. The owner signs the release APK.
2. Verify the signature, version, non-debuggable manifest and absence of
   retail data.
3. With the owner's Frame awake and Lepton Development running, use the debug
   APK to verify the picker fix and restore the owner's Frame setup from
   `logs/frame-backup/`.
4. Install the signed APK and smoke-test it.
5. Fill in the hash and record the release state in the docs.
6. Publish the GitHub **pre-release** only when the owner confirms. 1.2.36
   stays Latest.

Then take item 1 of the open items: Quest non-regression and a draft PR to
`main`. Report back before starting any new feature.
