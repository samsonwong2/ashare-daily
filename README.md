# ashare-daily

[中文](README.zh-CN.md)

Daily A-share commands: Qlib `cn_data` refresh, pool merge, cluster map, cluster review, regime validation, adaptive HTML, from-listing HTML, HRP dendrogram, and next-day triggers.

Qlib `cn_data` is required and is not downloaded by `pip`. Refresh it with `ashare-daily cn-data`. If `pip install` cannot find a package named `qlib`, install Qlib the way this machine already has it, then install this checkout.

## What one listing page looks like

`ashare-daily listing` writes one HTML file per name under `$PLOTLY_ROOT/{YYYYMMDD}_from_listing_stock/`. The pictures below are crops of the 2026-11-19 page for Midea Group:

`regime_transition_SZ000333_美的集团_20130918_20261119_adaptive.html`

The filename is the code, the name, the listing date `20130918`, and the last bar `20261119`. The file is about 31MB. Plotly 3.1.1 is loaded from `cdn.plot.ly`; the page is blank when that host cannot be reached. Eleven rows share one date axis, and figure 12 sits under them. The bar at the top sets `start-date` and `end-date`. Each row's Y axis rescales to that window, and the triangles stay pinned to the visible range. `全区间` restores the span from the listing date.

### Header on the last bar, 2026-11-19

- Trend state is 趋势上涨: the close is 6.7% above MA20 and has stayed above it since 2026-10-14. MA20 is 12.4759. The header says to treat that state as an observation: the 20-day-forward breakdown stats sit near neutral, and the line says not to use it as a buy or sell signal.
- The rule trained for this name is buy-and-hold. Train cutoff 2026-04-01: hold_up +712.5%, buy-and-hold +919.5%, cash 0.
- The figure 12 heading says the current six-state is ⑤趋势上行.
- Path slope `g` printed on the last bar of the legend: 2-year 16.0%, 1-year 21.7%, 6-month 37.4%, 3-month 25.9%, 1-month 218.3%. The realized CAGRs next to them (18.0%, 30.4%, 52.1%, 76.6%, 289.6%) are endpoint numbers. The subplot titles say those numbers and the path are different things.

The header also prints 427 switches, 83 early confirmations, 81 final confirmations, 608 volatility-cluster days, 336 extreme-cluster days, 1184 normal days, and 960 calm days.

### Down the page

| Row | What is drawn |
| --- | --- |
| 价格 | Daily candles, MA5 / MA10 / MA20, regime shading, switch triangles, trade letters |
| 成交量 | Volume |
| 年化波动率 | Left axis: `rv5` and `rv20`. Right axis: `vol5` percentile over 120 sessions, with lines at 30%, 70%, and 90% |
| 公平年化收益 | Left axis: this name's fair annualized return and the CSI 300 fair line at 4.3%. Right axis: 20-session gap, realized minus fair |
| 公平年化收益 (rv5) | Same pair, with the gap measured over 5 sessions |
| 净值（起点 = 1） | Red line: the rule selected for this name (buy-and-hold). Blue dotted line: `hold_up`. Vertical line: train cutoff |
| 图7–图11 | Candles against a rolling log fair path. Windows are 2 years, 1 year, 6 months, 3 months, and 1 month. Figures 7–10 draw a causal P95 band and an EWMA residual band. Figure 11 draws only the causal P95 |
| 图12 | Clean candles with the six-state background. This page's current state is ⑤趋势上行 |

Production orders on this page are "buy on entering an up state, sell on leaving it". A green triangle is an up switch, a red triangle is a down switch. On the candles, B and S are buy and sell marks; in an up state those names are 上涨买 and 上涨卖. X is an early leave from the up state. Hollow diamonds are the T+3 and T+10 confirmations, drawn on the confirmation day. The header says those diamonds use future returns and are not orders. ED and RU are diagnostic marks.

Six-state fills, matching the figure 12 legend: ①过热 red, ②急跌刀锋 dark green, ③趋势下行 light green, ④底部修复 light blue, ⑤趋势上行 light red, ⑥震荡 gray. How to read figures 7–11 is in [docs/图7-11公平路径上下轨辅助买卖.md](docs/图7-11公平路径上下轨辅助买卖.md). The state definitions are in [docs/六状态趋势划分.md](docs/六状态趋势划分.md).

### Full span, 2013-09-18 through 2026-11-19

![Price, volume, and volatility for Midea Group from listing through 2026-11-19](docs/images/listing-sz000333/price-full.png)

Green shading is an up state, red shading is a down state, gray shading is a range state. Thirteen years on one row compress each daily candle into a ribbon, and the volume row compresses with them.

![Fair annualized return and net value](docs/images/listing-sz000333/fair-nav.png)

The two upper panels put fair annualized return on the left axis. The gray dashed line is the CSI 300 fair rate, 4.3%. The right axis is realized minus fair, over 20 sessions and then over 5. Net value starts at 1. The red line is the selected buy-and-hold path, the blue dotted line is `hold_up`, and the vertical line is the train cutoff on 2026-04-01.

![Figures 7 through 11, full span](docs/images/listing-sz000333/paths-full.png)

The five paths are the same construction on five windows. On figure 7 the path is a red dashed line, the causal P95 rails are green above and orange below, and the EWMA rails are cyan above and pink below. Figures 8–11 use other colors as the window shortens. Figure 11 has the causal P95 rails and no EWMA rails. A shorter window draws the rails closer to the candles.

![Figure 12, six-state background, current state ⑤趋势上行](docs/images/listing-sz000333/fig12.png)

Figure 12 is a clean candle chart plus the six-state bands. The heading's current state is ⑤趋势上行, the light red bands.

### Window 2026-06-01 through 2026-11-19

![Price, volume, and volatility, 2026-06-01 through 2026-11-19](docs/images/listing-sz000333/price-2026h2.png)

The Y axis is rescaled to this half year, about 10 to 14. Most of the span is a green up state, with gray range bands in between. Green triangles along the top are up switches. Red triangles along the bottom are down switches. B, S, and X sit on the candles. The orange, blue, and purple lines are MA5, MA10, and MA20. Volume mostly sits between 1M and 4M, with a taller bar in early July and another in early October. Annualized volatility on the left runs from about 10% to 35%. The right axis is the `vol5` percentile, with lines at 30%, 70%, and 90%.

![Figure 7 and figure 10, same half-year window](docs/images/listing-sz000333/paths-2026h2.png)

Figure 7's 2-year causal P95 is ±33.7% wide, so those green and orange rails fall outside this window's Y axis. What remains is the red dashed 2-year path and the cyan and pink EWMA rails, about ±10.8% on the last bar. Figure 10's 3-month causal P95 is ±10.7%. The dark green upper rail and the dark red lower rail both stay on the panel, and the November closes rise to the upper rail. The green dashed line is the 3-month path. Cyan and pink are still the EWMA rails, about ±8.2% on the last bar.

The interactive HTML stored in the repo is the BYD sample. See [Example page](#example-page). This Midea file stays in the local directory `PLOTLY_ROOT/20261119_from_listing_stock/`.

## Install

```bash
pip install -e .
cp config.env.example config.env
cp configs/production_regime_switch_ewma_shrink.json.example configs/production_regime_switch_ewma_shrink.json
cp configs/shared_filter_config.json.example configs/shared_filter_config.json
```

Edit the three copies. `config.env` only needs `PLOTLY_ROOT`. The json files hold data paths. A missing file exits and names the example. `cluster-map` also needs `paths.etf_risk_report_script` in the local json when the risk step runs.

Point two symlinks at your regime shard directory and model cache. Do not copy those CSVs into git:

```bash
mkdir -p runtime/decision_packs
ln -sfn /path/to/20260901_stock runtime/decision_packs/20260901_stock
ln -sfn /path/to/regime_transition_model_cache_stock runtime/decision_packs/regime_transition_model_cache_stock
```

## Daily order

Run these in order. `adaptive` reads the validation directory written by `regime`. `listing` reads that day's `all_adaptive_stock` directory written by `adaptive`. If that directory is missing, `listing` exits and prints the path. It does not run `adaptive` for you.

Only `listing` writes the HTML under `$PLOTLY_ROOT/20260924_from_listing_stock`. The date comes from `--as-of 2026-09-24`. `cn-data` replaces the Qlib directory. The later commands write a pool file, cluster tables, a regime signal shard, a different HTML directory, an HRP page, or a trigger table.

```bash
ashare-daily cn-data --dest /home/huangtuo/data/qlib_data/cn_data
ashare-daily pool-merge
ashare-daily screen
ashare-daily screen-review
ashare-daily regime --skip-rebuild --skip-html
ashare-daily adaptive --as-of 2026-09-30
ashare-daily listing --as-of 2026-09-30
ashare-daily hrp
ashare-daily hrp --dist-t 0.8
ashare-daily triggers --listing-dir "$PLOTLY_ROOT/20260930_from_listing_stock"
ashare-daily rules7 --as-of 2026-09-30
```

`listing` is incremental unless you pass `--no-incremental`. An incremental patch continues EWMA rails already drawn on the previous HTML. It does not redraw those rails across the directory. Figure 12 runs unless `--no-fig12`.

### `ashare-daily cn-data`

Replaces `~/.qlib/qlib_data/cn_data` with one [chenditc/investment_data](https://github.com/chenditc/investment_data) release. It downloads `qlib_bin.tar.gz` and `qlib_bin.manifest.json` for the same tag, runs upstream `validate_archive.py --require-publishable`, and swaps the directory after that check and the extract both succeed. The previous directory is kept as `cn_data.bak.YYYYMMDD`. When that name already exists, the backup is `cn_data.bak.YYYYMMDD.2`. With no `--tag`, the tag is the GitHub latest release. `--tag 2026-10-04` pins one day. Files this checkout wrote into that directory are created again afterwards. `pool-merge` writes `instruments/csi1800.txt`. `screen` writes `instruments/cluster_mapping_selected.txt`. `cluster-map` overwrites that instruments file when you run it.

### `ashare-daily pool-merge`

Reads `csi800.txt` and `csi1000.txt` from the Qlib instruments directory in the local json. Keeps each file's latest end date, unions the codes, and writes `csi1800.txt` next to them. This does not draw HTML.

### `ashare-daily screen`

Scores every name in `csi1800.txt` with the same low-correlation / high-return blend `cluster-map` uses (35% low correlation, 65% 252-day cumulative return). Names at or above `0.85` are kept. It writes `$TEMP_DIR/stock_screen_scores.csv` and `$TEMP_DIR/stock_screen_selected.txt`, and copies that instruments file to `instruments/cluster_mapping_selected.txt`. `adaptive` and `listing` read the `$TEMP_DIR` txt. `regime` and `hrp` read the instruments copy. `--score-min` changes the line.

### `ashare-daily screen-review`

Reads `$TEMP_DIR/stock_screen_scores.csv` and trailing closes through `--as-of` (today when omitted). It writes `$TEMP_DIR/stock_screen_review/{YYYYMMDD}/missed_by_score.csv`, `weak_selected.csv`, and `screen_review_{YYYYMMDD}.md`. The first table is unselected names with the strongest 20-day return. The second is selected names with the weakest 20-day return. Windows default to 5, 20, and 60 days.

### `ashare-daily cluster-map`

Not in the daily order. `screen` writes the list that `adaptive` and `listing` read. This command still builds the old cluster map: distance `0.60`, 100 names, Sharpe-momentum scoring, detone off. It writes `cluster_mapping.csv`, `cluster_mapping_selected.csv`, and `cluster_mapping_selected.txt` under `TEMP_DIR`. The risk step runs only when `paths.etf_risk_report_script` in the local json points at a real file.

Recall auditor (not a subcommand). It does not change the daily pool. `POOL_*` is ignored. The band uses target 100, distance 0.60, a 10-session horizon, and a 0.8 correlation clone. Copy `stock_cluster_mapping_selected.csv` and its metadata JSON to `$TEMP_DIR/stock_cluster_mapping_selected_snapshot.csv` and `$TEMP_DIR/stock_cluster_mapping_selected_metadata_snapshot.json` before the next `cluster-map`, because that command overwrites the live files.

```bash
python -m ashare_daily.pool.builder.recall_audit --max-anchors 5
```

The smoke run overwrites `$TEMP_DIR/pool_recall_audit.csv` and `pool_recall_audit_summary.json`. A `band_scope` of `smoke` is not the full decision. The qlib marker stays out of the default test run. Invoke it with `pytest -m recall_qlib -o addopts=`.

### `ashare-daily cluster-review`

Audits the last `stock_cluster_mapping_selected.csv` against `stock_cluster_mapping.csv`. Those are the old cluster tables, not `stock_screen_scores.csv`. Skipping `cluster-map` leaves them as they were. `--future-end` defaults to today. This writes a review under the review output directory. It does not refresh the screen list or the listing HTML.

### `ashare-daily regime --skip-rebuild --skip-html`

Updates the regime-transition signal shard for the month of `--as-of`. With no `--as-of`, that date is today, not `2026-09-24`. The command checks that the validation directory exists, deletes that month's `.done`, and keeps the `.signals.csv`. It then runs the signal backtest (`--eval-start 2024-06-01`, `--horizon 10`). `--skip-rebuild` skips the reversal-metric rebuild. `--skip-html` skips the regime HTML, so nothing is written to `$PLOTLY_ROOT/{YYYYMMDD}all_stock`. September 2026 shares one shard, `2026-09.signals.csv`, which `adaptive` and `listing` both require.

### `ashare-daily adaptive --as-of 2026-09-24`

Draws the adaptive-stage HTML for the 100 cluster-selected names, ending 2026-09-24. Plot start and train cutoff default to `2026-04-01`. It reads `2026-09.signals.csv` and refuses to start if that file is missing. HTML goes to `$PLOTLY_ROOT/20260924all_adaptive_stock`. Training reuses `$PLOTLY_ROOT/_train_cache`. A ticket card is written into the same directory unless `--no-ticket-card` is set. This directory is the config source for `listing`. It is not the from-listing HTML folder.

### `ashare-daily listing --as-of 2026-09-24`

Draws one HTML per name from listing date through 2026-09-24. It first requires both `2026-09.signals.csv` and `$PLOTLY_ROOT/20260924all_adaptive_stock`. If the adaptive directory is missing, it exits and prints that path. HTML goes to `$PLOTLY_ROOT/20260924_from_listing_stock`. Incremental mode appends the next session after the newest older `*_from_listing_stock` directory under `PLOTLY_ROOT`. A gap of more than one session falls back to a full redraw. The patch continues EWMA rails already on that previous HTML. Figure 12 is added unless `--no-fig12` is set.

### `ashare-daily hrp`

Builds the HRP dendrogram for the cluster pool. Lookback is 252 days. Distance stays at the production default `0.60`. With no `--asof-date`, the end date is today. The page is `$TEMP_DIR/hrp_dendrogram_{YYYYMMDD}.html`. The representative table beside it is `cluster_representatives_{YYYYMMDD}.csv`. Pass `--asof-date 2026-09-24` when the page should match that listing day.

### `ashare-daily hrp --dist-t 0.8`

Same dendrogram with a coarser distance cut of `0.8`. The page is `$TEMP_DIR/hrp_dendrogram_{YYYYMMDD}_d080.html`, so it does not replace the `0.60` page. The representative table is `cluster_representatives_{YYYYMMDD}_d080.csv`. The end date is still today until you pass `--asof-date`.

### `ashare-daily triggers --listing-dir "$PLOTLY_ROOT/YYYYMMDD_from_listing_stock"`

Scans the from-listing HTML and writes next-session trigger prices back into that same directory: `next_day_triggers_{next-day}.md`, `.csv`, and `_hard_touch.csv`. The anchor is `SH000300`. `YYYYMMDD` in the line above is a placeholder. For the 2026-09-24 batch, replace it with `20260924`. If the shell did not expand `$PLOTLY_ROOT`, the command still looks up that directory name under `PLOTLY_ROOT` from `config.env`. When `--as-of` and `--next-day` are omitted, the date in the directory name is T, and T+1 is the next weekday. `20260924_from_listing_stock` becomes `--as-of 2026-09-24 --next-day 2026-09-25`. This skip does not know exchange holidays. Pass `--next-day` yourself when the next session is not the next weekday.

### `ashare-daily rules7 --as-of 2026-09-30`

Writes the figure-9 checklist into `$PLOTLY_ROOT/20260930_from_listing_stock`: `rules7_checklist_{as-of}.csv` and `.md`. Omit `--listing-dir` and the directory is that date's `*_from_listing_stock` folder. Omit both flags and the date is today. The anchor is `SH000300`.

## Example page

The crops in [What one listing page looks like](#what-one-listing-page-looks-like) are the 2026-11-19 Midea page. The interactive HTML in this repo is the BYD sample. [examples/查看HTML.md](examples/查看HTML.md) explains how to open `examples/regime_transition_SZ002594_比亚迪_20110630_20260924_adaptive.html`.

## Tests

```bash
pip install -e .
python -m pytest tests/test_paths.py tests/test_config_env.py tests/test_cli_argv.py tests/test_regime_resume.py tests/test_validation_precheck.py tests/test_listing_worker.py tests/test_as_of.py tests/test_filter_config.py tests/pool
```

`tests/pool` may still fail `test_export_mapping_columns_and_no_diagnostics_on_main_csv` with `KeyError: ma_stack`. That failure existed before this layout.
