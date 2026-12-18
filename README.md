# HEXTRACK

HEXTRACK (the `hexfetch` repository) is a self-hosted web dashboard for HEX
market data, historical statistics, and miner portfolios. The server is
written in Rust and embeds the frontend files from `static/`, so a separate
frontend build step is not required.

## Features

- **Profile:** historical portfolio value, T-Shares, estimated daily interest,
  liquid HEX, active miners, and a view of completed miners.
- **Live data:** HEX price, T-Share price and rate, payout per T-Share,
  penalties, and beat, with manual refresh and a configurable update interval.
- **Charts:** live price candles, line, or area view, plus historical HEX price,
  T-Share rate, payout per T-Share, and daily payout charts.
- **Miner tracking:** add a miner by start date, end date, and T-Shares; mark it
  completed or remove it. These actions change the dashboard record only; they
  do not submit an on-chain transaction.
- **Optional wallet tracking:** enter comma-separated PulseChain addresses to
  load liquid HEX balances and stakes from the chain. Without addresses, enter
  a liquid HEX amount manually.
- **Diagnostics:** inspect server, RPC, historical-data backfill, and wallet
  refresh status in Settings.

## Screenshots

<img width="1280" height="778" alt="image" src="https://github.com/user-attachments/assets/ceb599d1-c8b0-4111-9c61-704c3f8d0ffb" />  
<img width="1280" height="784" alt="image" src="https://github.com/user-attachments/assets/5c4d495e-6b2f-428a-8a02-802340e56990" />  
<img width="1255" height="568" alt="image" src="https://github.com/user-attachments/assets/67ba3176-84cf-4118-8dc7-6f2365868894" />  
<img width="1280" height="784" alt="image" src="https://github.com/user-attachments/assets/45969f9f-e4e1-4264-80e5-2c1ff708f12a" />  
<img width="1280" height="784" alt="image" src="https://github.com/user-attachments/assets/d245996b-c465-4c77-b011-776e372905bb" />  
<img width="1280" height="784" alt="image" src="https://github.com/user-attachments/assets/a5bd3879-da12-4c3b-870d-511e9351a8e7" />



## Run locally

Install the Rust stable toolchain, then run from the repository root:

```sh
cargo run
```

Open [http://localhost:5555](http://localhost:5555). To build an optimized
binary for the current host:

```sh
cargo build --release
```

The Cargo package and executable are named `hextrack-rs`. The same server
provides both the web interface and its API.

## Configuration and saved data

By default, the server listens on `0.0.0.0:5555` and stores its files in the
directory containing the executable. Use `HEXTRACK_BIND` to choose another
socket address and `HEXTRACK_DATA_DIR` to choose a persistent data directory:

```sh
HEXTRACK_BIND=127.0.0.1:8080 \
HEXTRACK_DATA_DIR=/var/lib/hexfetch \
cargo run
```

The data directory contains:

| File | Contents |
| --- | --- |
| `config.json` | Update interval, chart preferences, historical start day, liquid HEX amount, and configured wallet addresses |
| `miners.json` | Manually tracked and wallet-discovered miner records |
| `hexjson.json` | Cached historical daily HEX data |

Defaults include a one-minute live-data refresh, a seven-day live-chart range
with 15-minute candles, and historical charts starting at HEX day 1256. These
settings can be changed in the web interface.

## Data sources and privacy

The server gets HEX market prices from PulseChain RPC data and the
DexScreener and GeckoTerminal APIs. It reads on-chain PulseChain data for
historical statistics and configured wallet balances and stakes. RPC access
uses a built-in pool of public PulseChain endpoints with failover.

Wallet tracking is optional. If enabled, addresses are saved in `config.json`
and included in requests to the public RPC endpoint. The app does not require
wallet addresses for market charts or manual miner tracking; do not enter an
address if you do not want the server and its RPC provider to process it.

**Network access:** the HTTP server has no built-in authentication and listens
on all interfaces by default. Keep it on a trusted network, bind it to
`127.0.0.1`, or put appropriate access controls in front of it before making
it available on an untrusted network.

## API overview

The browser uses JSON endpoints for live data, chart data, historical data,
configuration, miners, and diagnostics. `GET /api/events` streams live updates
over Server-Sent Events. The server also provides `POST /api/refresh`,
`/api/add-miner`, `/api/end-miner`, and `/api/delete-miner`; configuration is
read and saved through `GET` and `POST /api/config`.

## Build artifacts and deployment

The GitHub Actions workflow in `.github/workflows/rust.yml` builds:

| Artifact | Target |
| --- | --- |
| `hextrack` | x86_64 Linux (musl) |
| `hextrack-arm` | aarch64 Linux (musl) |
| `hextrack.exe` | x86_64 Windows |

Tag builds prepare draft GitHub releases with SHA-256 checksums. The optional
`init.d/hexfetch` OpenRC script is tailored to a particular ARM device layout:
it expects `hexfetch-arm` in `/media/mmcblk0p1/hexfetch/` and copies it to
`/mnt/ramdisk/hexfetch/` before starting it. Adjust these paths for your
system. If the executable runs from a temporary ramdisk, set
`HEXTRACK_DATA_DIR` to persistent storage so application data survives a
restart.

## License

This project is distributed under the MIT License. See [LICENSE](LICENSE).
