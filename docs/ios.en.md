[Español](ios.md) · **English** · [Home](../README.en.md)

# Triple Triad HD for iPhone and iPad

**1.2.5**　|　iOS or iPadOS 16+　|　39.5 MB

[Download IPA](https://github.com/calidade/TripleTriadHD/releases/download/v1.2.5/Triple-Triad-HD-1.2.5-iOS.ipa) · [Bilingual manual](manuales/Manual-iOS.pdf) · [Report a test](https://github.com/calidade/TripleTriadHD/issues/new?template=ios-beta-en.md)

**Stable since 1.2.4.** The 1.2.5 IPA uses the same stable numbering as Android, Windows and Steam Deck. Export a save before updating and keep your Apple account and app identifier. Personal signing is still required.

**Updates from 1.2.3 onward** · When you open the menu, the game compares your version with public GitHub releases. Select **Update available** to open the release for your platform, or choose **Settings → Check for updates**. If you’re up to date, you’ll see “No updates available.” If the check fails, you can retry and keep playing offline.

Download your file manually from **Assets** on GitHub. The game never asks for credentials or installs anything. It requests the release list without sending saves or decks. Choose the IPA and sign it before installing.

## Install from Windows

1. Download the IPA to the PC. In PowerShell, run `Get-FileHash -Algorithm SHA256 -LiteralPath '.\Triple-Triad-HD-1.2.5-iOS.ipa'` in the download folder. Compare with [the original download hash](SHA256SUMS.txt) **before signing**. Signing changes the file.
2. Get [Sideloadly](https://sideloadly.io/) from its official site. Review the current iTunes and iCloud requirements for Windows. This is a third-party tool.
3. Connect and unlock your Apple device. Only trust a computer you recognize. Select the device in Sideloadly, drop in the IPA, use your own Apple Account and select **Start**.
4. If prompted, check your own profile under **Settings → General → VPN & Device Management**. If required, follow [Apple’s Developer Mode instructions](https://developer.apple.com/documentation/xcode/enabling-developer-mode-on-a-device).
5. Open the game. Select **Ajustes → Idioma → English** and try a CPU match first. In Story, save between matches and check that progress returns after reopening.

## Renew signing

A [free Apple Account](https://developer.apple.com/help/account/basics/about-your-developer-account) issues a profile that expires after **7 days**. Sign again using the same account, device and bundle identifier, installing over the existing copy. Avoid uninstalling. A refresh tool does not change the lifetime of the free profile.

## Versus

- **Wi-Fi** · Allow Local Network access. Create a room or join a host on the same router. When playing Windows or Steam Deck, host on that computer. Scan the QR code, use a photo or enter the room address, port and six digits.
- **Tailscale** · Connect both devices to the same permitted private network before opening the game. Choose **Remote play** and share the 100.x address, port and room code privately.
- **Bluetooth LE** · Keep the apps in the foreground and nearby. The Apple device hosts when playing Android, Windows or Steam Deck.

## Bluetooth LE

| Device | Download | Role |
| --- | --- | --- |
| iPhone or iPad | [Signed by you after download](https://github.com/calidade/TripleTriadHD/releases/download/v1.2.5/Triple-Triad-HD-1.2.5-iOS.ipa) | Create the room, or join another Apple device |
| Android 12+ with BLE | [Android APK](https://github.com/calidade/TripleTriadHD/releases/download/v1.2.5/Triple-Triad-HD-1.2.5-Android.apk) | Join from the main app with Nearby devices permission |
| Windows with BLE | [Windows EXE](https://github.com/calidade/TripleTriadHD/releases/download/v1.2.5/Triple-Triad-HD-1.2.5-Windows-x64.exe) | Open the installed game in Chrome or Edge |
| Steam Deck | [Linux ZIP](https://github.com/calidade/TripleTriadHD/releases/download/v1.2.5/Triple-Triad-HD-1.2.5-SteamDeck.zip) | Run Jugar.sh in Desktop Mode with Bluetooth on |

[Verify the downloads](SHA256SUMS.txt) · [Transfer your old save](../README.en.md#before-updating)

1. **Host** · On iPhone or iPad, go to **Local Versus → Bluetooth → Create Bluetooth room**. Allow Bluetooth. Leave the room open and tell the other player its name and six-digit code.
2. **Guest** · On Android 12+, Windows or Steam Deck choose **Local Versus → Join iOS · Bluetooth LE → Find rooms** in the main game. On another Apple device select **Bluetooth → Find rooms**. Select the host and enter the code.
3. Wait until both players are online. Choose decks, review any trade conditions, and select **I’m ready** on both devices.

| ![Apple host menu](capturas/ios-ble-crear.png) | ![Android BLE option](capturas/ios-ble-android.png) | ![Windows room search](capturas/ios-ble-windows-en.png) |
| :---: | :---: | :---: |
| Apple host | Android guest | Windows guest |

If the room is missing, verify Bluetooth permissions, keep the host screen open and scan again. The standard Android pairing option is for two Android devices. Use Wi-Fi or Tailscale if the BLE path is unavailable.

## Test status and feedback

The 1.2.5 IPA passed the ARM64 object layout check and WebKit tests with simulated native services. The built-in clients completed nine moves and a rematch in development. Android also completed a game using two emulators. The Linux client communicated with a simulated BlueZ service. Testing on a physical Deck and iPhone is pending. Installation and gameplay on Apple hardware were previously confirmed for 1.2.4.

[Open an iOS report](https://github.com/calidade/TripleTriadHD/issues/new?template=ios-beta-en.md) with the model, OS, app version, connection method, steps and result. Alternative installation or renewal methods are welcome. Remove account data, certificates, codes and network details before attaching screenshots.
