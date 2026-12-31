# CoinMarketCap Client (Emo)

A small Emo client for the CoinMarketCap Pro API's latest-quotes endpoint.
Given a CoinMarketCap API key, it fetches the latest prices for BTC, ETH, and
SOL quoted in USDT and returns them as `Price` values.

## Features

- Queries `https://pro-api.coinmarketcap.com/v3/cryptocurrency/quotes/latest`
  through the standard `http` package.
- `Symbol` enum (`btc`, `eth`, `sol`) maps to CoinMarketCap IDs `1`, `1027`,
  and `5426`.
- `Convert` enum (`usdt`) maps to `"USDT"`.
- Decodes the JSON response with the standard `json` package and keeps each
  item's `slug` and price.

## Requirements

- Emo toolchain (`emo`)
- A C compiler (such as Apple clang) for the `c` target
- OpenSSL development files for the runtime's TLS support (Linux:
  `libssl-dev` or equivalent; macOS: `openssl@3`, e.g. from Homebrew)
- Network access to `pro-api.coinmarketcap.com`
- A CoinMarketCap Pro API key

## Quick start

1. Create a `.env` file from the template and set your API key:

   ```bash
   cp .env.example .env
   ```

   ```dotenv
   API_KEY="your-cmc-api-key"
   ```

   `.env` is listed in `.gitignore`, so your key stays out of version
   control.

2. Run the program:

   ```bash
   emo run main.emo
   ```

   `main.emo` loads `.env` with the `dotenv` package and reads `API_KEY`
   through `os.getenv`.

The program prints one line per coin:

```text
bitcoin: <price>
ethereum: <price>
solana: <price>
```

Actual values come from the live API.

## Build

Compile for the `c` target with:

```bash
emo build -t c main.emo
```

On macOS, the linker does not search Homebrew's OpenSSL by default, so point
it at `openssl@3` explicitly:

```bash
emo build -t c \
  --cclib=-L/opt/homebrew/opt/openssl@3/lib \
  --cclib=-lssl --cclib=-lcrypto \
  main.emo
```

Use `emo check package.emo` to type-check the package without building.

## Configuration

- **API key**: read from the `API_KEY` variable in `.env` and passed to
  `src.lib.Client.new`; sent as the `X-CMC_PRO_API_KEY` header. Do not
  commit a real key.
- **Proxy and timeout**: `Client.client()` currently uses
  `http.with_proxy("127.0.0.1:7892")` and `with_timeout(10.0)`, and sends
  `Accept: application/json`. Adjust these in `src/lib.emo` if your setup
  differs.

## API

`src.lib.Client`:

| Member | Description |
| --- | --- |
| `Client.new(api_key String)` | Creates a client with the given API key. |
| `prices(coins Array[Symbol], convert Convert) Array[Price]` | Fetches latest prices for the requested coins and conversion unit. |
| `symbol_param(coins Array[Symbol]) String` | Builds the comma-separated CoinMarketCap ID list, e.g. `"1,1027,5426"`. |
| `select_prices(body String) Array[Price]` | Decodes a response body and extracts `slug` and price values. |
| `url() String` | Returns the quotes endpoint URL. |
| `client() http.Client` | Returns the configured HTTP client. |

`src.lib.Price`:

- `Price.new(slug String, price Float64)`
- Fields: `slug String`, `price Float64`

`src.lib` helpers:

- `symbol_to_s(sym Symbol) String` — maps `btc`, `eth`, and `sol` to `"1"`,
  `"1027"`, and `"5426"`.
- `convert_to_s(convert Convert) String` — maps `usdt` to `"USDT"`.

## Project layout

```text
.
├── main.emo          # example entry point
├── package.emo       # package manifest
├── package.lock      # locked dependency versions
├── .env.example      # API key template
├── src/
│   └── lib.emo       # Client, Price, Symbol, Convert
└── test/
    └── coins.emo     # unit tests for symbol mapping
```

## Testing

Run the tests with:

```bash
emo test
```

The test checks `Client.symbol_param` and `symbol_to_s` for `btc` and `eth`.

## Notes

- The package manifest declares the `c` target.
- Dependencies are pinned in `package.emo` and `package.lock`: direct
  dependencies are `os`, `dotenv`, `json`, and `http`; the lockfile also
  resolves the transitive `float`, `net`, and `time` packages.
- `select_prices` expects the response's `data` field to be a JSON array, and
  each item's `quote` field to be a JSON array whose first entry holds
  `price`; items that do not match keep a price of `0.0`.
