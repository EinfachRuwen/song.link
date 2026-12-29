<p align="center"><a href="README.md">English</a> · <b>Deutsch</b></p>

<p align="center">
  <img src="assets/logo.svg" alt="Logo von song.link" width="96" height="96">
</p>

<h1 align="center">song.link</h1>

<p align="center"><b>Ein Song-Link rein, Links für alle Streamingdienste raus.</b></p>

<p align="center">
  <a href="LICENSE"><img src="https://img.shields.io/github/license/EinfachRuwen/song.link?style=flat-square" alt="License"></a>
  <img src="https://img.shields.io/github/languages/top/EinfachRuwen/song.link?style=flat-square" alt="Top language">
  <a href="https://github.com/EinfachRuwen/song.link/commits"><img src="https://img.shields.io/github/last-commit/EinfachRuwen/song.link?style=flat-square" alt="Last commit"></a>
</p>

<p align="center">
  <a href="https://soli.by0.link"><b>▶ Öffnen</b></a>
</p>

## So funktioniert's

Füge den Link zu einem Song von einem Streamingdienst ein. Die App fragt bei der öffentlichen API von [Odesli (song.link)](https://odesli.co) nach demselben Titel auf allen anderen Plattformen, die sie kennt, und zeigt sie als Liste an, mit Titel, Interpret, Album und Cover. Einen Link kopierst du mit einem Tipp oder öffnest ihn direkt.

## Funktionen

| Funktion | Details |
|---|---|
| 🔗 **Ein Link rein, alle Links raus** | Jede Plattform, die die Odesli-API für den Titel liefert |
| 🎨 **Titeldetails** | Titel, Interpret, Album und Cover |
| 📋 **Kopieren oder öffnen** | Kopier-Knopf und direkter Link für jede Plattform |
| 🌗 **Dunkelmodus** | Ein Schalter, der sich deine Wahl merkt |
| ✨ **Animationen** | Animierter Titel, Ladeanimation und Übergänge mit Framer Motion |

> [!NOTE]
> Das ist eine unabhängige Oberfläche und steht in keiner Verbindung zu Odesli oder song.link.

## Lokal starten

```bash
git clone https://github.com/EinfachRuwen/song.link.git
cd song.link
npm install
npm run dev       # http://localhost:3000
```

Ein API-Schlüssel ist nicht nötig. `npm run build` und `npm start` erstellen einen Produktions-Build und liefern ihn aus.

## Technik

Next.js 14 · React 18 · TypeScript · Tailwind CSS · shadcn/ui (Radix) · Framer Motion · gebaut mit v0 und ChatGPT

## Lizenz

[MIT](LICENSE)

---

<p align="center"><sub>Gefällt's dir? Du kannst mich <a href="https://ko-fi.com/ruwig">auf Ko-fi unterstützen</a> ☕</sub></p>
