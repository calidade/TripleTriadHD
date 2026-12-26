# Triple Triad HD · Changelog

[Español](CAMBIOS.md) · [Home](README.en.md)

## What’s new in 1.2.5

- **Built-in Bluetooth LE.** Playing with an iPhone previously required a separate guest app or browser file with its own save. Now you can play with your usual collection and decks. QR, manual address, Tailscale and classic Android-to-Android Bluetooth remain available.
- **Playing with an iPhone or iPad.** Host the Bluetooth room on the Apple device. On Android 12+, Windows with Chrome or Edge, or Steam Deck, choose **Local Versus → Join iOS · Bluetooth LE → Find rooms**. Select the room and enter its six digits. Personal signing is still required on iOS.
- **Steam Deck.** The Windows server failed to start under Proton. Extract the Linux ZIP in Desktop Mode and run **Jugar.sh** from the full folder. It uses a browser and the included Linux server. Tested on virtual Linux with port 8080 busy and simulated Bluetooth. Physical Deck and iPhone pairing remains unverified.
- **Story.** Statistics now shows only possible wins, from 6–4 to 9–1. Your history and the 100 gil reward for a 9–1 win stay intact.

### Before updating

1. In the old version choose **Settings → Export save**. If you played in **TTHD · iOS BLE** or the **guest HTML**, export there as well before removing it. Keep the JSON files separate.
2. Update the main app in place. Keep your browser and profile on Windows. Use the same Apple account and app identifier on iOS.
3. To transfer progress use **Settings → Import save**, check the summary and confirm. **Imports replace the current save. Saves do not merge.**
4. Check your Story cards, gil and decks before removing the old add-on. Keep both backups.

## What’s new in 1.2.4

- iOS and iPadOS are stable following successful gameplay tests. The same IPA and Bluetooth add-ons are now distributed alongside Android and Windows. Personal signing is still required.

- **Portable saves** · Export and import your progress in Settings.
- **Versus** · The host can enable One, Diff, Direct or All. Both players use Story decks and the guest must accept again after rule changes. Trades permanently affect both collections. No duplicates or gil rewards. In One and Diff, the winner has 30 seconds to pick before the strongest cards are selected automatically.
- **Rematch** · Return to the same room with the same code, rules and scoreboard. Change decks or replace lost cards. Unfinished games do not trade cards. After a match, wait until both devices finish saving before leaving.
- **Music** · Blue Fields plays in menus. Shuffle or Boogie continues after losses and draws. The Winner plays once on victory, then Boogie returns if the board is still open. Audio recovery after screen lock has been revised.

## 1.2.3 · Story milestones and update notifications

[Android and Windows](https://github.com/calidade/TripleTriadHD/releases/tag/v1.2.3) · [iOS and Bluetooth LE guests](https://github.com/calidade/TripleTriadHD/releases/tag/v1.2.3-ios-beta.1)

- A tester reported an error in the “Total domination” milestone. We removed it because it required an impossible result on the standard board. You can earn all **13 remaining milestones** without resetting Story. Your cards, decks and gil carry over.
- The menu now flags newer GitHub releases for your platform. Use **Settings → Check for updates** to check your installed version and open the release page for a manual download.
- Updated screenshots, bilingual manuals and both Bluetooth LE add-ons.

> Versions before 1.2.3 are listed here for reference. To install the game, see the [current downloads](README.en.md).

## 1.2.2 · English and Spanish

- Switch languages instantly in Settings or Story settings. The current turn, hand, card selection, saves and custom deck names are preserved. Each Versus player can use a separate language.
- English is available throughout the game, including Mog’s tips, network notices, rules and help. Search all 110 cards by either name.
- Story reset uses **DELETE** in English and **BORRAR** in Spanish. Game rules, prices and rewards are unchanged.
- Android QR scanner labels follow the game. Windows setup, the launcher and iOS permission descriptions follow the system language.
- All three manuals and both Bluetooth LE guests have been updated. The iOS beta retains the startup fix. Native validation on Apple hardware remains pending.
- The 43 general tests passed. Language tests ran against packaged resources with simulated mobile services. A bilingual Versus match included reconnection and a rematch.

## 1.2.1

The HD artwork now keeps its original colors when the background changes ownership. The ear on the Fujin, Raijin card was corrected. [See the comparison](docs/capturas/colores-121.png).

The corrected iOS Beta 2 fixed a native object layout error affecting startup and Bluetooth. Packaging now checks the ARM64 layout before creating the IPA.

## 1.2.0 · Story and network play

- In Story, opponents’ cards adapt to your hand and collection within the selected difficulty.
- Bazaar cards cost 100, 300 or 600 gil. A win earns 50 gil, a 9–1 win earns 100, and a draw earns 25. Losing costs nothing. The update recalculated previous rewards once.
- The **All** trade rule shows all five opposing cards and marks which ones are new to your collection.
- Versus added Tailscale for remote matches while keeping local network play and Android-to-Android Bluetooth.
- The first iOS and iPadOS beta included Bluetooth LE add-ons for Android and Windows players joining a room hosted on iOS.
