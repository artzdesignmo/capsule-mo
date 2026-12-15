# Capsule Mo — Pocket Time Capsule Studio

**Seal a letter to the future. Open it on the day you choose.**

Capsule Mo is a pocket time capsule studio: write a letter to your future self (or someone else), pick an opening date, and seal it behind a wax stamp. A live countdown ticks down to the day it opens. Add a passphrase and the letter is really encrypted — AES-256-GCM, derived with PBKDF2 — before it is stored or shared. Everything runs in your browser; nothing is uploaded anywhere.

**Live demo:** https://openx-mo.vercel.app/capsule-mo/

![Capsule Mo](screenshot.png)

## What it does

- **Seal a capsule** — title, recipient, letter (up to 4,000 characters), and an opening date: 1 month / 6 months / 1 / 3 / 5 years, or any custom date. Four wax-sealed envelope themes: Classic, Midnight, Sakura, Neon.
- **Real encryption, optional** — with a passphrase, the letter is encrypted with AES-256-GCM (PBKDF2-SHA-256, 150,000 iterations) before it touches storage or a share link. Only the passphrase opens it; a wrong one fails loudly. Without a passphrase the capsule is sealed by the date only — and the app says so, honestly.
- **Live countdown** — every sealed capsule shows days / hours / minutes / seconds ticking down, on the shelf and in the stats bar.
- **3D envelope carousel** — the shelf is a draggable arc of envelopes, Mountain Grey Lab-showcase style: drag, swipe, arrow keys, dots or ‹ › buttons; the centre envelope faces you front-on while the others turn away, droop and fade. Tap a side envelope to bring it forward, tap again to open it.
- **Public wall (Google Form + Sheet)** — a second tab beside your shelf. Anyone can submit a capsule through the in-app form (Capsule Mo styled, no Google Form UI) — it posts straight to the linked Google Form's response endpoint, so submissions land in the Sheet. The Google Form link stays as a fallback in the wall settings. Only rows you mark `Approved = TRUE` appear on the wall. The wall reads the public Sheet directly (no server, no key). Wall letters are public by design and never encrypted — keep private words on your own shelf.
- **The opening moment** — on the day, the envelope flap flips open, the letter slides out, and confetti bursts. Opening early is possible (it is a promise, not a vault) — the app tells you the moment is the point.
- **Shareable capsules** — one link carries the whole sealed capsule (`#capsule=…`): the recipient sees the same countdown and the same passphrase gate. No account, no server.
- **Letter PNG export** — the opened letter rendered as a shareable card (free 1024 px, Pro 2048 px).
- **Backup & restore** — export all capsules as JSON, restore them later (Pro).
- **Mountain Grey Lab design system** — Dela Gothic One titles, English default with EN / 繁中 toggle, white / light-silver / black themes saved in localStorage, monochrome silver-grey icons, and a Buy Me a Coffee link.

## Free vs Pro

| | Free | MGL Pro |
|---|---|---|
| Capsules | 3 | Unlimited |
| Envelope themes | Classic | + Midnight, Sakura, Neon |
| Passphrase encryption | ✓ | ✓ |
| Share links | ✓ | ✓ |
| Letter PNG export | 1024 px | 2048 px |
| JSON backup & restore | — | ✓ |

One Pro key unlocks every Mountain Grey Lab tool. Monthly US$9.99 · Yearly US$88 · Lifetime US$166.

## Public wall setup

1. Create a Google Form with these questions: **Title** (short text), **To** (short text), **Message** (paragraph), **Open date** (date), **Theme** (multiple choice: Classic / Midnight / Sakura / Neon, optional).
2. In the Form's Responses tab, link responses to a Google Sheet.
3. In the Sheet, add a column headed **Approved**. Mark `TRUE` on the rows you want to publish.
4. Share the Sheet as **Anyone with the link can view** (the app reads it with no sign-in).
5. The wall ships already connected — the owner's Sheet ID and form link are baked in as defaults, so the Public wall tab reads the Sheet live with no setup. In ⚙️ you can point it at a different Sheet/Form, or clear the Sheet ID to go back to the demo entries. The in-app submit form posts to the configured form (its question entry IDs are baked into the app for the default form).

Until a Sheet is connected, the wall shows two clearly-labelled demo entries.

**How the in-app submit works:** the form posts `application/x-www-form-urlencoded` to the Google Form's `/formResponse` endpoint (`entry.<id>` per question, date as `_year` / `_month` / `_day`). No sign-in, no key, no server. Verified end-to-end: a test post landed in the Form with all five answers mapped correctly.

## Honest limits

- **The date lock is a ritual, not a vault.** The passphrase is real cryptography; the date is a promise you make to yourself. Anyone with the link (and the passphrase, if you set one) can open a capsule early. Capsule Mo never pretends otherwise.
- **No server, no recovery.** Capsules live in your browser's localStorage (or inside a share link). Clear the browser data without a backup and they are gone. Forget a passphrase and the letter is unrecoverable — by design.
- **Share links are long.** The sealed letter travels inside the URL hash, so very long letters make very long links. Keep letters short if you plan to share them.
- **Wall submissions pass through Google Forms.** The in-app form posts to the Form's public response endpoint (no sign-in, no key). The Form stores every submission — only rows you approve appear on the wall, but do check the Form's Responses tab for spam.

## How it works

1. **Compose** — tap ☰, write your letter, pick an opening date and an envelope.
2. **Seal** — optionally add a passphrase. The letter is encrypted in your browser with WebCrypto (`PBKDF2 → AES-GCM-256`) before it is stored.
3. **Wait** — the shelf counts down, live, to the opening day.
4. **Open** — on the day, tap the capsule: the wax seal breaks, the letter slides out, confetti falls.
5. **Share** — copy a capsule link and send it to someone. They get the same countdown, and must know the passphrase if you set one.

## Run it locally

Open `index.html` in any modern browser — no build step, no dependencies, no network calls except the optional Google Fonts link (the app falls back to system fonts offline).

```bash
# or serve it:
python3 -m http.server 8000
# → http://localhost:8000/
```

## Support

These open-source Mo projects are built in the open and free to use.
If one of them saved you time or made you smile, you can support the next build:

**[Buy Me a Coffee — @whynotartmoney](https://buymeacoffee.com/whynotartmoney)**

Support is optional and never gates any feature.
