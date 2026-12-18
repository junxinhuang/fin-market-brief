# 每日加密交易决策

生成时间：2026/12/18 14:40:39 北京时间
覆盖资产：BTC / ETH / SOL / 热门永续候选

## 1. 总判断

- 市场状态：偏空
- 今日主策略：主策略是反弹做空弱势币，避免在刚强平后追空。
- 风险偏好：unavailable。宏观 ETF 代理行情有效样本不足，不能判断 risk-on/risk-off；crypto 报告应降低宏观置信度。
- 情绪代理：Fear & Greed 8 / Extreme Fear；ETH gas 0.0469 gwei，链上交易很便宜，gas 本身不是风险源。
- 杠杆状态：Coinalyze 多空比和 OI history 已纳入；强平使用已发生强平流，不使用伪 heatmap。
- 仓位建议：总仓位 15%-30%，单笔 5%-8%，做空只在压力失败或跌破反抽失败后执行。
- 置信度：中等偏低到中等。原因是核心合约数据已接入，但 true liquidation heatmap、ETF flow、社交情绪仍缺。

我的猜测：当前更像“风险事件缓和后的修复行情”，不是无脑牛市启动。若 BTC 能稳在 1h/4h VWAP 上方，短线回踩多比追空更顺；但多头占比偏高的币不能追高。

## 2. 数据缺口

- 强平热力图：缺失/未验证；当前只使用 Coinalyze 已发生强平流。
- ETF flows：缺失/未验证；还未接稳定 BTC/ETH ETF flow API。
- ETH 社交情绪：缺失/未验证；当前只有 RSS 新闻叙事和 Fear & Greed。
- 宏观代理：当前不可用，不能用它放大结论。

## 3. 宏观与消息面

宏观/新闻结论：新闻层显示宏观/地缘事件仍是 BTC 反弹的重要催化，尤其是伊朗/霍尔木兹相关风险缓和叙事。
预测市场入口：接口入口：https://gamma-api.polymarket.com/markets?active=true&closed=false&search=<query>；当前环境偶发超时，查询时需重试。。

主要新闻：
- Cointelegraph: Here’s what happened in crypto today (Fri, 18 Dec 2026 06:00:00 +0000)
- Cointelegraph: Crypto firms make case for flexibility in Ethereum’s quantum upgrade (Fri, 18 Dec 2026 04:43:46 +0000)
- Cointelegraph: Block agrees to $964M penalty over Cash App anti-money laundering failures (Fri, 18 Dec 2026 00:18:02 +0000)
- Decrypt: Ledger Customer Data Exposed Again, This Time Through Bitcoin Wallet Maker’s Reviews Vendor (Thu, 17 Dec 2026 22:59:41 +0000)
- Decrypt: Jack Dorsey's Block to Pay Nearly $1 Billion Over Cash App's Money-Laundering Failures (Thu, 17 Dec 2026 22:41:13 +0000)

交易含义：新闻如果只带来短线拉升，但 OI 上升、long ratio 偏高且价格不再创新高，容易变成反弹末端；如果新闻后价格守住 VWAP 并且回踩缩量，则更像可交易的修复。

## 4. BTC

- 实时价格：44,823，24h 相对 prevDay：-0.72%
- 成交/持仓：24h notional volume $3.61B，base volume 79.4K BTC，Hyperliquid OI 47.3K BTC；Coinalyze OI 24h 缺失/未验证。
- 7d/30d背景：短中期仍弱；7d -4.54%，区间 42,489-48,700，位置 37.5%，VWAP 45,126；30d -28.91%，区间 40,806-64,575，位置 16.9%，VWAP 51,657
- 1h结构：阳线 O:44,814 H:45,070 L:44,729 C:44,824，VWAP下方，VWAP 44,936
- 4h结构：阳线 O:44,722 H:45,070 L:44,481 C:44,816，VWAP下方，VWAP 45,842
- 1d结构：阴线 O:44,829 H:45,509 L:44,323 C:44,816，VWAP下方，VWAP 54,800
- funding/premium：funding +<0.1%，premium -<0.1%
- Coinalyze long/short：缺失/未验证
- 估算多/空持仓：总 OI $2.12B；估多仓 $0；估空仓 $0。估算：Hyperliquid OI × 标记价 × Coinalyze 多空占比；不等同真实仓位分布或强平热力图。
- 估算强平价带：10x 多/空 40,341 / 49,305；25x 多/空 43,030 / 46,616；50x 多/空 43,927 / 45,719。未计维护保证金、真实入场分布和逐仓/全仓差异。
- 近6小时强平流：long liq 0.0000，short liq 0.0000。这是已发生强平流，不是热力图。
- 盘口深度/spread：bid 44,810 / ask 44,817，spread 7.0000 (0.0156%)，top20 bid 50.65 / ask 286.64，卖盘更厚，反弹上方抛压更明显
- 支撑：44,729-44,802
- 压力：46,256-46,474
- 判断：偏空。价格低于1h VWAP；价格低于4h VWAP；价格仍低于30d日线VWAP，中期反弹尚未确认反转
- 策略：反弹压力失败后做空，不在支撑位追空
- 触发条件：反弹 46,256-46,474 失败，1h 收不回 VWAP 后试空。
- 失效条件：放量站上 46,256-46,474 且 short liquidation 扩大。

## 5. ETH

- 实时价格：1,429，24h 相对 prevDay：+1.70%
- 成交/持仓：24h notional volume $1.34B，base volume 922K ETH，Hyperliquid OI 746K ETH；Coinalyze OI 24h 缺失/未验证。
- 7d/30d背景：短线反弹，但仍低于30d成本区；7d -1.39%，区间 1,304-1,508，位置 61.4%，VWAP 1,408；30d -19.54%，区间 1,243-1,845，位置 30.9%，VWAP 1,531
- 1h结构：阴线 O:1,433 H:1,437 L:1,426 C:1,429，VWAP下方，VWAP 1,435
- 4h结构：阳线 O:1,428 H:1,437 L:1,421 C:1,429，VWAP上方，VWAP 1,426
- 1d结构：阴线 O:1,437 H:1,459 L:1,414 C:1,429，VWAP下方，VWAP 1,627
- funding/premium：funding +<0.1%，premium -<0.1%
- Coinalyze long/short：缺失/未验证
- 估算多/空持仓：总 OI $1.07B；估多仓 $0；估空仓 $0。估算：Hyperliquid OI × 标记价 × Coinalyze 多空占比；不等同真实仓位分布或强平热力图。
- 估算强平价带：10x 多/空 1,286 / 1,572；25x 多/空 1,372 / 1,486；50x 多/空 1,401 / 1,458。未计维护保证金、真实入场分布和逐仓/全仓差异。
- 近6小时强平流：long liq 0.0000，short liq 0.0000。这是已发生强平流，不是热力图。
- 盘口深度/spread：bid 1,429 / ask 1,429，spread 0.1000 (0.0070%)，top20 bid 5.48K / ask 7.21K，卖盘更厚，反弹上方抛压更明显
- 支撑：1,421-1,426
- 压力：1,495-1,508
- 判断：震荡。价格低于1h VWAP；价格站在4h VWAP上方；价格仍低于30d日线VWAP，中期反弹尚未确认反转
- 策略：区间交易或等待突破/跌破确认
- 触发条件：突破 1,495-1,508 或跌破 1,421-1,426 后等反抽/回踩确认。
- 失效条件：区间上下沿被放量突破。

## 6. SOL

- 实时价格：55.66，24h 相对 prevDay：-0.33%
- 成交/持仓：24h notional volume $196M，base volume 3.43M SOL，Hyperliquid OI 4.78M SOL；Coinalyze OI 24h 缺失/未验证。
- 7d/30d背景：短线反弹，但仍低于30d成本区；7d -2.88%，区间 52.95-58.69，位置 47.1%，VWAP 55.64；30d -24.39%，区间 51.97-78.43，位置 13.9%，VWAP 63.63
- 1h结构：阴线 O:55.67 H:55.89 L:55.60 C:55.65，VWAP下方，VWAP 56.29
- 4h结构：阳线 O:55.52 H:55.89 L:55.31 C:55.65，VWAP下方，VWAP 56.53
- 1d结构：阴线 O:56.08 H:56.80 L:55.13 C:55.65，VWAP下方，VWAP 67.47
- funding/premium：funding +<0.1%，premium -<0.1%
- Coinalyze long/short：缺失/未验证
- 估算多/空持仓：总 OI $266M；估多仓 $0；估空仓 $0。估算：Hyperliquid OI × 标记价 × Coinalyze 多空占比；不等同真实仓位分布或强平热力图。
- 估算强平价带：10x 多/空 50.09 / 61.22；25x 多/空 53.43 / 57.88；50x 多/空 54.54 / 56.77。未计维护保证金、真实入场分布和逐仓/全仓差异。
- 近6小时强平流：long liq 0.0000，short liq 0.0000。这是已发生强平流，不是热力图。
- 盘口深度/spread：bid 55.65 / ask 55.65，spread 0.0010 (0.0018%)，top20 bid 3.92K / ask 1.67K，买盘更厚，短线回踩承接较好
- 支撑：55.31-55.60
- 压力：58.13-58.64
- 判断：偏空。价格低于1h VWAP；价格低于4h VWAP；价格仍低于30d日线VWAP，中期反弹尚未确认反转
- 策略：反弹压力失败后做空，不在支撑位追空
- 触发条件：反弹 58.13-58.64 失败，1h 收不回 VWAP 后试空。
- 失效条件：放量站上 58.13-58.64 且 short liquidation 扩大。

## 7. 热门叙事币

| 币种 |热度分 |24h |成交额 |OI |funding |处理 |
| --- |--- |--- |--- |--- |--- |--- |
| WLD |96.9 |+13.78% |$25.0M |$25.0M |-<0.1% |可交易：高成交/高OI/有波动，等待技术位确认 |
| STRK |94.7 |+7.68% |$8.77M |$12.8M |-<0.1% |可交易：高成交/高OI/有波动，等待技术位确认 |
| TRUMP |93.8 |-8.17% |$8.44M |$9.61M |-<0.1% |可交易：高成交/高OI/有波动，等待技术位确认 |
| ENA |93.1 |+7.01% |$31.6M |$37.6M |+<0.1% |可交易：高成交/高OI/有波动，等待技术位确认 |
| HYPE |91.3 |-3.06% |$346M |$1.19B |+<0.1% |可交易：高成交/高OI/有波动，等待技术位确认 |
| ZEC |91.1 |-2.83% |$151M |$176M |+<0.1% |可交易：高成交/高OI/有波动，等待技术位确认 |
| MON |90.8 |+13.85% |$4.20M |$23.0M |+<0.1% |不碰：流动性/OI 偏低 |
| INIT |90.0 |+17.69% |$8.64M |$2.73M |-<0.1% |可交易：高成交/高OI/有波动，等待技术位确认 |

热门币结论：只把前排当候选，不直接追。优先选择“高成交 + 高OI + funding不过热 + 有新闻叙事”的币；被脚本标成“不碰”的币，即使涨幅大也先排除。

热门币相关新闻：
- Cointelegraph: Zcash activates quantum-resistant payments in latest network upgrade (Thu, 17 Dec 2026 09:26:02 +0000)
- Cointelegraph: Commodity markets split on 24/7 trading as crypto platforms gain ground (Wed, 16 Dec 2026 21:19:53 +0000)

## 8. 仓位与执行

- 今日总仓位上限：总仓位 15%-30%，单笔 5%-8%，做空只在压力失败或跌破反抽失败后执行。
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
