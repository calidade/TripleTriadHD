[Español](ios.md) · **English** · [Home](../README.en.md)

# Triple Triad HD for iPhone and iPad

**1.2.3 · Beta 1**　|　iOS or iPadOS 16+　|　14.8 MB

[Download IPA](https://github.com/calidade/TripleTriadHD/releases/download/v1.2.3-ios-beta.1/Triple-Triad-HD-1.2.3-iOS.ipa) · [Bilingual manual](manuales/Manual-iOS.pdf) · [Report a test](https://github.com/calidade/TripleTriadHD/issues/new?template=ios-beta-en.md)

This build includes the startup correction from 1.2.1 and the new English interface. **Physical iPhone and iPad validation is still pending.** Keep your existing installation until you are ready to update. Signing, renewal and save retention on real devices still need confirmation.

**Updates from 1.2.3 onward** · When you open the menu, the game compares your version with public GitHub releases. Select **Update available** to open the release for your platform, or choose **Settings → Check for updates**. If you’re up to date, you’ll see “No updates available.” If the check fails, you can retry and keep playing offline.

Download your file manually from **Assets** on GitHub. The game never asks for credentials or installs anything. It requests the release list without sending saves or decks. Choose the IPA and sign it before installing.

## Install from Windows

1. Download the IPA to the PC. In PowerShell, run `Get-FileHash -Algorithm SHA256 -LiteralPath '.\Triple-Triad-HD-1.2.3-iOS.ipa'` in the download folder. Compare with [the original download hash](SHA256SUMS-iOS.txt) **before signing**. Signing changes the file.
2. Get [Sideloadly](https://sideloadly.io/) from its official site. Review the current iTunes and iCloud requirements for Windows. This is a third-party tool.
3. Connect and unlock your Apple device. Only trust a computer you recognize. Select the device in Sideloadly, drop in the IPA, use your own Apple Account and select **Start**.
4. If prompted, check your own profile under **Settings → General → VPN & Device Management**. If required, follow [Apple’s Developer Mode instructions](https://developer.apple.com/documentation/xcode/enabling-developer-mode-on-a-device).
5. Open the game. Select **Ajustes → Idioma → English** and try a CPU match first. In Story, save between matches and check that progress returns after reopening.

## Renew signing

A [free Apple Account](https://developer.apple.com/help/account/basics/about-your-developer-account) issues a profile that expires after **7 days**. Sign again using the same account, device and bundle identifier, installing over the existing copy. Avoid uninstalling. A refresh tool does not change the lifetime of the free profile.

## Versus

- **Wi-Fi** · Allow Local Network access. Create a room or join a host on the same router. When playing a PC, host on Windows. Scan the QR code, use a photo or enter the room address, port and six digits.
- **Tailscale** · Connect both devices to the same permitted private network before opening the game. Choose **Remote play** and share the 100.x address, port and room code privately. Use the regular [Android or Windows version](https://github.com/calidade/TripleTriadHD/releases/tag/v1.2.3) for Wi-Fi and Tailscale.
- **Bluetooth LE** · Keep the apps in the foreground and nearby. The Apple device hosts when playing Android or Windows.

## Bluetooth LE

| Device | Download | Role |
| --- | --- | --- |
| iPhone or iPad | [Signed by you after download](https://github.com/calidade/TripleTriadHD/releases/download/v1.2.3-ios-beta.1/Triple-Triad-HD-1.2.3-iOS.ipa) | Create the room, or join another Apple device |
| Android 12+ with BLE | [Guest APK](https://github.com/calidade/TripleTriadHD/releases/download/v1.2.3-ios-beta.1/Invitado-Bluetooth-Android.apk) | Join an Apple room with **TTHD · iOS BLE** |
| Windows with BLE | [Guest HTML](https://github.com/calidade/TripleTriadHD/releases/download/v1.2.3-ios-beta.1/Invitado-Bluetooth-Windows.html) | Open the local file in Chrome or Edge |

[Verify both add-ons](SHA256SUMS-Bluetooth.txt). The add-ons are separate from the main game and use their own local data.

1. **Host** · On iPhone or iPad, go to **Local Versus → Bluetooth → Create Bluetooth room**. Allow Bluetooth. Leave the room name and six-digit code visible.
2. **Join** · On another Apple device select **Bluetooth → Find rooms**. On Android open the add-on and select **Local Versus → Join iOS · Bluetooth LE → Find rooms**. Allow Nearby devices. On Windows choose **Local Versus → Find rooms** in the HTML and pick the room in the browser chooser.
3. **Play** · Select the exact room name and enter the six digits. Each player selects a hand and taps **I’m ready**. The host chooses the rules. Your own cards appear blue on each device.

| ![Apple host menu](capturas/ios-ble-crear.png) | ![Android BLE option](capturas/ios-ble-android.png) | ![Windows room code](capturas/ios-ble-windows.png) |
| :---: | :---: | :---: |
| Apple host | Android guest | Windows guest |

If the room is missing, verify Bluetooth permissions, keep the host screen open and scan again. The standard Android pairing option is for two Android devices. Use Wi-Fi or Tailscale if the BLE path is unavailable.

## Test status and feedback

The 1.2.3 package passed the ARM64 object layout check. WebKit exercised the bundled interface with simulated native services. Earlier bilingual browser tests included nine moves, reconnection and a rematch. Native launch, physical Bluetooth, audio, camera, orientation and signing renewal still need testing on Apple devices.

[Open an iOS report](https://github.com/calidade/TripleTriadHD/issues/new?template=ios-beta-en.md) with the model, OS, app version, connection method, steps and result. Alternative installation or renewal methods are welcome. Remove account data, certificates, codes and network details before attaching screenshots.
