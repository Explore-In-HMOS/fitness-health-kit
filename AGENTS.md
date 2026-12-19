# Fitness Health Kit App with Health Kit

HarmonyOS smart watch fitness app ("iFit"): a splash screen leads to a placeholder QR page, then a Huawei ID OAuth login in an ArkWeb `Web` view whose authorization code is exchanged for an access token. With the token it reads step counts from the Huawei Health Kit cloud REST API (`sampleSet:polymerize`), shows exercise images from the public wger API, live heart rate from the watch sensor, and an interval timer of fast/slow rounds. Part of the [Explore-In-HMOS sample catalog](https://github.com/Explore-In-HMOS/hmos-index).

## Project

| | |
|---|---|
| Platform | Smart wearable (HarmonyOS watch), `deviceTypes: ["wearable"]` |
| Language | ArkTS with ArkUI, Stage model, `Navigation` with a route map (`route_map.json`) |
| SDK | Compatible HarmonyOS 5.1.0(18); no `targetSdkVersion` set (`build-profile.json5`) |
| Kits | ArkWeb (OAuth page), Network Kit (`http`), Remote Communication Kit (`rcp`, wger), Sensor Service Kit (heart rate), ArkData preferences, `taskpool`, Ability Kit |
| Health data | Huawei Health Kit cloud REST API, not the on-device `@kit.HealthServiceKit` |
| Permissions | `ohos.permission.INTERNET`, `ohos.permission.READ_HEALTH_DATA` (heart rate sensor, requested at runtime) |
| Bundle | `com.hmosdemos.wearable.fitness_health_kit` |
| Tested on | Huawei Watch 5 |

## Layout

| Path | Role |
|---|---|
| `entry/src/main/ets/pages/Index.ets` | Splash animation, hosts the `Navigation` stack (`@Provide('mainStack')`), pushes `QRPage` after 3 s |
| `entry/src/main/ets/pages/QRPage.ets` | Decorative QR; tap opens the login |
| `entry/src/main/ets/pages/AuthenticationPage.ets` | `Web` view on `APIConstants.AUTH_URL`, catches `code` from the redirect, shows the token, Steps and Continue |
| `entry/src/main/ets/pages/StepsPage.ets`, `viewmodel/StepsViewModel.ets` | Step deltas (`com.huawei.continuous.steps.delta`) for a fixed time range |
| `entry/src/main/ets/pages/HomePage.ets` | Exercises, Heart Rate, Timer |
| `entry/src/main/ets/pages/ExercisesPage.ets`, `viewmodel/ExerciseViewModel.ets`, `utils/RCP.ets` | wger exercise images via `rcp` |
| `entry/src/main/ets/pages/HeartRatePage.ets` | `sensor.on(HEART_RATE)` with a particle animation |
| `entry/src/main/ets/pages/PrepareRound.ets`, `Timer.ets`, `viewmodel/TimerService.ets`, `RoundViewModel.ets` | Interval timer setup and run |
| `entry/src/main/ets/viewmodel/AuthenticationViewModel.ets` | Token exchange (`grant_type=authorization_code`), stores tokens in preferences |
| `entry/src/main/ets/common/Constants.ets` | OAuth placeholders |
| `entry/src/main/ets/utils/RCPConstants.ets` | Builds endpoint URLs from the `baseurl`, `url`, `sampleSet`, `authurl` string resources |

## Before it runs

| Placeholder | File | Value |
|---|---|---|
| `your_AUTH_URL` | `common/Constants.ets` (`APIConstants.AUTH_URL`) | Huawei OAuth authorize URL with your client ID, scopes for Health Kit steps, and redirect URI |
| `your_CLIENT_ID`, `your_CLIENT_SECRET` | `common/Constants.ets` | OAuth client of your AppGallery Connect app with Health Kit enabled |
| `your_REDIRECT_URL` | `common/Constants.ets` | Redirect URI registered for that client |

- The Health Kit cloud API needs an approved Health Kit application for the client; the steps call uses `hihealthbase-dre.things.dbankcloud.cn` from the `sampleSet` string resource.
- `RCPConstants.ets` reads the URLs through `ContextManager.getUIAbilityContext()`, but nothing calls `ContextManager.setContext`; set it (for example in `EntryAbility.onCreate`) before using the steps, token or exercise calls.
- `StepsViewModel.fetchStepData` queries a hard-coded range (`startTime: 1759494465000`, `endTime: 1761913665000`).
- The watch needs internet access.

## Build and run

1. Open the repository root in DevEco Studio 5.1 or later; the first sync runs `ohpm install` (no third-party packages).
2. Signing: `signingConfigs` in `build-profile.json5` is empty on purpose. Use automatic signing or a manual profile with the watch UDID.
3. Build: Build > Build Hap(s), or `hvigorw assembleHap --mode module -p product=default`.
4. Run on a watch; the heart rate sensor needs a real device. Device setup: [Run on a Smart Wearable](https://github.com/Explore-In-HMOS/hmos-index/blob/main/docs/GETTING_STARTED.md#5-run-on-a-smart-wearable).

## Conventions

- Keep the placeholders; never commit a real client ID, client secret, access or refresh token.
- New pages need an entry in `resources/base/profile/route_map.json` with a `@Builder` function, and use `@Consume('mainStack') pathStack`.
- Turn the heart rate sensor off in `aboutToDisappear`.
- Write "HarmonyOS", never "HarmonyOS NEXT" or "Harmony OS". The first line of `README.md` is the catalog index note; keep it first.
- Never commit signing material (`*.p12`, `*.cer`, `*.p7b`).
- License: MIT, `Copyright (c) <year> Explore-In-HMOS`.
