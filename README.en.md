<p align="center"><a href="README.md"><strong>Español</strong></a>　·　<strong>English</strong>　·　<a href="#switch-to-english">Switch to English</a></p>

<p align="center">
  <img src="docs/capturas/home-en.jpg" width="100%" alt="Triple Triad HD in English, with Squall beside the main menu">
</p>

<p align="center"><strong>Triple Triad HD · 1.2.4</strong><br>
Five cards, nine spaces and one last move that can turn the match around.</p>

<p align="center">
  <a href="https://github.com/calidade/TripleTriadHD/releases/download/v1.2.4/Triple-Triad-HD-1.2.4-Android.apk"><img src="docs/botones/android-en.svg" width="260" alt="Android APK · 39.6 MB"></a>
  <a href="https://github.com/calidade/TripleTriadHD/releases/download/v1.2.4/Triple-Triad-HD-1.2.4-Windows-x64.exe"><img src="docs/botones/windows-en.svg" width="260" alt="Windows x64 installer · 78.2 MB"></a>
  <a href="https://github.com/calidade/TripleTriadHD/releases/download/v1.2.4/Triple-Triad-HD-1.2.4-iOS.ipa"><img src="docs/botones/ios-en.svg" width="260" alt="iPhone and iPad IPA · 39.5 MB · Signing required"></a>
</p>

<p align="center">
  <a href="https://paypal.me/ESPCalidade"><img src="docs/botones/paypal-en.svg" width="350" alt="Support development · PayPal · ESPCalidade"></a><br>
  <em>If Triple Triad HD has given you a few good matches, a donation helps me keep building the next update.</em>
</p>

<p align="center"><a href="docs/manuales/Manual-Android.pdf">Android manual</a> · <a href="docs/manuales/Manual-Windows.pdf">Windows manual</a> · <a href="docs/manuales/Manual-iOS.pdf">iOS manual</a> · <a href="https://github.com/calidade/TripleTriadHD/releases">All releases</a><br>English starts on page 4 of each PDF.</p>

An independent, noncommercial fan project by **@Calidade_ESP** inspired by the card game in *Final Fantasy VIII*. Play offline against the CPU, collect cards in Story or challenge a friend on another device.

[Installation](#installation) · [First match](#first-match) · [Rules](#rules) · [Story](#story) · [Versus](#versus) · [Saves](#saves) · [Troubleshooting](#troubleshooting) · [Changelog](CHANGELOG.md)

## What’s new in 1.2.4

- **Portable saves** · Export and import your progress in Settings.
- **Versus** · The host can enable One, Diff, Direct or All. Both players use Story decks and the guest must accept again after rule changes. Trades permanently affect both collections. No duplicates or gil rewards. In One and Diff, the winner has 30 seconds to pick before the strongest cards are selected automatically.
- **Rematch** · Return to the same room with the same code, rules and scoreboard. Change decks or replace lost cards. Unfinished games do not trade cards. After a match, wait until both devices finish saving before leaving.
- **Music** · Blue Fields plays in menus. Shuffle or Boogie continues after losses and draws. The Winner plays once on victory, then Boogie returns if the board is still open. Audio recovery after screen lock has been revised.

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
| [Android](https://github.com/calidade/TripleTriadHD/releases/download/v1.2.4/Triple-Triad-HD-1.2.4-Android.apk) | Android 8+ and an up-to-date Android System WebView | Open the APK in Files. Check the source before [allowing installation](https://support.google.com/android/answer/9457058?hl=en). Choose **Update** to keep your data. |
| [Windows](https://github.com/calidade/TripleTriadHD/releases/download/v1.2.4/Triple-Triad-HD-1.2.4-Windows-x64.exe) | 64-bit Windows, Edge or Chrome and a free port 8080 | Stop the old server. Run the EXE, open the desktop shortcut and leave the server window open. The installer includes Node.js. |
| [iPhone and iPad](docs/ios.en.md) | iOS or iPadOS 16+ and personal signing | Sign the [IPA](https://github.com/calidade/TripleTriadHD/releases/download/v1.2.4/Triple-Triad-HD-1.2.4-iOS.ipa) for your device. Free Apple accounts need [renewal every 7 days](https://developer.apple.com/help/account/basics/about-your-developer-account). Stable since 1.2.4. Installation and gameplay confirmed. |

Download the installer for your platform. GitHub’s automatic *Source code* archives contain the repository documentation. While the repository is private, sign in with an authorized account to download.

> [!IMPORTANT]
> **Windows protected your PC or unknown publisher?** This installer has no publisher signature. [Microsoft Defender SmartScreen](https://learn.microsoft.com/en-us/windows/security/operating-system-security/virus-and-threat-protection/microsoft-defender-smartscreen/) can flag unfamiliar downloads. Check the source and hash first. Keep security protections enabled. Stop if your antivirus identifies a specific threat or the hash differs.

<details>
<summary>Check your download with PowerShell</summary>

Open PowerShell in the download folder and run the command for your file.

```powershell
Get-FileHash -Algorithm SHA256 -LiteralPath '.\Triple-Triad-HD-1.2.4-Windows-x64.exe'
Get-FileHash -Algorithm SHA256 -LiteralPath '.\Triple-Triad-HD-1.2.4-Android.apk'
```

Compare the hash against [Android and Windows](docs/SHA256SUMS.txt), [iOS](docs/SHA256SUMS-iOS.txt) or the [Bluetooth add-ons](docs/SHA256SUMS-Bluetooth.txt). Check the original IPA before signing it.

</details>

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

On Windows open **Local Versus**. Between phones, one player chooses **Create room**. The other player scans the QR code or enters the address, port and six-digit code. Keep both apps and the host server open. A disconnected seat is reserved for two minutes.

![Windows room with a sample QR code](docs/capturas/sala.jpg)

### Bluetooth

**Two Android devices** · Pair in system Settings first. Choose **Local Versus → Bluetooth** on both. Allow Nearby devices if prompted. One player creates the Bluetooth room. The other chooses the paired phone and enters the code.

**An iPhone or iPad is playing** · The Apple device hosts. Another Apple device can search directly. For Android 12+ install the [BLE guest APK](https://github.com/calidade/TripleTriadHD/releases/download/v1.2.4/Invitado-Bluetooth-Android.apk). For Windows open the [guest HTML](https://github.com/calidade/TripleTriadHD/releases/download/v1.2.4/Invitado-Bluetooth-Windows.html) in Chrome or Edge with Bluetooth LE. [Full instructions](docs/ios.en.md#bluetooth-le). This path is experimental.

### Tailscale

Install [Tailscale](https://tailscale.com/download) on every participating device.

> [!IMPORTANT]
> **All players must connect to the same private Tailscale network (tailnet)** and have permission to communicate. Simply connecting to the VPN is not enough if each player is on a different tailnet.
>
> If you are using several devices of your own, you can sign in to them with the same account. When playing with friends, one person creates the network and [invites the others from Users → Invite external users](https://tailscale.com/docs/features/sharing/how-to/invite-any-user). Each player accepts the invitation and signs in with their own account on that same network. Do not share passwords; restrict access to the devices needed for playing.

Connect Tailscale before opening the game. Check that the host and guest are on the same tailnet and that their devices can communicate using their Tailscale IP addresses.

1. With Windows, host on the PC and select its Tailscale address in the room. Between phones choose **Remote play → Create Tailscale room**.
2. Privately share the host’s 100.x IPv4 address, port and six digits.
3. The other player selects **Join with address and code**. Do not share invitations publicly. No router port forwarding is required.

## Saves

Story automatically saves confirmed changes. Use **Save** between matches and check the timestamp in Settings. Pending rewards return when you reopen Story. Unfinished turns and unconfirmed edits are not saved. **Pause → Quit match → Exit** gives no gil or trade.

On Windows keep the same browser and profile at `http://127.0.0.1:8080/`. A standalone HTML file has separate data. On phones update in place. Progress is local.

### Can I transfer my save to another device?

Yes. Open **Settings → Export save** from the main menu. Transfer the JSON file to your other device. Back up the destination first, then choose **Import save**, check the summary and confirm. Import replaces progress without merging it. Invalid files are rejected.

Android, Windows and iOS share the same save format for cards, gil, decks, stats, history, milestones and Story progress. Transfers are manual. The BLE add-ons have separate storage.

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

[Español](README.md) · [Stable release](https://github.com/calidade/TripleTriadHD/releases/tag/v1.2.4) · [iOS and add-ons](https://github.com/calidade/TripleTriadHD/releases/tag/v1.2.4) · [Launch poster](docs/capturas/lanzamiento-122.png)
