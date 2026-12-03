# NetDiagnose

A cross-platform network diagnostics and security app built with Flutter. NetDiagnose helps users measure connection speed, review past results, and detect signs of spoofed or rogue Wi-Fi networks.

## Features

- **Spoofed / rogue Wi-Fi detection** using BSSID comparison, gateway MAC monitoring, duplicate-SSID detection, and open-network flagging
- **Quick Test (~29s) and Deep Test (~60s)** speed test modes
- **Live download and upload gauges** with latency measured under load
- **Connection and network details** (connection type, Wi-Fi information)
- **Test history** saved locally on the device
- **Network security check**
- **Device information**
- Runs on **Android, iOS, Web, and Windows**

## Screenshots

| Home | Live Speed Test | Spoofing Warning |
|---|---|---|
| ![Home](ScreenShots/home.png) | ![Speed test](ScreenShots/speed-test.png) | ![Spoofing warning](ScreenShots/spoof-warning.png) |

## Spoofed / Rogue Wi-Fi Detection

NetDiagnose checks the network you are connected to and warns you about signs of an evil-twin access point or a man-in-the-middle attack. It uses four checks:

| Check | What it looks for | Why it matters |
|---|---|---|
| **BSSID comparison** | The access point's MAC address differs from the one previously seen for the same network name | A different device may be impersonating a trusted network |
| **Gateway MAC change** | The router's MAC address changes during or between sessions | A common sign of ARP spoofing and man-in-the-middle attacks |
| **Duplicate SSID** | Two access points broadcast the same network name with different BSSIDs | Possible evil-twin attack (legitimate multi-access-point setups can also trigger this) |
| **Open network flag** | The network uses no encryption | Traffic can be read by anyone nearby |

When a check fails, the app shows a "Possible spoofed network" warning explaining the likely causes (a rogue "evil twin" hotspot, a replaced router, or a different access point on a mesh network) and advises the user to avoid logging into anything sensitive.

## Tech Stack

- **Framework:** Flutter (Dart)
- **Networking:** `http`, `connectivity_plus`, `network_info_plus`
- **Device and permissions:** `device_info_plus`, `battery_plus`, `permission_handler`
- **Local storage:** `shared_preferences`
- **Code quality:** `flutter_lints`, `flutter_test`

## Getting Started

1. Install [Flutter](https://docs.flutter.dev/get-started/install) (version 3.44 or later).
2. Clone the repository: `git clone https://github.com/cybertalhaakhter/smart-network-diagnostic-app.git`
3. Move into the project folder: `cd smart-network-diagnostic-app`
4. Install dependencies: `flutter pub get`
5. Run the app: `flutter run`

## Project Structure

- `lib/` application source code (screens and result widgets such as the speed gauge)
- `test/` automated tests
- `ScreenShots/` app screenshots used in this README
- `android/`, `ios/`, `web/`, `windows/` platform-specific folders

## Limitations

- Spoofing detection is heuristic. It raises warnings and cannot prove an attack.
- Legitimate setups (mesh Wi-Fi, repeaters, router replacement) can cause false positives.
- The first connection to a network has no saved baseline to compare against.
- Platform restrictions limit which Wi-Fi details can be read on iOS and the web.

## Future Work

- More network security checks
- Exportable diagnostic reports

## License

This project is licensed under the MIT License. See the [LICENSE](LICENSE) file for details.
