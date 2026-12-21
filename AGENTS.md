# MrBulb

HarmonyOS smart watch app that controls a simulated smart bulb (no real light is connected). Three `ArcSwiper` pages: on/off, brightness and RGB sliders, and daily morning (07:00) and night (23:00) reminders through the reminder agent. A wrist twist read from the gyroscope toggles the bulb with a vibration. A 2*3 ArkTS widget shows the state and sends on/off and brightness changes back to the app with `postCardAction` (`message` to the form ability, `call` to the UIAbility). Part of the [Explore-In-HMOS sample catalog](https://github.com/Explore-In-HMOS/hmos-index).

## Project

| | |
|---|---|
| Platform | Smart wearable (HarmonyOS watch), `deviceTypes: ["wearable"]` |
| Language | ArkTS with ArkUI, Stage model, `ArcSwiper` |
| SDK | HarmonyOS 5.1.0(18), target and compatible (`build-profile.json5`); model version 5.1.0 |
| Kits | Form Kit (`FormExtensionAbility`, `formProvider.updateForm`), Background Tasks Kit (`reminderAgentManager`), Notification Kit, Sensor Service Kit (`sensor` gyroscope, `vibrator`), ArkData (`preferences`), IPC Kit (`rpc` for callee replies) |
| Permissions | `ohos.permission.VIBRATE`, `ohos.permission.KEEP_BACKGROUND_RUNNING` (needed for widget `call` events), `ohos.permission.GYROSCOPE`, `ohos.permission.PUBLISH_AGENT_REMINDER` |
| Tested on | Huawei Watch 5 (README) |
| Bundle name | `com.hmosdemos.wearable.mr_bulb` |

## Layout

| Path | Role |
|---|---|
| `entry/src/main/ets/pages/Index.ets` | `ArcSwiper` with the three components; gyroscope twist detection; asks to enable notifications |
| `entry/src/main/ets/components/OpenClose.ets`, `ColorController.ets`, `Reminders.ets` | On/off button, brightness and RGB `Slider`s, morning/night `Toggle`s |
| `entry/src/main/ets/viewmodel/Bulb.ets` | `@Observed` model over `AppStorage` links; pushes `isOpen` to the widget, publishes and cancels reminders |
| `entry/src/main/ets/util/Pref.ets` | `user_preferences` store: `isOpen`, `brightness`, `formId` |
| `entry/src/main/ets/entryability/EntryAbility.ets` | `PersistentStorage` defaults, `callee.on('openClose' / 'setBright')` for widget `call` events |
| `entry/src/main/ets/entryformability/EntryFormAbility.ets` | Saves the form ID, handles widget `message` events, vibrates, updates the form |
| `entry/src/main/ets/wearable_card/pages/WearableCardCard.ets` | Widget UI (`@LocalStorageProp('isOpen')`) |
| `entry/src/main/resources/base/profile/form_config.json` | `wearable_card`, 2*3 only, dynamic, `updateEnabled: false` |

## How app and widget stay in sync

- Each widget tap posts both a `message` event (handled in `EntryFormAbility.onFormEvent`, writes preferences, updates the form) and a `call` event (handled in `EntryAbility`, writes `AppStorage`).
- The app updates the widget only for `isOpen`, and only when a `formId` was saved by `onAddForm`.
- Reminder IDs are kept in `AppStorage` (`morningReminderId`, `nightReminderId`) and persisted with `PersistentStorage`.
- The reminder `wantAgent.pkgName` in `Bulb.ets` is `com.hmosdemos.mrbulb`, not the app's bundle name; tapping the reminder does not open the app until they match.

## Build and run

1. Open the repository root in DevEco Studio 5.1 or later; the first sync runs `ohpm install`.
2. Signing: `signingConfigs` in `build-profile.json5` is empty on purpose. Use File > Project Structure > Signing Configs > Automatically generate signature.
3. Build: Build > Build Hap(s), or `hvigorw assembleHap --mode module -p product=default` with the DevEco command line tools.
4. Run on a watch; add the widget from the watch's Cards page. The gyroscope twist needs a real device. Device setup: [Run on a Smart Wearable](https://github.com/Explore-In-HMOS/hmos-index/blob/main/docs/GETTING_STARTED.md#5-run-on-a-smart-wearable).

## Conventions

- Write "HarmonyOS", never "HarmonyOS NEXT" or "Harmony OS", in code, strings and docs.
- The first line of `README.md` is the catalog index note; keep it first.
- Unsubscribe the gyroscope (`sensor.off`) in `aboutToDisappear`.
- Never commit signing material (`*.p12`, `*.cer`, `*.p7b`).
- License: MIT, `Copyright (c) <year> Explore-In-HMOS`.
