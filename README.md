# Bet On It

A fast, minimal game for learning the Hebrew alef-bet. A letter's name is called, and you tap the matching letter before time runs out.

**Play:** https://sxowedits.github.io/bet-on-it/

## What's in it

- Pick exactly which letters (and vowels) to practice
- Modes: Classic, Syllable sprint, Listen, Spell it, plus boss rounds every 5 levels
- Rewards: XP and levels, coins, combos, fever mode, golden questions, streaks with streak freezes, daily and weekly chests, a weekly challenge, 33 badges, and 31 word cards to collect
- Bronze, silver and gold rings on each letter as you master it
- A shop with themes, letter styles and power-ups
- No sign-up needed: progress saves in your browser, and a transfer code moves it to another device
- Optional email and password accounts through Firebase, switched on by adding a config

## How saving works

Right now the site runs in guest mode: progress saves in each player's own browser, and nothing is sent anywhere. To move progress to another device, tap **Transfer** on the home screen, copy the code, and enter it on the other device.

If accounts are switched on later (below), signed-in players' progress is saved privately in Firebase and follows them to any device. A guest who creates an account brings their progress with them.

## Optional: turning on accounts (Firebase)

The site works fully without this. Firebase needs a Google account, so whoever owns that account sets it up:

1. Create a project at https://console.firebase.google.com
2. Add a **web app** and copy its config into `firebase-config.js`
3. **Authentication › Sign-in method:** turn on **Email/Password**
4. **Authentication › Settings › Authorized domains:** add `sxowedits.github.io` (and any custom domain)
5. **Firestore Database:** create a database, then paste the contents of `firestore.rules` into its **Rules** tab and publish

Firebase web config values are meant to be public. The Firestore rules keep each player's data private.

## Files

- `index.html`: the whole game (HTML, CSS and JavaScript in one file)
- `firebase-config.js`: Firebase settings
- `firestore.rules`: database security rules
- `handjet.woff2`, `rubik-spray.woff2`: Handjet and Rubik Spray Paint (trimmed to Hebrew), with their licenses in the `OFL-*.txt` files
- `favicon.svg`, `icon-*.png`, `apple-touch-icon.png`, `manifest.webmanifest`: app icons, so the game can be added to a phone's home screen

There's no build step. It's a static site served by GitHub Pages.

## Credits

- Fonts: [Noto Sans Hebrew](https://fonts.google.com/noto/specimen/Noto+Sans+Hebrew), [Noto Serif Hebrew](https://fonts.google.com/noto/specimen/Noto+Serif+Hebrew) and [Manrope](https://fonts.google.com/specimen/Manrope) via Google Fonts; [Handjet](https://fonts.google.com/specimen/Handjet) and [Rubik Spray Paint](https://fonts.google.com/specimen/Rubik+Spray+Paint), all under the SIL Open Font License
- Accounts and saving: [Firebase](https://firebase.google.com)
