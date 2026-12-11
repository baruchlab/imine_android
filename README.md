# iMine

> *"It is not possible to win at iMine, you can only survive as long as you can."*

iMine is an experimental art-game about **conflict minerals**: you play a miner
digging tantalum - one of the precious ingredients of the phone you are
holding. Dig with pickaxe swings, get paid a few cents, try not to get robbed
or killed. The minerals you mine are worth far more than you will ever see.

Originally released in 2010 as a PhoneGap app backed by a PHP server
(i-mine.org). This repository is the **2026 offline restoration**: the whole
game - accounts, paydays, death rolls, saves - now runs entirely in the
browser or in a Capacitor WebView. No server needed, ever again.

## Play

| Where | How |
|---|---|
| In a browser | serve the `www/` folder statically (e.g. GitHub Pages) or just open `www/index.html` |
| On Android | build the APK below |

## Features

- **Named miners** - save & exit, resume by name ("already mining!")
- **Shake or tap** to dig (devicemotion with tap fallback)
- **Shovel upgrade** ($1 → 5g/dig) - swaps in the Johannesburg-presentation miner artwork
- **Mineral prices** - tin / tantalum / tungsten references + live gold (gold-api.com)
- **Value mined & exploitation rate** - the running gap between what you dig and what you keep
- **About screen** - the original project's story, credits and license

## Build the Android APK

### Option A - let GitHub Actions build it (no Android Studio needed)

Every push to `main` runs `.github/workflows/build-apk.yml` and uploads
`imine-debug-apk` as a workflow artifact (Actions → latest run → Artifacts).
Download, send to your phone, install. Done.

### Option B - Android Studio locally

See the full guide in the commit history / docs: install Node.js + Android
Studio, then:

```sh
npm install
npx cap add android
npx cap sync android
npx cap open android   # Run on a phone, or Build > Generate Signed Bundle/APK
```

### Signed releases

Tag a version (`git tag v1.0.0 && git push --tags`) and
`.github/workflows/release-apk.yml` builds, signs and attaches the APK to a
GitHub Release. Requires these repository secrets (Settings → Secrets):

| Secret | How to get it |
|---|---|
| `KEYSTORE_B64` | `base64 -w0 imine.keystore` |
| `KEYSTORE_PASSWORD`, `KEY_PASSWORD`, `KEYSTORE_ALIAS` | from when you created the keystore |

⚠️ Back up your keystore. Losing it means no updates for installed users, ever.

- **Survival mode (v2)** - piece-rate pay at a volatile, exploitative daily price; food bill every 5-minute game-day; miss it and malnourishment eats your strength until you can't dig - then you die


## Theory

The game's economy is the argument. See Baruch Gottlieb's essay
[The Materiality of Digital Utopias](docs/materiality-of-digital-utopias.md)
(ISEA 2011, Istanbul): *"ethical values are inscribed in our hardware."*


See also: [The Economics of iMine](docs/the-economics-of-imine.md) — the game's economy, its omissions, and the hardware of its own restoration (2026).


## What's new in v2.0.0

**The networked world.** Every miner can join the global ledger: names are forever (first come, first served - the 2010 rule), grams dug and status sync on every dig, death is permanent and world-visible. The landing screen's **the world** shows the live cumulative tally, the top miners, and a world map of everyone who opted in (approximate location only; participation is consent-based). Data lives in a Supabase project; the game still runs fully offline without it.

## Credits

iMine is made by **Baruch Gottlieb**, **Horacio González Diéguez** & **Cocomoya**.
Supported by LABoral, Transnational Temps, vhplab, guifinet, Birdmovil;
extra math help from Axel Hunstock and Juan José Pezzutti.

2026 restoration from the original APK and a recovered i-mine.org cache.
Shovel miner artwork: Johannesburg presentation version.

## License

[Peer-Production License](LICENSE) (non-commercial, copyleft, since 2012).
This excludes distribution via F-Droid; direct APK sideloading is the intended
distribution channel.

## Updating the installed app

The APK checks GitHub Releases on startup; if a newer tag exists, a red bar
offers the update (install confirmation always comes from Android itself).
To ship an update: bump `APP_VERSION` (top of the game's script), then
`git tag v1.0.1 && git push --tags` - the release workflow builds, signs and
attaches the new APK, and installed apps will advertise it.

Signature continuity matters: after the first install signed with the release
keystore, every later build must use the same keystore, or Android refuses the
overwrite (and uninstalling loses players' saves).
