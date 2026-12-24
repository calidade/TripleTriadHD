# Triple Triad HD · Changelog

[Español](CAMBIOS.md) · [Home](README.en.md)

## What’s new in 1.2.4

- iOS and iPadOS are stable following successful gameplay tests. The same IPA and Bluetooth add-ons are now distributed alongside Android and Windows. Personal signing is still required.

- **Portable saves** · Export and import your progress in Settings.
- **Versus** · The host can enable One, Diff, Direct or All. Both players use Story decks and the guest must accept again after rule changes. Trades permanently affect both collections. No duplicates or gil rewards. In One and Diff, the winner has 30 seconds to pick before the strongest cards are selected automatically.
- **Rematch** · Return to the same room with the same code, rules and scoreboard. Change decks or replace lost cards. Unfinished games do not trade cards. After a match, wait until both devices finish saving before leaving.
- **Music** · Blue Fields plays in menus. Shuffle or Boogie continues after losses and draws. The Winner plays once on victory, then Boogie returns if the board is still open. Audio recovery after screen lock has been revised.

## 1.2.3 · Story milestones and update notifications

[Android and Windows](https://github.com/calidade/TripleTriadHD/releases/tag/v1.2.3) · [iOS and Bluetooth LE guests](https://github.com/calidade/TripleTriadHD/releases/tag/v1.2.3-ios-beta.1)

- A tester reported an error in the “Total domination” milestone. We removed it because it required a 10–0 win, which is impossible on the standard board. You can earn all **13 remaining milestones** without resetting Story. Your cards, decks and gil carry over.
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
