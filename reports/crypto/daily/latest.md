# 每日加密交易决策

生成时间：2026/11/29 16:46:54 北京时间
覆盖资产：BTC / ETH / SOL / 热门永续候选

## 1. 总判断

- 市场状态：偏空
- 今日主策略：主策略是反弹做空弱势币，避免在刚强平后追空。
- 风险偏好：mixed。跨资产信号混合，crypto 方向主要看 BTC 结构、funding/OI 和新闻催化。
- 情绪代理：Fear & Greed 11 / Extreme Fear；ETH gas 0.0429 gwei，链上交易很便宜，gas 本身不是风险源。
- 杠杆状态：Coinalyze 多空比和 OI history 已纳入；强平使用已发生强平流，不使用伪 heatmap。
- 仓位建议：总仓位 15%-30%，单笔 5%-8%，做空只在压力失败或跌破反抽失败后执行。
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
- Cointelegraph: Here’s what happened in crypto today (Sat, 28 Nov 2026 13:55:00 +0000)
- Decrypt: Could AI Break Bitcoin? Not Yet, Research Firm K33 Says (Fri, 27 Nov 2026 20:46:02 +0000)
- Decrypt: 4 Scary Bitcoin Charts That Suggest This Bear Market Is Different (Fri, 27 Nov 2026 19:46:02 +0000)
- Cointelegraph: Bitcoin whales pile into BTC despite shrinking profit cushion (Fri, 27 Nov 2026 19:23:00 +0000)
- Decrypt: $7 Billion in Bitcoin Options Just Expired: Here’s What It Means (Fri, 27 Nov 2026 18:16:03 +0000)

交易含义：新闻如果只带来短线拉升，但 OI 上升、long ratio 偏高且价格不再创新高，容易变成反弹末端；如果新闻后价格守住 VWAP 并且回踩缩量，则更像可交易的修复。

## 4. BTC

- 实时价格：58,734，24h 相对 prevDay：-1.41%
- 成交/持仓：24h notional volume $1.29B，base volume 21.8K BTC，Hyperliquid OI 37.0K BTC；Coinalyze OI 24h 缺失/未验证。
- 7d/30d背景：短中期仍弱；7d -4.09%，区间 57,257-64,575，位置 20.3%，VWAP 60,334；30d -24.04%，区间 55,170-81,177，位置 13.7%，VWAP 66,284
- 1h结构：阴线 O:59,351 H:59,351 L:58,383 C:58,743，VWAP下方，VWAP 59,407
- 4h结构：阴线 O:59,351 H:59,351 L:58,383 C:58,743，VWAP下方，VWAP 60,348
- 1d结构：阴线 O:59,334 H:59,620 L:58,383 C:58,745，VWAP下方，VWAP 69,045
- funding/premium：funding -<0.1%，premium -<0.1%
- Coinalyze long/short：缺失/未验证
- 估算多/空持仓：总 OI $2.17B；估多仓 $0；估空仓 $0。估算：Hyperliquid OI × 标记价 × Coinalyze 多空占比；不等同真实仓位分布或强平热力图。
- 估算强平价带：10x 多/空 52,861 / 64,607；25x 多/空 56,385 / 61,083；50x 多/空 57,559 / 59,909。未计维护保证金、真实入场分布和逐仓/全仓差异。
- 近6小时强平流：long liq 0.0000，short liq 0.0000。这是已发生强平流，不是热力图。
- 盘口深度/spread：bid 58,744 / ask 58,745，spread 1.0000 (0.0017%)，top20 bid 102.28 / ask 73.02，买盘更厚，短线回踩承接较好
- 支撑：58,383-58,383
- 压力：59,620-59,694
- 判断：偏空。价格低于1h VWAP；价格低于4h VWAP；价格仍低于30d日线VWAP，中期反弹尚未确认反转
- 策略：反弹压力失败后做空，不在支撑位追空
- 触发条件：反弹 59,620-59,694 失败，1h 收不回 VWAP 后试空。
- 失效条件：放量站上 59,620-59,694 且 short liquidation 扩大。

## 5. ETH

- 实时价格：1,628，24h 相对 prevDay：-1.46%
- 成交/持仓：24h notional volume $308M，base volume 187K ETH，Hyperliquid OI 635K ETH；Coinalyze OI 24h 缺失/未验证。
- 7d/30d背景：短中期仍弱；7d -5.55%，区间 1,607-1,845，位置 8.6%，VWAP 1,684；30d -27.44%，区间 1,537-2,450，位置 10.0%，VWAP 1,902
- 1h结构：阴线 O:1,648 H:1,648 L:1,612 C:1,628，VWAP下方，VWAP 1,648
- 4h结构：阴线 O:1,648 H:1,648 L:1,612 C:1,628，VWAP下方，VWAP 1,696
- 1d结构：阴线 O:1,647 H:1,655 L:1,612 C:1,628，VWAP下方，VWAP 2,006
- funding/premium：funding +<0.1%，premium -<0.1%
- Coinalyze long/short：缺失/未验证
- 估算多/空持仓：总 OI $1.03B；估多仓 $0；估空仓 $0。估算：Hyperliquid OI × 标记价 × Coinalyze 多空占比；不等同真实仓位分布或强平热力图。
- 估算强平价带：10x 多/空 1,465 / 1,790；25x 多/空 1,563 / 1,693；50x 多/空 1,595 / 1,660。未计维护保证金、真实入场分布和逐仓/全仓差异。
- 近6小时强平流：long liq 0.0000，short liq 0.0000。这是已发生强平流，不是热力图。
- 盘口深度/spread：bid 1,628 / ask 1,628，spread 0.1000 (0.0061%)，top20 bid 7.80K / ask 7.56K，买卖盘接近平衡
- 支撑：1,612-1,612
- 压力：1,655-1,656
- 判断：偏空。价格低于1h VWAP；价格低于4h VWAP；价格仍低于30d日线VWAP，中期反弹尚未确认反转；7d趋势仍弱，反弹需要更多确认
- 策略：反弹压力失败后做空，不在支撑位追空
- 触发条件：反弹 1,655-1,656 失败，1h 收不回 VWAP 后试空。
- 失效条件：放量站上 1,655-1,656 且 short liquidation 扩大。

## 6. SOL

- 实时价格：69.94，24h 相对 prevDay：-1.46%
- 成交/持仓：24h notional volume $103M，base volume 1.45M SOL，Hyperliquid OI 4.14M SOL；Coinalyze OI 24h 缺失/未验证。
- 7d/30d背景：短中期仍弱；7d -1.07%，区间 65.81-78.43，位置 32.8%，VWAP 70.95；30d -27.35%，区间 64.88-98.16，位置 15.2%，VWAP 78.29
- 1h结构：阴线 O:70.70 H:70.86 L:69.22 C:69.95，VWAP下方，VWAP 70.77
- 4h结构：阴线 O:70.70 H:70.86 L:69.22 C:69.95，VWAP下方，VWAP 71.17
- 1d结构：阴线 O:70.51 H:71.19 L:69.22 C:69.95，VWAP下方，VWAP 82.51
- funding/premium：funding +<0.1%，premium -<0.1%
- Coinalyze long/short：缺失/未验证
- 估算多/空持仓：总 OI $289M；估多仓 $0；估空仓 $0。估算：Hyperliquid OI × 标记价 × Coinalyze 多空占比；不等同真实仓位分布或强平热力图。
- 估算强平价带：10x 多/空 62.94 / 76.93；25x 多/空 67.14 / 72.73；50x 多/空 68.54 / 71.34。未计维护保证金、真实入场分布和逐仓/全仓差异。
- 近6小时强平流：long liq 0.0000，short liq 0.0000。这是已发生强平流，不是热力图。
- 盘口深度/spread：bid 69.95 / ask 69.95，spread 0.0010 (0.0014%)，top20 bid 4.60K / ask 5.52K，买卖盘接近平衡
- 支撑：69.22-69.22
- 压力：71.13-71.19
- 判断：偏空。价格低于1h VWAP；价格低于4h VWAP；价格仍低于30d日线VWAP，中期反弹尚未确认反转
- 策略：反弹压力失败后做空，不在支撑位追空
- 触发条件：反弹 71.13-71.19 失败，1h 收不回 VWAP 后试空。
- 失效条件：放量站上 71.13-71.19 且 short liquidation 扩大。

## 7. 热门叙事币

| 币种 |热度分 |24h |成交额 |OI |funding |处理 |
| --- |--- |--- |--- |--- |--- |--- |
| WLFI |95.2 |-13.04% |$55.7M |$6.78M |-<0.1% |只观察：衍生品拥挤或溢价异常 |
| ZEC |89.1 |-3.66% |$146M |$262M |+<0.1% |可交易：高成交/高OI/有波动，等待技术位确认 |
| VVV |88.1 |-5.00% |$8.51M |$60.5M |+<0.1% |可交易：高成交/高OI/有波动，等待技术位确认 |
| XMR |88.0 |-2.68% |$99.0M |$67.1M |-<0.1% |可交易：高成交/高OI/有波动，等待技术位确认 |
| SKY |86.6 |-9.36% |$1.34M |$2.84M |-<0.1% |不碰：流动性/OI 偏低 |
| BLUR |85.1 |-18.33% |$1.66M |$1.21M |-0.268% |不碰：流动性/OI 偏低 |
| TRUMP |84.4 |-2.83% |$24.6M |$7.75M |-<0.1% |可交易：高成交/高OI/有波动，等待技术位确认 |
| ZRO |83.5 |-3.93% |$2.70M |$36.4M |+<0.1% |不碰：流动性/OI 偏低 |

热门币结论：只把前排当候选，不直接追。优先选择“高成交 + 高OI + funding不过热 + 有新闻叙事”的币；被脚本标成“不碰”的币，即使涨幅大也先排除。

热门币相关新闻：
- Cointelegraph: Justin Sun calls for Trump family-linked WLFI token to be delisted (Sat, 28 Nov 2026 13:28:00 +0000)
- Cointelegraph: Privacy coins face diverging fortunes as KuCoin moves to drop Monero (Fri, 27 Nov 2026 00:35:39 +0000)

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
