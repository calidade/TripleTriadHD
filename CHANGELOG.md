# Triple Triad HD · Changelog

[Español](CAMBIOS.md) · [Home](README.en.md)

## 1.2.3 · Story milestones and update notifications

[Android and Windows](https://github.com/calidade/TripleTriadHD/releases/tag/v1.2.3) · [iOS and Bluetooth LE guests](https://github.com/calidade/TripleTriadHD/releases/tag/v1.2.3-ios-beta.1)

- A tester reported an error in the “Total domination” milestone. We removed it because it required a 10–0 win, which is impossible on the standard board. You can earn all **13 remaining milestones** without resetting Story. Your cards, decks and gil carry over.
- The menu now flags newer GitHub releases for your platform. Use **Settings → Check for updates** to check your installed version and open the release page for a manual download.
- Updated screenshots, bilingual manuals and both Bluetooth LE add-ons.

## 1.2.2 · English and Spanish

[Android and Windows](https://github.com/calidade/TripleTriadHD/releases/tag/v1.2.2) · [iOS and Bluetooth LE guests](https://github.com/calidade/TripleTriadHD/releases/tag/v1.2.2-ios-beta.1)

- Switch languages instantly in Settings or Story settings. The current turn, hand, card selection, saves and custom deck names are preserved. Each Versus player can use a separate language.
- English is available throughout the game, including Mog’s tips, network notices, rules and help. Search all 110 cards by either name.
- Story reset uses **DELETE** in English and **BORRAR** in Spanish. Game rules, prices and rewards are unchanged.
- Android QR scanner labels follow the game. Windows setup, the launcher and iOS permission descriptions follow the system language.
- All three manuals and both Bluetooth LE guests have been updated. The iOS beta retains the startup fix. Native validation on Apple hardware remains pending.
- The 43 general tests passed. Language tests ran against packaged resources with simulated mobile services. A bilingual Versus match included reconnection and a rematch.

## 1.2.1

The HD artwork now keeps its original colors when the background changes ownership. The ear on the Fujin, Raijin card was corrected. [See the comparison](docs/capturas/colores-121.png).

The corrected iOS Beta 2 fixed a native object layout error affecting startup and Bluetooth. Packaging now checks the ARM64 layout before creating the IPA.
