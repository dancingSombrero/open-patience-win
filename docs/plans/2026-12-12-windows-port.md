# Windows port — plan

Status: draft · 2026-12-12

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
  (`shared_preferences_windows`, a JSON file under `%APPDATA%`),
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
| 1.1 | **Save on window close.** `game_screen.dart` saves only on `AppLifecycleState.paused/detached`. On Windows, closing the window doesn't reliably send `paused`, and the process can exit before the async save finishes. Add an `AppLifecycleListener(onExitRequested: …)` that waits for `SaveRequested` to finish before returning `AppExitResponse.exit`. This fixes the root cause: there is no exit hook today. | Widget test: simulate an exit request and assert that the repository has the save before the exit is allowed. |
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

Options, in recommended order:

1. **Portable zip on GitHub Releases.** This is the contents of
   `build/windows/x64/runner/Release/`. It's the simplest option and matches
   the project's no-store ethos. Add a `windows` job to `release.yml` that
   attaches `open-patience-<version>-windows-x64.zip` and a SHA-256 file.
2. **MSIX** through the `msix` dev package. It installs and uninstalls
   cleanly and gives a Start-menu entry. The unsigned build triggers
   SmartScreen, so a code-signing certificate is needed for a smooth
   install (cost and process are an open question).
3. **winget manifest** that points at the release asset (optional, later).
4. Microsoft Store: out of scope for now.

The MSIX manifest must declare **no** `internetClient` capability, to keep
the no-network promise in the same way as the Android release manifest.

### Phase 6 — Docs and listing

- README: say "Android and Windows", add Windows install instructions, and
  keep the "no ads, no tracking, no network" line.
- `RELEASING.md`: add the Windows release steps.
- `CLAUDE.md` / `CONTRIBUTING.md`: describe the Windows CI lane and the
  icon-generation change.

## Risks and open questions

- **Exit-time save (1.1)** is the only real correctness risk. Everything else
  is polish.
- **Code signing** for MSIX or for avoiding SmartScreen warnings costs money.
  Decide whether a zip is enough for v1.
- **Reproducible builds:** F-Droid reproducibility doesn't apply to Windows.
  Decide whether the Windows build needs its own reproducibility guarantee.
- **ARM64 Windows:** Flutter supports it. Leave it out of v1 unless someone
  asks for it.
- Developers need a Windows machine or a Windows CI runner to build or debug.
  It can't be done from the Linux dev container.

## Out of scope

Game rules, persistence format, new variants, macOS/iOS.
