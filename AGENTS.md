# How To Build Watch Face Painter

HarmonyOS smart watch codelab that paints an analog watch face with ArkGraphics2D drawing primitives: a `Canvas` backed by `DrawingRenderingContext` is redrawn every second with a radial-gradient or flat dial, a `RoundRect` bezel, tick marks, hour/minute/second hands built from `drawing.Path`, and a curved second-hand tail made with `arcTo`. Tapping the face cycles through three themes (Aurora, Ember, Mono), each pairing a palette with a hand style (cap and join) and a tick style. Part of the [Explore-In-HMOS sample catalog](https://github.com/Explore-In-HMOS/hmos-index).

## Project

| | |
|---|---|
| Platform | Smart wearable (HarmonyOS watch), `deviceTypes: ["wearable"]` |
| Language | ArkTS with ArkUI, Stage model, single page |
| SDK | HarmonyOS 6.0.0(20), target and compatible (`build-profile.json5`) |
| Kits | ArkGraphics 2D (`drawing`: `Brush`, `Pen`, `Path`, `RoundRect`, `ShaderEffect`), ArkUI (`CircleShape`), `@ohos.display` for the screen size |
| Permissions | None |
| Third-party packages | None |
| Tested on | Huawei Watch 5, DevEco Studio wearable simulator |

## Layout

| Path | Role |
|---|---|
| `entry/src/main/ets/pages/Index.ets` | Single page hosting `WatchFaceCanvas` full screen |
| `entry/src/main/ets/components/WatchFaceCanvas.ets` | `Canvas` + `DrawingRenderingContext`, 1 s `setInterval` refresh, tap to switch theme, circular clip |
| `entry/src/main/ets/services/WatchFacePainter.ets` | All drawing: background, dial, bezel, ticks, hands, second tail, center pin |
| `entry/src/main/ets/services/WatchTimeService.ets` | Converts a timestamp into hand angles (12 o'clock = -90 degrees) |
| `entry/src/main/ets/constants/WatchFaceConstants.ets` | `DIAL_PALETTES`, `HAND_STYLES`, `TICK_STYLES` (colors as `0xAARRGGBB`) |
| `entry/src/main/ets/model/WatchFaceModel.ets` | `DialPalette`, `HandStyle`, `TickStyle`, `WatchFaceTime` interfaces |

## How the drawing works

- The canvas size is the shorter side of the default display (`display.getDefaultDisplaySync()`), falling back to `renderingContext.size.width`; painting is skipped while the size is 0.
- Each tick repaints the whole face into `renderingContext.canvas`, then calls `invalidate()`.
- The theme index selects the same position in all three constant arrays, so `DIAL_PALETTES`, `HAND_STYLES` and `TICK_STYLES` must keep the same length (3 today).
- The timer is cleared in `aboutToDisappear`; keep that when adding animations.

## Build and run

1. Open the repository root in DevEco Studio 6.0 or later (SDK 6.0.0(20)).
2. Signing: `signingConfigs` in `build-profile.json5` is empty on purpose. Use File > Project Structure > Signing Configs > Automatically generate signature, or a manual profile with the watch UDID.
3. Build: Build > Build Hap(s), or `hvigorw assembleHap --mode module -p product=default` with the DevEco command line tools.
4. Run on a watch or the wearable emulator. Device setup: [Run on a Smart Wearable](https://github.com/Explore-In-HMOS/hmos-index/blob/main/docs/GETTING_STARTED.md#5-run-on-a-smart-wearable).

## Conventions

- Write "HarmonyOS", never "HarmonyOS NEXT" or "Harmony OS", in code, strings and docs.
- The first line of `README.md` is the catalog index note; keep it first. README titles use "How To ..." with every word capitalized.
- Never commit signing material (`*.p12`, `*.cer`, `*.p7b`).
- License: MIT, `Copyright (c) <year> Explore-In-HMOS`.
