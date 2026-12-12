# Windows port — plan

Status: draft · 2026-12-12 · revised with owner decisions (see "Decisions")

## Goal

Ship Open Patience as a native Windows desktop app (x64, Windows 10+) built
from the same codebase as the Android app. Keep the same promises: no ads,
no tracking, no network access, everything bundled offline.

## Where we start

- Platforms in the repo today: `android/`, `linux/` (used locally to record
  the README video), `web/`. There's no `windows/` folder yet.
- `lib/core` and `lib/persistence` are pure Dart, so the game logic needs no
  changes.
- All runtime plugins already have Windows support: `shared_preferences`
  (`shared_preferences_windows` 2.4.1 writes
  `%APPDATA%\<CompanyName>\<ProductName>\shared_preferences.json`, the
  Roaming app-data folder. We keep that location, so the storage code doesn't
  change),
  `audioplayers` (`audioplayers_windows`, Media Foundation) and
  `path_provider_windows`. All three are already in `pubspec.lock`.
- Several things assume Android: `--flavor production`/`Testing` (Gradle
  product flavors), `flutter_launcher_icons`/`flutter_native_splash` config
  (Android/iOS only), the CI integration lane (Android emulator), and the
  F-Droid release plumbing.

## Phases

Every code change follows the repo's RED → GREEN → REFACTOR rule. Each item
lists the test that drives it.

### Phase 0 — Scaffold (no app-code changes)

1. Run `flutter create --platforms=windows --org <existing org> .` and
   commit `windows/`. Set the runner's window title to "Open Patience" and
   fill in `Runner.rc` (company, product, version from `pubspec.yaml`).
2. Make `flutter build windows --release` succeed on a Windows machine or
   CI runner. Flutter can't cross-compile Windows builds from Linux, so this
   needs `windows-latest`.
3. Manual smoke test: launch, deal Klondike and FreeCell, play a sound, quit
   and relaunch, then check that records persist.

### Phase 1 — Desktop correctness

| # | Change | Driving test |
|---|---|---|
| 1.1 | **Offer to save on close.** On Windows the app never reaches `AppLifecycleState.paused`: minimizing gives `hidden`, and closing the window ends the process. So the existing save in `game_screen.dart` never runs on Windows. Fix: an `AppLifecycleListener(onExitRequested: …)` in the game screen. If a deal is in progress, it shows a themed dialog: **Save & quit / Quit without saving / Cancel**. "Save" dispatches `SaveRequested`, waits for it to finish, then returns `AppExitResponse.exit`. "Quit" exits right away. "Cancel" returns `AppExitResponse.cancel`. Nothing changes when no game is in progress (exit immediately) or on Android, which still saves silently on pause. Wins and stats are already saved when they happen, so they don't depend on this dialog. | Widget tests: an exit request during a game shows the dialog. Each button produces the right `AppExitResponse` and a save is either written or not. An exit request on the menu exits with no dialog. |
| 1.2 | **System UI mode.** `SystemChrome.setEnabledSystemUIMode(immersiveSticky)` does nothing on desktop. Leave it, but document that, and make sure no layout depends on it. | Existing widget tests, run with `debugDefaultTargetPlatformOverride = TargetPlatform.windows`. |
| 1.3 | **Minimum window size and resizing.** Set a minimum client size in `windows/runner/main.cpp`, for example 800×600, so `BoardGeometry` never gets a degenerate area. Make free resizing safe: live relayout with no stale drag state. | Unit test in `board_geometry`: the minimum size gives a valid layout. Widget test: resizing in the middle of a game keeps the state. |
| 1.4 | **Mouse input.** Check that drag, tap and double-tap work with a mouse. These are Flutter gesture recognizers, so they should work as they are. Add hover cursors (`SystemMouseCursors.click` / `grab`) on movable cards. | Widget tests that repeat the existing drag/tap/double-tap flows with `PointerDeviceKind.mouse`. |
| 1.5 | **Keyboard shortcuts (nice to have).** Ctrl+Z (undo), Ctrl+Y / Ctrl+Shift+Z (redo), F2 (new deal), Esc (menu). Use `Shortcuts`/`Actions` that dispatch the existing `GameEvent`s, so there is no logic in widgets. | Widget test: each key event dispatches the right bloc event. |
| 1.6 | **Layout on wide screens.** Landscape is already handled (`board.dart`, `main_menu_screen.dart`). Check that the layout works on 16:9 and ultrawide windows and with Windows display scaling at 100%, 150% and 200%. | Widget tests at a few `MediaQuery` sizes and device-pixel ratios. |

### Phase 2 — Branding assets (through `tools/`, never by hand)

- **App icon.** Extend `tools/logo/build_logo.py` to also write
  `windows/runner/resources/app_icon.ico` (16/24/32/48/64/256 px). Or turn on
  `flutter_launcher_icons`' `windows:` block (`generate: true`,
  `image_path`) and regenerate. Either way the script stays the single
  source of truth (CLAUDE.md rule 5). Update `tools/CLAUDE.md`.
- **Splash screen.** `flutter_native_splash` doesn't support Windows. The
  Windows runner shows the window only once the first frame is drawn, so a
  separate splash isn't needed. If we want one later, it should be a Flutter
  splash widget, not a native one.

### Phase 3 — Build flavors and versioning

- Gradle product flavors don't exist on Windows, and Flutter's `--flavor`
  isn't supported for Windows builds. Use `--dart-define=CHANNEL=production`
  or `CHANNEL=testing` for anything the app needs to know at runtime (for
  example the "(Testing)" label), and keep the Windows build flavor-free.
  Update the "Run the app locally" note in CLAUDE.md to work per platform.
- Version: take `FLUTTER_BUILD_NAME`/`NUMBER` from `pubspec.yaml`. The
  generated runner already does this.

### Phase 4 — CI

Add a `windows` job to `.github/workflows/ci.yml` on `windows-latest`. Run it
on main and PRs only, like the emulator lane:

1. `flutter pub get`
2. `flutter build windows --release`
3. `flutter test integration_test -d windows`. This is the golden-path suite,
   on real Win32 rendering and input. Desktop doesn't need an emulator, so
   this lane is cheaper than the Android one.

The per-push Linux job (analyze, boundary grep, format, `flutter test`) stays
as it is. Core and widget tests are platform-neutral.

### Phase 5 — Packaging and distribution

**Decision: a portable zip on GitHub Releases, nothing more.** The app is
mainly for personal use. Anyone else who wants it can download the same zip.

- Add a `windows` job to `release.yml` that builds on `windows-latest` and
  attaches `open-patience-<version>-windows-x64.zip`, which contains
  `build/windows/x64/runner/Release/`, plus a `.sha256` checksum file.
- Unsigned: on first launch Windows SmartScreen shows "Windows protected
  your PC". Click **More info → Run anyway**. Mention this in the README.
- No installer, MSIX, code signing, winget or Store.
- Uninstall means deleting the folder. Saves stay in
  `%APPDATA%\<CompanyName>\<ProductName>\` until that folder is deleted
  by hand. Mention this in the README too.

### Phase 6 — Docs and listing

- README: say "Android and Windows", add Windows install instructions, and
  keep the "no ads, no tracking, no network" line.
- `RELEASING.md`: add the Windows release steps.
- `CLAUDE.md` / `CONTRIBUTING.md`: describe the Windows CI lane and the
  icon-generation change.

## Decisions

- **Exit-time save:** a prompt, not a silent save that holds up closing
  (Phase 1.1).
- **Save location:** keep `shared_preferences`' default Roaming `%APPDATA%`.
- **Distribution:** an unsigned portable zip only (Phase 5).
- **Architecture:** x64 only. ARM64 is left out until someone asks for it.
- **Reproducible builds:** not needed for Windows. F-Droid's
  reproducible-build check only covers the Android APK. The Windows zip is
  built by CI from a release tag and published with a SHA-256 checksum,
  which is enough for personal use.

## Risks and open questions

- Developers need a Windows machine or a Windows CI runner to build or debug.
  It can't be done from the Linux dev container. A Claude Code session
  connected to the owner's Windows machine through Remote Control can run
  the Windows build and tests there.

## Out of scope

Game rules, persistence format and location, new variants, macOS/iOS,
ARM64, installers/MSIX/code signing.
