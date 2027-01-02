# 每日加密交易决策

生成时间：2027/01/02 15:46:41 北京时间
覆盖资产：BTC / ETH / SOL / 热门永续候选

## 1. 总判断

- 市场状态：偏空
- 今日主策略：主策略是反弹做空弱势币，避免在刚强平后追空。
- 风险偏好：unavailable。宏观 ETF 代理行情有效样本不足，不能判断 risk-on/risk-off；crypto 报告应降低宏观置信度。
- 情绪代理：Fear & Greed 12 / Extreme Fear；ETH gas 0.2639 gwei，链上交易很便宜，gas 本身不是风险源。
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
- Decrypt: Satoshi-Era Wallets Keep Waking Up. Here's Who Moved Their Bitcoin in 2026 (Fri, 01 Jan 2027 18:01:03 +0000)
- Cointelegraph: Bitcoin mining difficulty posts first annual decline as AI reshapes the industry (Fri, 01 Jan 2027 16:14:13 +0000)
- Decrypt: Is Your Bitcoin Exposed to Quantum Computers? Here's How to Check (Fri, 01 Jan 2027 16:01:04 +0000)
- Decrypt: Crypto Crystal Ball 2027: Can Crypto Make a Comeback? (Fri, 01 Jan 2027 14:01:03 +0000)
- Cointelegraph: US Bitcoin ETFs post first annual net outflows as investors pull $7.3B (Fri, 01 Jan 2027 13:33:03 +0000)

交易含义：新闻如果只带来短线拉升，但 OI 上升、long ratio 偏高且价格不再创新高，容易变成反弹末端；如果新闻后价格守住 VWAP 并且回踩缩量，则更像可交易的修复。

## 4. BTC

- 实时价格：46,826，24h 相对 prevDay：-5.07%
- 成交/持仓：24h notional volume $3.45B，base volume 71.9K BTC，Hyperliquid OI 53.9K BTC；Coinalyze OI 24h 缺失/未验证。
- 7d/30d背景：中期震荡修复；7d -5.07%，区间 46,384-51,750，位置 8.3%，VWAP 48,759；30d -11.39%，区间 40,806-53,633，位置 47.0%，VWAP 46,674
- 1h结构：阴线 O:46,907 H:47,038 L:46,791 C:46,831，VWAP下方，VWAP 48,131
- 4h结构：阴线 O:47,267 H:47,268 L:46,705 C:46,831，VWAP下方，VWAP 49,073
- 1d结构：阴线 O:47,360 H:47,375 L:46,384 C:46,831，VWAP下方，VWAP 49,721
- funding/premium：funding +<0.1%，premium -<0.1%
- Coinalyze long/short：缺失/未验证
- 估算多/空持仓：总 OI $2.52B；估多仓 $0；估空仓 $0。估算：Hyperliquid OI × 标记价 × Coinalyze 多空占比；不等同真实仓位分布或强平热力图。
- 估算强平价带：10x 多/空 42,143 / 51,509；25x 多/空 44,953 / 48,699；50x 多/空 45,889 / 47,763。未计维护保证金、真实入场分布和逐仓/全仓差异。
- 近6小时强平流：long liq 0.0000，short liq 0.0000。这是已发生强平流，不是热力图。
- 盘口深度/spread：bid 46,831 / ask 46,832，spread 1.0000 (0.0021%)，top20 bid 69.42 / ask 78.22，买卖盘接近平衡
- 支撑：46,791-46,807
- 压力：49,376-49,634
- 判断：偏空。24h 价格偏弱；价格低于1h VWAP；价格低于4h VWAP；价格站上30d日线VWAP，中期修复质量更好；7d趋势仍弱，反弹需要更多确认
- 策略：反弹压力失败后做空，不在支撑位追空
- 触发条件：反弹 49,376-49,634 失败，1h 收不回 VWAP 后试空。
- 失效条件：放量站上 49,376-49,634 且 short liquidation 扩大。

## 5. ETH

- 实时价格：1,522，24h 相对 prevDay：-4.73%
- 成交/持仓：24h notional volume $683M，base volume 435K ETH，Hyperliquid OI 627K ETH；Coinalyze OI 24h 缺失/未验证。
- 7d/30d背景：中期震荡修复；7d -3.59%，区间 1,513-1,659，位置 6.0%，VWAP 1,572；30d -5.72%，区间 1,243-1,659，位置 67.0%，VWAP 1,468
- 1h结构：阴线 O:1,525 H:1,529 L:1,521 C:1,522，VWAP下方，VWAP 1,571
- 4h结构：阴线 O:1,544 H:1,544 L:1,513 C:1,522，VWAP下方，VWAP 1,578
- 1d结构：阴线 O:1,550 H:1,552 L:1,513 C:1,522，VWAP上方，VWAP 1,520
- funding/premium：funding -<0.1%，premium -<0.1%
- Coinalyze long/short：缺失/未验证
- 估算多/空持仓：总 OI $954M；估多仓 $0；估空仓 $0。估算：Hyperliquid OI × 标记价 × Coinalyze 多空占比；不等同真实仓位分布或强平热力图。
- 估算强平价带：10x 多/空 1,370 / 1,674；25x 多/空 1,461 / 1,583；50x 多/空 1,491 / 1,552。未计维护保证金、真实入场分布和逐仓/全仓差异。
- 近6小时强平流：long liq 0.0000，short liq 0.0000。这是已发生强平流，不是热力图。
- 盘口深度/spread：bid 1,522 / ask 1,522，spread 0.1000 (0.0066%)，top20 bid 3.05K / ask 6.33K，卖盘更厚，反弹上方抛压更明显
- 支撑：1,513-1,522
- 压力：1,622-1,628
- 判断：偏空。24h 价格偏弱；价格低于1h VWAP；价格低于4h VWAP；价格站上30d日线VWAP，中期修复质量更好
- 策略：反弹压力失败后做空，不在支撑位追空
- 触发条件：反弹 1,622-1,628 失败，1h 收不回 VWAP 后试空。
- 失效条件：放量站上 1,622-1,628 且 short liquidation 扩大。

## 6. SOL

- 实时价格：57.41，24h 相对 prevDay：-4.51%
- 成交/持仓：24h notional volume $172M，base volume 2.92M SOL，Hyperliquid OI 4.89M SOL；Coinalyze OI 24h 缺失/未验证。
- 7d/30d背景：短中期仍弱；7d -4.18%，区间 57.13-63.08，位置 4.8%，VWAP 59.47；30d -16.50%，区间 51.97-69.87，位置 30.4%，VWAP 58.43
- 1h结构：阳线 O:57.39 H:57.66 L:57.31 C:57.42，VWAP下方，VWAP 59.11
- 4h结构：阴线 O:58.03 H:58.03 L:57.13 C:57.42，VWAP下方，VWAP 59.89
- 1d结构：阴线 O:58.59 H:58.59 L:57.13 C:57.42，VWAP下方，VWAP 62.00
- funding/premium：funding -<0.1%，premium -<0.1%
- Coinalyze long/short：缺失/未验证
- 估算多/空持仓：总 OI $281M；估多仓 $0；估空仓 $0。估算：Hyperliquid OI × 标记价 × Coinalyze 多空占比；不等同真实仓位分布或强平热力图。
- 估算强平价带：10x 多/空 51.66 / 63.15；25x 多/空 55.11 / 59.70；50x 多/空 56.26 / 58.55。未计维护保证金、真实入场分布和逐仓/全仓差异。
- 近6小时强平流：long liq 0.0000，short liq 0.0000。这是已发生强平流，不是热力图。
- 盘口深度/spread：bid 57.41 / ask 57.41，spread 0.0010 (0.0017%)，top20 bid 2.70K / ask 3.89K，卖盘更厚，反弹上方抛压更明显
- 支撑：57.17-57.33
- 压力：61.03-61.30
- 判断：偏空。24h 价格偏弱；价格低于1h VWAP；价格低于4h VWAP；价格仍低于30d日线VWAP，中期反弹尚未确认反转
- 策略：反弹压力失败后做空，不在支撑位追空
- 触发条件：反弹 61.03-61.30 失败，1h 收不回 VWAP 后试空。
- 失效条件：放量站上 61.03-61.30 且 short liquidation 扩大。

## 7. 热门叙事币

| 币种 |热度分 |24h |成交额 |OI |funding |处理 |
| --- |--- |--- |--- |--- |--- |--- |
| WLD |95.2 |-10.38% |$14.3M |$24.5M |-<0.1% |只观察：衍生品拥挤或溢价异常 |
| ZEC |93.4 |-12.23% |$393M |$302M |+<0.1% |可交易：高成交/高OI/有波动，等待技术位确认 |
| ARB |86.5 |-7.97% |$4.48M |$5.38M |-<0.1% |不碰：流动性/OI 偏低 |
| AVNT |86.4 |+25.82% |$2.00M |$1.45M |-0.122% |不碰：流动性/OI 偏低 |
| TRUMP |86.2 |-8.93% |$1.98M |$7.21M |-<0.1% |不碰：流动性/OI 偏低 |
| ADA |84.2 |-5.43% |$9.86M |$16.9M |-<0.1% |可交易：高成交/高OI/有波动，等待技术位确认 |
| XPL |84.2 |-9.65% |$2.93M |$8.65M |+<0.1% |不碰：流动性/OI 偏低 |
| ENA |83.5 |-6.98% |$28.3M |$34.4M |-<0.1% |可交易：高成交/高OI/有波动，等待技术位确认 |

热门币结论：只把前排当候选，不直接追。优先选择“高成交 + 高OI + funding不过热 + 有新闻叙事”的币；被脚本标成“不碰”的币，即使涨幅大也先排除。

热门币相关新闻：
- Cointelegraph: Trump signs law banning war, death bets on US prediction markets: Report (Wed, 30 Dec 2026 22:11:27 +0000)
- Cointelegraph: Zcash nears $1K, heads for back-to-back annual gains despite crypto downturn (Wed, 30 Dec 2026 20:04:25 +0000)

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
