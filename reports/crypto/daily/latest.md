# 每日加密交易决策

生成时间：2026/12/02 01:24:41 北京时间
覆盖资产：BTC / ETH / SOL / 热门永续候选

## 1. 总判断

- 市场状态：偏多
- 今日主策略：主策略是回踩做多 BTC/ETH/SOL 中结构最强者，热门币只做确认后的短线机会。
- 风险偏好：mixed。跨资产信号混合，crypto 方向主要看 BTC 结构、funding/OI 和新闻催化。
- 情绪代理：Fear & Greed 12 / Extreme Fear；ETH gas 0.2083 gwei，链上交易很便宜，gas 本身不是风险源。
- 杠杆状态：Coinalyze 多空比和 OI history 已纳入；强平使用已发生强平流，不使用伪 heatmap。
- 仓位建议：总仓位 20%-35%，单笔 5%-10%，只在回踩确认后加仓。
- 置信度：中等偏低到中等。原因是核心合约数据已接入，但 true liquidation heatmap、ETF flow、社交情绪仍缺。

我的猜测：当前更像“风险事件缓和后的修复行情”，不是无脑牛市启动。若 BTC 能稳在 1h/4h VWAP 上方，短线回踩多比追空更顺；但多头占比偏高的币不能追高。

## 2. 数据缺口

- 强平热力图：缺失/未验证；当前只使用 Coinalyze 已发生强平流。
- ETF flows：缺失/未验证；还未接稳定 BTC/ETH ETF flow API。
- ETH 社交情绪：缺失/未验证；当前只有 RSS 新闻叙事和 Fear & Greed。
- 宏观代理：已用 ETF 代理行情判断，但不是官方 DXY/收益率/VIX。

## 3. 宏观与消息面

宏观/新闻结论：新闻层显示宏观/地缘事件仍是 BTC 反弹的重要催化，尤其是伊朗/霍尔木兹相关风险缓和叙事。
预测市场入口：接口入口：https://gamma-api.polymarket.com/markets?active=true&closed=false&search=<query>；当前环境偶发超时，查询时需重试。。

主要新闻：
- Cointelegraph: Bitcoin stalls at $61.4K as Iran strike fears push oil to 2-week high (Tue, 01 Dec 2026 17:09:16 +0000)
- Decrypt: Fireblocks Pitches a Quantum-Safe Bitcoin Fix That Needs No Network Upgrade (Tue, 01 Dec 2026 14:01:03 +0000)
- Cointelegraph: Here’s what happened in crypto today (Tue, 01 Dec 2026 13:33:56 +0000)
- Cointelegraph: What if AI breaks Bitcoin’s SHA-256? Satoshi had a plan (Tue, 01 Dec 2026 13:30:00 +0000)
- Cointelegraph: Russia’s biggest bank rolls out wallets with BTC, ETH and USDT support (Tue, 01 Dec 2026 12:47:02 +0000)

交易含义：新闻如果只带来短线拉升，但 OI 上升、long ratio 偏高且价格不再创新高，容易变成反弹末端；如果新闻后价格守住 VWAP 并且回踩缩量，则更像可交易的修复。

## 4. BTC

- 实时价格：60,645，24h 相对 prevDay：+2.85%
- 成交/持仓：24h notional volume $5.22B，base volume 86.9K BTC，Hyperliquid OI 37.2K BTC；Coinalyze OI 24h 缺失/未验证。
- 7d/30d背景：短线反弹，但仍低于30d成本区；7d +1.42%，区间 57,257-62,207，位置 68.5%，VWAP 60,101；30d -22.57%，区间 55,170-81,177，位置 21.1%，VWAP 65,440
- 1h结构：阴线 O:60,686 H:60,850 L:60,609 C:60,646，VWAP上方，VWAP 59,886
- 4h结构：阴线 O:60,999 H:61,111 L:60,542 C:60,646，VWAP上方，VWAP 59,983
- 1d结构：阳线 O:59,588 H:61,495 L:59,248 C:60,647，VWAP下方，VWAP 67,785
- funding/premium：funding -<0.1%，premium -<0.1%
- Coinalyze long/short：缺失/未验证
- 估算多/空持仓：总 OI $2.26B；估多仓 $0；估空仓 $0。估算：Hyperliquid OI × 标记价 × Coinalyze 多空占比；不等同真实仓位分布或强平热力图。
- 估算强平价带：10x 多/空 54,581 / 66,710；25x 多/空 58,219 / 63,071；50x 多/空 59,432 / 61,858。未计维护保证金、真实入场分布和逐仓/全仓差异。
- 近6小时强平流：long liq 0.0000，short liq 0.0000。这是已发生强平流，不是热力图。
- 盘口深度/spread：bid 60,646 / ask 60,647，spread 1.0000 (0.0016%)，top20 bid 79.42 / ask 89.25，买卖盘接近平衡
- 支撑：60,542-60,609
- 压力：61,403-61,495
- 判断：偏多。24h 价格走强；价格站在1h VWAP上方；价格站在4h VWAP上方；价格仍低于30d日线VWAP，中期反弹尚未确认反转
- 策略：回踩支撑后做多，不追高
- 触发条件：回踩 60,542-60,609 不破，1h 重新站回 VWAP 后试多。
- 失效条件：跌破 60,542-60,609 且 OI 上升、价格不收回。

## 5. ETH

- 实时价格：1,686，24h 相对 prevDay：+2.76%
- 成交/持仓：24h notional volume $947M，base volume 563K ETH，Hyperliquid OI 635K ETH；Coinalyze OI 24h 缺失/未验证。
- 7d/30d背景：短线反弹，但仍低于30d成本区；7d +0.42%，区间 1,603-1,762，位置 52.3%，VWAP 1,673；30d -25.87%，区间 1,537-2,450，位置 16.4%，VWAP 1,880
- 1h结构：阳线 O:1,686 H:1,692 L:1,684 C:1,686，VWAP上方，VWAP 1,676
- 4h结构：阴线 O:1,699 H:1,703 L:1,682 C:1,686，VWAP上方，VWAP 1,680
- 1d结构：阳线 O:1,665 H:1,726 L:1,654 C:1,686，VWAP下方，VWAP 1,971
- funding/premium：funding +<0.1%，premium -<0.1%
- Coinalyze long/short：缺失/未验证
- 估算多/空持仓：总 OI $1.07B；估多仓 $0；估空仓 $0。估算：Hyperliquid OI × 标记价 × Coinalyze 多空占比；不等同真实仓位分布或强平热力图。
- 估算强平价带：10x 多/空 1,518 / 1,855；25x 多/空 1,619 / 1,754；50x 多/空 1,652 / 1,720。未计维护保证金、真实入场分布和逐仓/全仓差异。
- 近6小时强平流：long liq 0.0000，short liq 0.0000。这是已发生强平流，不是热力图。
- 盘口深度/spread：bid 1,686 / ask 1,686，spread 0.1000 (0.0059%)，top20 bid 6.72K / ask 6.10K，买卖盘接近平衡
- 支撑：1,684-1,684
- 压力：1,720-1,726
- 判断：偏多。24h 价格走强；价格站在1h VWAP上方；价格站在4h VWAP上方；价格仍低于30d日线VWAP，中期反弹尚未确认反转
- 策略：回踩支撑后做多，不追高
- 触发条件：回踩 1,684-1,684 不破，1h 重新站回 VWAP 后试多。
- 失效条件：跌破 1,684-1,684 且 OI 上升、价格不收回。

## 6. SOL

- 实时价格：73.18，24h 相对 prevDay：+3.09%
- 成交/持仓：24h notional volume $131M，base volume 1.80M SOL，Hyperliquid OI 3.92M SOL；Coinalyze OI 24h 缺失/未验证。
- 7d/30d背景：短线反弹，但仍低于30d成本区；7d +5.03%，区间 65.81-74.23，位置 87.4%，VWAP 71.42；30d -22.58%，区间 64.88-98.16，位置 24.9%，VWAP 77.46
- 1h结构：阴线 O:73.25 H:73.43 L:73.11 C:73.16，VWAP上方，VWAP 72.30
- 4h结构：阴线 O:73.40 H:73.58 L:73.09 C:73.16，VWAP上方，VWAP 71.02
- 1d结构：阳线 O:72.55 H:74.23 L:71.94 C:73.16，VWAP下方，VWAP 81.20
- funding/premium：funding +<0.1%，premium -<0.1%
- Coinalyze long/short：缺失/未验证
- 估算多/空持仓：总 OI $287M；估多仓 $0；估空仓 $0。估算：Hyperliquid OI × 标记价 × Coinalyze 多空占比；不等同真实仓位分布或强平热力图。
- 估算强平价带：10x 多/空 65.86 / 80.50；25x 多/空 70.25 / 76.11；50x 多/空 71.72 / 74.65。未计维护保证金、真实入场分布和逐仓/全仓差异。
- 近6小时强平流：long liq 0.0000，short liq 0.0000。这是已发生强平流，不是热力图。
- 盘口深度/spread：bid 73.17 / ask 73.17，spread 0.0010 (0.0014%)，top20 bid 3.63K / ask 7.75K，卖盘更厚，反弹上方抛压更明显
- 支撑：73.09-73.11
- 压力：74.04-74.23
- 判断：震荡。24h 价格走强；价格站在1h VWAP上方；价格站在4h VWAP上方；价格仍低于30d日线VWAP，中期反弹尚未确认反转；7d涨幅较大且接近区间上沿，追多性价比下降
- 策略：区间交易或等待突破/跌破确认
- 触发条件：突破 74.04-74.23 或跌破 73.09-73.11 后等反抽/回踩确认。
- 失效条件：区间上下沿被放量突破。

## 7. 热门叙事币

| 币种 |热度分 |24h |成交额 |OI |funding |处理 |
| --- |--- |--- |--- |--- |--- |--- |
| ZEC |94.5 |+9.32% |$452M |$348M |+<0.1% |可交易：高成交/高OI/有波动，等待技术位确认 |
| NEAR |94.2 |+9.90% |$46.4M |$121M |+<0.1% |可交易：高成交/高OI/有波动，等待技术位确认 |
| TRUMP |94.1 |+25.00% |$64.9M |$16.7M |-<0.1% |可交易：高成交/高OI/有波动，等待技术位确认 |
| HYPE |92.8 |+5.99% |$544M |$1.31B |+<0.1% |可交易：高成交/高OI/有波动，等待技术位确认 |
| PUMP |92.5 |+9.31% |$25.1M |$49.6M |+<0.1% |可交易：高成交/高OI/有波动，等待技术位确认 |
| LIT |92.3 |+5.01% |$40.2M |$88.9M |+<0.1% |可交易：高成交/高OI/有波动，等待技术位确认 |
| ENA |91.5 |+8.75% |$20.7M |$34.1M |+<0.1% |可交易：高成交/高OI/有波动，等待技术位确认 |
| VVV |90.6 |+5.47% |$21.5M |$58.2M |+<0.1% |可交易：高成交/高OI/有波动，等待技术位确认 |

热门币结论：只把前排当候选，不直接追。优先选择“高成交 + 高OI + funding不过热 + 有新闻叙事”的币；被脚本标成“不碰”的币，即使涨幅大也先排除。

热门币相关新闻：
- Decrypt: Anthropic’s Cryptography Breakthrough Turns Out to Be More Theory Than Real Life (Tue, 01 Dec 2026 17:00:54 +0000)
- Cointelegraph: Blockstream researcher expects quantum-safe Bitcoin proposal in 2027 (Tue, 01 Dec 2026 11:51:15 +0000)
- Cointelegraph: Trump Media borrows $450M against Bitcoin to repay convertible debt (Tue, 01 Dec 2026 08:25:07 +0000)

## 8. 仓位与执行

- 今日总仓位上限：总仓位 20%-35%，单笔 5%-10%，只在回踩确认后加仓。
- 主交易：优先 BTC/ETH/SOL，不优先小币追涨。
- 首仓：A 级机会 5%-10%，B 级 2%-5%；没有回踩/反抽确认不进。
- 加仓：只在盈利方向加仓；突破回踩确认或跌破反抽失败才加。
- 止损：放在结构失效位外，不用“感觉”扛单。
- 止盈：第一目标在近端支撑/压力，第二目标看 VWAP 延伸和已发生强平流释放方向。
- 暂停交易条件：宏观代理不可用且新闻出现重大突发、盘口 spread 异常、funding/OI 极端但价格横盘。

## 9. 触发清单

- 做多触发：BTC 稳在 1h/4h VWAP 上方，ETH/SOL 回踩不破，Coinalyze OI 不出现“价格横盘但杠杆猛增”的坏组合。
- 做空触发：主流币冲压力失败，1h 收不回 VWAP，且 long ratio 偏高或 OI 堆积。
- 降仓触发：BTC 跌回关键支撑下方，RSS 出现监管/安全/宏观冲击，或强平流显示多头连续释放但价格不反弹。
- 重新评估触发：true heatmap 接入、ETF flow 接入、或 BTC 突破/跌破日报关键位。
