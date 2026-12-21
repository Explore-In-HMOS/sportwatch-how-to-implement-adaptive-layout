# How To Implement Adaptive Layout

SportWatch codelab that adapts one page to round and rectangular screens with CSS media queries only. The page is a water counter (goal: 8 glasses) with add and reset buttons. Round screens show an arc progress ring and stacked content; rectangular screens show a linear bar and side-by-side content. A swipe to the right closes the app. Part of the [Explore-In-HMOS sample catalog](https://github.com/Explore-In-HMOS/hmos-index).

## Project

| | |
|---|---|
| Platform | SportWatch, `deviceType: ["liteWearable"]` in `entry/src/main/config.json` |
| Language | JavaScript with HML and CSS (lite JS framework, FA model). Not ArkTS: there is no `.ets` code and no `module.json5` |
| SDK | HarmonyOS 6.1.1(24) target, 4.0.0(10) compatible (`build-profile.json5`) |
| System modules | `@system.app` (`app.terminate`) |
| Permissions | None |
| Tested on | SportWatch devices listed in the README: Huawei Watch GT 4/5/6, GT 4/5 Pro, Watch Fit 3/4, Watch D2, Watch Ultimate |

## Layout

| Path | Role |
|---|---|
| `entry/src/main/js/MainAbility/pages/index/index.css` | The subject of the codelab: base rules and three `@media` tiers |
| `entry/src/main/js/MainAbility/pages/index/index.hml` | One layout tree for all screens |
| `entry/src/main/js/MainAbility/pages/index/index.js` | Counter logic; no screen shape logic |
| `entry/src/main/js/MainAbility/i18n/` | `en-US.json` and `zh-CN.json`, read with `this.$t("strings.<key>")` |
| `entry/src/main/config.json` | App and module config: bundle name, device type, page list |

## How the layout adapts

| Tier | Condition | Screens |
|---|---|---|
| 1 | Base rules | Round, 454 or 466 px |
| 2 | `round-screen: true` and `max-width: 400` | Small round, 390 px |
| 3 | `round-screen: false` | Rectangular, 408 x 480 |
| 4 | `round-screen: false` and `max-width: 370` | Narrow rectangular, 336 x 480 |

- Order matters: tier 4 also matches tier 3 and must stay after it.
- Each rule inside `@media` lists the same properties in the same order as its base rule; only values change. The CSS header warns that breaking this can cause rendering errors. When you add a property, add it in all four tiers.
- `padding` takes lengths only, and `input` width and height take px only; use percentage widths and margins for insets.
- The ring and the bar both exist in the HML; `display` hides one of them.
- The goal is in two places: `GOAL` in `index.js` and the text `of_goal` in both i18n files.
- The count is kept in page data only and is lost when the app closes.

## Build and run

1. Open the repository root in DevEco Studio 6.1.1 or later (`modelVersion` in `hvigor/hvigor-config.json5`) and let it sync.
2. Signing: `signingConfigs` in `build-profile.json5` is empty on purpose. Use File > Project Structure > Signing Configs, or a manual profile with the watch UDID.
3. Build: Build > Build Hap(s), or `hvigorw assembleHap --mode module -p product=default` with the DevEco command line tools.
4. Run on the SportWatch emulator or a physical watch: [Run on a SportWatch](https://github.com/Explore-In-HMOS/hmos-index/blob/main/docs/GETTING_STARTED.md#6-run-on-a-sportwatch). Check at least one round and one rectangular device profile.

## Conventions

- Lite JS only: no `@kit.*` imports and no ArkUI components. The only import is `@system.app`.
- Keep shape and size logic in CSS, not in HML or JavaScript.
- Add new strings to both i18n files.
- README and project titles use title case for every word: "How To ...", not "How to ...".
- Write "SportWatch" in this repo, not "Lite Wearable". Keep `liteWearable` in `config.json` and `lite_wearable` in the bundle name: they are identifiers.
- Write "HarmonyOS", never "HarmonyOS NEXT" or "Harmony OS".
- The first line of `README.md` is the catalog index note; keep it first.
- Never commit signing material (`*.p12`, `*.cer`, `*.p7b`).
- License: MIT, `Copyright (c) <year> Explore-In-HMOS`.
