# Mastodon Random Cafe ☕️🌍

[![Build & Test](https://github.com/seungjin/mstd-random-cafe/actions/workflows/build.yml/badge.svg)](https://github.com/seungjin/mstd-random-cafe/actions/workflows/build.yml)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![License: Apache 2.0](https://img.shields.io/badge/License-Apache%202.0-blue.svg)](https://opensource.org/licenses/Apache-2.0)

A sophisticated Mastodon bot that discovers and shares charming cafes from around the world. It picks a random global city, finds a highly-rated cafe nearby via Google Places, generates accessible AI alt-text for the photos, and posts a beautifully formatted status to Mastodon.

Built as a **WASI P3 (WebAssembly System Interface Preview 3)** component. Alt-text generation is delegated to the [`lachuoi/image-alt-text`](https://github.com/lachuoi/image-alt-text) p3 component, which this component `import`s (`lachuoi:alt-text/alt@0.1.0`) and is linked with at build time by [`wac`](https://github.com/bytecodealliance/wac).

## 🚀 Quick Start

1.  **Clone the repository:**
    ```bash
    git clone https://github.com/seungjin/mstd-random-cafe.git
    cd mstd-random-cafe
    ```

2.  **Configure your environment:**
    ```bash
    cp sample.env .env
    # Edit .env with your API keys and Mastodon details
    ```

3.  **Run the bot:**
    ```bash
    just run
    ```

## 🛠 Features

-   **Global Reach:** Selects from 10,000+ cities in `src/geopoints.csv`, with configurable weighting for specific countries.
-   **Smart Filtering:** Excludes non-cafe place types and only keeps places meeting the minimum rating and rating count (defaults: 3.0 and 10).
-   **Resilient Uploads:** Retries Mastodon media and status posts on failure using a configurable exponential-style backoff.
-   **Request Timeouts:** Every outgoing HTTP request has configurable connect/first-byte/between-bytes timeouts so a stalled fetch never hangs indefinitely.
-   **AI-Powered Accessibility:** Automatically generates alt-text for cafe photos via the linked `image-alt-text` component (Synthetic or Gemini provider).
-   **WASI P3 Architecture:** Fully p3 Component Model, using `wasi:http@0.3.0` for all network requests and true component-to-component linking for alt text.
-   **Multi-Platform Deployment:** Runs anywhere Wasmtime is available, or as a tiny OCI container.

## ⚙️ Configuration

The bot uses environment variables for configuration. Use the `sample.env` file as a template.

| Variable | Required | Description |
| :--- | :--- | :--- |
| `MSTDN_URI` | **Yes** | The domain of your Mastodon instance (e.g., `mastodon.social`). |
| `MSTDN_ACCESS_TOKEN` | **Yes** | Access token for your Mastodon bot account. |
| `GOOGLE_API_KEY` | **Yes** | Google Cloud API key with the Places API enabled (city/cafe search + photos). |
| `ALT_TEXT_PROVIDER` | No | Alt-text provider: `synthetic` (default) or `gemini`. |
| `ALT_TEXT_LANG` | No | Alt-text language (`en`, `ko`, `ja`, …). Default: `en`. |
| `SYNTHETIC_API_KEY` | With default provider | Key for `ALT_TEXT_PROVIDER=synthetic`. Read by the linked component. |
| `GEMINI_API_KEY` | With `gemini` | Key for `ALT_TEXT_PROVIDER=gemini`. Read by the linked component. |
| `WEIGHTED_COUNTRIES` | No | Comma-separated ISO2 codes to weight (Default: `DE,GB,FR,ES,IT,TW,TH,VN,MX,PT,KR`). |
| `EXCLUDED_PLACE_TYPE` | No | Comma-separated Google Places types to exclude from selection (Default: `hotel,lodge,gas_station,convenience_store,restaurant,bar`). |
| `MIN_RATING` | No | Minimum Google Places rating for a cafe to be considered (Default: `3.0`). |
| `MIN_RATINGS_TOTAL` | No | Minimum number of user ratings required (Default: `10`). |
| `MSTDN_RETRY_BACKOFF_SECS` | No | Comma-separated seconds to wait between retries of failed Mastodon uploads, one final attempt after the last wait (Default: `60,120,240,480`). |
| `DEBUG_PLACES` | No | When set, log the reason each Google Places result is filtered out. |

### Debugging Empty Results
If a run fails with no candidates, set `DEBUG_PLACES=1` to print, for every place, whether it was dropped for an excluded type or for failing the rating / rating-count thresholds. Adjust `MSTDN_RETRY_BACKOFF_SECS` if your instance rate-limits uploads.

## 💻 Development

The project uses `just` as a task runner:

-   `just build` / `just build-release`: Build the bot component (`wasm32-wasip3`).
-   `just alt-text`: Fetch + sha256-verify the pinned `image-alt-text` release into `dist/`.
-   `just compose [debug|release]`: Build the bot and `wac plug` it with the alt-text component → `dist/mstd-random-cafe.wasm`.
-   `just run [debug|release]`: Compose, then run on `wasmtime -S p3 -S http`.
-   `just test`: Host-side unit tests.
-   `just clean`: Remove build artifacts.

### How the composition works

`wit/world.wit` declares `import lachuoi:alt-text/alt@0.1.0` (its interface is
vendored under `wit/deps/`). The bot builds as a regular p3 component that
merely *imports* that interface; `wac plug` links it with the
`image-alt-text` component (which *exports* it). At runtime alt text is a
plain in-process function call — no subprocess, no extra HTTP hop from this
side. The alt-text component reads its own provider key from the environment
(`SYNTHETIC_API_KEY` / `GEMINI_API_KEY`), which is why `-S inherit-env=y`
is required.

Pinned component: `image-alt-text v0.1.1`, sha256
`fc1474cffc91ef032a90a35b59f5d26b02f8b8f6c3840b57dd8e3099d6fafbb9`
(verified by `just alt-text`).

For linting and testing:
```bash
cargo clippy
cargo fmt
cargo test
```

### Prerequisites
-   **Rust**: Nightly `2026-12-06` (pinned in `rust-toolchain.toml`); `wasm32-wasip3` is nightly-only.
-   **wac**: `cargo install wac-cli` (composes the bot with the alt-text component).
-   **Wasmtime**: 48 or newer (`-S p3` required).
-   **Just**: `brew install just` (or similar)

## 📦 Deployment

### Container (OCI)
Build a minimal, secure container image:
```bash
docker build -t mstd-random-cafe .
```

### Systemd
Automate the bot on a schedule (e.g., hourly) using the provided units:
1.  Customize `mstd-random-cafe.service` with your project path.
2.  `sudo cp mstd-random-cafe.* /etc/systemd/system/`
3.  `sudo systemctl enable --now mstd-random-cafe.timer`

## 📄 License

This project is dual-licensed under the **MIT License** and the **Apache License (Version 2.0)**.

Copyright (c) 2026 Seungjin Kim
