<p align="center">
  <a href="https://apps.apple.com/us/app/piper-neural-tts/id6759636010">
    <img src="PiperApp/Resources/piper_apple_app_logo.png" width="130"><br>
    <img src="https://developer.apple.com/assets/elements/badges/download-on-the-app-store.svg" width="180">
  </a>
</p>

<h3 align="center">
  Piper is now available on the App Store! 🎉<br>
  Experience high-quality <b>offline neural text-to-speech</b> directly on your device.<br><br>
  Want to try the latest features early?<br>
  Join the <a href="https://testflight.apple.com/join/Adkg5F5H">TestFlight Beta</a> 🚀
</h3>

<p align="center">
  <a href="https://testflight.apple.com/join/Adkg5F5H">
    <img src="https://camo.githubusercontent.com/f8394f7cf70cc272e627e53e2d46241bc3fc83f145ee9e95a09a248efa2e72e8/68747470733a2f2f616e6f746865726c656e732e6170702f74657374666c696768742d62616467652e706e67" width="180">
  </a>
</p>

[![Build](https://github.com/piper-tts-apps/piper-app-apple/actions/workflows/build.yml/badge.svg?branch=main)](https://github.com/piper-tts-apps/piper-app-apple/actions/workflows/build.yml)

# 📥 Cloning & Building Piper

## System Requirements

* iOS 16.4+ (experimental fork target; upstream releases target iOS 18.0+)
* macOS 13.3+
* Xcode 26+
* `mise`

---

## Getting the Sources

```bash
git clone https://github.com/piper-tts-apps/piper-app-apple.git
cd piper-app-apple
```

---

## Install Toolchain (via mise)

Piper uses `mise` to manage development tools.

Install mise

```bash
curl https://mise.run | sh
```

Then install tools:

```bash
mise install
```

This installs:

* Tuist
* SwiftLint

---

## Generate the Xcode Project

Piper uses **Tuist** with Swift Package Manager for dependencies. First resolve SPM dependencies, then generate the workspace:

```bash
mise run install
mise run generate
```

Open the generated `Piper.xcworkspace` in Xcode.

```bash
open Piper.xcworkspace
```

> **Note:** Run `mise run install` whenever `Package.swift` or dependencies change. Otherwise `mise run generate` alone is sufficient.

### Available Mise Tasks

| Task | Description |
|------|-------------|
| `mise run install` | Resolve SPM dependencies (`Package.swift`) |
| `mise run generate` | Generate Xcode project |
| `mise run build <number> [simulator\|device]` | Build from command line (for CI) |
| `mise run lint [--fix]` | Run SwiftLint |

---

# 📱 Running the App

## Simulator

1. Open the generated workspace
2. Select an iOS Simulator
3. Build & Run `Piper`

---

## Physical Device

1. Open the generated workspace
2. Select your device
3. Configure code signing for:
   * `Piper`
   * `PiperTTS`

---

## Experimental iOS 16.4 TrollStore build

This fork lowers the iOS deployment target and uses SwiftUI's older
`WindowGroup(content:)` initializer to avoid a SwiftUI symbol unavailable on
iOS 16. The system speech-provider API used for Piper's system-wide voices is
available from iOS 16, but this compatibility build is experimental.

To build a TrollStore-signed IPA without a provisioning profile,
run the **Experimental iOS 16.4 TrollStore IPA** workflow from the Actions tab.
Download the
`Piper-ios16.4-TrollStore` artifact from the completed workflow and install the
IPA with TrollStore. This artifact is not suitable for App Store or normal
provisioned-device installation. Xcode archives without signing, then the
workflow applies TrollStore-compatible `ldid` signatures with the required app
group entitlements. It verifies ONNX Runtime 1.22.0 from Microsoft's NuGet
package and uses its iOS XCFramework to avoid the upstream binary-download
endpoint's invalid TLS certificate.

---

# Project Structure

* `PiperApp` – Main iOS/macOS app
* `PiperTTS` – Audio Unit extension
* `PiperAppUtils` – Shared utilities, model management, constants
* `PiperTests` – Unit tests for `PiperAppUtils`
* `Screenshots` – UI tests for App Store screenshots

# License

MIT – see `LICENSE-MIT`, GPL-3.0 for bundled resources
