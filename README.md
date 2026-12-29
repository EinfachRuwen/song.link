<p align="center"><b>English</b> · <a href="README.de.md">Deutsch</a></p>

<p align="center">
  <img src="assets/logo.svg" alt="song.link logo" width="96" height="96">
</p>

<h1 align="center">song.link</h1>

<p align="center"><b>One song link in, links for every streaming service out.</b></p>

<p align="center">
  <a href="LICENSE"><img src="https://img.shields.io/github/license/EinfachRuwen/song.link?style=flat-square" alt="License"></a>
  <img src="https://img.shields.io/github/languages/top/EinfachRuwen/song.link?style=flat-square" alt="Top language">
  <a href="https://github.com/EinfachRuwen/song.link/commits"><img src="https://img.shields.io/github/last-commit/EinfachRuwen/song.link?style=flat-square" alt="Last commit"></a>
</p>

<p align="center">
  <a href="https://soli.by0.link"><b>▶ Open</b></a>
</p>

## How it works

Paste a link to a song from one streaming service. The app asks the public [Odesli (song.link)](https://odesli.co) API for the same track on every other platform it knows and shows them as a list, with title, artist, album and cover art. Copy a link with one tap or open it directly.

## Features

| Feature | Details |
|---|---|
| 🔗 **One link in, all links out** | Every platform the Odesli API returns for the track |
| 🎨 **Track details** | Title, artist, album and cover art |
| 📋 **Copy or open** | Copy button and direct link for each platform |
| 🌗 **Dark mode** | A toggle that remembers your choice |
| ✨ **Motion** | Animated title, loading animation and transitions with Framer Motion |

> [!NOTE]
> This is an independent front end and is not affiliated with Odesli or song.link.

## Run it locally

```bash
git clone https://github.com/EinfachRuwen/song.link.git
cd song.link
npm install
npm run dev       # http://localhost:3000
```

No API key is needed. `npm run build` and `npm start` create and serve a production build.

## Tech stack

Next.js 14 · React 18 · TypeScript · Tailwind CSS · shadcn/ui (Radix) · Framer Motion · built with v0 and ChatGPT

## License

[MIT](LICENSE)

---

<p align="center"><sub>Like it? You can <a href="https://ko-fi.com/ruwig">support me on Ko-fi</a> ☕</sub></p>
