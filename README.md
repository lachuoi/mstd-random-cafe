# Mastodon Random Cafe ☕️🌍

[![Build & Test](https://github.com/seungjin/mstd-random-cafe/actions/workflows/build.yml/badge.svg)](https://github.com/seungjin/mstd-random-cafe/actions/workflows/build.yml)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![License: Apache 2.0](https://img.shields.io/badge/License-Apache%202.0-blue.svg)](https://opensource.org/licenses/Apache-2.0)

A sophisticated Mastodon bot that discovers and shares charming cafes from around the world. It picks a random global place via the linked `place-random` component, finds a highly-rated cafe nearby via Google Places, generates accessible AI alt-text for the photos, and posts a beautifully formatted status to Mastodon.

Built as a **WASI P3 (WebAssembly System Interface Preview 3)** component. Random place selection and alt-text generation are delegated to the [`lachuoi/place-random`](https://github.com/lachuoi/place-random) and [`lachuoi/image-alt-text`](https://github.com/lachuoi/image-alt-text) p3 components, which this component `import`s (`lachuoi:place-random/place@0.1.0` and `lachuoi:alt-text/alt@0.1.0`) and is linked with at build time by [`wac`](https://github.com/bytecodealliance/wac).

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

-   **Global Reach:** Selects from GeoNames `cities1000` via the linked `place-random` component, choosing a country first by weight and then a place within it by population.
-   **Smart Filtering:** Excludes non-cafe place types and only keeps places meeting the minimum rating and rating count (defaults: 3.0 and 10).
-   **Smart Photo Selection:** Downloads all available photos (up to 10) and lets the LLM choose the 4 that best represent the cafe and its location.
-   **Resilient Uploads:** Retries Mastodon media and status posts on failure using a configurable exponential-style backoff.
-   **Request Timeouts:** Every outgoing HTTP request has configurable connect/first-byte/between-bytes timeouts so a stalled fetch never hangs indefinitely.
-   **AI-Powered Accessibility:** Automatically generates alt-text for cafe photos via the linked `image-alt-text` component (Synthetic or Gemini provider).
-   **WASI P3 Architecture:** Fully p3 Component Model, using `wasi:http@0.3.0` for all network requests and true component-to-component linking for place selection and alt text.
-   **Multi-Platform Deployment:** Runs anywhere Wasmtime is available, or as a tiny OCI container.

## ⚙️ Configuration

The bot uses environment variables for configuration. Use the `sample.env` file as a template.

| Variable | Required | Description |
| :--- | :--- | :--- |
| `MSTDN_URI` | **Yes** | The domain of your Mastodon instance (e.g., `mastodon.social`). |
| `MSTDN_ACCESS_TOKEN` | **Yes** | Access token for your Mastodon bot account. |
| `GOOGLE_API_KEY` | **Yes** | Google Cloud API key with the Places API enabled (city/cafe search + photos). |
| `ALT_TEXT_PROVIDER` | No | Provider for alt-text and photo selection: `synthetic` (default) or `gemini`. |
| `ALT_TEXT_LANG` | No | Alt-text language (`en`, `ko`, `ja`, …). Default: `en`. |
| `SYNTHETIC_API_KEY` | With default provider | Key for `ALT_TEXT_PROVIDER=synthetic` (read by the linked component and used for photo selection). |
| `SYNTHETIC_API_URL` | No | (Optional) Override the Synthetic chat-completions endpoint used for photo selection. Default: `https://api.synthetic.new/openai/v1/chat/completions`. |
| `GEMINI_API_KEY` | With `gemini` | Key for `ALT_TEXT_PROVIDER=gemini` (read by the linked component and used for photo selection). |
| `GEMINI_API_KEY_API_URI` | No | (Optional) Override the Gemini `generateContent` endpoint used for photo selection. Default: `https://generativelanguage.googleapis.com/v1beta/models/gemini-3.5-flash-lite:generateContent`. |
| `WEIGHTED_COUNTRIES` | No | JSON object mapping ISO2 codes to `place-random` country weight factors; unlisted countries use 1 and 0 excludes a country. A country is selected first by factor, then a place within it by population (Default: `DE,GB,FR,ES,IT,TW,TH,VN,MX,PT,KR` at 2x; `CN` and `RU` at 0). A legacy comma-separated list is also accepted and treated as 2x. |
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
-   `just place-random`: Fetch + sha256-verify the pinned `place-random` release into `dist/`.
-   `just compose [debug|release]`: Build the bot and `wac plug` it with the alt-text and place-random components → `dist/mstd-random-cafe.wasm`.
-   `just run [debug|release]`: Compose, then run on `wasmtime -S p3 -S http`.
-   `just cwasm [debug|release]`: Compose, then precompile the component with `wasmtime compile` → `dist/mstd-random-cafe.cwasm`.
-   `just run-cwasm [debug|release]`: Compose, precompile, then run the `.cwasm` with `wasmtime run --allow-precompiled`.
-   `just test`: Host-side unit tests.
-   `just release <version>`: Tag and push a release (e.g. `just release 0.0.5`); GitHub Actions builds and uploads the wasm, cwasm, and checksum assets.
-   `just clean`: Remove build artifacts.

The `.cwasm` file is not portable: Wasmtime precompiled artifacts are tied to
the exact Wasmtime version and host architecture/CPU features used to build
them. Regenerate it on the deployment machine after upgrading Wasmtime;
running a mismatched `.cwasm` fails with an incompatible-artifact error.
Release `.cwasm` assets are precompiled on x86_64 Linux with Wasmtime
`52.0.0`; run them with that exact Wasmtime version, or rebuild locally with
`just cwasm release`.

### How the composition works

`wit/world.wit` declares `import lachuoi:alt-text/alt@0.1.0` and
`import lachuoi:place-random/place@0.1.0` (their interfaces are vendored
under `wit/deps/`). The bot builds as a regular p3 component that merely
*imports* those interfaces; `wac plug` links it with the `image-alt-text`
and `place-random` components (which *export* them). At runtime alt text and
place selection are plain in-process function calls — no subprocess, no
extra HTTP hop from this side. The `place-random` component embeds the
GeoNames `cities1000` table and makes no network requests. The alt-text
component reads its own provider key from the environment
(`SYNTHETIC_API_KEY` / `GEMINI_API_KEY`), which is why `-S inherit-env=y`
is required.

Pinned components:

-   `image-alt-text v0.1.4`, sha256 `8ecc60cef4b794e4298f6567659be8a58abf1927af6d172dee65d3958ffeee0a` (verified by `just alt-text`).
-   `place-random v0.0.4`, sha256 `e6ece175e3131a390d9c7655f4da84edf9f7ae9653685f258406b73e395b9a0d` (verified by `just place-random`).

For linting and testing:
```bash
cargo clippy
cargo fmt
cargo test
```

### Prerequisites
-   **Rust**: Nightly `2026-12-06` (pinned in `rust-toolchain.toml`); `wasm32-wasip3` is nightly-only.
-   **wac**: `cargo install wac-cli` (composes the bot with the alt-text and place-random components).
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
