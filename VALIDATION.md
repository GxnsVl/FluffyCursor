# Validation — Fluffy Cursor 1.2.0

Validated on Windows, 2026-10-02.

## Build and tests

- `gradlew.bat test buildPlugin`: successful against IntelliJ IDEA 2024.3.6, JVM target 21.
- Final regression run: **28 tests, zero failures**.
- Tests cover bounded spring convergence, refresh-rate timing equivalence, directional stretching, single forward/back landing recoil, reduced typing deformation, idle rendering, native-caret restoration, and settings serialization/migration.
- The analytic six-vertex motion polygon is compared with the previous generic convex hull in eight movement directions plus idle, at normal and quarter strength. Sampled geometry matches.

## Optimization

The per-frame geometry path no longer constructs point lists, sorts them, builds hull lists or allocates a transform/new path. It writes six vertices into a renderer-owned path. Glow stroke objects are cached. Animation timers already stop after settlement; repaint remains restricted to changed bounds.

No quantitative FPS/CPU benchmark was performed; these changes reduce identified allocations, not a claim of measured FPS improvement.

## Compatibility

- Declared platform builds: 243–262 (2024.3–2026.2).
- The artifact contains JVM JARs, with no bundled platform-specific binaries.
- JetBrains Plugin Verifier reports **Compatible** for this exact 1.1.1 artifact on IntelliJ IDEA 2026.2.3 (IU-262.10968.63), PyCharm 2026.2.3 (PY-262.10968.92), and Rider 2026.2.3.1 (RD-262.10968.170).
- These were the latest stable releases returned by JetBrains' product release API on 2026-10-02. The default `verifyPlugin` task pins these three targets for repeatable checks.
- Previous API verification also accepted the native-caret hiding API on IDEA 2024.3.6, IDEA 2026.1.4 and PyCharm 2026.1.4.
- The release has not been manually checked in a live IDE. Linux/Wayland and macOS runtime behavior remain untested.
- Stable internal plugin ID and settings storage preserve upgrade compatibility with Smooth Caret.

Artifact: `build/distributions/fluffy-cursor-1.1.1.zip`.

JetBrains 1.2.0 adds color-picker dialogs, readable animation/style names, section guidance, and a detailed open-source description. `test buildPlugin` passed with all 28 tests. Artifact: `build/distributions/fluffy-cursor-1.2.0.zip`. The API-verification results above refer to 1.1.1; 1.2.0 was built against the same 2024.3.6 SDK. The new Swing controls have not been manually checked in a live JetBrains IDE.

## VS Code edition — 1.0.0

Validated on Windows, 2026-10-02. The VSIX is a separate artifact from the JetBrains plugin.

- `npm test`: **12 tests, zero failures**. Coverage includes 60/200/240 Hz timing equivalence, single landing recoil, reduced typing stretch, settings validation, idempotent installation, byte-for-byte restoration, later customization preservation, conflict detection, corrupted backup rejection, and desktop workbench path discovery.
- Playwright checks in headless Edge passed on a Monaco-shaped DOM fixture: motion rendering, idle scheduling, typing settlement, scroll snapping, multicursor rendering, modern native EditContext focus, native-caret restoration on focus loss, and disposal. These are renderer integration checks, not a full Monaco/desktop visual test.
- Extension-host smoke test passed in **VS Code 1.140.0** using an isolated profile: extension activation, all three commands registered, configuration defaults, and opening a text document.
- `vsce package --no-dependencies` produced `vscode/fluffy-cursor-1.0.0.vsix`. It contains only the extension manifest, guide/license, and four small JavaScript files; no SDKs, test tools, or native dependencies are bundled.
- The full effect was not installed into the user's existing VS Code. That workbench already contains Neovide and Jelly Cursor scripts; the installer detects this conflict instead of stacking another cursor renderer.
- Manual visual behavior in desktop VS Code, actual monitor refresh rate, and Linux/macOS runtime behavior remain untested. Full effects depend on internal workbench markup, require a writable installation, and may trigger VS Code's integrity warning. Reinstallation after IDE updates may be necessary.

VS Code 1.0.1: multicarets and selection-count transitions now snap without stretch/recoil, preventing reused Monaco cursor nodes from generating crossing trails. Browser regression checks cover diverging positions and merging back to one caret.

## VS Code / Code OSS — 1.1.0 visual settings

- `npm test`: **14 tests, zero failures**, including explicit color validation and webview content-policy/disclosure checks.
- Playwright settings checks passed: preset selection, white color persistence, theme-toggle control disabling, save/apply message separation, error presentation, local motion preview, and a narrow 480 px layout without horizontal overflow. Desktop and narrow screenshots were inspected.
- Renderer browser regression checks passed, including multicaret count changes and native EditContext focus.
- A VS Code 1.140.0 extension-host test with an isolated profile passed: activation, commands/defaults, a document opened, and the new visual settings tab opened.
- Install/update now changes the renderer script URL revision to avoid loading a cached script with old settings. A repeated-install regression check confirms the URL changes while removal remains byte-for-byte reversible.
- `vsce package --no-dependencies` creates `vscode/fluffy-cursor-1.1.0.vsix`, including local settings assets and a settings screenshot. No runtime dependencies, native binaries, or remote preview assets are required.
- Code OSS on Linux and JetBrains visual controls have not been manually validated. Applying VS Code / Code OSS settings still requires workbench write access and a reload; the visual panel explicitly discloses that installation files are modified.

## Google Colab browser edition — 1.0.0

Validated on Windows, 2026-10-03.

- Current Colab DOM was inspected through the public introductory notebook. Activating a code cell created the expected Monaco editor, input textarea, viewport, and native cursor elements in the main document. No cell content was modified or executed.
- `node colab/build.js` generated a Manifest V3 package using the existing tested physics and adapted renderer. Its manifest is scoped to the Colab origin and requests only storage permission.
- `node colab/test.js` passed with the actual unpacked extension loaded in an isolated headless Edge profile. A local fixture intercepted a Colab-origin URL; checks covered automatic content-script injection, local settings, live white color changes, motion target alignment, ancestor notebook scrolling, cell switching, disable/enable restoration, and presets.
- The popup and editor-fixture screenshots were visually inspected. The browser extension has not been tested editing a live authenticated Colab notebook, on Firefox/mobile, or on Linux/macOS. Colab's internal DOM may change.
- Artifact: `fluffy-cursor-colab-1.0.0.zip`. No SDKs, browser executables, or development dependencies are included. The package changes page presentation locally and does not modify installation files or notebook content.

## Google Colab Firefox edition — 1.0.0

Validated on Windows, 2026-10-03.

- Mozilla web-ext loaded the actual package as a temporary add-on in an isolated installed Firefox profile.
- Firefox 155 (Playwright) passed Gecko renderer and popup integration checks: browser.* promise API contract, live white color updates, spring settlement, and native caret restoration on disable. Storage was simulated in this integration fixture; it is not a live Colab notebook test.
- Edge unpacked-extension regression tests passed after the shared API adapter change.
- Firefox manifest declares a stable add-on ID, desktop minimum 140, and no data collection. The XPI is unsigned and intended for temporary installation. Mozilla signing and store publication have not been performed.

## Universal JetBrains edition — 1.3.0

Validated on Windows, 2026-12-08. Latest stable releases were checked using the official JetBrains Products API. Version 1.3.0 extends the supported platform range to 2024.3–2026.3 (243–263) while retaining the 2024.3.6 compilation SDK and JVM 21 target.

- All **28 unit tests passed**: animation, geometry/rendering, native caret visibility, and settings.
- IntelliJ Plugin Verifier **1.411** reported **Compatible** for the exact release ZIP on all four targets:

| IDE | Version | Verified build | Result |
| --- | --- | --- | --- |
| IntelliJ IDEA | 2026.3.1 | IU-263.8311.190 | Compatible |
| PyCharm | 2026.3.1 | PY-263.8311.194 | Compatible |
| CLion | 2026.3.1 | CL-263.8311.200 | Compatible |
| Rider | 2026.3.1 | RD-263.8311.206 | Compatible |

- The successful verification command was `gradlew test buildPlugin verifyPlugin --offline --no-daemon`, after SDKs and dependencies were downloaded. The earlier online pass was interrupted while waiting on Marketplace dependencies. Offline verification completed all four checks without unresolved compatibility problems.
- Rider uses the supported multi-OS SDK archive (`useInstaller = false`). The downloaded archive identifies itself as build 263.8311.206; the Products API lists the installer as 263.8311.205 for the same 2026.3.1 release.
- ZIP contents were checked: version 1.3.0, upper bound 263.*, only com.intellij.modules.platform required, and no native binaries. The same 82,241-byte ZIP is used across products and operating systems.
- This is binary API verification, not a manual visual test. WebStorm, PhpStorm, GoLand, RubyMine, DataGrip, and RustRover share the declared platform dependency but were not individually verified. Linux/macOS visual behavior remains untested. Future platform branches after 263 are not declared compatible.
