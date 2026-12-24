<div align="center">

# BaimTheory Loader

**One-click Steam account loader and manager for Windows.**

Sign in to any Steam account instantly — no password typing, no Steam Guard codes. Keep as many accounts as you like in an encrypted vault and switch between them in a click. Optionally buy ready-to-play accounts right inside the app.

### ➡️ [Download the latest version](https://github.com/koryboyd/BaimTheory-Loader/releases/latest)

Grab `BaimTheoryLoader.exe` from the **Assets** list. Free. No install.

<br>

[![Latest release](https://img.shields.io/github/v/release/koryboyd/BaimTheory-Loader?label=version&color=e09e54)](https://github.com/koryboyd/BaimTheory-Loader/releases/latest)
[![Downloads](https://img.shields.io/github/downloads/koryboyd/BaimTheory-Loader/total?label=downloads&color=2fae69)](https://github.com/koryboyd/BaimTheory-Loader/releases)
![Platform](https://img.shields.io/badge/Windows-10%20%7C%2011-0a84ff?logo=windows&logoColor=white)
![Price](https://img.shields.io/badge/loader-free-2fae69)
[![Discord](https://img.shields.io/badge/Discord-join%20%26%20buy-5865F2?logo=discord&logoColor=white)](https://discord.gg/7F2vyGDcy4)

🔒 Only distributed here — **verify every build** on [VirusTotal](https://www.virustotal.com/gui/home/search). Your logins stay **encrypted on your own PC**.

💬 **[Join the Discord](https://discord.gg/7F2vyGDcy4)** for live stock, buying help and support.

</div>

---

## What is it?

BaimTheory Loader does two things:

1. **A multi-account loader.** Store all your Steam accounts — your own, your alts, your bought ones — in one encrypted vault. Press **Launch** and it signs Steam in to that account for you. Switching account is one click instead of signing out, typing a password and waiting for a Steam Guard code.

2. **A store (optional).** Browse and buy ready-to-play Steam accounts for popular games, pay with crypto, and the account drops straight into your vault. You never have to use the store — the loader is fully useful with accounts you already own.

> You keep control of your accounts. Logins are stored **encrypted on your own PC**, never on a server.

---

## Why people use it

- **Instant sign-in.** Launch any account without typing a password or waiting for a 2FA code.
- **Unlimited accounts, one window.** Mains, smurfs, bought accounts — all in one place, searchable and grouped.
- **Bring your own accounts.** Add accounts you already own by password or token. The store is optional.
- **Encrypted vault.** Your logins are protected on your PC and locked behind a master password or Windows Hello.
- **Never lose an account.** Automatic encrypted backups, plus cloud recovery, so you can move to a new PC or recover after reinstalling Windows.
- **Built-in Steam tools.** Steam Guard codes, trade confirmations, ban/hours checks, card idling and more — without juggling the mobile app.

---

## The multi-account loader

This is the heart of the app, and it works with any Steam account you own.

### Your vault
- Add accounts by **Steam password** or by **login token**, or import a `.maFile` for Steam Guard.
- **Groups and tags** (`main`, `smurf`, `rust`…), favourites, custom display names, and private notes stored only in your encrypted vault.
- **Powerful search.** Type in the search box or press **Ctrl+K** anywhere to jump to an account. The box understands filters like `is:ready`, `is:rejected`, `is:expiring`, `game:rust` and `tag:main`, and you can **save searches** you use often.
- **Dashboard** tiles summarise your vault at a glance — ready to launch, tokens expiring, rejected — and click a tile to open those accounts.
- **Health at a glance:** VAC/game bans, CS2 cooldowns, hours, Steam level and token expiry show on every account before you launch, kept fresh by a background check.

### Launching
- **One click to play.** The loader closes Steam if it's open and reopens it already signed in to the chosen account. Your other accounts stay saved — no password, no Steam Guard code.
- **Start a game straight away** — pick a game to auto-launch after sign-in, with per-account launch options.
- **Sign in Invisible or Online**, or start Steam in **offline mode** (after one online sign-in on that PC).
- **Auto-start accounts** — mark accounts to sign in automatically when the loader opens.
- **Rest / rotate accounts** — "rest" an account to skip it in *Launch next*, handy for rotating smurfs or cooling down after a match.
- Create a **desktop shortcut** to launch a specific account directly.

### Per-game extras
- **CS2:** copy configs and weapon loadouts between accounts, clear Workshop subscriptions, claim the weekly drop, copy your friend code, view stats on Leetify / csstats.gg.
- **Rust:** save and apply per-account Rust configs and launch options.
- **Any game:** back up and restore a game's settings (Steam userdata), or copy one account's settings to another.

---

## Steam tools

A built-in toolbox so you rarely need Steam's mobile app or extra sites:

- **Mobile authenticator** — turn an account's Steam Guard mobile authenticator on, show **live 2FA codes**, export authenticator files, and import existing `.maFile`s.
- **Sign-in approvals** — approve or deny Steam sign-in requests right from the loader, like the phone app's green tick.
- **Trading** — accept, decline, send and review trade offers, confirm them, copy your trade link, and auto-accept gifts.
- **Steam Market** — browse and manage your market activity.
- **Account pages** — change Steam name, change password, clear name history, manage Family Library Sharing and Family View, check friends status and inventory value.
- **Game tools** — per-game hours across all games, launch options, and the CS2 / Rust helpers above.
- **Idle & card farming** — idle games you choose for playtime and farm trading-card drops across your accounts, with auto-start per account.
- **Maintenance** — VAC repair, a network/connection test, an optional **DNS accelerator** (DoH + hosts, no proxy, no certificates), a hosts editor, and **ArchiSteamFarm (ASF)** integration using your vault accounts.

> Tools live under **Steam tools** and the **More ▾** menu on each account. Turn on **Show advanced tools** in Settings to reveal the full set.

---

## Other launchers

Beyond Steam, the loader can save and switch sign-ins for **22 other apps**, including Epic Games, Battle.net, EA app, Ubisoft Connect, Riot Client (VALORANT / League), GOG Galaxy, Rockstar, Jagex, Escape from Tarkov (BSG), Albion Online, Discord, Spotify and more — handy if you run multiple accounts on those too.

---

## Settings & personalisation

Make the loader fit how you play. All changes save automatically under **Settings**.

**Keep accounts safe**
- **App lock** — a separate password that locks the loader, with auto-lock after idle and a **Ctrl+L** lock hotkey.
- **Windows Hello** unlock.
- **Privacy mode** — hide login names on cards and details so you can stream or screenshare.
- **Hide from screen capture (streamproof)** — the loader window won't appear in OBS or screen recordings.
- **Clipboard auto-clear** — passwords and codes you copy are wiped from the clipboard after a short delay.

**Steam login hardening** (applied each time you sign in)
- Disable CS2 Workshop map downloads, Remote Play, Steam Cloud, and new-release news on login — faster, quieter sign-ins.

**Steam cleaner**
- **Quick Clean** or **auto-clean on unlock** clears leftover Steam data so accounts don't bleed into each other. Closes Steam first, and can clear Workshop subscriptions.

**Backups**
- Automatic encrypted backups with a backup password, a kept-copies limit, and optional **cloud backup** (encrypted on your PC, uploaded at most once a day when the vault changes).

**Appearance & behaviour**
- Light / dark theme, app language (5 languages), minimise to tray, desktop notifications (optionally combined into one notice), a recent-sales news bar, and **Show advanced tools** to reveal the cleaner, groups, bulk-select and the full tool set.
- Opt-in anonymous crash reports (never includes logins, tokens or account data).

---

## Keyboard shortcuts

| Shortcut | Action |
| --- | --- |
| **Ctrl+K** | Quick Switch — jump to any account |
| **Ctrl+L** | Lock the loader (after setting an app-lock password) |
| **Ctrl+A** | Select all accounts in the current group |
| **Ctrl+Z** | Undo an account removal (within 15 seconds) |

**Search filters:** `is:ready`, `is:rejected`, `is:expiring`, `game:rust`, `tag:main` — combine them in the search box, then save the search from **Filters**.

---

## The store (optional)

If you want a ready-to-play account instead of setting one up yourself:

- **Games:** CS2, Rust, Rainbow Six Siege, Apex Legends, ARC Raiders, Escape from Tarkov, DayZ, Battlefield 6, Modern Warfare 4, ARK Ascended, Wardogs and ROB RUN — with **live stock and prices**.
- **Pay with crypto:** SOL, USDC or USDT, **on the Solana network only**.
  > ⚠️ Never send on Ethereum (ERC20), Tron (TRC20) or BNB Chain (BEP20). Those payments cannot arrive.
- **Automatic delivery.** The account is added to your vault a few minutes after payment confirms — then it's a one-click launch like any other.
- **Warranty:** every purchase includes a **6-hour** warranty (**12 hours** if you add it at checkout) with up to **3 replacements**. Account **bans are not covered**.
- **Extras:** store credit, gifting, pre-orders and back-in-stock alerts.

> ✅ **Buying takes ~2 minutes and is covered.** Pick an account → scan the QR with your wallet → it lands in your vault automatically. Every order has a warranty with up to 3 replacements. Prices start from a few dollars.

---

## Getting started

### 1. Download & run
1. Download `BaimTheoryLoader.exe` from the **[latest release](https://github.com/koryboyd/BaimTheory-Loader/releases/latest)**.
2. Put it in its own folder and double-click it. **Don't run it as administrator.** Nothing is installed.
3. On first launch, set a **master password** (and optionally **Windows Hello**) to protect your vault.

### 2a. Add an account you already own
1. Open **My accounts → Add accounts**.
2. Sign in with the account's **Steam password** (the loader fetches a login token), or paste a `login----token` line, or import a `.maFile`.
3. Select the account and press **Launch**.

### 2b. Or buy one
1. Open **Store**, pick an account, choose quantity (tick 12-hour warranty if you want it) and **Buy**.
2. Pay the exact amount shown in SOL, USDC or USDT **on Solana** — scan the QR with your wallet.
3. The account lands in your vault automatically. Open **My accounts** and press **Launch**.

**Requirements:** Windows 10 or 11 (64-bit), with Steam installed.

---

## Make the most of it

A quick path from "installed" to "power user":

1. **Lock it down.** Set a master password, turn on **Windows Hello** and **App lock** with a short auto-lock, so a walk-away never exposes your accounts.
2. **Turn on backups.** Set a backup folder and password, enable **automatic** and **cloud** backups. Now a dead PC or fresh Windows install can't lose your accounts.
3. **Organise.** Tag accounts (`main`, `smurf`, `rust`), drop them into groups, and favourite the ones you use daily.
4. **Launch like a pro.** Press **Ctrl+K**, type a name or a filter (`game:rust`, `is:ready`), hit Enter — signed in. Pick a game to auto-start after sign-in so you go straight into the match.
5. **Stay stream-safe.** Flip on **Privacy mode** and **Hide from screen capture** before you go live.
6. **Keep accounts healthy.** Let the background sign-in check run; sort by **expiring** or **rejected** from the Dashboard and refresh tokens before they bite.
7. **Run advanced tools.** Enable **Show advanced tools** for the cleaner, bulk-select and the full Steam toolbox (authenticator, trading, ASF, idling).

---

## Backups & moving to a new PC

- **Automatic backups** keep an encrypted copy of your vault so you never lose your accounts.
- **Export/Import encrypted vault** (`.btvault`) to move everything to a new PC.
- **Cloud recovery** lets you restore your vault with a recovery code after a reinstall.

> Keep your `.btvault` file, your backup password and your recovery code safe. Anyone who has them can open your vault.

---

## Security & privacy

- Your account logins are stored **encrypted on your PC**, protected with Windows DPAPI and your master password — never uploaded to a server.
- Lock the app with a **master password** or **Windows Hello**, with a lock hotkey and a privacy mode that hides logins.
- Store purchases pass briefly through the backend only so the paid order can be delivered to your vault; usable login data is removed afterwards.
- Logs never contain your passwords or tokens.

**Golden rule:** never share your vault file, backup password, recovery code, or an account's `login----token` with anyone. They work like a password.

---

## Updates

The loader updates itself. Every update is verified against our signing keys and an exact file hash before it installs, so you always run a genuine build.

---

## Is it safe? Verify every download

BaimTheory Loader is distributed **only** from this GitHub page and its [Releases](https://github.com/koryboyd/BaimTheory-Loader/releases). Don't trust copies from anywhere else.

- **Scan it yourself.** Every release lists the file's **SHA-256**. Paste that hash into [VirusTotal](https://www.virustotal.com/gui/home/search), or upload the `.exe` directly, to see the scan.
- **Check the hash matches.** In PowerShell: `Get-FileHash .\BaimTheoryLoader.exe` — it must match the value in the release notes.
- **Verified updates.** The loader only installs updates that match our signing keys and an exact file hash, so you always run a genuine build.

### "Windows protected your PC"

The app isn't code-signed yet, so Windows **SmartScreen** may warn you the first time you run it. Click **More info → Run anyway** — after you've confirmed the SHA-256 above.

---

## FAQ

**Is it free?** Yes. The loader and all its tools are free. You only pay if you choose to buy an account in the store.

**Do I have to buy accounts to use it?** No. It's a full multi-account loader for accounts you already own.

**Does it need my Steam password every time?** No. It stores a login token, so after the first sign-in it launches without a password or Steam Guard prompt.

**Is my Steam password safe?** It's encrypted locally on your PC and never sent to us. You can also add accounts by token and never enter a password at all.

**Can I use it on multiple PCs?** Yes — export your encrypted vault or use cloud recovery to bring your accounts to another PC.

**Does it work with VAC / is it a cheat?** No. It's an account manager and sign-in helper. It doesn't touch any game's anti-cheat.

---

## Support

- 💬 **[Discord](https://discord.gg/7F2vyGDcy4)** — fastest help, live stock and buying support.
- 🐛 **[Open an issue](https://github.com/koryboyd/BaimTheory-Loader/issues)** for bugs and feature requests.
- Or use **Help & support** inside the loader.

*This repository hosts the official BaimTheory Loader download and release notes.*
