<div align="center">

<img src="assets/favicon.png" width="96" alt="QuranPedia logo">

# QuranPedia Landing Page

**الموسوعة القرآنية بلغات العالم** — the Quran encyclopedia in your language.

A static, bilingual (Arabic / English) landing page that lets visitors pick a language and download the matching **Quran Pedia** mobile app from Google Play or the App Store.

<img src="docs/preview.png" width="780" alt="Landing page hero preview">

</div>

## What is this?

QuranPedia is a family of Quran encyclopedia apps, one per language. This repo is the single marketing page that links them all together:

- A hero section with floating phone mockups and a download call-to-action.
- A **"Choose your language"** grid: one card per app, each with its icon, a short Arabic blurb (for Arabic-speaking visitors), a description in the app's own language, screenshots, and **Google Play** / **App Store** buttons.
- The Arabic app is featured as a full-width main card; the Africa app shows a scrolling strip of its supported languages.
- Dark green and gold design, scroll-reveal animations, light pointer parallax (disabled with `prefers-reduced-motion`), RTL-aware.

## The apps

| Icon | Language | Google Play package |
|:-:|---|---|
| <img src="assets/icons/ar.jpg" width="48" height="48" alt="العربية"> | العربية | [`com.osoulcenter.quranpedia`](https://play.google.com/store/apps/details?id=com.osoulcenter.quranpedia) |
| <img src="assets/icons/en.jpg" width="48" height="48" alt="Africa"> | Africa | [`com.osoulcenter.pediaafrica`](https://play.google.com/store/apps/details?id=com.osoulcenter.pediaafrica) |
| <img src="assets/icons/hi.jpg" width="48" height="48" alt="हिन्दी"> | हिन्दी | [`com.osoulcenter.pediaindia`](https://play.google.com/store/apps/details?id=com.osoulcenter.pediaindia) |
| <img src="assets/icons/es.jpg" width="48" height="48" alt="Español"> | Español | [`com.osoulcenter.pediaspaniol`](https://play.google.com/store/apps/details?id=com.osoulcenter.pediaspaniol) |
| <img src="assets/icons/pt.jpg" width="48" height="48" alt="Português"> | Português | [`com.osoulcenter.pediaportogues`](https://play.google.com/store/apps/details?id=com.osoulcenter.pediaportogues) |
| <img src="assets/icons/zh.jpg" width="48" height="48" alt="中文"> | 中文 | [`com.osoulcenter.pediachinese`](https://play.google.com/store/apps/details?id=com.osoulcenter.pediachinese) |
| <img src="assets/icons/th.jpg" width="48" height="48" alt="ไทย"> | ไทย | [`com.osoulcenter.pediathai`](https://play.google.com/store/apps/details?id=com.osoulcenter.pediathai) |
| <img src="assets/icons/fil.jpg" width="48" height="48" alt="Filipino"> | Filipino | [`com.osoulcenter.pediafilipino`](https://play.google.com/store/apps/details?id=com.osoulcenter.pediafilipino) |
| <img src="assets/icons/ms.jpg" width="48" height="48" alt="Bahasa Melayu"> | Bahasa Melayu | [`com.osoulcenter.pediamalysi`](https://play.google.com/store/apps/details?id=com.osoulcenter.pediamalysi) |

The Africa app covers Kiswahili, Hausa, Amharic, Afaan Oromoo, Somali, Yorùbá, Luganda, English and Arabic.

## Screenshots

<p align="center">
<img src="assets/shots/ar-1.jpg" width="19%" alt="">
<img src="assets/shots/en-2.jpg" width="19%" alt="">
<img src="assets/shots/zh-3.jpg" width="19%" alt="">
<img src="assets/shots/th-4.jpg" width="19%" alt="">
<img src="assets/shots/es-5.jpg" width="19%" alt="">
</p>

## Project structure

```
.
├── index.html          # the whole site: markup, CSS and JS in one file
├── assets/
│   ├── favicon.png     # favicon / apple-touch-icon
│   ├── icons/          # app icons, one per language ({k}.jpg)
│   └── shots/          # app screenshots ({k}-1.jpg … {k}-6.jpg)
└── docs/
    └── preview.png     # image used in this README
```

Language keys: `ar`, `en` (Africa), `hi`, `es`, `pt`, `zh`, `th`, `fil`.

## Run locally

No build step, no dependencies. Serve the folder with any static server:

```bash
python3 -m http.server 8000
# open http://localhost:8000
```

## Editing content

All app data lives in the `apps` array inside the `<script>` at the bottom of [`index.html`](index.html). Each entry has:

| Field | Meaning |
|---|---|
| `k` | language key, used for icon and screenshot file names |
| `dir` | text direction of the card (`rtl` / `ltr`) |
| `lang` | language name shown as the card title |
| `ar` | short Arabic description, shown above the native one (omit for the Arabic card) |
| `tag` | description in the app's own language |
| `gp` | Google Play package suffix (appended to `com.osoulcenter.`) |
| `ios` | full App Store URL |
| `chips` | optional scrolling list of languages (used by the Africa card) |

To add a language: drop `assets/icons/<k>.jpg` and `assets/shots/<k>-2.jpg … -5.jpg`, then add an entry to `apps`.

## Tech

Plain HTML, CSS and vanilla JavaScript. Fonts (Readex Pro, Noto Sans Devanagari / Thai / SC) load from Google Fonts. Fully static, so it deploys anywhere (GitHub Pages, Netlify, any bucket).
