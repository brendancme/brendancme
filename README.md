<div align="center">
  <img src="assets/header.svg" width="100%" alt="Brendan C. Lee — quant trader"/>
</div>

<div align="center">

<a href="https://brendanc.me"><img src="https://img.shields.io/badge/Website-brendanc.me-8A2A1C?style=for-the-badge&logo=astro&logoColor=white"/></a>
<a href="https://brendanc.me/research/"><img src="https://img.shields.io/badge/Research-notes-1C1B19?style=for-the-badge&logo=readthedocs&logoColor=white"/></a>
<a href="https://brendanc.me/portfolio/"><img src="https://img.shields.io/badge/Portfolio-3F6B5C?style=for-the-badge&logo=github&logoColor=white"/></a>
<a href="https://brendanc.me/cv/"><img src="https://img.shields.io/badge/CV-6E6A61?style=for-the-badge&logo=googledocs&logoColor=white"/></a>
<a href="https://brendanc.me/rss.xml"><img src="https://img.shields.io/badge/RSS-E3A47A?style=for-the-badge&logo=rss&logoColor=white"/></a>
<img src="https://komarev.com/ghpvc/?username=brendancme&label=views&color=8a2a1c&style=for-the-badge"/>

</div>

<br/>

I'm a quant trader. I'm a director of Node Ag, a venture firm I co-founded, and a limited partner at Evernew Capital.

I have recently started writing up small pieces of research on quantitative trading and DeFi, and that is where most of my time goes now.

<br/>

## 📈 Now researching

> [!NOTE]
> **Funding rates on Bitfinex.** I'm working through how the funding market there behaves and writing it up as short notes. Each one is published on [brendanc.me](https://brendanc.me/research/) as a web page, with the Markdown source and a PDF alongside, and an arXiv link where there is one. Nothing is out yet; the first notes are in progress.

<table>
<tr>
<td width="50%" valign="top">

**How the notes are published**
- One folder per note: `index.md`, plus an optional `paper.pdf`
- Math rendered at build time with KaTeX, with no client-side JavaScript
- Every page links to its raw Markdown and generates a BibTeX entry
- English or 繁體中文, with an [RSS feed](https://brendanc.me/rss.xml)

</td>
<td width="50%" valign="top">

**Stack**

<img src="https://skillicons.dev/icons?i=astro,ts,md,githubactions,cloudflare&perline=5" height="40"/>

Astro · TypeScript · KaTeX · GitHub Pages · Cloudflare

<br/>

<a href="https://brendanc.me/research/"><img src="https://img.shields.io/badge/Read-brendanc.me%2Fresearch-1C1B19?style=flat-square"/></a>
<a href="https://github.com/brendancme/brendancme.github.io"><img src="https://img.shields.io/badge/Source-brendancme.github.io-8A2A1C?style=flat-square"/></a>

</td>
</tr>
</table>

<br/>

## 🚀 Now building

Two products I'm working on. Both are closed source, so there is no repo to link, but both are live.

<table>
<tr>
<td width="50%" valign="top">

### [stable.ag](https://stable.ag)

Find the cheapest way to turn local currency into a stablecoin. Enter an amount, and it compares, live, how much USDT or USDC each exchange really gives you after fees, using each exchange's public order book.

<img src="https://skillicons.dev/icons?i=ts,nodejs,cloudflare&perline=3" height="32"/>

<a href="https://stable.ag"><img src="https://img.shields.io/badge/Visit-stable.ag-1C1B19?style=flat-square"/></a>

</td>
<td width="50%" valign="top">

### [Fundo 放多](https://getfundo.io)

Automatic management of USD and USDT lending on Bitfinex, so idle funds earn interest every day. The funds stay in your own Bitfinex account.

It is the practical side of the funding-rate research above.

<a href="https://getfundo.io"><img src="https://img.shields.io/badge/Visit-getfundo.io-3F6B5C?style=flat-square"/></a>

</td>
</tr>
</table>

<br/>

## 🏗️ Things I built

<table>
<tr>
<td width="50%" valign="top"><img src="assets/strategy.jpg" width="100%" alt="Backtest report with a rising PnL curve above bar charts of profit, volume and position"/><br/><sub>Backtest report: cumulative PnL, per-period profit, volume and position</sub></td>
<td valign="top">

**Quantitative strategy.** A strategy for Bitcoin futures trading, with its own backtesting, stop-loss and take-profit.

In 2020 my group took **1st place** in the FTX HatchQ Trading Competition, and I placed **4th** in the individual ranking.

<img src="https://skillicons.dev/icons?i=py&perline=1" height="32"/>

</td>
</tr>
<tr>
<td width="50%" valign="top"><img src="assets/ftx.jpg" width="100%" alt="Screenshot of the FTX exchange front page"/><br/><sub>The FTX exchange, whose HTTP API the library wraps</sub></td>
<td valign="top">

**[FTX API Wrapper](https://github.com/brendancme/ftx-api-wrapper-python3)**: an unofficial Python wrapper for the FTX exchange HTTP API, for fetching market data, placing orders and building third-party clients.

- All public and private endpoints except OTC and options
- Withdrawals deliberately unsupported, for asset safety

<sub>FTX ceased operating in November 2022; the code is kept for reference.</sub>

</td>
</tr>
</table>

<br/>

<img src="assets/line-bot.svg" width="100%" alt="Message flow of the 2020 Grenade LINE bot: the webhook routes each command to a text, image or Flex reply"/>

**Grenade Line ChatBot** (2020 – now). The chatbot behind [Grenade](https://www.grenade.tw/)'s LINE official account. The first version, from 2020, answered cryptocurrency lookups: prices, Ethereum gas and addresses, the BTC Fear and Greed Index and the USDT–TWD exchange rate. It has been revised several times since.

<img src="https://skillicons.dev/icons?i=py,flask&perline=2" height="32"/>

<br/>

## 🛠️ Open-source trading tools

<table>
<tr>
<td width="96" align="center">🔔</td>
<td>

**[Cypto-TradingView-Webhook](https://github.com/brendancme/Cypto-TradingView-Webhook)**: a crypto trading frame that takes TradingView signals over a webhook.

</td>
</tr>
<tr>
<td width="96" align="center">🔌</td>
<td>

**Exchange API wrappers** in Python 3, in the same shape as the FTX one: [DexLab](https://github.com/brendancme/dexlab-api-wrapper-python3), [Bonfida](https://github.com/brendancme/bonfida-api-wrapper-python3) and [BitAsset](https://github.com/brendancme/bitasset-api-wrapper-python3).

</td>
</tr>
<tr>
<td width="96" align="center">🤖</td>
<td>

**Bots**: a [grid bot for DexLab](https://github.com/brendancme/DexLab_Grid_Bot) and an [SRM auto-staker](https://github.com/brendancme/ftx-srm-auto-staker) with support for SRM, SRM_LOCKED, MSRM and MSRM_LOCKED.

</td>
</tr>
</table>

<br/>

## ⚡ Toolbox

<p align="center">
  <img src="https://skillicons.dev/icons?i=py,ts,js,flask,astro,wordpress,cloudflare,githubactions,git&perline=9"/>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Hugo-FF4088?style=flat-square&logo=hugo&logoColor=white"/>
  <img src="https://img.shields.io/badge/LINE_Messaging_API-06C755?style=flat-square&logo=line&logoColor=white"/>
  <img src="https://img.shields.io/badge/KaTeX-8A2A1C?style=flat-square&logo=latex&logoColor=white"/>
</p>

<br/>

<details>
<summary><b>🌐 Sites I have looked after</b></summary>
<br/>

| | |
|---|---|
| <a href="https://stable.ag"><img src="assets/stable.jpg" width="320" alt="Screenshot of the stable.ag home page, comparing how much USDT each exchange gives for 100,000 TWD"/></a> | **[stable.ag](https://stable.ag)** (2026 – now). Compares, live, how much USDT or USDC each exchange really gives you for an amount of local currency. Closed source. |
| <a href="https://getfundo.io"><img src="assets/fundo.jpg" width="320" alt="Screenshot of the Fundo home page"/></a> | **[Fundo 放多](https://getfundo.io)** (now). Automatic USD and USDT lending on Bitfinex, with the funds staying in your own Bitfinex account. Closed source. |
| <a href="https://www.grenade.tw/"><img src="assets/grenade.jpg" width="320" alt="Screenshot of the Grenade home page"/></a> | **[Grenade](https://www.grenade.tw/)** (2020 – now). Website for a Taiwanese crypto media outlet covering exchanges, crypto cards and AI tools. I have looked after the site since 2020, through several rebuilds. WordPress, Blocksy and Elementor. |
| <a href="https://evernewcap.com/"><img src="assets/evernew.jpg" width="320" alt="Screenshot of the Evernew Capital home page"/></a> | **[Evernew Capital](https://evernewcap.com/)** (2020 – 2025). Website for a crypto venture fund founded in 2018. I looked after it as the fund's IT support; first built on WordPress, it now runs on Hugo. |

</details>

<details>
<summary><b>🏅 Honors</b></summary>
<br/>

| | | |
|---|---|---|
| 2020 | FTX HatchQ Trading Competition (Group) | 1st |
| 2020 | FTX HatchQ Trading Competition (Personal) | 4th |
| 2014 | National Energy Technology Competition | Bronze |

</details>

<details>
<summary><b>🧭 Path so far</b></summary>
<br/>

```mermaid
timeline
    2018-2021 : National Taipei University : Electrical Engineering, Public Administration and Policy
    2019      : 42 Silicon Valley : Piscine
    2020      : Evernew Capital and Grenade Lab : FTX HatchQ, 1st place
    2024-now  : Node Ag : Director
```

</details>

<br/>

## 🤝 Find me

<a href="https://brendanc.me"><img src="assets/connect.svg" width="100%" alt="Brendan C. Lee — research notes at brendanc.me"/></a>

<p align="center">
  <a href="https://brendanc.me"><img src="https://img.shields.io/badge/Website-brendanc.me-8A2A1C?style=for-the-badge"/></a>
  <a href="https://brendanc.me/research/"><img src="https://img.shields.io/badge/Research-notes-1C1B19?style=for-the-badge"/></a>
  <a href="https://brendanc.me/cv/"><img src="https://img.shields.io/badge/CV-brendanc.me%2Fcv-6E6A61?style=for-the-badge"/></a>
  <a href="https://brendanc.me/rss.xml"><img src="https://img.shields.io/badge/RSS-feed-E3A47A?style=for-the-badge&logo=rss&logoColor=white"/></a>
</p>

<br/>

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/brendancme/brendancme/output/snake-dark.svg"/>
    <img src="https://raw.githubusercontent.com/brendancme/brendancme/output/snake-light.svg" width="100%" alt="contribution snake"/>
  </picture>
</p>

<p align="center"><sub>The research lives at <a href="https://brendanc.me">brendanc.me</a>.</sub></p>
