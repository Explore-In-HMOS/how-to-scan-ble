# How To Scan Ble

HarmonyOS smart watch codelab for Bluetooth Low Energy in both roles on one screen: the watch can advertise (peripheral) a fixed packet with manufacturer data and service UUIDs, and scan (central) for packets that carry the same manufacturer data. Scan hits are shown as the last five results with device ID, name, RSSI and parsed manufacturer data; the advertising state is shown live. Run it on two watches to see one find the other. Part of the [Explore-In-HMOS sample catalog](https://github.com/Explore-In-HMOS/hmos-index).

## Project

| | |
|---|---|
| Platform | Smart wearable (HarmonyOS watch), `deviceTypes: ["wearable"]` |
| Language | ArkTS with ArkUI, Stage model, single page |
| SDK | HarmonyOS 5.1.0(18), target and compatible (`build-profile.json5`); hvigor model 5.1.0 |
| Kits | Connectivity Kit (`ble`: `startAdvertising`, `disableAdvertising`, `enableAdvertising`, `stopAdvertising`, `createBleScanner`), Ability Kit (`abilityAccessCtrl`), Basic Services Kit |
| Permissions | `ohos.permission.ACCESS_BLUETOOTH` (requested in `aboutToAppear`; `usedScene.abilities` names `FormAbility`, which does not exist) |
| Tested on | Huawei Watch 5 |

## Layout

| Path | Role |
|---|---|
| `entry/src/main/ets/pages/Index.ets` | Advertising and scanning controls, status texts, last-5 result list; swaps its own handlers into both managers |
| `entry/src/main/ets/utils/BleAdvertising.ets` | `BleAdvertisingManager` singleton: advertising settings and data, state listener, disable/enable/stop by `advHandle` |
| `entry/src/main/ets/utils/BleScanning.ets` | `BleScanManager` singleton: `BleScanner` with a manufacturer filter, low-power duty, aggressive match; full AD structure parser (flags, names, UUIDs, service data, manufacturer data) |
| `entry/src/main/ets/utils/RequestPermission.ets` | `requestPermission()` helper, true only if all are granted |

## How advertiser and scanner match

| Field | Value |
|---|---|
| Manufacturer ID | `4567` (advertised and used as scan filter) |
| Manufacturer data | `[1, 2, 3, 4]`, filter mask `[0xFF, 0xFF, 0xFF, 0xFF]` |
| Advertised service UUIDs | `00001888-...`, `18881888-...` |
| Scan response service data | `00001999-...`, `19991999-...` with `[5, 6, 7, 8]` |

- The scan filter only accepts packets with exactly this manufacturer ID and data, so a scan finds other devices running this app, not arbitrary BLE devices. Widen or drop the filter to see everything nearby.
- Advertising and scan-response payloads are each capped at 31 bytes; `includeDeviceName` is off to stay under it.
- The "Tx Power" line in the results shows `rssi`, not the advertised TX power.
- The managers are module-level singletons; `Index` replaces their `onReceiveEvent` before `on(...)` is called, and restores the defaults in `aboutToDisappear`.

## Build and run

1. Open the repository root in DevEco Studio 5.1 or later; the first sync runs `ohpm install`.
2. Signing: `signingConfigs` in `build-profile.json5` is empty on purpose. Use File > Project Structure > Signing Configs > Automatically generate signature, or a manual profile with the watch UDID.
3. Build: Build > Build Hap(s), or `hvigorw assembleHap --mode module -p product=default` with the DevEco command line tools.
4. Run on real watches with Bluetooth on (BLE does not work in the emulator); use two devices, one advertising and one scanning. Device setup: [Run on a Smart Wearable](https://github.com/Explore-In-HMOS/hmos-index/blob/main/docs/GETTING_STARTED.md#5-run-on-a-smart-wearable).

## Conventions

- Write "HarmonyOS", never "HarmonyOS NEXT" or "Harmony OS", in code, strings and docs.
- The first line of `README.md` is the catalog index note; keep it first. README titles use "How To ..." with every word capitalized.
- Keep `requestPermissions` in `module.json5` in step with the permissions the code requests.
- Never commit signing material (`*.p12`, `*.cer`, `*.p7b`).
- License: MIT, `Copyright (c) <year> Explore-In-HMOS`.
