# ashare-daily

[English](README.md)

A 股日常命令：Qlib `cn_data` 替换、股票池合并、聚类映射、聚类复查、状态验证、自适应 HTML、上市以来 HTML、HRP 树状图、次日触发价。

需要 Qlib 的 `cn_data`。`pip` 不会下载这份行情，用 `ashare-daily cn-data` 替换。如果 `pip install` 找不到名为 `qlib` 的包，先按本机已有的方式装好 Qlib，再安装本仓库。

## 一页上市以来的图

`ashare-daily listing` 给每只股票写一份 HTML，目录是 `$PLOTLY_ROOT/{YYYYMMDD}_from_listing_stock/`。下面的图裁自 2026-11-19 这一批里的美的集团：

`regime_transition_SZ000333_美的集团_20130918_20261119_adaptive.html`

文件名依次是代码、名称、上市日 `20130918`、最后一根 K 线 `20261119`。文件大约 31MB。图用 Plotly 3.1.1 绘制，脚本从 `cdn.plot.ly` 加载；这个地址访问不到时，页面是空白的。主图 11 行共用日期，图 12 接在下面。页顶可以改 `start-date` 和 `end-date`。窗口一变，每一行的 Y 轴按窗口重算，三角标记挂到当前可见的区间。`全区间` 回到上市日以来的整段。

### 页眉在 2026-11-19 这根 K 线上的数字

- 趋势状态是趋势上涨：收盘比 MA20 高 6.7%，自 2026-10-14 起站在 MA20 之上，MA20 = 12.4759。同一行把这个状态标成观察量：20 日前瞻跌破后的统计偏中性，页眉写明勿当买卖信号。
- 这只股票训练出来的规则是买入持有。训练截止 2026-04-01：hold_up +712.5%，买入持有 +919.5%，现金 0。
- 图 12 的标题写当前六状态是⑤趋势上行。
- 图例印在末日的路径年化 g：2 年 16.0%，1 年 21.7%，6 个月 37.4%，3 个月 25.9%，1 个月 218.3%。旁边的实现 CAGR（18.0%、30.4%、52.1%、76.6%、289.6%）是窗口两端算出来的数字。图题写明，这个数字和路径是两个量。

页眉还印着：切换点 427，早期确认 83，最终确认 81，波动率聚集日 608，极端聚集日 336，正常日 1184，平稳日 960。

### 从上到下

| 行 | 画的是什么 |
| --- | --- |
| 价格 | 日 K、MA5 / MA10 / MA20、状态底色、切换三角、买卖字母 |
| 成交量 | 成交量 |
| 年化波动率 | 左轴 `rv5`、`rv20`。右轴是 `vol5` 在近 120 日里的历史分位，参考线 30%、70%、90% |
| 公平年化收益 | 左轴是本票公平年化，以及沪深 300 公平年化 4.3%。右轴是 20 日差额，实现减公平 |
| 公平年化收益 (rv5) | 同一对照，差额改成 5 日 |
| 净值（起点 = 1） | 红线是本票自选净值，这里是买入持有。蓝点线是 `hold_up`。竖线是训练截止 |
| 图7–图11 | K 线对照滚动 log 公平路径。窗口是 2 年、1 年、6 个月、3 个月、1 个月。图 7 到图 10 有因果 P95 和 EWMA 残差轨。图 11 只有因果 P95 |
| 图12 | 干净 K 线加六状态底色。这一页的当前状态是⑤趋势上行 |

这一页的生产买卖是「进上涨态买，离上涨态卖」。绿三角是上行切换，红三角是下行切换。K 线上的 B、S 是买和卖；落在上涨态里时，名字是上涨买、上涨卖。X 是提前离上涨。空心菱形是 T+3 和 T+10 确认，标在确认日。页眉写明菱形用到未来收益，不是买卖单。ED 和 RU 是诊断标记。

六状态底色和图 12 图例一致：①过热红，②急跌刀锋深绿，③趋势下行浅绿，④底部修复浅蓝，⑤趋势上行浅红，⑥震荡灰。图 7 到图 11 的读法在 [docs/图7-11公平路径上下轨辅助买卖.md](docs/图7-11公平路径上下轨辅助买卖.md)。状态定义在 [docs/六状态趋势划分.md](docs/六状态趋势划分.md)。

### 全区间：2013-09-18 至 2026-11-19

![美的集团上市至 2026-11-19 的价格、成交量和波动率](docs/images/listing-sz000333/price-full.png)

绿底是上涨态，红底是下跌态，灰底是横盘态。十三年压在一行里，单日 K 线收成一条色带，成交量也收在第二行。

![公平年化与净值](docs/images/listing-sz000333/fair-nav.png)

上面两行的左轴是公平年化，灰虚线是沪深 300 公平年化 4.3%，右轴是实现减公平的差额，先是 20 日，再是 5 日。净值从 1 起算。红线是这只股票的自选净值（买入持有），蓝点线是 `hold_up`，竖线是训练截止 2026-04-01。

![图7到图11，全区间](docs/images/listing-sz000333/paths-full.png)

五条路径是同一套算法、五个窗口。图 7 的路径是红虚线，因果 P95 是绿上轨和橙下轨，EWMA 轨是青上、粉下。图 8 到图 11 随窗口变短换了颜色。图 11 有因果 P95，没有 EWMA 轨。窗口越短，轨道越贴着 K 线。

![图12 六状态，当前是⑤趋势上行](docs/images/listing-sz000333/fig12.png)

图 12 是干净 K 线加上六状态色带。标题里的当前状态是⑤趋势上行，也就是浅红底。

### 窗口收到 2026-06-01 至 2026-11-19

![2026-06-01 至 2026-11-19 的价格、成交量和波动率](docs/images/listing-sz000333/price-2026h2.png)

Y 轴按这半年重算，价格大约在 10 到 14。这一段以绿底上涨态为主，中间夹灰底横盘。上方的绿三角是上行切换，下方的红三角是下行切换。B、S、X 标在 K 线上。橙、蓝、紫三条线依次是 MA5、MA10、MA20。成交量大多在 1M 到 4M，7 月初和 10 月初各有一根更高的柱。左轴年化波动大约 10% 到 35%。右轴是 `vol5` 历史分位，横线是 30%、70%、90%。

![同一窗口的图7和图10](docs/images/listing-sz000333/paths-2026h2.png)

图 7 的 2 年因果 P95 宽 ±33.7%，超出这半年的 Y 轴，裁图里剩下红虚线路径，以及青、粉两条 EWMA 轨，末日宽度大约 ±10.8%。图 10 的 3 个月因果 P95 是 ±10.7%，深绿上轨和深红下轨都留在图里，11 月的收盘抬到上轨附近。绿虚线是 3 个月路径。青、粉仍是 EWMA 轨，末日宽度大约 ±8.2%。

仓库里可以直接打开的交互页是比亚迪那一份，见文末「示例页面」。美的集团这份 HTML 在本机 `PLOTLY_ROOT/20261119_from_listing_stock/`。

## 安装

```bash
pip install -e .
cp config.env.example config.env
cp configs/production_regime_switch_ewma_shrink.json.example configs/production_regime_switch_ewma_shrink.json
cp configs/shared_filter_config.json.example configs/shared_filter_config.json
```

改这三份拷贝。`config.env` 只需要 `PLOTLY_ROOT`。两个 json 放数据路径。缺文件时命令会退出，并写出对应的 example 文件名。`cluster-map` 跑到风险步骤时，还需要本地 json 里的 `paths.etf_risk_report_script`。

用两条符号链接指向状态分片目录和模型缓存。不要把那些 CSV 拷进 git：

```bash
mkdir -p runtime/decision_packs
ln -sfn /path/to/20260901_stock runtime/decision_packs/20260901_stock
ln -sfn /path/to/regime_transition_model_cache_stock runtime/decision_packs/regime_transition_model_cache_stock
```

## 日常顺序

按下面顺序跑。`adaptive` 读 `regime` 写出的验证目录。`listing` 读当天 `adaptive` 写出的 `all_adaptive_stock` 目录。这个目录不存在时，`listing` 退出并打印该路径，不会替你去跑 `adaptive`。

只有 `listing` 会把 HTML 写进 `$PLOTLY_ROOT/20260924_from_listing_stock`。日期来自 `--as-of 2026-09-24`。`cn-data` 替换 Qlib 目录。后面的命令分别写股票池、聚类表、状态信号分片、另一个 HTML 目录、HRP 页面或触发价表。

```bash
ashare-daily cn-data
ashare-daily pool-merge
ashare-daily screen
ashare-daily screen-review
#ashare-daily cluster-map
ashare-daily cluster-review
ashare-daily regime --skip-rebuild --skip-html
ashare-daily adaptive --as-of 2026-09-24
ashare-daily listing --as-of 2026-09-24
ashare-daily hrp --asof-date 2026-09-24
ashare-daily hrp --asof-date 2026-09-24 --dist-t 0.8
ashare-daily triggers --listing-dir "$PLOTLY_ROOT/20260924_from_listing_stock"
ashare-daily rules7 --as-of 2026-09-24
```

`listing` 默认增量。加上 `--no-incremental` 才全量重算。增量补丁会续上前一份 HTML 里已经画好的 EWMA 上下轨，不会再整目录重画这些轨。图 12 默认会画，加上 `--no-fig12` 才跳过。

### `ashare-daily cn-data`

用 [chenditc/investment_data](https://github.com/chenditc/investment_data) 的一个 Release 整份换掉 `/home/huangtuo/data/qlib_data/cn_data`。同一个标签下下载 `qlib_bin.tar.gz` 和 `qlib_bin.manifest.json`，再跑上游 `validate_archive.py --require-publishable`。校验和解压都成功后才替换目录。旧目录留在 `cn_data.bak.YYYYMMDD`；这个名字已经存在时，备份写成 `cn_data.bak.YYYYMMDD.2`。不写 `--tag` 时，标签是 GitHub 上的 latest release。`--tag 2026-10-04` 固定某一天。这个目录里后写的文件，由后面的命令重新生成。`pool-merge` 写 `instruments/csi1800.txt`。`screen` 写 `instruments/cluster_mapping_selected.txt`。真的去跑 `cluster-map` 时，它会覆盖这份 instruments 文件。

### `ashare-daily pool-merge`

从本地 json 里的 Qlib instruments 目录读取 `csi800.txt` 和 `csi1000.txt`。各取最新结束日的成分，按代码取并集，在同一目录写出 `csi1800.txt`。这条不画 HTML。

### `ashare-daily screen`

给 `csi1800.txt` 里每只股票打 `cluster-map` 同一条低相关 / 高收益分（35% 低相关，65% 近 252 日累计涨幅）。分数 ≥ `0.85` 留下。写出 `$TEMP_DIR/stock_screen_scores.csv` 和 `$TEMP_DIR/stock_screen_selected.txt`，并把同一份 instruments 文件复制到 `instruments/cluster_mapping_selected.txt`。`adaptive` 和 `listing` 读 `$TEMP_DIR` 那份。`regime` 和 `hrp` 读 instruments 里那份。`--score-min` 改这条线。

### `ashare-daily screen-review`

读 `$TEMP_DIR/stock_screen_scores.csv`，用 `--as-of`（不写就是今天）之前的收盘价算近 5、20、60 日收益。写到 `$TEMP_DIR/stock_screen_review/{YYYYMMDD}/`：`missed_by_score.csv`、`weak_selected.csv` 和 `screen_review_{YYYYMMDD}.md`。第一张表是没选上、近 20 日涨得最好的。第二张表是选上、近 20 日最弱的。

### `ashare-daily cluster-map`

不在日常顺序里。`adaptive` 和 `listing` 读 `screen` 写出的名单。这条命令仍是旧的聚类：距离 `0.60`、选出 100 只、评分用夏普动量、去噪关闭。写出 `cluster_mapping.csv`、`cluster_mapping_selected.csv` 和 `cluster_mapping_selected.txt`，都在 `TEMP_DIR` 下。风险步骤只有在本地 json 的 `paths.etf_risk_report_script` 指向真实文件时才会跑。

召回率审计器不是子命令，也不改日更池子。`POOL_*` 会被忽略。判定带用目标 100、距离 0.60、10 个交易日、相关性 0.8 的近亲。下一次 `cluster-map` 之前，把 `stock_cluster_mapping_selected.csv` 和对应的 metadata JSON 复制成 `$TEMP_DIR/stock_cluster_mapping_selected_snapshot.csv` 与 `$TEMP_DIR/stock_cluster_mapping_selected_metadata_snapshot.json`，因为日更会覆盖现场文件。

```bash
python -m ashare_daily.pool.builder.recall_audit --max-anchors 5
```

这次试跑会覆盖 `$TEMP_DIR/pool_recall_audit.csv` 和 `pool_recall_audit_summary.json`。`band_scope` 为 `smoke` 时不是全量判定。qlib 标记默认不进测试。要跑它用 `pytest -m recall_qlib -o addopts=`。

### `ashare-daily cluster-review`

对照上一次留下的 `stock_cluster_mapping_selected.csv` 和 `stock_cluster_mapping.csv` 做质量复查。这两份是旧聚类表，不是 `stock_screen_scores.csv`。跳过 `cluster-map` 时，这两份文件保持原样。`--future-end` 默认是今天。复查结果写到复查输出目录。这条不刷新 screen 名单，也不刷新 listing HTML。

### `ashare-daily regime --skip-rebuild --skip-html`

按 `--as-of` 所在月份更新状态切换信号分片。不写 `--as-of` 时日期是今天，不是 `2026-09-24`。命令先确认验证目录存在，删掉该月的 `.done`，保留 `.signals.csv`，再跑信号回测（`--eval-start 2024-06-01`，`--horizon 10`）。`--skip-rebuild` 跳过反转指标重算。`--skip-html` 跳过状态 HTML，所以不会写出 `$PLOTLY_ROOT/{YYYYMMDD}all_stock`。2026 年 9 月共用一份分片 `2026-09.signals.csv`，后面的 `adaptive` 和 `listing` 都要这份文件。

### `ashare-daily adaptive --as-of 2026-09-24`

给聚类选出的 100 只股票画自适应阶段 HTML，截止日期是 2026-09-24。画图起点和训练截止默认都是 `2026-04-01`。它读取 `2026-09.signals.csv`，文件不在就直接退出。HTML 写到 `$PLOTLY_ROOT/20260924all_adaptive_stock`。训练命中 `$PLOTLY_ROOT/_train_cache` 就不再重训。除非加上 `--no-ticket-card`，同一目录里还会写一张 ticket card。这个目录是 `listing` 的配置来源，不是上市以来那份 HTML。

### `ashare-daily listing --as-of 2026-09-24`

按每只股票的上市日画到 2026-09-24。启动前同时要求 `2026-09.signals.csv` 和 `$PLOTLY_ROOT/20260924all_adaptive_stock` 都存在。adaptive 目录缺失时退出并打印该路径。HTML 写到 `$PLOTLY_ROOT/20260924_from_listing_stock`。增量模式会在 `PLOTLY_ROOT` 下找更早的 `*_from_listing_stock`，只补下一根 K 线。缺了不止一天就退回全量重画。补丁会续上前一份 HTML 里已经画好的 EWMA 上下轨。图 12 默认会加，加上 `--no-fig12` 才跳过。

### `ashare-daily hrp`

给聚类股票池画 HRP 树状图。代码里的默认截止日期是 `2026-09-02`，回看 252 天。距离用生产默认 `0.60`。页面是 `$TEMP_DIR/hrp_dendrogram.html`。旁边的代表清单是 `cluster_representatives_20260902.csv`，文件名没有距离后缀。要对齐 2026-09-24，需要自己加上 `--asof-date` 和 `--output`。

### `ashare-daily hrp --dist-t 0.8`

同一张树状图，距离改成更粗的 `0.8`。HTML 默认仍是 `$TEMP_DIR/hrp_dendrogram.html`，所以会覆盖上一条 `hrp` 写出的页面。代表清单单独保存为 `cluster_representatives_20260902_d080.csv`（`0.8` 写成 `_d080`）。不传 `--asof-date` 时，截止日期仍是 `2026-09-02`。

### `ashare-daily triggers --listing-dir "$PLOTLY_ROOT/YYYYMMDD_from_listing_stock"`

扫描上市以来 HTML，把下一交易日的触发价写回这个目录：`next_day_triggers_{下一交易日}.md`、`.csv`，以及 `_hard_touch.csv`。锚是 `SH000300`。上面这一行里的 `YYYYMMDD` 是占位符。对 2026-09-24 这批，要换成 `20260924`，并且先在 shell 里导出 `PLOTLY_ROOT`。`config.env` 只由 `ashare-daily` 读取，shell 不会展开里面的变量，未展开的 `$PLOTLY_ROOT` 会原样传进参数。扫描器还要求 `--as-of`（最后收盘日）和 `--next-day`（下一交易日）。这一批应写成：

```bash
export PLOTLY_ROOT="$(grep -E '^PLOTLY_ROOT=' config.env | cut -d= -f2-)"
ashare-daily triggers \
  --listing-dir "$PLOTLY_ROOT/20260924_from_listing_stock" \
  --as-of 2026-09-24 \
  --next-day 2026-09-25
```

### `ashare-daily rules7 --as-of 2026-09-30`

把当天的图9规则清单写进 `$PLOTLY_ROOT/20260930_from_listing_stock`：`rules7_checklist_{收盘日}.csv` 和 `.md`。不写 `--listing-dir` 时，目录由 `--as-of` 拼出来；两个都不写时，日期是今天。锚是 `SH000300`。`$TEMP_DIR/cluster_representatives_{YYYYMMDD}.csv` 存在时，清单带上聚类列。

## 示例页面

上面 [一页上市以来的图](#一页上市以来的图) 是 2026-11-19 美的集团页面的裁图。仓库里放着的可交互 HTML 仍是比亚迪。打开方式见 [examples/查看HTML.md](examples/查看HTML.md)，文件是 `examples/regime_transition_SZ002594_比亚迪_20110630_20260924_adaptive.html`。

## 测试

```bash
pip install -e .
python -m pytest tests/test_paths.py tests/test_config_env.py tests/test_cli_argv.py tests/test_regime_resume.py tests/test_validation_precheck.py tests/test_listing_worker.py tests/test_as_of.py tests/test_filter_config.py tests/pool
```

`tests/pool` 里的 `test_export_mapping_columns_and_no_diagnostics_on_main_csv` 仍可能因 `KeyError: ma_stack` 失败。这次改目录之前就有这个失败。
