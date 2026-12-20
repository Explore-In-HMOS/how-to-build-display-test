# How to Build Display Test

HarmonyOS smart watch codelab for the UiTest display, window and input APIs (`ResizeDirection`, `MouseButton`, `MatchPattern`, `DisplayRotation`). The app is one round-face "Playground" page built with `ArcList`: a resize target card, a rail of four buttons with overlapping labels ("Submit", "Submit Form", "submit-2", "RESUBMIT"), a mouse zone that reports the last button and action, a live rotation readout from `display`, and a log of the last six actions. The real work is the `ohosTest` suite, which drives those cards with `@kit.TestKit` and asserts the documented wearable behavior: window resize is rejected and display rotation is a no-op. Part of the [Explore-In-HMOS sample catalog](https://github.com/Explore-In-HMOS/hmos-index).

## Project

| | |
|---|---|
| Platform | Smart wearable (HarmonyOS watch), `deviceTypes: ["wearable"]` |
| Language | ArkTS with ArkUI, Stage model, one `@Entry` page (`PlaygroundPage`) |
| SDK | HarmonyOS 6.0.1(21), target and compatible (`build-profile.json5`) |
| Kits | App: ArkUI (`ArcList`, `ArcListItem`, `display`, `LengthMetrics`), Ability Kit, Core File Kit (backup template). Tests: Test Kit (`Driver`, `UiWindow`, `ON`, `MatchPattern`, `MouseButton`, `ResizeDirection`, `DisplayRotation`), Basic Services Kit, `@ohos/hypium` |
| Permissions | None |
| Third-party packages | None declared in `oh-package.json5` |
| Tested on | Huawei Watch 5 (README) |

## Layout

| Path | Role |
|---|---|
| `entry/src/main/ets/pages/Index.ets` | `PlaygroundPage`: cards, `onMouse` handler, `display.on('change')` listener, action log |
| `entry/src/main/ets/model/PlaygroundModels.ets` | `MATCH_TARGET_ITEMS`, `MOUSE_ZONE_ID`, `PlaygroundLogEntry`, `MAX_LOG_ENTRIES = 6` |
| `entry/src/ohosTest/ets/test/List.test.ets` | Registers all suites |
| `entry/src/ohosTest/ets/test/ResizeDirectionTest.test.ets` | `UiWindow.resize()` for all 8 directions, expects error `17000005` |
| `entry/src/ohosTest/ets/test/MouseButtonTest.test.ets` | Left and right click, middle double-click, left long-click with Ctrl on the mouse zone |
| `entry/src/ohosTest/ets/test/MatchPatternTest.test.ets` | `ON.text(label, pattern)` for all six `MatchPattern` values against the rail |
| `entry/src/ohosTest/ets/test/DisplayRotationTest.test.ets` | `setDisplayRotation` / `setDisplayRotationEnabled` leave the baseline rotation unchanged |

## How the tests find the UI

- Tests locate components by id: `mouse-zone` (`MOUSE_ZONE_ID`), `mouse-zone-status`, `last-match-label`, `rotation-status-label`, `resize-probe` and the `match-*` ids from `MATCH_TARGET_ITEMS`. Renaming an id or a rail label breaks the suites; change both sides together.
- The rail labels are chosen so each `MatchPattern` resolves a different button or none (`REG_EXP` is case-sensitive, `REG_EXP_ICASE` is not).
- The resize and rotation suites assert the wearable outcome; on a phone, tablet or PC they would fail by design.
- The app has no resize or rotation trigger of its own; only the test `Driver` calls those APIs.
- The suites do not launch the app; open the Playground page on the device before running them.

## Build and run

1. Open the repository root in DevEco Studio 6.0.1 or later (hvigor `modelVersion` 6.0.1).
2. Signing: `signingConfigs` in `build-profile.json5` is empty on purpose. Use File > Project Structure > Signing Configs > Automatically generate signature, or a manual profile with the watch UDID.
3. Build: Build > Build Hap(s), or `hvigorw assembleHap --mode module -p product=default`.
4. Run on a watch or the emulator. Device setup: [Run on a Smart Wearable](https://github.com/Explore-In-HMOS/hmos-index/blob/main/docs/GETTING_STARTED.md#5-run-on-a-smart-wearable).
5. Run the instrumentation tests from `entry/src/ohosTest` in DevEco Studio (right-click `List.test.ets` > Run) with the app in the foreground.

## Conventions

- Write "HarmonyOS", never "HarmonyOS NEXT" or "Harmony OS", in code, strings and docs.
- The first line of `README.md` is the catalog index note; keep it first. README titles use "How To ..." with every word capitalized.
- Never commit signing material (`*.p12`, `*.cer`, `*.p7b`).
- License: MIT, `Copyright (c) 2026 Explore-In-HMOS`.
