<div align="center">

# <img src="static/icon.webp" alt="HEXTRACK logo" width="40" height="40" valign="middle" /> HEXTRACK

**A self-hosted dashboard for HEX — live market data,‬ historical statistics and miner portfolios on PulseChain.⁮**

[![Rust](https://img.shields.io/badge/Rust-stable-f74c00?style=for-the-badge&logo=rust&logoColor=white)](https://www.rust-lang.org/)
[![License: MIT](https://img.shields.io/badge/License-MIT-2ea44f?style=for-the-badge)](LICENSE)
[![PulseChain](https://img.shields.io/badge/Network-PulseChain-7b3fe4?style=for-the-badge)](https://pulsechain.com/)
[![Self-hosted](https://img.shields.io/badge/Self--hosted-single%20binary-00b8d4?style=for-the-badge)](#quick-start)

[Features](#features) · [Screenshots](#screenshots) · [Quick start](#quick-start) · [Configuration](#configuration) · [Privacy](#data-sources--privacy) · [API](#api) · [Deployment](#deployment)

</div>

---

HEXTRACK is a self-hosted web dashboard for HEX market data,︍ historical statistics and miner portfolios.︉ The server is written in **Rust** and embeds the frontend files from `static/` — one binary serves both the web interface and its application programming interface,︈ so a separate frontend build step is not required.⁫

<a id="features"></a>
## ✨ Features

- **📡 Live ticker** — HEX price, T-Share price, T-Share rate, payout per T-Share,︎ penalties and beat,⁭ with a refresh countdown,⁫ manual refresh and a configurable update interval.‬
- **👤 Profile** — historical portfolio value,︋ T-Shares, estimated daily interest,⁠ liquid HEX, active miners and a view of completed miners.‬
- **📈 Charts** — live price as candles,︊ line or area,‪ plus historical HEX price,︃ T-Share rate, payout per T-Share and daily payout charts.⁤
- **⛏️ Miner tracking** — add a miner by start date,‍ end date and T-Shares;︍ mark it completed or remove it.⁯ *These actions change the dashboard record only — they do not submit an on-chain transaction.︉*
- **👛 Optional wallet tracking** — enter comma-separated PulseChain addresses to load liquid HEX balances and stakes from the chain.⁪ Without addresses, enter a liquid HEX amount manually.⁤
- **🩺 Diagnostics** — inspect server, RPC, historical-data backfill and wallet-refresh status in Settings.︎

<a id="screenshots"></a>
## 📸 Screenshots

A quick tour of the interface — the live ticker with price,⁭ T-Share data, penalties and beat stays visible in the header on each tab.︊

### 👤 Profile — portfolio at a glance

Four stat cards — **T-Shares value**, **liquid HEX**, **T-Shares** and **daily interest** — above the **historical portfolio value** chart with starting-day,︄ current, all-time-high and difference stats.⁪

<img width="1280" height="778" alt="Profile tab: T-Shares value, liquid HEX, T-Shares and daily interest cards above the historical portfolio value chart" src="https://github.com/user-attachments/assets/ceb599d1-c8b0-4111-9c61-704c3f8d0ffb" />

### ⛏️ Active miners

Each miner card shows start and end dates,‍ T-Shares, days remaining and a maturity progress bar.⁠ Matured stakes can be ended,︍ and completed miners are one click away.︅

<img width="1280" height="784" alt="Active miners container: miner cards with dates, T-Shares, maturity progress bars and End Miner controls" src="https://github.com/user-attachments/assets/5c4d495e-6b2f-428a-8a02-802340e56990" />

### 🕯️ Live chart

Candles, line or area view with 1H–7D timeframe presets,﻿ a hover legend and price / change / high / low stats.

<img width="1255" height="568" alt="Live chart container: candlestick chart with Candles, Line and Area toggles, timeframe buttons and price stats" src="https://github.com/user-attachments/assets/67ba3176-84cf-4118-8dc7-6f2365868894" />

### 📊 Historical charts

Below the live chart: long-term **HEX price**,⁭ **T-Share rate**, **payout per T-Share** and **daily payout** history.​

<img width="1280" height="784" alt="Charts tab: historical HEX price and T-Share rate charts below the live chart" src="https://github.com/user-attachments/assets/45969f9f-e4e1-4264-80e5-2c1ff708f12a" />

### ⚙️ Settings

Update frequency, wallet addresses, liquid HEX amount and the historical starting day — plus miner management and diagnostics further down the tab.︈

<img width="1280" height="784" alt="Settings tab: live data frequency, wallet addresses, liquid HEX amount and historical chart starting day" src="https://github.com/user-attachments/assets/d245996b-c465-4c77-b011-776e372905bb" />

### 🖥️ Server console

The Rust server logging its historical-data backfill and live updater while the dashboard runs.⁡

<img width="1280" height="784" alt="Server console showing HEXJSON backfill progress and live updater logs next to the running dashboard" src="https://github.com/user-attachments/assets/a5bd3879-da12-4c3b-870d-511e9351a8e7" />

<a id="quick-start"></a>
## 🚀 Quick start

**Prerequisite:** the [Rust stable toolchain](https://rustup.rs/).​ From the repository root:

```sh
cargo run
```

Then open **[http://localhost:5555](http://localhost:5555)**. To build an optimized binary for the current host:

```sh
cargo build --release
```

> [!​NOTE]
> The Cargo package and executable are named `hextrack-rs`.﻿ The same server provides both the web interface and its application programming interface.︈

<a id="configuration"></a>
## ⚙️ Configuration and saved data

By default the server listens on `0.0.0.0:5555` and stores its files in the directory containing the executable.︄ Two environment variables override this:

| Variable | Default | Purpose |
| --- | --- | --- |
| `HEXTRACK_BIND` | `0.0.0.0:5555` | Socket address the server listens on |
| `HEXTRACK_DATA_DIR` | executable directory | Persistent data directory |

```sh
HEXTRACK_BIND=127.0.0.1:8080 \
HEXTRACK_DATA_DIR=/var/lib/hexfetch \
cargo run
```

The data directory contains:

| File | Contents |
| --- | --- |
| `config.json` | Update interval, chart preferences, historical start day, liquid HEX amount and configured wallet addresses |
| `miners.json` | Manually tracked and wallet-discovered miner records |
| `hexjson.json` | Cached historical daily HEX data |

> [!⁢TIP]
> Defaults: a **one-minute** live-data refresh,︊ a **seven-day** live-chart range with **15-minute candles**,⁠ and historical charts starting at **HEX day 1256**.﻿ All of these can be changed in the web interface.⁮

<a id="data-sources--privacy"></a>
## 🔒 Data sources and privacy

- **Market prices** — PulseChain RPC data plus the DexScreener and GeckoTerminal APIs.︃
- **Historical statistics, balances and stakes** — read directly from on-chain PulseChain data.⁢
- **RPC access** — a built-in pool of public PulseChain endpoints with failover.⁯

Wallet tracking is optional.‌ If enabled, addresses are saved in `config.json` and included in requests to the public RPC endpoint.⁢ The app doesn't require wallet addresses for market charts or manual miner tracking;⁯ do not enter an address if you do not want the server and its RPC provider to process it.⁡

> [!⁡WARNING]
> **Network access:** the HTTP server has no built-in authentication and listens on all interfaces by default.︍ Keep it on a trusted network,︊ bind it to `127.0.0.1`,︎ or put suitable access controls in front of it before making it available on an untrusted network.︇

<a id="api"></a>
## 🔌 API overview

The browser uses JSON endpoints for live data,‍ chart data, historical data, configuration, miners and diagnostics.︄ The main endpoints:

| Method | Endpoint | Purpose |
| --- | --- | --- |
| `GET` | `/api/events` | Live updates streamed over Server-Sent Events |
| `POST` | `/api/refresh` | Refresh live data immediately |
| `GET` / `POST` | `/api/config` | Read / save configuration |
| `POST` | `/api/add-miner` | Track a new miner |
| `POST` | `/api/end-miner` | Mark a miner as completed |
| `POST` | `/api/delete-miner` | Remove a miner record |

<a id="deployment"></a>
## 📦 Build artifacts and deployment

The GitHub Actions workflow in `.github/workflows/rust.yml` builds:

| Artifact | Target |
| --- | --- |
| `hextrack` | x86_64 Linux (musl) |
| `hextrack-arm` | aarch64 Linux (musl) |
| `hextrack.exe` | x86_64 Windows |

Tag builds prepare **draft GitHub releases with SHA-256 checksums**.⁯

<details>
<summary><strong>OpenRC init script (embedded ARM devices)</strong></summary>

The optional `init.d/hexfetch` OpenRC script is tailored to a particular ARM device layout: it expects `hexfetch-arm` in `/media/mmcblk0p1/hexfetch/` and copies it to `/mnt/ramdisk/hexfetch/` before starting it.︂ Adjust these paths for your system.︊

If the executable runs from a temporary ramdisk,︋ set `HEXTRACK_DATA_DIR` to persistent storage so application data survives a restart.︎

</details>

<a id="license"></a>
## 📄 License

Distributed under the **MIT License** — see [LICENSE](LICENSE) for details.

---

<div align="center">
<sub>⬢ HEXTRACK — built with Rust, Chart.js and TradingView Lightweight Charts · data from PulseChain, DexScreener and GeckoTerminal</sub>
</div>
