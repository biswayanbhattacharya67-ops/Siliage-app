# Sillage – install it on your phone

This folder is the full app, set up to work offline and to use Claude for AI suggestions.

## What's inside
- `index.html` – the app
- `sw.js` – keeps the app working with no internet
- `manifest.webmanifest` and `icons/` – let your phone install it with its own icon

## 1. Put it online once (free)
The phone needs to load the app from a web address (https) one time. After that it runs offline.
Opening `index.html` straight from your files won't work for installing.

**Easiest: Netlify Drop (from a computer)**
1. Go to app.netlify.com/drop
2. Drag this whole `sillage` folder onto the page.
3. You get a link like `https://something.netlify.app`. Make a free account to keep it.

**Or: GitHub Pages**
1. Create a new public repository and upload everything in this folder.
2. Settings → Pages → Branch: `main`, folder `/ (root)` → Save.
3. Your app is at `https://<your-username>.github.io/<repo-name>/`.

## 2. Install it
- **Android (Chrome):** open your link → menu (⋮) → *Install app* / *Add to Home screen*.
- **iPhone (Safari):** open your link → Share → *Add to Home Screen*.

Open it once while online so it saves itself. From then on it opens with no internet.

## 3. Move your data from the Claude version
In the version inside Claude: Profile → *Back up everything*.
In the installed app: Profile → *Restore from a backup* and pick that file.
(Photos aren't in backups; add them again from each fragrance's edit page.)

## 4. Turn on the AI feature
1. Go to platform.claude.com, sign in, then Settings → API keys → *Create key*. Copy it (starts with `sk-ant-`); it's shown only once.
2. Add a little credit under Billing. API use is paid per request and separate from a Claude.ai subscription. Each suggestion is one short request.
3. In the app: Profile → Claude AI → paste the key → *Test connection*.

The key is stored only on your phone, inside the app. It's sent only to Anthropic, never included in backups.
Because the app calls Claude straight from your phone, keep the link to yourself, and don't put a key into a copy you share with others.
If a key is ever exposed, delete it in the Console and make a new one.

## What works offline
Everything: shelf, adding and editing bottles, photos, wear log, spray history, testing and ratings, wishlist, clone map, matrix, family balance, backups.

Needs internet: AI similar-scent suggestions and live weather (you can always tap Hot, Mild, Cold or Rainy yourself).

## Updating the app later
Replace `index.html` on your host, and change `VERSION` at the top of `sw.js` (for example to `sillage-v1.2`).
The installed app picks up the new version the next time it opens online. Your data stays on the phone.

## Optional: a real Android app file
Paste your app's link into PWABuilder (pwabuilder.com) and choose Android to get a package you can install or publish to the Play Store.
