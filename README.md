# exhale

A free, calm website for busy high school students: a place to breathe, unwind, and reset between studying.
No ads, no accounts, no cookies. Everything runs in the visitor's own browser.

**Live at https://exhalebetween.com.** It can also be installed as an app on phones and computers.

Plain HTML, CSS, and JavaScript. No frameworks, no build step, no server.

---

## 1. Look at it on your computer

Double-click `index.html`. That's it. Every page works this way.

> Two things only work from a real web address (not a double-clicked file): installing it as an app / offline mode,
> and real audio files in `audio/`. To test those on your computer, open Terminal in this folder and run
> `python3 -m http.server`, then visit http://localhost:8000.

---

## 2. What's where

`LICENSE`: all rights reserved (see the Copyright section).

```
exhale/
├── index.html              Home page (welcome + activity bubbles)
├── css/
│   ├── base.css            Colors, font, nav, footer, buttons. Used by EVERY page
│   ├── home.css            The bubble buttons
│   └── pages.css           Resources, About + Privacy pages
├── js/
│   ├── main.js             Tiny shared helpers (reduced motion, turns on the app/offline mode)
│   ├── chime.js            Soft bell sound (breathing, body scan, stretches, timer)
│   └── count.js            Anonymous visit counter (GoatCounter), stored here, not loaded from outside
├── fonts/                  Manrope font, stored on the site so visitors never contact Google
├── activities/
│   ├── breathing/          Box breathing
│   ├── mind-jar/           Mind jar (canvas + mini physics)
│   ├── unsent-letter/      Unsent letter
│   ├── grounding/          5-4-3-2-1
│   ├── body-scan/          Body scan
│   ├── stretches/          Desk stretches (edit stretches-data.js)
│   └── sounds/             Ambient sound mixer
├── timer/                  Study timer
├── journal/                Journal (+ prompts.js, pdf-maker.js)
├── resources/              "Need to talk to someone?"
├── about/                  About (your note)
├── privacy/                Privacy policy (for teens and parents; Google Play needs it too)
├── audio/                  (optional) real sound recordings, see audio/README.txt
├── manifest.webmanifest    App name, colors, and icons (makes it installable)
├── sw.js                   Offline mode: saves the site on the device
├── icon-192.png, icon-512.png, icon-maskable-512.png   App icons
├── apple-touch-icon.png    Icon when saved to an iPhone home screen
├── favicon.svg             Browser tab icon
├── og-image.png            Preview picture when the link is shared
├── CNAME                   Tells GitHub to use exhalebetween.com (don't delete!)
├── sitemap.xml + robots.txt   For Google
└── README.md               This file
```

Every activity folder has its own `index.html` (the page), a `.css` file (its look), and a `.js` file (what it does).
Every file has comments explaining what each part does.

---

## 3. Easy things to change

| I want to… | Edit this |
|---|---|
| Change the colors | The top of `css/base.css` (the `:root` section). The current palette is **"Moonlit"**: midnight blue fading to a soft mauve (`--horizon`) at the bottom. Also update `theme-color` in each page's `<head>` and in `manifest.webmanifest`, and remake the icons and `og-image.png`. |
| Change the welcome words | `index.html` |
| Add or change journal prompts | `journal/prompts.js` |
| Change the body scan words or timing | The `AREAS` list in `activities/body-scan/body-scan.js` |
| Add a stretch or a routine | `activities/stretches/stretches-data.js` |
| Change the grounding wording | The `STEPS` list in `activities/grounding/grounding.js` |
| Change the break ideas in the timer | `BREAK_IDEAS` in `timer/timer.js` |
| Use a real rain or ocean recording | See `audio/README.txt` |
| Change your About note | `about/index.html` |
| Add a new page or file | Also add it to the `FILES` list in `sw.js` (so it works offline), and to `sitemap.xml` if it's a page. |

---

## 4. Updating the live site

The site is hosted free on **GitHub Pages** (repository `exhale`), at the custom domain **exhalebetween.com**.

1. Change files on your computer.
2. **If you changed anything at all, open `sw.js` and bump `VERSION`** (for example `exhale-v5` → `exhale-v6`; it's `exhale-v5` as of 2026-11-28).
   This tells installed apps to save the new version.
3. On GitHub, go to the repository → **Add file → Upload files** → drag in the changed files
   (or select everything inside the `exhale` folder; GitHub replaces the old ones) → **Commit changes**.
4. Wait 1–2 minutes, then open exhalebetween.com. Phones show the update the next time the app is opened with internet.

*Tip: upload a folder's files by dragging the folder itself, so they land in the right place. After uploading,
open one changed file on GitHub to check it really was replaced.*

---

## 5. How it's set up (for reference)

**Domain: exhalebetween.com**
- Registered at **Porkbun**, with auto-renew on. It renews in **Nov 2027**. 2FA is on.
- DNS records at Porkbun:
  - 4 **A** records (host empty): `185.199.108.153`, `185.199.109.153`, `185.199.110.153`, `185.199.111.153`
  - **CNAME** `www` → `oliviainaloha11-dev.github.io`
  - a **TXT** record for Google Search Console verification
  - Keep the email (MX) records.
- On GitHub, go to **Settings → Pages**: the custom domain is `exhalebetween.com`, and **Enforce HTTPS** is on.

**Google Search Console**
- The property type is **Domain** (`exhalebetween.com`), verified with the TXT record above.
- The sitemap was submitted as the full address: `https://exhalebetween.com/sitemap.xml`. The short version shows "invalid".
- New sites take a few days to a few weeks to appear in Google.

**Visit counter: GoatCounter** (code `exhalebetween`)
- The dashboard is at **exhalebetween.goatcounter.com**.
- It counts page views only: no cookies, no IP addresses stored, nothing anyone types.
- **Where visits come from:** add `?ref=` to a link to label it. The installed app already uses `?ref=app`.
  For example, `https://exhalebetween.com/?ref=library` shows up as "library" under Top referrers.
- **Ignore your own visits:** on each of your devices, open `https://exhalebetween.com/#toggle-goatcounter` once.
- New sites get some automatic visits from bots, so count real reach from the day you first shared the link.

**Google Play (later)**
- A parent creates the Play Console account ($25, ID check).
- Package the site with PWABuilder.
- Run a closed test with 12+ testers for 14 days.
- The Privacy page is already done.

---

## 6. Before sharing it somewhere new
- [ ] Double-check the crisis line info on the Resources page is still current
      (988lifeline.org and crisistextline.org).
- [ ] Try the page you changed on your phone.
- [ ] Share the link with a friend and see if the preview picture shows up.

---

## Copyright
© 2026 Olivia · Chill Nook Studio. **All rights reserved.** See `LICENSE`. Exceptions: the Manrope font (SIL OFL 1.1) and `js/count.js` (GoatCounter, ISC) keep their own licenses.
- The homepage has a maker credit above the heading: "made by **Olivia** · Chill Nook Studio", which links to https://chillnookstudio.github.io/ so flyer/QR visitors can find the other projects. Its style is `.made-by` in `css/home.css`.
- Every page footer shows the © line, linked to the studio homepage.
- The student chose this on purpose: no "ask to reuse" note and no open license. Don't add either unless they ask.

## Privacy (what the site actually does)
- **Nothing anyone writes ever leaves their device.** There are no accounts, no ads, no cookies, and no server.
- **Saved on the visitor's own device only:**
  - the journal draft, under `exhale.journal.draft`. It's skipped completely if the visitor turns off "Save my draft on this device".
  - that on/off choice, under `exhale.journal.nosave`
  - timer settings, under `exhale.timer.settings`
- The mind jar and unsent letter save nothing.
- **The only thing sent anywhere** is an anonymous page-view count to GoatCounter: page, title, referrer and screen size.
- **The font is stored on the site itself**, so visitors never contact Google.
- **A security rule (CSP)** on every page blocks the site from loading anything from, or sending anything to, any other website. The only exception is the counter.
- The full policy, written for teens and parents, is at `privacy/index.html`.
