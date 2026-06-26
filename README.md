# 紫微斗數 · Purple Star Astrology (ZWDS)

A private, fully offline Zi Wei Dou Shu calculator — runs entirely in your browser with zero server calls. Your birth data is never transmitted anywhere.

## Live site

👉 `https://<your-username>.github.io/<repo-name>/`

## Features

- Full 12-palace natal chart (本命盘) with all 14 major stars, brightness ratings and the Four Transformations (四化 禄权科忌)
- **学业 Studies tab** — reads the chart for children/students: aptitude by palace, scholar stars (文昌 文曲 魁钺), yearly outlook and month-by-month study breakdown with ▲ helpful windows and ⚠ what to watch
- **大限 Decade** — step through each 10-year luck cycle
- **流年 Year** — annual forecast with opportunities and danger spots
- **流月 Month** — month-by-month breakdown for any year; tap a month to open its full chart
- Plain-English explanations for every palace and star — no prior ZWDS knowledge needed
- Solar **and** lunar birth date input (with leap-month toggle)
- Works fully offline after first load — save the HTML file to use without internet

## Privacy

This is a **static single-file app**. There is no backend, no database, no analytics. All chart calculation happens in the visitor's own browser using the bundled [iztro](https://github.com/SylarLong/iztro) engine. Birth data is never sent anywhere.

## Deploy to GitHub Pages

1. Push this repo to GitHub
2. Go to **Settings → Pages**
3. Set source to **Branch: main / (root)**
4. Your site will be live at `https://<username>.github.io/<repo>/`

## Local use

Just open `index.html` in any browser — no install, no server needed.

## Built with

- [iztro](https://github.com/SylarLong/iztro) — ZWDS calculation engine
- [lunar-lite](https://www.npmjs.com/package/lunar-lite) — lunar ↔ solar date conversion
- Pure HTML / CSS / JS, no framework

## Disclaimer

This calculator reproduces traditional ZWDS chart construction and the classical meanings of the stars and palaces. It is a tool for reflection and self-understanding — not a prediction of fixed outcomes. As the masters themselves say, your choices shape the result.
