<p align="center"><a href="README.md"><strong>Español</strong></a>　·　<strong>English</strong>　·　<a href="#switch-to-english">Switch to English</a></p>

<p align="center">
  <img src="docs/capturas/lanzamiento-125.png" width="100%" alt="Triple Triad HD · Ya disponible / Now available · Android · Windows · iOS · Steam Deck">
</p>

<p align="center"><strong>Triple Triad HD · 1.2.5</strong><br>
Five cards, nine spaces and one last move that can turn the match around.</p>

<p align="center">
  <a href="https://github.com/calidade/TripleTriadHD/releases/download/v1.2.5/Triple-Triad-HD-1.2.5-Android.apk"><img src="docs/botones/android-en.svg" width="23%" alt="Download Android · APK · 39.6 MB"></a>
  <a href="https://github.com/calidade/TripleTriadHD/releases/download/v1.2.5/Triple-Triad-HD-1.2.5-Windows-x64.exe"><img src="docs/botones/windows-en.svg" width="23%" alt="Download Windows x64 · EXE · 78.2 MB"></a>
  <a href="https://github.com/calidade/TripleTriadHD/releases/download/v1.2.5/Triple-Triad-HD-1.2.5-iOS.ipa"><img src="docs/botones/ios-en.svg" width="23%" alt="Download iOS · IPA · 39.5 MB"></a>
  <a href="https://github.com/calidade/TripleTriadHD/releases/download/v1.2.5/Triple-Triad-HD-1.2.5-SteamDeck.zip"><img src="docs/botones/deck-en.svg" width="23%" alt="Download Steam Deck · ZIP · 87.1 MB"></a>

</p>

<p align="center">
  <a href="https://paypal.me/ESPCalidade"><img src="docs/botones/paypal-en.svg" width="350" alt="Support development · PayPal · ESPCalidade"></a><br>
  <em>If Triple Triad HD has given you a few good matches, a donation helps me keep building the next update.</em>
</p>

<p align="center"><a href="docs/manuales/Manual-Android.pdf">Android manual</a> · <a href="docs/manuales/Manual-Windows.pdf">Windows manual</a> · <a href="docs/manuales/Manual-iOS.pdf">iOS manual</a> · <a href="docs/manuales/Manual-SteamDeck.pdf">Steam Deck manual</a> · <a href="https://github.com/calidade/TripleTriadHD/releases">All releases</a><br>English starts on page 5 of each PDF.</p>

> [!TIP]
> **Bluetooth with iPhone or iPad is built in.** On the Apple device, select **Local Versus → Bluetooth → Create Bluetooth room**. On Android 12+, Windows or Steam Deck, select **Local Versus → Join iOS · Bluetooth LE → Find rooms**. Choose the room and enter the six-digit code. [Illustrated guide](docs/ios.en.md#bluetooth-le).

An independent, noncommercial fan project by **@Calidade_ESP** inspired by the card game in *Final Fantasy VIII*. Play offline against the CPU, collect cards in Story or challenge a friend on another device.

[Save transfer](#before-updating) · [Installation](#installation) · [Steam Deck](#steam-deck) · [First match](#first-match) · [Rules](#rules) · [Story](#story) · [Versus](#versus) · [Saves](#saves) · [Troubleshooting](#troubleshooting) · [Changelog](CHANGELOG.md)

## What’s new in 1.2.5

- **Built-in Bluetooth LE.** Playing with an iPhone previously required a separate guest app or browser file with its own save. Now you can play with your usual collection and decks. QR, manual address, Tailscale and classic Android-to-Android Bluetooth remain available.
- **Playing with an iPhone or iPad.** Host the Bluetooth room on the Apple device. On Android 12+, Windows with Chrome or Edge, or Steam Deck, choose **Local Versus → Join iOS · Bluetooth LE → Find rooms**. Select the room and enter its six digits. Personal signing is still required on iOS.
- **Steam Deck.** The Windows server failed to start under Proton. Extract the Linux ZIP in Desktop Mode and run **Jugar.sh** from the full folder. It uses a browser and the included Linux server. Tested on virtual Linux with port 8080 busy and simulated Bluetooth. Physical Deck and iPhone pairing remains unverified.
- **Story.** Statistics now shows only possible wins, from 6–4 to 9–1. Your history and the 100 gil reward for a 9–1 win stay intact.

### Before updating

1. In the old version choose **Settings → Export save**. If you played in **TTHD · iOS BLE** or the **guest HTML**, also open the original 1.2.4 add-on and export its save before removing it. Use the same browser, profile and file location for the HTML. Keep the JSON files separate.
2. Update the main app in place. Keep your browser and profile on Windows. Use the same Apple account and app identifier on iOS.
3. To transfer progress use **Settings → Import save**, check the summary and confirm. **Imports replace the current save. Saves do not merge.**
4. Check your Story cards, gil and decks before removing the old add-on. Keep both backups.

**Updates from 1.2.3 onward** · When you open the menu, the game compares your version with public GitHub releases. Select **Update available** to open the release for your platform, or choose **Settings → Check for updates**. If you’re up to date, you’ll see “No updates available.” If the check fails, you can retry and keep playing offline.

Download your file manually from **Assets** on GitHub. The game never asks for credentials or installs anything. It requests the release list without sending saves or decks.

## Switch to English

**English and Spanish** · Select the gear, then **Ajustes → Idioma → English**. To switch back, choose **Settings → Language → Español**. The first launch defaults to Spanish. Your choice is saved on this device or browser profile.

| [![Spanish settings with Español selected](docs/capturas/settings-es.jpg)](docs/capturas/settings-es.jpg) | [![English settings with English selected](docs/capturas/settings-en.jpg)](docs/capturas/settings-en.jpg) |
| :---: | :---: |
| **Ajustes → Idioma** | **Settings → Language** |

Change languages during a match from **Pause → Settings** or **Menu → Settings** in Versus. The current turn, board and selected card stay in place. Each player can use a different language. Opening the menu does not pause a network match.

## Installation

| Platform | Requirements | Getting started |
| --- | --- | --- |
| [Android](https://github.com/calidade/TripleTriadHD/releases/download/v1.2.5/Triple-Triad-HD-1.2.5-Android.apk) | Android 8+ and an up-to-date Android System WebView | Open the APK in Files. Check the source before [allowing installation](https://support.google.com/android/answer/9457058?hl=en). Choose **Update** to keep your data. |
| [Windows](https://github.com/calidade/TripleTriadHD/releases/download/v1.2.5/Triple-Triad-HD-1.2.5-Windows-x64.exe) | 64-bit Windows, Edge or Chrome and a free port 8080 | Stop the old server. Run the EXE, open the desktop shortcut and leave the server window open. The installer includes Node.js. |
| [iPhone and iPad](docs/ios.en.md) | iOS or iPadOS 16+ and personal signing | Sign the [IPA](https://github.com/calidade/TripleTriadHD/releases/download/v1.2.5/Triple-Triad-HD-1.2.5-iOS.ipa) for your device. Free accounts require [renewal every 7 days](https://developer.apple.com/help/account/basics/about-your-developer-account). |
| [Steam Deck](#steam-deck) | SteamOS Desktop Mode and a browser | Linux x86-64 ZIP with the server included. |

Download the installer or Steam Deck ZIP for your platform. GitHub’s automatic *Source code* archives contain the repository documentation.

> [!IMPORTANT]
> **Windows protected your PC or unknown publisher?** This installer has no publisher signature. [Microsoft Defender SmartScreen](https://learn.microsoft.com/en-us/windows/security/operating-system-security/virus-and-threat-protection/microsoft-defender-smartscreen/) can flag unfamiliar downloads. Check the source and hash first. Keep security protections enabled. Stop if your antivirus identifies a specific threat or the hash differs.

<details>
<summary>Check your download with PowerShell</summary>

Open PowerShell in the download folder and run the command for your file.

```powershell
Get-FileHash -Algorithm SHA256 -LiteralPath '.\Triple-Triad-HD-1.2.5-Windows-x64.exe'
Get-FileHash -Algorithm SHA256 -LiteralPath '.\Triple-Triad-HD-1.2.5-Android.apk'
```

Check the [SHA-256 hashes for all downloads](docs/SHA256SUMS.txt). Verify the IPA before signing it.

</details>

### Steam Deck

1. In **Desktop Mode**, install Chrome or Firefox from Discover if needed. Extract the entire [Steam Deck ZIP](https://github.com/calidade/TripleTriadHD/releases/download/v1.2.5/Triple-Triad-HD-1.2.5-SteamDeck.zip) into your home folder.
2. In Dolphin open `Jugar.sh` **Properties → Permissions**, allow execution and choose **Run**. You can also run `bash Jugar.sh` in that folder and visit the printed address if the browser does not open.
3. Use touch or the trackpad as a mouse. To add it as a non-Steam game select `Jugar.sh` and leave Proton disabled. Close the tab to finish. The server stops after three minutes without contact.
4. Keep the same browser and profile after updating. The usual local port is `18925`. If the address changes, return to the original address to export your save.

[Steam Deck manual](docs/manuales/Manual-SteamDeck.pdf) · Startup tested on virtual Linux with port 8080 busy. Interface tested at 1280 × 800. Bluetooth was simulated. SteamOS and pairing with iPhone on a physical Deck still need testing.

![Local Versus on the Steam Deck build](docs/capturas/deck-en.jpg)

## First match

1. Open **Play against the CPU** and choose Easy, Normal or Expert. Start with **Open** to see your opponent’s hand.
2. Use a preset deck or choose five cards. **My decks** stores three decks. Search all 110 cards in either language, for example **Rubí** or **Carbuncle**. Select the magnifying glass to inspect a card.
3. Tap a card and then an empty space, or drag it to the board. On a keyboard use **1–5**, the arrow keys and **Enter**. Press **Esc** to cancel.
4. Only touching edges count. Higher numbers flip opposing cards. **A is 10**. Put Squall’s top A below an opposing 8 to capture it. You always play blue. The card left in hand counts, so six cards win.

![A match with both hands and elemental spaces](docs/capturas/tablero.jpg)

## Rules

| Rule | Effect |
| --- | --- |
| Open | Both hands are visible. |
| Same | Match at least two facing edges. Your own cards can complete the pair. Matching enemy cards flip. |
| Plus | Two or more facing pairs with the same sum flip the opposing cards in that group. For example, 3 + 4 and 2 + 5 both make 7. |
| Same Wall | Outer edges count as A for Same. Enabling this rule also enables Same. |
| Combo | Cards flipped by Same or Plus can capture adjacent cards by beating their values. This continues automatically. |
| Elemental | Match the symbol to gain 1 on each side. A mismatch or no element costs 1. Same and Plus use printed values. |
| Random | Draw five random cards without modifying saved decks. Story draws only from your collection. |
| Sudden Death | After a draw, each player takes the five cards of their color into the next round until someone wins. |

## Story

Start with **10 basic cards**, three decks and **0 gil**. Collect all 110, track 13 milestones and review match, purchase and transfer history. The CPU adapts to your hand and collection within the selected difficulty. Rewards are independent of difficulty and rules.

| [![Story progress and next milestone](docs/capturas/story-en.jpg)](docs/capturas/story-en.jpg) | [![Mog recommends a card in the Bazaar](docs/capturas/shop-en.jpg)](docs/capturas/shop-en.jpg) |
| :---: | :---: |
| **Story** · Progress and milestones | **Moogle Bazaar** · Advice and prices |

| Result | Reward | Bazaar category | Price |
| --- | ---: | --- | ---: |
| 6–4, 7–3 or 8–2 | 50 gil | Basic · levels 1–3 | 100 gil |
| 9–1 | 100 gil | Intermediate · levels 4–7 | 300 gil |
| Draw | 25 gil | Special · levels 8–10 | 600 gil |
| Loss | 0 gil | | |

On the standard board **9–1 is the highest possible score**. The second player keeps one card in hand and nobody can flip the last card placed.

### Trade rules

- **No trade** keeps your collection intact.
- **One** lets the winner pick one missing card.
- **Diff** awards the victory margin, up to five available cards. A 6–4 win gives a choice of two.
- **Direct** keeps every card of your color, even on a draw. You can lose cards despite winning.
- **All** awards the entire original opposing hand, including any card left unplayed. Only new cards enter the album. If you already own two of the five, [the receipt shows all five and three new additions](docs/capturas/todas.jpg).

## Versus

Each player selects a hand and taps **I’m ready**. Player 1 sets the rules. Free play and Versus without trades use all 110 cards and leave Story unchanged.

### Wi-Fi or Ethernet

On Windows or Steam Deck open **Local Versus → Create room · Wi-Fi or Tailscale**. Between phones, one player chooses **Create room**. Scan the QR or enter the address, port and six digits on the other device. Keep the host running.

![Windows room with a sample QR code](docs/capturas/sala.jpg)

### Bluetooth

**Two Android devices** · Pair in system Settings first. Choose **Local Versus → Bluetooth** on both. Allow Nearby devices if prompted. One player creates the Bluetooth room. The other chooses the paired phone and enters the code.

**Playing with iPhone or iPad** · Host on the Apple device. On Android 12+, Windows or Steam Deck, select **Local Versus → Join iOS · Bluetooth LE → Find rooms**. Use Chrome or Edge on Windows. Another iPhone or iPad can search in Bluetooth. [Full instructions](docs/ios.en.md#bluetooth-le).

### Tailscale

Install [Tailscale](https://tailscale.com/download) on every participating device.

> [!IMPORTANT]
> **All players must connect to the same private Tailscale network (tailnet)** and have permission to communicate. Simply connecting to the VPN is not enough if each player is on a different tailnet.
>
> If you are using several devices of your own, you can sign in to them with the same account. When playing with friends, one person creates the network and [invites the others from Users → Invite external users](https://tailscale.com/docs/features/sharing/how-to/invite-any-user). Each player accepts the invitation and signs in with their own account on that same network. Do not share passwords; restrict access to the devices needed for playing.

Connect Tailscale before opening the game. Check that the host and guest are on the same tailnet and that their devices can communicate using their Tailscale IP addresses.

1. On Windows or Steam Deck choose **Local Versus → Create room · Wi-Fi or Tailscale** and select the Tailscale address in the room. Between phones choose **Remote play → Create Tailscale room**.
2. Privately share the host’s 100.x IPv4 address, port and six digits.
3. The other player selects **Join with address and code**. Do not share invitations publicly. No router port forwarding is required.

## Saves

Story automatically saves confirmed changes. Use **Save** between matches and check the timestamp in Settings. Pending rewards return when you reopen Story. Unfinished turns and unconfirmed edits are not saved. **Pause → Quit match → Exit** gives no gil or trade.

On Windows keep the same browser and profile at `http://127.0.0.1:8080/`. A standalone HTML file has separate data. On phones update in place. Progress is local.

### Can I transfer my save to another device?

Yes. Open **Settings → Export save** from the main menu. Transfer the JSON file to your other device. Back up the destination first, then choose **Import save**, check the summary and confirm. Import replaces progress without merging it. Invalid files are rejected.

All four platforms share the same save format for cards, gil, decks, stats, history, milestones and Story progress. [How to transfer your old add-on save](#before-updating).

<details>
<summary>Reset Story permanently</summary>

Claim any pending rewards. Open **Story → Settings → Reset Story**, continue, type **DELETE** in uppercase and choose **Delete and start over**. In Spanish the confirmation word is **BORRAR**.

This erases your Story cards, decks, gil, milestones, statistics and history. You restart with ten cards and three decks. Other modes and general settings are unaffected.

</details>

## Troubleshooting

- **Port 8080 busy** · Close the previous server and reopen the Windows shortcut. If the tab was closed, use **Open game**.
- **Android cannot load the game** · Update the APK in place and check Android System WebView. Do not clear storage if you want to keep your save.
- **No connection** · Confirm the host is still running, use the current code and avoid guest Wi-Fi isolation. For remote matches verify that both players are on the same tailnet, then check the Tailscale address and network permissions.
- **Apple device problems** · [Report a test or suggest another installation method](https://github.com/calidade/TripleTriadHD/issues/new?template=ios-beta-en.md). Never post account details, room codes or private addresses.

## Credits and legal notice

**Triple Triad HD** is an independent fan project by **@Calidade_ESP**, for personal, noncommercial use. Some classic art, music and sound effects come from *Triple Triad Gold*.

**Square Enix did not develop, publish, sponsor or endorse this project.** Final Fantasy VIII, its characters, artwork, music and trademarks belong to their respective owners. Access to these files does not grant redistribution rights over third-party assets.

[Español](README.md) · [Downloads 1.2.5](https://github.com/calidade/TripleTriadHD/releases/tag/v1.2.5) · [Steam Deck](#steam-deck) · [Bluetooth with iOS](docs/ios.en.md#bluetooth-le) · [Launch poster](docs/capturas/lanzamiento-125.png)
