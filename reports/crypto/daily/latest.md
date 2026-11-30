# 每日加密交易决策

生成时间：2026/11/30 17:57:24 北京时间
覆盖资产：BTC / ETH / SOL / 热门永续候选

## 1. 总判断

- 市场状态：震荡偏空但不追空
- 今日主策略：主策略是反弹做空弱势币，避免在刚强平后追空。
- 风险偏好：risk-on。美股/信用/美元组合偏支持风险资产，crypto 多头信号质量可上调一级，但仍需合约数据确认。
- 情绪代理：Fear & Greed 19 / Extreme Fear；ETH gas 0.2032 gwei，链上交易很便宜，gas 本身不是风险源。
- 杠杆状态：Coinalyze 多空比和 OI history 已纳入；强平使用已发生强平流，不使用伪 heatmap。
- 仓位建议：总仓位 0%-20%，单笔 2%-5%，中间位置不开重仓。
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
- Cointelegraph: Bitcoin ETFs near $6B in outflows before November’s final session (Mon, 30 Nov 2026 09:09:56 +0000)
- Cointelegraph: Here’s what happened in crypto today (Mon, 30 Nov 2026 06:00:00 +0000)
- Cointelegraph: Anthropic lattice breakthrough report, K-shaped crypto recovery: Hodler’s Digest (Sun, 29 Nov 2026 23:10:47 +0000)
- Decrypt: Bitcoin ETFs Shatter Monthly Outflow Record With $5.5 Billion Exit in November (Sun, 29 Nov 2026 17:01:02 +0000)
- Decrypt: Could AI Break Bitcoin? Not Yet, Research Firm K33 Says (Fri, 27 Nov 2026 20:46:02 +0000)

交易含义：新闻如果只带来短线拉升，但 OI 上升、long ratio 偏高且价格不再创新高，容易变成反弹末端；如果新闻后价格守住 VWAP 并且回踩缩量，则更像可交易的修复。

## 4. BTC

- 实时价格：59,245，24h 相对 prevDay：+1.09%
- 成交/持仓：24h notional volume $4.16B，base volume 69.6K BTC，Hyperliquid OI 37.7K BTC；Coinalyze OI 24h 缺失/未验证。
- 7d/30d背景：短中期仍弱；7d -3.27%，区间 57,257-62,207，位置 40.1%，VWAP 60,027；30d -23.59%，区间 55,170-81,177，位置 15.7%，VWAP 65,935
- 1h结构：阴线 O:59,523 H:59,523 L:59,205 C:59,243，VWAP下方，VWAP 59,722
- 4h结构：阴线 O:59,660 H:59,810 L:59,205 C:59,243，VWAP下方，VWAP 60,385
- 1d结构：阴线 O:60,001 H:60,620 L:59,205 C:59,243，VWAP下方，VWAP 68,475
- funding/premium：funding -<0.1%，premium -<0.1%
- Coinalyze long/short：缺失/未验证
- 估算多/空持仓：总 OI $2.24B；估多仓 $0；估空仓 $0。估算：Hyperliquid OI × 标记价 × Coinalyze 多空占比；不等同真实仓位分布或强平热力图。
- 估算强平价带：10x 多/空 53,321 / 65,170；25x 多/空 56,875 / 61,615；50x 多/空 58,060 / 60,430。未计维护保证金、真实入场分布和逐仓/全仓差异。
- 近6小时强平流：long liq 0.0000，short liq 0.0000。这是已发生强平流，不是热力图。
- 盘口深度/spread：bid 59,242 / ask 59,243，spread 1.0000 (0.0017%)，top20 bid 72.82 / ask 103.34，卖盘更厚，反弹上方抛压更明显
- 支撑：59,151-59,205
- 压力：60,620-61,070
- 判断：偏空。价格低于1h VWAP；价格低于4h VWAP；价格仍低于30d日线VWAP，中期反弹尚未确认反转
- 策略：反弹压力失败后做空，不在支撑位追空
- 触发条件：反弹 60,620-61,070 失败，1h 收不回 VWAP 后试空。
- 失效条件：放量站上 60,620-61,070 且 short liquidation 扩大。

## 5. ETH

- 实时价格：1,650，24h 相对 prevDay：+1.80%
- 成交/持仓：24h notional volume $689M，base volume 417K ETH，Hyperliquid OI 634K ETH；Coinalyze OI 24h 缺失/未验证。
- 7d/30d背景：短中期仍弱；7d -3.51%，区间 1,603-1,762，位置 29.4%，VWAP 1,672；30d -26.83%，区间 1,537-2,450，位置 12.4%，VWAP 1,893
- 1h结构：阴线 O:1,658 H:1,658 L:1,648 C:1,650，VWAP下方，VWAP 1,651
- 4h结构：阴线 O:1,664 H:1,668 L:1,648 C:1,650，VWAP下方，VWAP 1,694
- 1d结构：阴线 O:1,656 H:1,691 L:1,643 C:1,650，VWAP下方，VWAP 1,990
- funding/premium：funding +<0.1%，premium -<0.1%
- Coinalyze long/short：缺失/未验证
- 估算多/空持仓：总 OI $1.05B；估多仓 $0；估空仓 $0。估算：Hyperliquid OI × 标记价 × Coinalyze 多空占比；不等同真实仓位分布或强平热力图。
- 估算强平价带：10x 多/空 1,485 / 1,815；25x 多/空 1,584 / 1,716；50x 多/空 1,617 / 1,683。未计维护保证金、真实入场分布和逐仓/全仓差异。
- 近6小时强平流：long liq 0.0000，short liq 0.0000。这是已发生强平流，不是热力图。
- 盘口深度/spread：bid 1,650 / ask 1,650，spread 0.1000 (0.0061%)，top20 bid 6.25K / ask 6.22K，买卖盘接近平衡
- 支撑：1,648-1,649
- 压力：1,684-1,691
- 判断：偏空。价格低于1h VWAP；价格低于4h VWAP；价格仍低于30d日线VWAP，中期反弹尚未确认反转
- 策略：反弹压力失败后做空，不在支撑位追空
- 触发条件：反弹 1,684-1,691 失败，1h 收不回 VWAP 后试空。
- 失效条件：放量站上 1,684-1,691 且 short liquidation 扩大。

## 6. SOL

- 实时价格：71.25，24h 相对 prevDay：+2.38%
- 成交/持仓：24h notional volume $156M，base volume 2.18M SOL，Hyperliquid OI 3.99M SOL；Coinalyze OI 24h 缺失/未验证。
- 7d/30d背景：短线反弹，但仍低于30d成本区；7d -1.02%，区间 65.81-73.90，位置 67.3%，VWAP 70.75；30d -25.31%，区间 64.88-98.16，位置 19.1%，VWAP 77.91
- 1h结构：阴线 O:71.57 H:71.64 L:71.21 C:71.25，VWAP上方，VWAP 71.09
- 4h结构：阴线 O:71.71 H:71.93 L:71.21 C:71.25，VWAP下方，VWAP 71.37
- 1d结构：阴线 O:71.35 H:72.30 L:70.74 C:71.25，VWAP下方，VWAP 81.87
- funding/premium：funding -<0.1%，premium -<0.1%
- Coinalyze long/short：缺失/未验证
- 估算多/空持仓：总 OI $284M；估多仓 $0；估空仓 $0。估算：Hyperliquid OI × 标记价 × Coinalyze 多空占比；不等同真实仓位分布或强平热力图。
- 估算强平价带：10x 多/空 64.12 / 78.37；25x 多/空 68.40 / 74.10；50x 多/空 69.82 / 72.67。未计维护保证金、真实入场分布和逐仓/全仓差异。
- 近6小时强平流：long liq 0.0000，short liq 0.0000。这是已发生强平流，不是热力图。
- 盘口深度/spread：bid 71.25 / ask 71.25，spread 0.0010 (0.0014%)，top20 bid 9.09K / ask 11.0K，买卖盘接近平衡
- 支撑：71.14-71.21
- 压力：72.33-72.86
- 判断：震荡。24h 价格走强；价格站在1h VWAP上方；价格低于4h VWAP；价格仍低于30d日线VWAP，中期反弹尚未确认反转
- 策略：区间交易或等待突破/跌破确认
- 触发条件：突破 72.33-72.86 或跌破 71.14-71.21 后等反抽/回踩确认。
- 失效条件：区间上下沿被放量突破。

## 7. 热门叙事币

| 币种 |热度分 |24h |成交额 |OI |funding |处理 |
| --- |--- |--- |--- |--- |--- |--- |
| LIT |95.7 |+9.30% |$20.4M |$89.4M |-<0.1% |可交易：高成交/高OI/有波动，等待技术位确认 |
| WLFI |95.0 |-19.18% |$26.0M |$6.72M |-<0.1% |只观察：衍生品拥挤或溢价异常 |
| CASHCAT |94.5 |+52.49% |$6.07M |$11.8M |-<0.1% |只观察：衍生品拥挤或溢价异常 |
| HYPE |94.0 |+7.35% |$497M |$1.26B |+<0.1% |可交易：高成交/高OI/有波动，等待技术位确认 |
| ZEC |93.9 |+7.00% |$297M |$325M |+<0.1% |可交易：高成交/高OI/有波动，等待技术位确认 |
| TRUMP |92.9 |-6.31% |$16.5M |$8.39M |-<0.1% |只观察：衍生品拥挤或溢价异常 |
| kPEPE |90.0 |+6.44% |$11.0M |$17.8M |+<0.1% |可交易：高成交/高OI/有波动，等待技术位确认 |
| NEAR |89.8 |+3.76% |$36.0M |$105M |+<0.1% |可交易：高成交/高OI/有波动，等待技术位确认 |

热门币结论：只把前排当候选，不直接追。优先选择“高成交 + 高OI + funding不过热 + 有新闻叙事”的币；被脚本标成“不碰”的币，即使涨幅大也先排除。

热门币相关新闻：
- Cointelegraph: Justin Sun calls for Trump family-linked WLFI token to be delisted (Sat, 28 Nov 2026 13:28:00 +0000)
- Cointelegraph: Franklin Templeton makes room for HYPE in crypto index ETF (Fri, 27 Nov 2026 21:15:29 +0000)
- Decrypt: Nvidia's Blackwell Chips Turn Up in China as Trump Floats Government Stake (Fri, 27 Nov 2026 17:09:30 +0000)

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
