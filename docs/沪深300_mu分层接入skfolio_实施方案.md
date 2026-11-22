# 沪深300 μ 分层接入 skfolio:实施方案

| 项 | 内容 |
| --- | --- |
| 日期 | 2026-11-22 |
| 状态 | 草案,等你确认。本文只规定改什么、怎么验,没有改任何代码 |
| 依据 | [`designs/csi300-mu-layers-skfolio.md`](designs/csi300-mu-layers-skfolio.md)(方案 A:先验统一、α 开关、回归测试) |
| 动到的文件 | `src/ashare_daily/csi300_l2_skfolio.py`、`tests/test_csi300_l2_skfolio.py`、`scripts/csi300_l2_eval.py`、`scripts/csi300_l2_alpha_research.py`(一行),文档两处小改 |
| 运行环境 | `/home/huangtuo/python/envs/py312`(skfolio 1.12.8,带 SCIP)。默认 `python3` 是 skfolio 0.15.2,没有 SCIP,不能用 |
| 证据口径 | 下文数字来自合成数据上的实测和对现有代码的实际运行,脚本在 `/tmp`,未入库;§7 的测试夹具会把这些数字固化进仓库。没有联网检索 |
| 工作量 | 人约 1 天,CC 约 1 小时,另加 4 次 `eval` 重放的机时(每次预计十几分钟到半小时) |

## 0. 摘要

**做什么。** 把休眠的变体 H 改成"μ = 均衡先验 π + 过门槛才打开的小倾斜 α"。门槛没过时 α 恒为 0,H 就是成本敏感的均衡复制。变体 G 一行不动,继续做基线。

**落地前逐行核对代码,发现四件设计文档没写到的事。它们改变了实现和验收口径:**

1. H 里现有的 `max_turnover=0.5` 在 skfolio 里是**逐资产**权重变动上限,不是总换手。`previous=None` 时它等于"每只权重不超过 0.5"。后果:持仓上限为 1 的行业无解,静默回退成 G 的选择,α 完全不起作用;上限为 2 的行业每只最多 0.5,α 一强就顶成 0.5/0.5。这类上限为 1、成员数不少于 2 的行业有 44 个,占当前成分表指数权重的 46.6%。目前没有账本数字受影响,因为 H 从没被构建过(四个价格信号都没过门槛)。
2. G(`BenchmarkTracker`)**不吃** `transaction_costs` 和 `previous_weights`。它最小化跟踪误差,没有收益项,而 skfolio 把成本只扣在期望收益里。实测成本从 0 到 5%、有无上期持仓,权重差都是 0。账本里 G 比 F 多出的 75 次换股和 0.67 个百分点成本(1.05% 对 0.38%),至少有一部分来自这里。
3. 一次性成本直接放进日度效用会把组合冻住:在夹具上,10 bps 的换股成本比一天的效用增益大一到两个数量级。要按预期持有期摊销。
4. "α=0 复现 G"不能按权重比。同一个平坦谷底里,两个求解器的落点相差 0.05;而且在一个夹具上,G 在默认 SCIP 容差下选错了名字(没选到真最优,F7)。要比的是跟踪误差。

**要你拍板的三件事(默认值已给,不回复就按默认做):**

| 问题 | 默认 | 备选 |
| --- | --- | --- |
| G 要不要改成成本敏感 | 不改。G 是账本基线,改了会动已有数字;本计划只加一条特征化测试把现状钉住 | 另开一个小改动:给 G 加摊销成本项或收紧 SCIP 容差 |
| 均衡风险厌恶 δ | 1.9(ERP 4.3% 除以指数波动 15% 的平方) | 4(相当于现有 `risk_aversion=2.0`),作为灵敏度跑 |
| 成本摊销天数 | 20 个交易日 | 60,作为灵敏度跑 |

## 1. 范围

**做:**

- H 的 μ 改成 π + κ·IC·σ·z/√h,λ=δ/2。
- 删掉 `max_turnover`,成本按持有期摊销。
- 门槛开关:`verdict.csv` 里没有通过的信号,α 强制为 0;H 在 α=0 时也构建。
- 覆盖报告(缺评分的成员数和权重)和回退计数。
- 9 条新测试,1 条现有测试改成显式传 α。
- 在实盘窗口上做 4 次重放(一次对账 G,三次主配置与灵敏度)。

**不做:**

- 300 只联合优化(方案 B)、对冲腿 carry(方案 C)、放开行业权重带(阶段 2)。
- 改 G、改 B 的 ETF μ 流水线。
- 多个信号合并(`OpinionPooling` 等)。B 的 μ 将来作为 `scores.csv` 里的一个 signal 进来,走同一个门槛,接口不用改。

## 2. 已核对的事实

| 编号 | 事实 | 实测 | 对方案的影响 |
| --- | --- | --- | --- |
| F1 | skfolio 1.12.8 的效用是 μᵀw − λ·风险,没有 1/2,所以 δ 对应 λ=δ/2 | 3 资产夹具,δ=2:λ=1 还原 0.5/0.3/0.2;λ=2 给 0.731/0.208/0.062 | λ=δ/2 写死在 `tilt_industry` |
| F2 | 全篮子、α=0、无成本时,λ=δ/2 还原指数权重 | 5 只、T=250、特异波动 0.002 到 0.012、指数权重 0.40/0.25/0.15/0.12/0.08:最大权重差 3e-5;换成 λ=δ 时 0.48(0.88/0.11/0/0.008/0) | 用它做 λ 约定的回归测试,走生产路径 |
| F3 | G 不吃成本和上期持仓 | 上期持仓放在三只别的名字上,成本取 0、0.1%、1%、5%,G 选的都是同一组 3 只;`replicate_industry` 在成本 0 与 5%、有无上期持仓下权重差为 0.00 | G 的 `transaction_costs`、`previous_weights` 形同虚设(只有 `fallback` 用得上);用特征化测试钉住 |
| F4 | 一次性成本和日度效用单位不一致 | 上期持仓取 α=0 的组合,一次性 10 bps。不摊销:α_scale 取 0.2 和 0.0145 都不动(换手 0.000)。摊销 20 天:0.2 全换(换手 2.0),0.0145 部分换(0.6)。摊销 60 天:0.0145 也全换 | `transaction_costs = cost / COST_AMORTIZATION_DAYS`;测试钉住"不摊销冻结、摊销后会动" |
| F5 | `max_turnover` 是逐资产上限 | skfolio 文档原文。在现有测试用的 6 只夹具(评分随编号递增,`previous=None`)上跑当前 `tilt_industry`:`cap=1` 时 `weights_` 为 `None`,回退成 G 的选择;`cap=2` 与 `cap=3` 的结果都恰为 0.5/0.5。删掉 `max_turnover` 后,宽夹具上 `cap` 取 1、2、3 都不再回退,`cap=2` 的权重变成 0.60/0.40 和 0.43/0.57 | 删除 `max_turnover`;44 个行业(46.6% 权重)的 α 现在被静默忽略 |
| F6 | 最优点附近目标很平,两个求解器落点不同 | 宽夹具(15 只选 3):真最优 0.278/0.435/0.287,G 给 0.274/0.411/0.315,新路径给 0.273/0.459/0.268;同样 3 只;跟踪误差(RMSE)0.00357 对 0.00356;最大权重差 0.049(δ=1.9)、0.055(δ=2)、0.036(δ=4);求解时限取 3、10、30 秒结果完全一样 | 设计文档的"最大权重差 ≤ 0.03"在生产路径上不成立(0.0225 是脚手架配置下的数);验收改成同名加跟踪误差对等 |
| F7 | G 在默认 SCIP 容差下可能选不到真最优名字(只在这一个夹具上见过,真实数据里的频率没测) | 同一夹具 `cap=1`:G 选 S04(RMSE 0.007738);暴力枚举的最优是 S06(0.007664,低 0.97%)。把 `numerics/feastol` 收紧到 1e-9,G 改选 S06;只把 `limits/gap`、`limits/absgap` 设为 0 没有变化。新路径直接选 S06 | `cap=1` 只要求新路径的跟踪误差不比 G 差超过 2%,不要求同名。是否收紧 G 的容差不在本计划内(会动账本数字) |
| F8 | `max_tracking_error` 度量的是 RMSE | skfolio 文档原文。只留 α 项(去掉 π)时,夹具上跟踪误差贴到 0.00996(上限 0.01);含 π 时只有 0.006 左右 | 保留 0.01 不动。把组合拉回指数的是 π,不是这个上限 |

补充:`industry_member_counts(top_k=10, count=2)` 让最重的 10 个行业持仓上限为 2,其余 69 个为 1。79 个行业里 25 个只有 1 个成员。

## 3. 与设计文档的差异

| 设计文档 | 本方案 | 原因 |
| --- | --- | --- |
| 前提 5、成功标准 1:同名且最大权重差 ≤ 0.03 | `cap=3` 夹具:同名,新路径跟踪误差不超过 G 的 1.02 倍,最大权重差 ≤ 0.10。`cap=1` 夹具:只要求跟踪误差不超过 1.02 倍 | F6、F7 |
| 成功标准 4:α=0 的账本复现 G(净超额 −2.47%、跟踪误差 5.24%、换股 176 次) | 只在优化器成本为 0 时重放,判据换成 gross 累计超额、日标准差、回退率(§5)。成本感知版本不要求复现,只要求并排报告 | F3、F4、F7 |
| 方案内容:沿用 `transaction_costs`、`max_turnover` | `transaction_costs` 按持有期摊销;删除 `max_turnover` | F4、F5 |
| 没提回退 | 回退计数;门槛没过时 H 也构建(α=0) | 防止静默回退再发生;α=0 时的 H 就是"均衡复制" |
| 没提 G | G 不改,只加特征化测试 | F3、F7。改 G 要你单独决定 |

设计文档本身没有改动,仍是草案。需要的话我再把这几处同步进去。

## 4. 设计

### 4.1 μ 的构成

| 项 | 定义 | 说明 |
| --- | --- | --- |
| π | δ·Σ·w_b | w_b 是行业内可用成员的指数权重,归一化到和为 1(skfolio 的 `EquilibriumMu` 按给定权重原样使用,不会替你归一化)。Σ 用 `EmpiricalCovariance`,风险项用同一个 |
| λ | δ/2 | F1 |
| α_i | κ·IC·σ_i·z_i/√h | z_i:行业内评分的 z 分数(ddof=1,只用有评分的成员算,缺评分记 0,有评分成员不足 2 个时全为 0)。σ_i:窗口内 r_i 减行业篮子日收益的样本标准差,是研究里特质收益波动的代用品。h=5,和 IC 研究的持有期一致 |
| κ | max(0, 1 − 1/t²) | t² − 1 估计真实效应的平方,把 t 值里的噪声扣掉。t=3.83 时 0.93,t=2.0 时 0.75。启发式,不调参。它不修正四个信号的多重检验,那是门槛的事 |
| IC、t | `verdict.csv` 里通过的信号的 `mean_ic`、`t_stat` | 没有通过的信号,α 整体为 0 |

为什么 α 要除以 √5:IC 衡量的是评分对 5 日收益的相关,5 日收益的期望是 IC·σ_日·√5·z,折成每天是 IC·σ_日·z/√5。

在行业内 α=0 时,效用 π·w − λ·wᵀΣw 等于 −λ·(w−w_b)ᵀΣ(w−w_b) 加常数,所以最大化效用就是最小化对指数的跟踪方差。这就是"α=0 退化成复制"的代数来源。

### 4.2 优化设置

H 继续用 `MeanRisk`(`MAXIMIZE_UTILITY`)。不能用 `BenchmarkTracker`:它是 `MINIMIZE_RISK`,没有收益项,放不下 α 和成本。

| 参数 | 现状 | 新 |
| --- | --- | --- |
| `risk_aversion` | 2.0 | δ/2(默认 0.95) |
| `prior_estimator` | `EmpiricalPrior(mu_estimator=FixedMu(0.0005*z))` | `EmpiricalPrior(mu_estimator=EquilibriumAlphaMu(...), covariance_estimator=EmpiricalCovariance())` |
| `max_tracking_error` | 0.01 | 不变 |
| `cardinality`、`solver`、`solver_params` | 沿用 | 不变 |
| `previous_weights` | 上期持仓 | 不变 |
| `transaction_costs` | `cost` | `cost / COST_AMORTIZATION_DAYS` |
| `max_turnover` | 0.5 | 删除 |
| 失败处理 | 回退 `replicate_industry` | 不变,但计数 |

摊销的道理:一笔 c 的一次性成本换来每天 ΔU 的效用增益,持有 H 天,值得换当且仅当 H·ΔU > c·换手,即日度成本取 c/H。F4 的数字显示这个量级不退化:不摊销全冻结,摊销 60 天全换,20 天介于其间。

### 4.3 开关

- 新函数 `alpha_scale_from_gate(mean_ic, t_stat, positive_year_fraction, stress_nonnegative) -> float`,放在 `signal_passes` 旁边。不过门槛返回 0.0;过了返回 `mean_ic * max(0, 1 - 1/t_stat**2)`。
- `tilt_industry` 的 `alpha_scale` 默认 0.0,忘了传就是不倾斜(失败关闭)。
- eval 脚本里用 `_gate_decision(alpha_dir) -> (信号名或 None, alpha_scale)` 取代 `_passed_signal`。它从 `verdict.csv` 的数字重新算 `signal_passes`,不信 `passed` 那一列(门槛只在代码里有一个定义)。多个信号通过时取 t 值最大者,和现状一致。
- 按反转信号现在的数字(IC 0.0156,t 3.83)算,`alpha_scale` 约为 0.0145。它没过门槛,所以实盘里 α 仍是 0。

### 4.4 覆盖报告与回退计数

- `alpha_coverage(alpha, member_weight) -> (缺评分的成员数, 缺评分的权重占比)`,纯函数。`walk_tilt` 对每个 as-of 日累计,结束时打印窗口内的平均值和最大值。现状基线:300 只里 77 只缺评分,占 21.0% 权重。
- `tilt_industry` 接受可选的 `stats` 字典,记录 `solved` 和 `fallback` 两个计数。`walk_tilt` 结束时打印回退比例。F5 说明静默回退会让整个倾斜失效而没人发现,所以它要有计数。

### 4.5 接口

| 对象 | 变化 | 说明 |
| --- | --- | --- |
| `EquilibriumAlphaMu(BaseMu)` | 新增,参数 `weights`、`risk_aversion`、`alpha`、`covariance_estimator` | 按 `FixedMu` 的写法(只存参数,`fit` 里算 `mu_`)。`mu_` 等于 skfolio `EquilibriumMu` 的 `mu_` 加 `alpha`;`alpha` 为空时与 `EquilibriumMu` 逐位相同 |
| `FixedMu` | 删除 | 只有 H 用它,换完没有引用 |
| `tilt_industry` | 位置参数不变;新增仅关键字 `alpha_scale=0.0`、`delta=EQUILIBRIUM_DELTA`、`cost_amortization_days=COST_AMORTIZATION_DAYS`、`stats=None` | 现有调用和测试不会因签名断掉 |
| `walk_tilt` | 新增仅关键字 `alpha_scale=0.0`、`delta`、`cost_amortization_days`;`alpha_of` 可返回空 Series | 默认同样失败关闭 |
| `alpha_scale_from_gate`、`alpha_coverage` | 新增 | 见上 |

## 5. 预注册:常量与判据(冻结表)

提交本文档即冻结。冻结之后任何改动都在文末"变更记录"加一行并写明原因。重放结果不能用来回头改这张表。

| 项 | 值 | 来源或理由 |
| --- | --- | --- |
| `EQUILIBRIUM_DELTA` | 1.9 | ERP 4.3% ÷ (指数年化波动 15%)² ≈ 1.91。灵敏度:4.0 |
| λ | δ/2 | F1 |
| `SIGNAL_HORIZON_DAYS` | 5 | 与 `csi300_l2_alpha_research.py` 的 `HOLDING_PERIOD` 同源(该脚本改成引用它,值不变) |
| κ | max(0, 1 − 1/t²) | §4.1,启发式,不调参 |
| `COST_AMORTIZATION_DAYS` | 20 | 按月度换手的粗略持有期,假设值,不调参。灵敏度:60 |
| `MAX_INDUSTRY_TRACKING_ERROR` | 0.01 | 现有 |
| `SOLVER_SECONDS` | 3 | 现有 |
| 门槛 | 现有 `signal_passes`(IC>0、HAC t>2、至少 2/3 年份为正、2015/2018/2022/2024 不翻) | 现有,不动 |
| 夹具等价判据(cap=3) | 同名;新路径跟踪误差 ≤ G × 1.02;最大权重差 ≤ 0.10 | 实测 0.997 倍、0.049 |
| 夹具等价判据(cap=1) | 新路径跟踪误差 ≤ G × 1.02 | 实测 0.990 倍(名字不同,新路径更好) |
| 实盘重放判据(优化器成本 0,α=0,H 对 G) | gross 累计超额相差 ≤ 0.30 个百分点;日标准差相对差 ≤ 5%;回退占比 ≤ 5%。换股次数只报告 | 占位值,没有噪声底可参照:夹具上 G 的结果与求解时限无关(F6),G 对 G 标定不出噪声 |
| 判据不达标时 | 不放宽。先列出 H 与 G 选名不同的(日期,行业)格子,算两者的样本内跟踪误差比;比值 ≤ 1.02 的算无害并列,在变更记录里由你一次性重定允差 | 防止事后调阈值 |
| 主配置与灵敏度 | 主配置 δ=1.9、摊销 20 天;灵敏度 δ=4.0 和摊销 60 天各跑一次。**只报告,不据账本结果挑参数** | 98 个交易日、一个调样周期、指数跌 17.9% 的窗口,只够做健全性检查 |

## 6. 代码改动清单

| 文件 | 改动 |
| --- | --- |
| `src/ashare_daily/csi300_l2_skfolio.py` | 新增常量 `EQUILIBRIUM_DELTA`、`SIGNAL_HORIZON_DAYS`、`COST_AMORTIZATION_DAYS`;新增 `EquilibriumAlphaMu`、`alpha_scale_from_gate`、`alpha_coverage`;重写 `tilt_industry` 的 μ 与优化设置(§4.2),加 `stats`;`walk_tilt` 透传新参数并打印覆盖和回退;删除 `FixedMu`;模块文档里补一句 H 的 μ 构成 |
| `tests/test_csi300_l2_skfolio.py` | 新增 9 条测试(§7);`test_tilt_also_respects_the_cap` 改成显式传 `alpha_scale` |
| `scripts/csi300_l2_eval.py` | `_passed_signal` 换成 `_gate_decision`;只要给了 `--alpha-dir` 就构建 H(过门槛叫 `H_skfolio_<信号>`,否则叫 `H_skfolio_equilibrium`);新增 `--h-cost-bps`(默认等于 `--cost-bps`,只改 H 的优化器成本,模拟扣费仍按 `--cost-bps`)、`--mu-delta`、`--cost-amort-days`;打印所选信号和 `alpha_scale`;代表股目录由 `reps_skfolio_alpha` 改名 `reps_skfolio_mu`(仓库内没有别处引用) |
| `scripts/csi300_l2_alpha_research.py` | `HOLDING_PERIOD = SIGNAL_HORIZON_DAYS`,从库里导入。值不变,不影响研究结果 |
| `docs/skfolio行业内选股与alpha检验.md` | 重放跑完后,在 §4 表里加 H 的行,在 §5 改"变体 H 没有构建"那一条 |
| `docs/代表股对冲_IF实盘口径评估.md` | 第 49 行"折成年化约 −8%"改为"分红加基差 −2.25%/98 个交易日,折成年化约 −5.7%;−8.5% 是基差单项" |

`scripts/csi300_l2_futures_ledger.py` 不用改:它按 `--eval-dir` 里的 `daily_*.csv` 通配读取,H 会自动出现在 IF 账本里。

## 7. 测试计划(先写测试)

夹具:

- `_window`(现有):6 只、80 个交易日、等权。
- `_wide_window()`(新):15 只、120 个交易日,随机数种子 7,**调用顺序固定**:先 `f ~ N(0, 0.010, T)`、`g ~ N(0, 0.006, T)`,再 `beta ~ U(0.7, 1.3, n)`、`idio ~ U(0.006, 0.016, n)`,再噪声 `N(0, 1, (T, n))`,收益 `R = f·betaᵀ + g + 噪声·idio + 0.0003`,最后 `w_b ~ Dirichlet(1.5·1ₙ)` 作为指数权重。上面所有实测数都来自这个顺序。
- `_full_basket_window()`(新):5 只、T=250、种子 5。先抽公共因子 `N(0, 0.01, T)`,再抽噪声 `N(0, 1, (T, 5))`。收益 = 公共因子 × beta + 噪声 × 特异波动,beta 取 0.8、0.9、1.0、1.1、1.2,特异波动取 0.002、0.004、0.006、0.009、0.012,指数权重 0.40/0.25/0.15/0.12/0.08。
- 评分向量:`default_rng(11)` 抽 15 个标准正态数,按 `_wide_window` 的列顺序对应。
- z 暴露:组合权重与行业内 z 分数(15 只全有评分,ddof=1)的内积。
- "持有某只"指权重大于 1e-4;"同名"指两个组合持有的名字集合相同。
- 跟踪误差指组合日收益相对指数篮子日收益的 RMSE(与 skfolio 的 `max_tracking_error` 同口径)。

| # | 测试 | 断言 | 依据 |
| --- | --- | --- | --- |
| 1 | `test_equilibrium_alpha_mu_is_prior_plus_alpha` | `alpha` 为空时 `mu_` 与 skfolio `EquilibriumMu` 逐位相同;加 α 后两者之差等于 α | 构造 |
| 2 | `test_risk_aversion_is_half_of_delta` | `_full_basket_window`,`cap=5`,α=0,成本 0:权重等于指数权重,最大偏差 ≤ 1e-3 | F2(实测 3e-5;λ=δ 时 0.48) |
| 3 | `test_zero_alpha_tracks_as_well_as_replication` | `_wide_window`,α=0,成本 0,无上期持仓。(a) `cap=3`:同名,新路径跟踪误差 ≤ G × 1.02,最大权重差 ≤ 0.10。(b) `cap=1`:新路径跟踪误差 ≤ G × 1.02 | F6、F7 |
| 4 | `test_closed_gate_zeroes_alpha` | (a) `alpha_scale_from_gate` 对现有门槛测试里所有不过的组合返回 0.0,对 (0.02, 2.5, 0.7, True) 返回 0.0168。(b) 给 `tilt_industry` 很强的评分但 `alpha_scale=0.0`,权重与评分为空时逐位相同 | 构造 |
| 5 | `test_open_gate_tilts_toward_alpha` | `_wide_window`,`alpha_scale=0.0145`,成本 0:组合的 z 暴露至少比 α=0 时高 1.0;不超过 3 只;权重和为 1;跟踪误差 ≤ 0.01 | 实测 z 暴露从 −0.07 到 +1.37,跟踪误差 0.0036 到 0.0059 |
| 6 | `test_one_off_cost_is_amortized_over_the_holding_period` | 上期持仓取 α=0 的组合,`alpha_scale=0.2`,成本 0.001。`cost_amortization_days=1`:换手 ≤ 1e-6(冻结)。`=20`:换手 ≥ 1.0 | F4(实测 0.000 与 2.0) |
| 7 | `test_every_cap_is_solved_not_fallen_back` | `_wide_window`,α 开,`cap` 取 1、2、3:`stats["fallback"] == 0` | F5(实测三种 `cap` 在 α 关和开时都不回退) |
| 8 | `test_alpha_coverage_counts_missing_members_and_weight` | 4 个成员权重 4/3/2/1,评分只给前两个:返回 (2, 0.3) | 构造 |
| 9 | `test_benchmark_tracker_ignores_transaction_costs` | 特征化测试。`replicate_industry`,`_wide_window`,`cap=3`,上期持仓取标准差最大的 3 只:成本 0 与 0.05 的权重逐位相同 | F3 |

测试 9 断言的是现状。将来 G 改成成本敏感时,这条要删掉或反转,它的作用是不让人误以为 G 在管成本。

测试 3(b) 里新路径选的名字和 G 不同是正常的(F7),所以只比跟踪误差。

现有 4 条测试都要继续通过。基线:`4 passed`,约 8 秒。新增测试的 SCIP 求解每次约 1 秒,远小于 3 秒时限,结果不依赖时限。

## 8. 实施步骤

| 步 | 做什么 | 完成标准 |
| --- | --- | --- |
| 0a | 基线提交。下面这 6 个要改的文件现在都是 git 未跟踪(`??`),没有历史可还原,§9 的回滚靠这一步。只 `git add` 这 6 个路径,不要带上工作区里你其他未提交的改动(见下方命令) | `git show --stat HEAD` 里只有这 6 个文件 |
| 0b | 冻结 §5:提交本文档(和设计文档)。你来提交,我不替你提交 | 文档进入 git |
| 1 | 基线与特征化:跑现有测试;先写测试 9 | 4 条现有测试通过;测试 9 立刻通过 |
| 2 | 先写其余新测试(1 到 8)和 `test_tilt_also_respects_the_cap` 的改动 | 红:导入失败或断言失败。不能全绿,全绿说明测试没测到东西 |
| 3 | 实现,每做完一块跑一次测试。顺序:常量加 `EquilibriumAlphaMu`(测试 1);重写 `tilt_industry`(2、3、5、6、7);`alpha_scale_from_gate`、`alpha_coverage`(4、8);`walk_tilt` 透传;删 `FixedMu`;`HOLDING_PERIOD` 改引用 | 全部 13 条测试通过 |
| 4 | 接线 eval 脚本(§6) | 不带 `--alpha-dir` 时 `eval` 的行为与改动前一致 |
| 5 | 重放 R0:优化器成本 0,α=0,H 对 G | 满足 §5 的实盘重放判据 |
| 6 | R1 主配置;R2、R3 灵敏度;跑 IF 账本 | 并排报告表(见 §9);三次运行都没有崩溃 |
| 7 | 文档:更新 `skfolio行业内选股与alpha检验.md`,改 `代表股对冲_IF实盘口径评估.md` 第 49 行 | 数字与 `variants_summary.csv` 对得上 |
| 8 | 12 月 14 日调样之后,用同一套参数记录第一截样本外 | 只记录,不调参 |

基线提交(步 0a)只含要改的 6 个文件:

```bash
cd /home/huangtuo/ashare-daily
git add src/ashare_daily/csi300_l2_skfolio.py tests/test_csi300_l2_skfolio.py \
  scripts/csi300_l2_eval.py scripts/csi300_l2_alpha_research.py \
  docs/skfolio行业内选股与alpha检验.md docs/代表股对冲_IF实盘口径评估.md
git commit -m "Baseline: CSI300 L2 skfolio files before the mu-layer change"
```

这 6 个文件依赖的 `src/ashare_daily/csi300_l2_reps.py` 和 `scripts/csi300_l2_futures_ledger.py` 也是未跟踪的,本计划不改它们。要不要一起纳入基线,你定。

测试命令:

```bash
cd /home/huangtuo/ashare-daily
/home/huangtuo/python/envs/py312/bin/python -m pytest tests/test_csi300_l2_skfolio.py -q
```

重放命令(步 5 到 6)。输出目录一律另起,不写进现有账本用的 `eval/`、`reps/`:

```bash
cd /home/huangtuo/ashare-daily
PY=/home/huangtuo/python/envs/py312/bin/python
STOCK=/home/huangtuo/temp/stock/hs300_sw2

# R0 重放:H 的优化器成本为 0,和 G 在同一次运行里并排
$PY scripts/csi300_l2_eval.py --start 2026-06-16 --end 2026-11-09 --with-skfolio \
  --alpha-dir $STOCK/alpha --h-cost-bps 0 \
  --out-dir $STOCK/eval_mu_replay --reps-dir $STOCK/reps_mu_replay

# R1 主配置(成本感知,δ=1.9,摊销 20 天)
$PY scripts/csi300_l2_eval.py --start 2026-06-16 --end 2026-11-09 --with-skfolio \
  --alpha-dir $STOCK/alpha \
  --out-dir $STOCK/eval_mu_live --reps-dir $STOCK/reps_mu_live
$PY scripts/csi300_l2_futures_ledger.py \
  --eval-dir $STOCK/eval_mu_live --out-dir $STOCK/futures_mu_live

# R2、R3 灵敏度:各加一个参数,输出目录各自另起
#   R2: --mu-delta 4.0          --out-dir $STOCK/eval_mu_delta4
#   R3: --cost-amort-days 60    --out-dir $STOCK/eval_mu_amort60
```

首次运行用 `time` 记下 R0 的耗时。现有文档说 `--with-skfolio` 约十几分钟,H 多一次求解,预计翻倍。

## 9. 验收与回滚

**验收:**

1. `pytest tests/test_csi300_l2_skfolio.py` 全绿(4 条现有、其中 1 条改过,加 9 条新增)。
2. R0 满足 §5 的实盘重放判据。同一次运行里 A 到 G 各行与现有 `eval/variants_summary.csv` 一致,允许浮点末位差异(G 的代码没动,这一条验证接线没带偏;前提是行情数据自上次运行以来没有被重新复权或回填)。
3. R1 跑通,给出并排表:H 与 G、F 的 gross 与净超额、日标准差、年化跟踪误差、换股次数、换股成本、回退比例、覆盖(缺评分只数与权重占比)。**这张表没有通过线。** H 与 G 的差异是设计的产物(成本感知),不是缺陷。
4. 门槛没过时,H 的 α 为 0,打印里能看到"alpha_scale 0.0"。

**回滚:** 所有改动都在 H 路径上,而 H 从没进过账本。不带 `--alpha-dir` 就不构建 H,现有账本流程不变。要撤销,把那 6 个文件还原到步 0a 的基线提交(`git checkout <基线提交> -- <文件>`)。没做步 0a 就没有回滚点。

## 10. 风险与未决问题

| 风险或问题 | 影响 | 处理 |
| --- | --- | --- |
| 近似并列的名字会翻转(F7),成本摊销只能部分抑制 | 换股次数可能比预期多 | R1 报告换股次数;灵敏度 R3 看摊销天数的影响 |
| δ 与摊销天数共同决定组合有多"粘",都没调参 | H 对 G 的差异很大程度取决于这两个值 | 预注册、跑灵敏度、不据账本挑参数 |
| `alpha/scores.csv` 只覆盖 223/300 只(缺 77 只,21.0% 权重,半导体缺 16/20,证券缺 7/20),原因没查 | 小行业的 z 分数基于少数几只;"门槛在沪深300上通过"的含义打折 | 覆盖报告每次运行打印。逐只查原因,输出一行一只的表,原因归入:不在 qlib 成员文件、缺 bin、历史不足、其他。12 月 14 日前完成 |
| B 的 μ 过门槛的窗口(从 2013 年逐只重跑,还是看结果前预注册一个短窗版) | 决定 B 的 μ 有没有资格进 `scores.csv` | 不在本计划内。12 月 14 日前在看到任何 B 的 μ 输出之前固定 |
| 行业标签是当前分类向后套用,幸存者偏差未处理 | IC 研究偏乐观 | 沿用现有声明,不在本计划内 |
| σ_i 用"对行业篮子的残差波动"代替 IC 研究里的特质收益波动 | α 的尺度有偏差,按比例传进倾斜幅度 | 已在 §4.1 标明,没有单独检验。按 κ·IC≈0.0145、σ 在 1.1% 到 1.5% 估算,α 约为每天每个 z 0.7 到 1 bp |
| G 的 SCIP 容差可能让 `cap=1` 的选名差约 1% 跟踪误差(F7,只在一个夹具上见过,真实数据里的频率没测) | G 可能不是严格的最小跟踪误差基线 | 不在本计划内。R0 不达标时要列出"选名不同的格子"(§5),那份清单会给出真实数据上的频率;达标就不会产生它。你再决定是否收紧 `numerics/feastol`(会动账本数字) |

## 11. 本计划之外

- 方案 C(对冲腿 carry 层):账本最大一行是基差 −3.41%/98 天,本计划做完后的第一个后续实验。
- 阶段 2:行业篮子层面的信号过同一套门槛后,才放开行业权重带。
- G 改成成本敏感(见 §0 的第一个问题)。

## 变更记录

| 日期 | 改动 | 原因 |
| --- | --- | --- |
| 2026-11-22 | 初稿 | |
