# 每日加密交易决策

生成时间：2026/12/31 04:17:07 北京时间
覆盖资产：BTC / ETH / SOL / 热门永续候选

## 1. 总判断

- 市场状态：震荡
- 今日主策略：主策略是等待确认，围绕支撑/压力做小仓区间，不做方向重注。
- 风险偏好：unavailable。宏观 ETF 代理行情有效样本不足，不能判断 risk-on/risk-off；crypto 报告应降低宏观置信度。
- 情绪代理：Fear & Greed 10 / Extreme Fear；ETH gas 0.1703 gwei，链上交易很便宜，gas 本身不是风险源。
- 杠杆状态：Coinalyze 多空比和 OI history 已纳入；强平使用已发生强平流，不使用伪 heatmap。
- 仓位建议：总仓位 0%-20%，单笔 2%-5%，中间位置不开重仓。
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
- Cointelegraph: Ethereum researcher claims AI advance that could weaken crypto wallet security (Wed, 30 Dec 2026 19:09:45 +0000)
- Decrypt: 21Shares Is Closing Its Dogecoin, Ethereum and Solana ETFs (Wed, 30 Dec 2026 17:01:02 +0000)
- Decrypt: Coinbase Confirms Christmas Day Hack Cost It $87.5 Million, Blames It on Solana Deposit Bug in Its Software (Wed, 30 Dec 2026 16:36:58 +0000)
- Cointelegraph: Why Coinbase may need a new clearinghouse for Bitcoin perpetuals (Wed, 30 Dec 2026 16:21:32 +0000)
- Cointelegraph: Bitcoin price tests $49K as markets brace for Fed minutes (Wed, 30 Dec 2026 15:59:01 +0000)

交易含义：新闻如果只带来短线拉升，但 OI 上升、long ratio 偏高且价格不再创新高，容易变成反弹末端；如果新闻后价格守住 VWAP 并且回踩缩量，则更像可交易的修复。

## 4. BTC

- 实时价格：48,423，24h 相对 prevDay：+1.09%
- 成交/持仓：24h notional volume $2.19B，base volume 45.2K BTC，Hyperliquid OI 54.5K BTC；Coinalyze OI 24h 缺失/未验证。
- 7d/30d背景：中期震荡修复；7d +2.91%，区间 46,915-50,665，位置 40.2%，VWAP 49,055；30d -18.74%，区间 40,806-61,495，位置 36.8%，VWAP 47,869
- 1h结构：阳线 O:48,414 H:48,441 L:48,357 C:48,424，VWAP上方，VWAP 48,420
- 4h结构：阳线 O:48,414 H:48,441 L:48,357 C:48,424，VWAP下方，VWAP 48,631
- 1d结构：阳线 O:48,063 H:49,235 L:47,683 C:48,423，VWAP下方，VWAP 50,566
- funding/premium：funding +<0.1%，premium -<0.1%
- Coinalyze long/short：缺失/未验证
- 估算多/空持仓：总 OI $2.64B；估多仓 $0；估空仓 $0。估算：Hyperliquid OI × 标记价 × Coinalyze 多空占比；不等同真实仓位分布或强平热力图。
- 估算强平价带：10x 多/空 43,581 / 53,265；25x 多/空 46,486 / 50,360；50x 多/空 47,455 / 49,391。未计维护保证金、真实入场分布和逐仓/全仓差异。
- 近6小时强平流：long liq 0.0000，short liq 0.0000。这是已发生强平流，不是热力图。
- 盘口深度/spread：bid 48,419 / ask 48,420，spread 1.0000 (0.0021%)，top20 bid 66.97 / ask 75.91，买卖盘接近平衡
- 支撑：48,355-48,357
- 压力：49,171-49,235
- 判断：震荡。价格站在1h VWAP上方；价格低于4h VWAP；价格站上30d日线VWAP，中期修复质量更好
- 策略：区间交易或等待突破/跌破确认
- 触发条件：突破 49,171-49,235 或跌破 48,355-48,357 后等反抽/回踩确认。
- 失效条件：区间上下沿被放量突破。

## 5. ETH

- 实时价格：1,563，24h 相对 prevDay：+1.95%
- 成交/持仓：24h notional volume $579M，base volume 370K ETH，Hyperliquid OI 630K ETH；Coinalyze OI 24h 缺失/未验证。
- 7d/30d背景：中期震荡修复；7d +2.46%，区间 1,521-1,625，位置 40.5%，VWAP 1,568；30d -6.13%，区间 1,243-1,726，位置 66.3%，VWAP 1,485
- 1h结构：阳线 O:1,560 H:1,563 L:1,559 C:1,563，VWAP上方，VWAP 1,559
- 4h结构：阳线 O:1,560 H:1,563 L:1,559 C:1,563，VWAP上方，VWAP 1,556
- 1d结构：阳线 O:1,537 H:1,598 L:1,533 C:1,563，VWAP上方，VWAP 1,530
- funding/premium：funding +<0.1%，premium -<0.1%
- Coinalyze long/short：缺失/未验证
- 估算多/空持仓：总 OI $985M；估多仓 $0；估空仓 $0。估算：Hyperliquid OI × 标记价 × Coinalyze 多空占比；不等同真实仓位分布或强平热力图。
- 估算强平价带：10x 多/空 1,407 / 1,719；25x 多/空 1,500 / 1,625；50x 多/空 1,532 / 1,594。未计维护保证金、真实入场分布和逐仓/全仓差异。
- 近6小时强平流：long liq 0.0000，short liq 0.0000。这是已发生强平流，不是热力图。
- 盘口深度/spread：bid 1,563 / ask 1,563，spread 0.1000 (0.0064%)，top20 bid 5.04K / ask 9.14K，卖盘更厚，反弹上方抛压更明显
- 支撑：1,556-1,559
- 压力：1,592-1,598
- 判断：偏多。价格站在1h VWAP上方；价格站在4h VWAP上方；价格站上30d日线VWAP，中期修复质量更好
- 策略：回踩支撑后做多，不追高
- 触发条件：回踩 1,556-1,559 不破，1h 重新站回 VWAP 后试多。
- 失效条件：跌破 1,556-1,559 且 OI 上升、价格不收回。

## 6. SOL

- 实时价格：58.90，24h 相对 prevDay：-0.10%
- 成交/持仓：24h notional volume $103M，base volume 1.73M SOL，Hyperliquid OI 4.89M SOL；Coinalyze OI 24h 缺失/未验证。
- 7d/30d背景：短中期仍弱；7d -0.52%，区间 58.03-62.66，位置 18.7%，VWAP 60.23；30d -18.82%，区间 51.97-74.23，位置 31.1%，VWAP 60.16
- 1h结构：阳线 O:58.81 H:58.93 L:58.77 C:58.90，VWAP下方，VWAP 59.62
- 4h结构：阳线 O:58.81 H:58.93 L:58.77 C:58.90，VWAP下方，VWAP 59.99
- 1d结构：阴线 O:59.34 H:60.94 L:58.44 C:58.90，VWAP下方，VWAP 62.67
- funding/premium：funding +<0.1%，premium -<0.1%
- Coinalyze long/short：缺失/未验证
- 估算多/空持仓：总 OI $288M；估多仓 $0；估空仓 $0。估算：Hyperliquid OI × 标记价 × Coinalyze 多空占比；不等同真实仓位分布或强平热力图。
- 估算强平价带：10x 多/空 53.01 / 64.79；25x 多/空 56.54 / 61.25；50x 多/空 57.72 / 60.08。未计维护保证金、真实入场分布和逐仓/全仓差异。
- 近6小时强平流：long liq 0.0000，short liq 0.0000。这是已发生强平流，不是热力图。
- 盘口深度/spread：bid 58.90 / ask 58.90，spread 0.0010 (0.0017%)，top20 bid 5.19K / ask 2.98K，买盘更厚，短线回踩承接较好
- 支撑：58.77-58.85
- 压力：60.88-60.94
- 判断：偏空。价格低于1h VWAP；价格低于4h VWAP；价格仍低于30d日线VWAP，中期反弹尚未确认反转
- 策略：反弹压力失败后做空，不在支撑位追空
- 触发条件：反弹 60.88-60.94 失败，1h 收不回 VWAP 后试空。
- 失效条件：放量站上 60.88-60.94 且 short liquidation 扩大。

## 7. 热门叙事币

| 币种 |热度分 |24h |成交额 |OI |funding |处理 |
| --- |--- |--- |--- |--- |--- |--- |
| TAO |97.8 |-12.80% |$99.4M |$27.0M |-<0.1% |只观察：衍生品拥挤或溢价异常 |
| ZEC |96.7 |+12.21% |$473M |$364M |+<0.1% |可交易：高成交/高OI/有波动，等待技术位确认 |
| NEAR |95.2 |+10.86% |$91.4M |$106M |+<0.1% |可交易：高成交/高OI/有波动，等待技术位确认 |
| STRK |94.3 |+24.57% |$31.6M |$24.9M |+<0.1% |可交易：高成交/高OI/有波动，等待技术位确认 |
| LIT |94.0 |+7.16% |$29.7M |$66.9M |+<0.1% |可交易：高成交/高OI/有波动，等待技术位确认 |
| PUMP |90.9 |+2.86% |$46.1M |$70.4M |+<0.1% |可交易：高成交/高OI/有波动，等待技术位确认 |
| VVV |90.7 |-2.52% |$17.1M |$75.4M |+<0.1% |可交易：高成交/高OI/有波动，等待技术位确认 |
| UNI |90.3 |+5.21% |$5.16M |$18.6M |+<0.1% |可交易：高成交/高OI/有波动，等待技术位确认 |

热门币结论：只把前排当候选，不直接追。优先选择“高成交 + 高OI + funding不过热 + 有新闻叙事”的币；被脚本标成“不碰”的币，即使涨幅大也先排除。

热门币相关新闻：
- Cointelegraph: Zcash nears $1K, heads for back-to-back annual gains despite crypto downturn (Wed, 30 Dec 2026 20:04:25 +0000)
- Cointelegraph: Bittensor co-founder pledges to repay users after $39M hack (Wed, 30 Dec 2026 18:25:50 +0000)
- Cointelegraph: Zcash co-founder aims to make privacy proofs quantum-resistant within weeks (Wed, 30 Dec 2026 13:48:57 +0000)
- Cointelegraph: Bittensor stops producing blocks amid suspected crypto exploit (Wed, 30 Dec 2026 10:01:06 +0000)

## 8. 仓位与执行

- 今日总仓位上限：总仓位 0%-20%，单笔 2%-5%，中间位置不开重仓。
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
