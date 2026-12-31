#  OHLCV Data Downloader

A Python tool for downloading and maintaining historical cryptocurrency candlestick data (OHLCV) from Binance. It uses [CCXT](https://github.com/ccxt/ccxt) to communicate with Biannce ( and any exchange) and [pandas](https://pandas.pydata.org/) to fetch ohlcv data from the cloud.

The project is intended as a reusable market-data collection utility for research, data analysis, and backtesting workflows. It downloads market data only: it does **not** place orders, manage funds, or provide trading signals.

> **Project status:** A useful working foundation, but treat it as a project in development until you have tested it against your own markets, timeframes, network conditions, and data-quality requirements. Read the limitations below before using its output for research or backtesting.

## Why We built it

Downloading candles once is straightforward. Maintaining a local dataset over time is more involved: requests have limits, historical ranges may need several API calls, results can overlap, and a process should not need to download its entire history every time it runs.

This project brings those tasks together in one small pipeline:

1. Discover eligible Binance spot markets or provide a symbol list yourself.
2. Divide a requested time range into smaller OHLCV requests.
3. Fetch batches and, when requested, multiple symbols concurrently.
4. sort and deduplicate candles by timestamp.
5. Optionally insert rows for missing time slots and forward-fill their prices.
6. Save each symbol to its own CSV file.
7. On later runs, fetch from the last saved candle and merge the new data into the existing history.

The design favors simple, inspectable CSV files and incremental updates over a database or a large framework.

## Main abilities

- **Historical downloads:** request a configurable number of candles for a symbol.
- **Incremental updates:** fetch candles after the latest saved timestamp rather than repeatedly downloading the full history.
- **Multiple symbols:** download or update a list of Binance symbols, such as `BTC/USDT` and `ETH/USDT`.
- **Market discovery:** build a list of Binance spot markets quoted in USDT, excluding base assets listed in `stable_coins`.
- **Batch requests:** split large date ranges into batches of up to 1,000 candles per request.
- **Concurrency:** use thread pools for symbol jobs and candle-batch requests.
- **Duplicate handling:** keep one row per timestamp, preferring the latest row encountered during a merge.
- **Gap handling:** optionally create rows for missing candle intervals; missing prices are forward-filled and missing volume is set to zero.
- **CSV storage:** maintain one CSV file per symbol and replace files atomically after a successful write.
- **Run summaries:** report how many symbols were downloaded, updated, unchanged, skipped, or failed.
- **Less 0.1 error rate :** the tests showed that processor rarely fails
- **Very fast :** downloading 8 million candles might take between 10 to 20 minutes 
- **Flexible design :** thanks to ccxt , you can easily use it for other exchanges as well , it takes minor changes

## Technologies and dependencies

| Dependency | What it is used for |
|---|---|
| Python | Runs the downloader and coordinates the workflow. |
| `ccxt` | Connects to Binance, loads market metadata, and requests OHLCV candles. |
| `pandas` | Cleans candle values, sorts and deduplicates rows, merges old and new data, and writes CSV files. |
| Python standard library | `json` reads configuration; `pathlib` handles paths; `os` performs atomic replacement; `concurrent.futures` provides thread pools; `time` and `math` support timing, retries, and batch calculations. |

The script creates a Binance CCXT client with `enableRateLimit=True`. It does not configure API keys, because the code shown uses public market-data endpoints and does not submit private account or trading requests.

### Install

Use a virtual environment so the project dependencies do not interfere with other Python projects.

```bash
python -m venv .venv
```

Activate it:

```bash
# Windows PowerShell
.venv\Scripts\Activate.ps1

# macOS / Linux
source .venv/bin/activate
```

Install the required third-party packages:

```bash
python -m pip install --upgrade pip
python -m pip install ccxt pandas
```

A minimal `requirements.txt` can contain:

```text
ccxt
pandas
```

For repeatable deployments, pin the package versions that you have tested, for example by generating a lock file or recording the output of `pip freeze`. This repository does not claim that every package version has been tested.

## Repository layout

A simple layout for publishing the project is:

```text
binance-ohlcv-downloader/
├── data_fetcher.py        # The DataFetcherBinance class and example entry point
├── main.py                # Optional: your own script that imports and runs the class
├── configs.json           # Local configuration; do not commit personal secrets
├── requirements.txt
├── README.md
├── .gitignore
└── Data/                  # Generated CSV datasets; normally not committed
```

The uploaded script currently has its example entry point at the bottom of the same file. Save it as `data_fetcher.py` to use the commands below. For the quick-start example, put the import-and-run snippet in a separate `main.py` file in the same directory. You can also keep and run the original entry point in `data_fetcher.py` instead.

## Configuration

The constructor always opens `configs.json` from the process's current working directory. Therefore, the file must exist and contain valid JSON even when you pass a symbol explicitly.

Create a `configs.json` file beside the script:

```json
{
  "stable_coins": [
    "USDT",
    "USDC",
    "BUSD",
    "FDUSD",
    "TUSD",
    "DAI"
  ],
  "symbol_1": []
}
```

- `stable_coins` is used by `fetch_binance_symbols()` to exclude markets whose **base** asset is in this list.
- `symbol_1` stores the market list generated by `fetch_binance_symbols()`. The downloader and updater use this list when their `symbols` argument is omitted.
- If you always pass `symbols=[...]`, `symbol_1` is not needed for that call, but `configs.json` is still opened by the constructor. Keep both keys in the file if you plan to use market discovery and default symbol selection.

**Important symbol-selection behavior:** in the current code, calling `download_datasets()` or `update_datasets()` without a `symbols` argument selects every symbol in `configs.json` under `symbol_1`. If that list contains 185 markets, the job can process all 185. To process only BTC/USDT, pass `symbols=["BTC/USDT"]` explicitly. Do not assume the default is BTC/USDT.

## Quick start: download BTC/USDT

The timeframe is currently set to `4h` in the class constructor. The example below downloads up to 2,000 recent, closed four-hour candles and saves them under `Data/BTCUSDT.csv`.

```python
from data_fetcher import DataFetcherBinance

fetcher = DataFetcherBinance(
    target_candle=2000,
    save_to="Data",
    workers=4,
)

result = fetcher.download_datasets(
    symbols=["BTC/USDT"],
    symbol_workers=1,
)

print(result)
```

Run the script containing this code:

```bash
python main.py
```

The symbol format is CCXT's unified format, such as `BTC/USDT`, not Binance's raw market ID `BTCUSDT`.

## Downloading and updating data

### Initial download

```python
fetcher.download_datasets(
    symbols=["BTC/USDT"],
    symbol_workers=1,
)
```

By default, `overwrite=False`. If the CSV for a symbol already exists and is readable, the download job returns `skipped` instead of replacing it. To intentionally download that symbol again:

```python
fetcher.download_datasets(
    symbols=["BTC/USDT"],
    symbol_workers=1,
    overwrite=True,
)
```

**Caution:** `overwrite=True` creates a fresh initial dataset for the configured `target_candle` window; it is not an incremental update and can replace a longer CSV history with that smaller window.

### Incremental update

```python
fetcher.update_datasets(
    symbols=["BTC/USDT"],
    symbol_workers=1,
    overlap_candles=1,
)
```

If the CSV does not exist, the updater downloads an initial dataset. If it does exist, the updater reads the last saved timestamp, requests data starting from the overlap window, merges old and new rows, removes duplicate timestamps, fills detected gaps, and writes the result back to the CSV.

The updater intentionally preserves the full existing history. `target_candle` controls the initial download length; it does not truncate an existing dataset during an update.

`overlap_candles` controls how many saved candle positions are included again in the next request. The default of `1` starts at the last saved candle. A small overlap can help refresh the most recent saved candle if an exchange revises it.

### Download several selected symbols

```python
symbols = ["BTC/USDT", "ETH/USDT", "SOL/USDT"]

fetcher.download_datasets(
    symbols=symbols,
    symbol_workers=2,
)
```

### Discover eligible USDT spot markets

```python
fetcher.fetch_binance_symbols()
```

This loads Binance market metadata and saves the filtered list to `configs.json` as `symbol_1`. The filter includes markets where CCXT reports `spot=True`, the quote asset is exactly `USDT`, and the base asset is not in `stable_coins`.

This is a broad market filter, not a curated list. It does not, in the current implementation, add additional screening for market activity, liquidity, listing age, or suitability for a particular strategy. Review the generated list before processing it.

To process the discovered list intentionally:

```python
symbols = fetcher.configs.get("symbol_1", [])
fetcher.update_datasets(symbols=symbols, symbol_workers=2)
```

## Output format

The downloader creates one CSV per symbol. The filename is made by removing the slash from the symbol:

| Symbol | Example filename |
|---|---|
| `BTC/USDT` | `BTCUSDT.csv` |
| `ETH/USDT` | `ETHUSDT.csv` |

The CSV columns are:

```text
timestamp,Open,High,Low,Close,volume,DateTime
```

- `timestamp` is the candle opening timestamp in Unix milliseconds.
- `Open`, `High`, `Low`, and `Close` are the candle prices.
- `volume` is the traded volume returned by the exchange, or zero for an inserted gap row.
- `DateTime` is a UTC datetime derived from `timestamp`.

## How the code is organized and why

The class separates the work into stages so each part has one main responsibility:

1. **Market setup:** `__init__()` reads configuration, creates the CCXT Binance client, and loads market metadata once.
2. **Symbol selection:** `fetch_binance_symbols()` and `_should_include_market()` discover eligible markets; public methods also accept an explicit symbol list.
3. **Time-range calculation:** timeframe helpers align timestamps and calculate the latest fully closed candle. This avoids intentionally requesting the currently forming candle as the end of the range.
4. **Request batching:** `_build_fetch_batches()` divides a large interval into requests of at most 1,000 candles. This keeps each request within the batch size selected by this implementation.
5. **Concurrent fetching:** thread pools can process batches and separate symbols concurrently. Worker counts are divided between these two levels to limit the intended total concurrency.
6. **Data normalization:** pandas converts numeric columns, removes duplicate timestamps, sorts the data, and creates the UTC datetime column.
7. **Gap handling:** the gap-filling methods insert missing time slots before the data is prepared for CSV output.
8. **Persistence:** each symbol has its own CSV. The script writes a temporary file and uses `os.replace()` to replace the destination after writing, reducing the chance of leaving a partially written final CSV if the write fails.
9. **Job reporting:** each symbol job returns a status and count, and the orchestrator prints a summary.

This structure makes it easier to test or change one stage—for example, adding another storage backend—without rewriting the entire workflow.

## Understanding the run summary

The final summary counts **symbols/jobs**, not individual candles:

- `Downloaded`: symbols for which a new initial dataset was saved.
- `Updated`: symbols for which one or more new candle timestamps were added.
- `Unchanged`: symbols for which the update job added zero new timestamps.
- `Skipped`: existing datasets skipped by `download_datasets()` when `overwrite=False`.
- `Failed`: symbols whose job raised an exception.

For example, `Unchanged: 185` means 185 symbol jobs returned zero newly added candle timestamps. It does **not** mean 185 candles. In this implementation, `unchanged` also does not prove that the CSV file is byte-for-byte identical; it means the update job reported no new candles added.

## Important limitations and things to verify

Please understand these behaviors before relying on the output:


1. **Gap rows are synthetic.** `check_and_fill_gaps()` inserts rows with missing OHLC values and zero volume. `_forward_fill_prices()` then carries the last known OHLC prices forward. These rows are not actual Binance trades or candles, and the current CSV does not include a flag identifying them. For strict research or backtesting, consider preserving a `is_synthetic` column or disabling gap filling.
2. **Forward-fill can leave leading prices empty.** If a gap occurs before the first real candle in a dataset, there is no previous price to copy, so the corresponding OHLC values can remain null.
3. **Concurrency needs conservative testing.** The code submits requests from multiple threads while sharing one CCXT exchange instance. `enableRateLimit=True` enables CCXT's rate limiter, but you should not assume that a shared client is safe under every concurrent workload or that the chosen worker count can never trigger exchange limits. Start with low `workers` and `symbol_workers`, monitor errors, and test the exact CCXT version you deploy.
4. **Retries are limited.** `_fetch_single_batch()` retries `ccxt.NetworkError` up to three attempts. Other exchange or application errors may fail the job rather than being retried.
5. **Market discovery is broad.** The current filter checks spot status, a USDT quote, and the configured stablecoin base list. It is not a liquidity, volume, or investment-quality filter.
6. **Historical availability varies.** A market may not have the full requested history, and Binance's available data can differ by symbol. The code raises an error if it receives no candles for an initial download.
7. **CSV is the only storage backend.** There is no database, automatic cloud backup, scheduler, dashboard, or data-versioning system in the current code.
8. **No trading functions.** The project is a public market-data downloader, not an execution bot or portfolio manager.

## Troubleshooting

| Symptom | What to check |
|---|---|
| It processes many coins unexpectedly | Check whether `symbols` was omitted. The current default uses all entries in `configs.json` → `symbol_1`. Pass `symbols=["BTC/USDT"]` to select only BTC. |
| `FileNotFoundError` for `configs.json` | Create the JSON file in the process's current working directory, or run the program from the directory that contains it. |
| `No symbols to process` | Pass a non-empty `symbols` list or populate `symbol_1` by running `fetch_binance_symbols()`. |
| A symbol job is `skipped` | The CSV already exists and `overwrite=False` was used with `download_datasets()`. Use `update_datasets()` to update it, or consciously use `overwrite=True` for a fresh download. |
| A symbol is `unchanged` | The updater added no new candle timestamps. Check the latest saved timestamp, the latest closed candle, and whether Binance returned newer data. |
| Requests fail or are rate-limited | Reduce `workers` and `symbol_workers`, check connectivity, and inspect the exception printed for the failed symbol. |
| CSV contains null or repeated-looking prices | Check whether gap filling inserted synthetic rows and whether forward-fill was applied. These values should not be mistaken for observed market candles. |



## Contributing and feedback

Issues, bug reports, and pull requests are welcome. When reporting a problem, include the symbol, timeframe, relevant configuration (without secrets), the action being run, and the relevant error message. Do not upload API keys, account credentials, or private information.

## Disclaimer

This project collects publicly available exchange market data. It is provided for educational and research purposes, without warranties about completeness, accuracy, or uninterrupted availability. It is not financial advice and does not recommend buying or selling any asset. Verify the data and its treatment—especially synthetic gap rows—before using it in research or backtests.
