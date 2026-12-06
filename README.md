# Bet On It

A fast, minimal game for learning the Hebrew alef-bet. A letter's name is called, and you tap the matching letter before time runs out.

**Play:** https://sxowedits.github.io/bet-on-it/

## What's in it

- Pick exactly which letters (and vowels) to practice
- Modes: Classic, Syllable sprint, Listen, Spell it, plus boss rounds every 5 levels
- Rewards: XP and levels, coins, combos, fever mode, golden questions, streaks with streak freezes, daily and weekly chests, a weekly challenge, 33 badges, and 31 word cards to collect
- Bronze, silver and gold rings on each letter as you master it
- A shop with themes, letter styles and power-ups
- Accounts with Google or email and password, or play as a guest

## How saving works

| How you play | Where progress is saved |
| --- | --- |
| Guest | In that browser only |
| Signed in | In Firebase, private to your account, on every device |

When a guest creates an account, their guest progress moves into the new account.

## Setting up accounts (Firebase)

The site works without this, in guest-only mode. To turn on accounts:

1. Create a project at https://console.firebase.google.com
2. Add a **web app** and copy its config into `firebase-config.js`
3. **Authentication › Sign-in method:** turn on **Google** and **Email/Password**
4. **Authentication › Settings › Authorized domains:** add `sxowedits.github.io` (and any custom domain)
5. **Firestore Database:** create a database, then paste the contents of `firestore.rules` into its **Rules** tab and publish

Firebase web config values are meant to be public. The Firestore rules keep each player's data private.

## Files

- `index.html`: the whole game (HTML, CSS and JavaScript in one file)
- `firebase-config.js`: Firebase settings
- `firestore.rules`: database security rules
- `fonts/`: Handjet and Rubik Spray Paint (trimmed to Hebrew), with their licenses
- `icons/`, `manifest.webmanifest`: app icons, so the game can be added to a phone's home screen

There's no build step. It's a static site served by GitHub Pages.

## Credits

- Fonts: [Noto Sans Hebrew](https://fonts.google.com/noto/specimen/Noto+Sans+Hebrew), [Noto Serif Hebrew](https://fonts.google.com/noto/specimen/Noto+Serif+Hebrew) and [Manrope](https://fonts.google.com/specimen/Manrope) via Google Fonts; [Handjet](https://fonts.google.com/specimen/Handjet) and [Rubik Spray Paint](https://fonts.google.com/specimen/Rubik+Spray+Paint), all under the SIL Open Font License
- Accounts and saving: [Firebase](https://firebase.google.com)
