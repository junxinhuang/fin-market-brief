# 每日加密交易决策

生成时间：2026/12/05 05:32:43 北京时间
覆盖资产：BTC / ETH / SOL / 热门永续候选

## 1. 总判断

- 市场状态：偏空
- 今日主策略：主策略是反弹做空弱势币，避免在刚强平后追空。
- 风险偏好：mixed。跨资产信号混合，crypto 方向主要看 BTC 结构、funding/OI 和新闻催化。
- 情绪代理：Fear & Greed 6 / Extreme Fear；ETH gas 1.7913 gwei，链上交易很便宜，gas 本身不是风险源。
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
- Cointelegraph: ‘Memecoins had to walk’ so tokenized RWAs could run: Solana exec (Fri, 04 Dec 2026 20:39:45 +0000)
- Cointelegraph: Bitcoin exchange inflows reach highest level since FTX collapse (Fri, 04 Dec 2026 20:15:03 +0000)
- Decrypt: Cathie Wood’s ARK Buys $37 Million in Crypto Stocks, Bitcoin ETF as Market Crashes (Fri, 04 Dec 2026 20:06:06 +0000)
- Decrypt: Bitcoin Crashes Below $50K as Crypto Fear Hits Record Low: What's Next? (Fri, 04 Dec 2026 18:44:59 +0000)
- Decrypt: Elon Musk Says Bitcoin Faces 'No Immediate Risk' From AI as Crypto Security Fears Mount (Fri, 04 Dec 2026 18:15:47 +0000)

交易含义：新闻如果只带来短线拉升，但 OI 上升、long ratio 偏高且价格不再创新高，容易变成反弹末端；如果新闻后价格守住 VWAP 并且回踩缩量，则更像可交易的修复。

## 4. BTC

- 实时价格：48,118，24h 相对 prevDay：-11.08%
- 成交/持仓：24h notional volume $9.68B，base volume 190K BTC，Hyperliquid OI 49.6K BTC；Coinalyze OI 24h 缺失/未验证。
- 7d/30d背景：短中期仍弱；7d -19.76%，区间 47,484-61,495，位置 4.1%，VWAP 54,206；30d -40.28%，区间 47,484-80,888，位置 1.7%，VWAP 61,117
- 1h结构：阴线 O:48,802 H:48,890 L:47,830 C:48,069，VWAP下方，VWAP 51,840
- 4h结构：阴线 O:48,776 H:48,990 L:47,484 C:48,064，VWAP下方，VWAP 55,537
- 1d结构：阴线 O:52,851 H:53,633 L:47,484 C:48,064，VWAP下方，VWAP 63,795
- funding/premium：funding +<0.1%，premium -<0.1%
- Coinalyze long/short：缺失/未验证
- 估算多/空持仓：总 OI $2.39B；估多仓 $0；估空仓 $0。估算：Hyperliquid OI × 标记价 × Coinalyze 多空占比；不等同真实仓位分布或强平热力图。
- 估算强平价带：10x 多/空 43,306 / 52,930；25x 多/空 46,193 / 50,043；50x 多/空 47,156 / 49,080。未计维护保证金、真实入场分布和逐仓/全仓差异。
- 近6小时强平流：long liq 0.0000，short liq 0.0000。这是已发生强平流，不是热力图。
- 盘口深度/spread：bid 48,061 / ask 48,063，spread 2.0000 (0.0042%)，top20 bid 20.85 / ask 65.49，卖盘更厚，反弹上方抛压更明显
- 支撑：47,484-47,830
- 压力：52,750-53,633
- 判断：偏空。24h 价格偏弱；价格低于1h VWAP；价格低于4h VWAP；价格仍低于30d日线VWAP，中期反弹尚未确认反转；7d趋势仍弱，反弹需要更多确认
- 策略：反弹压力失败后做空，不在支撑位追空
- 触发条件：反弹 52,750-53,633 失败，1h 收不回 VWAP 后试空。
- 失效条件：放量站上 52,750-53,633 且 short liquidation 扩大。

## 5. ETH

- 实时价格：1,506，24h 相对 prevDay：-8.29%
- 成交/持仓：24h notional volume $1.33B，base volume 847K ETH，Hyperliquid OI 798K ETH；Coinalyze OI 24h 缺失/未验证。
- 7d/30d背景：短中期仍弱；7d -9.41%，区间 1,480-1,726，位置 10.3%，VWAP 1,614；30d -37.89%，区间 1,480-2,436，位置 2.6%，VWAP 1,787
- 1h结构：阴线 O:1,538 H:1,543 L:1,502 C:1,506，VWAP下方，VWAP 1,563
- 4h结构：阴线 O:1,549 H:1,550 L:1,502 C:1,506，VWAP下方，VWAP 1,623
- 1d结构：阴线 O:1,614 H:1,627 L:1,502 C:1,506，VWAP下方，VWAP 1,899
- funding/premium：funding +<0.1%，premium -<0.1%
- Coinalyze long/short：缺失/未验证
- 估算多/空持仓：总 OI $1.20B；估多仓 $0；估空仓 $0。估算：Hyperliquid OI × 标记价 × Coinalyze 多空占比；不等同真实仓位分布或强平热力图。
- 估算强平价带：10x 多/空 1,356 / 1,657；25x 多/空 1,446 / 1,566；50x 多/空 1,476 / 1,536。未计维护保证金、真实入场分布和逐仓/全仓差异。
- 近6小时强平流：long liq 0.0000，short liq 0.0000。这是已发生强平流，不是热力图。
- 盘口深度/spread：bid 1,505 / ask 1,505，spread 0.1000 (0.0066%)，top20 bid 4.38K / ask 5.52K，卖盘更厚，反弹上方抛压更明显
- 支撑：1,502-1,502
- 压力：1,598-1,627
- 判断：偏空。24h 价格偏弱；价格低于1h VWAP；价格低于4h VWAP；价格仍低于30d日线VWAP，中期反弹尚未确认反转；7d趋势仍弱，反弹需要更多确认
- 策略：反弹压力失败后做空，不在支撑位追空
- 触发条件：反弹 1,598-1,627 失败，1h 收不回 VWAP 后试空。
- 失效条件：放量站上 1,598-1,627 且 short liquidation 扩大。

## 6. SOL

- 实时价格：61.28，24h 相对 prevDay：-11.53%
- 成交/持仓：24h notional volume $334M，base volume 5.08M SOL，Hyperliquid OI 4.47M SOL；Coinalyze OI 24h 缺失/未验证。
- 7d/30d背景：短中期仍弱；7d -14.48%，区间 60.42-74.23，位置 6.0%，VWAP 68.44；30d -35.91%，区间 60.42-97.13，位置 2.3%，VWAP 74.00
- 1h结构：阴线 O:62.30 H:62.47 L:61.14 C:61.26，VWAP下方，VWAP 65.81
- 4h结构：阴线 O:62.12 H:62.51 L:60.42 C:61.26，VWAP下方，VWAP 68.68
- 1d结构：阴线 O:68.77 H:69.87 L:60.42 C:61.26，VWAP下方，VWAP 78.22
- funding/premium：funding +<0.1%，premium -<0.1%
- Coinalyze long/short：缺失/未验证
- 估算多/空持仓：总 OI $274M；估多仓 $0；估空仓 $0。估算：Hyperliquid OI × 标记价 × Coinalyze 多空占比；不等同真实仓位分布或强平热力图。
- 估算强平价带：10x 多/空 55.16 / 67.41；25x 多/空 58.83 / 63.74；50x 多/空 60.06 / 62.51。未计维护保证金、真实入场分布和逐仓/全仓差异。
- 近6小时强平流：long liq 0.0000，short liq 0.0000。这是已发生强平流，不是热力图。
- 盘口深度/spread：bid 61.27 / ask 61.28，spread 0.0100 (0.0163%)，top20 bid 9.48K / ask 2.49K，买盘更厚，短线回踩承接较好
- 支撑：60.42-61.14
- 压力：68.46-69.87
- 判断：偏空。24h 价格偏弱；价格低于1h VWAP；价格低于4h VWAP；价格仍低于30d日线VWAP，中期反弹尚未确认反转；7d趋势仍弱，反弹需要更多确认
- 策略：反弹压力失败后做空，不在支撑位追空
- 触发条件：反弹 68.46-69.87 失败，1h 收不回 VWAP 后试空。
- 失效条件：放量站上 68.46-69.87 且 short liquidation 扩大。

## 7. 热门叙事币

| 币种 |热度分 |24h |成交额 |OI |funding |处理 |
| --- |--- |--- |--- |--- |--- |--- |
| STRK |93.5 |-13.41% |$22.4M |$11.9M |-<0.1% |只观察：衍生品拥挤或溢价异常 |
| LIT |91.3 |-10.28% |$28.9M |$62.0M |-<0.1% |只观察：衍生品拥挤或溢价异常 |
| WLFI |91.0 |-19.54% |$7.98M |$5.62M |-<0.1% |只观察：衍生品拥挤或溢价异常 |
| XMR |90.4 |-14.46% |$55.7M |$39.2M |+<0.1% |可交易：高成交/高OI/有波动，等待技术位确认 |
| FARTCOIN |87.2 |-15.41% |$7.14M |$8.88M |+<0.1% |可交易：高成交/高OI/有波动，等待技术位确认 |
| UNI |86.8 |-10.83% |$12.2M |$15.1M |-<0.1% |可交易：高成交/高OI/有波动，等待技术位确认 |
| DOT |86.7 |-13.94% |$4.29M |$4.83M |-<0.1% |不碰：流动性/OI 偏低 |
| XRP |86.7 |-11.86% |$83.5M |$57.5M |-<0.1% |可交易：高成交/高OI/有波动，等待技术位确认 |

热门币结论：只把前排当候选，不直接追。优先选择“高成交 + 高OI + funding不过热 + 有新闻叙事”的币；被脚本标成“不碰”的币，即使涨幅大也先排除。

热门币相关新闻：
- Cointelegraph: STRK jumps over 40% as Starknet unveils quantum-resistant L1 plans, adds Nikita Bier (Thu, 03 Dec 2026 21:58:24 +0000)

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
