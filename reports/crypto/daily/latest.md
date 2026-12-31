# 每日加密交易决策

生成时间：2027/01/01 04:34:09 北京时间
覆盖资产：BTC / ETH / SOL / 热门永续候选

## 1. 总判断

- 市场状态：震荡
- 今日主策略：主策略是等待确认，围绕支撑/压力做小仓区间，不做方向重注。
- 风险偏好：unavailable。宏观 ETF 代理行情有效样本不足，不能判断 risk-on/risk-off；crypto 报告应降低宏观置信度。
- 情绪代理：Fear & Greed 19 / Extreme Fear；ETH gas 0.1063 gwei，链上交易很便宜，gas 本身不是风险源。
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
- Decrypt: Out of Crypto, Into AI: Why Treasury Firms Swapped Tokens for Data Centers (Thu, 31 Dec 2026 18:01:03 +0000)
- Cointelegraph: Bitcoin battles for $50K as US stocks fall in last 2026 trading session (Thu, 31 Dec 2026 17:32:01 +0000)
- Cointelegraph: Ethereum researcher urges privacy protocol withdrawals, warns $500M at risk (Thu, 31 Dec 2026 16:59:29 +0000)
- Decrypt: How AI and Quantum Fears Crashed Bitcoin in 2026 (Thu, 31 Dec 2026 16:01:03 +0000)
- Cointelegraph: Here’s what happened in crypto today (Thu, 31 Dec 2026 14:10:18 +0000)

交易含义：新闻如果只带来短线拉升，但 OI 上升、long ratio 偏高且价格不再创新高，容易变成反弹末端；如果新闻后价格守住 VWAP 并且回踩缩量，则更像可交易的修复。

## 4. BTC

- 实时价格：49,256，24h 相对 prevDay：+1.81%
- 成交/持仓：24h notional volume $4.72B，base volume 94.0K BTC，Hyperliquid OI 59.1K BTC；Coinalyze OI 24h 缺失/未验证。
- 7d/30d背景：中期震荡修复；7d +0.15%，区间 47,668-51,750，位置 39.1%，VWAP 49,292；30d -17.44%，区间 40,806-60,743，位置 42.4%，VWAP 47,599
- 1h结构：阴线 O:49,336 H:49,347 L:49,201 C:49,265，VWAP下方，VWAP 49,878
- 4h结构：阴线 O:49,336 H:49,347 L:49,201 C:49,264，VWAP上方，VWAP 49,210
- 1d结构：阴线 O:49,992 H:51,750 L:48,881 C:49,265，VWAP下方，VWAP 50,274
- funding/premium：funding +<0.1%，premium +<0.1%
- Coinalyze long/short：缺失/未验证
- 估算多/空持仓：总 OI $2.91B；估多仓 $0；估空仓 $0。估算：Hyperliquid OI × 标记价 × Coinalyze 多空占比；不等同真实仓位分布或强平热力图。
- 估算强平价带：10x 多/空 44,330 / 54,182；25x 多/空 47,286 / 51,226；50x 多/空 48,271 / 50,241。未计维护保证金、真实入场分布和逐仓/全仓差异。
- 近6小时强平流：long liq 0.0000，short liq 0.0000。这是已发生强平流，不是热力图。
- 盘口深度/spread：bid 49,264 / ask 49,265，spread 1.0000 (0.0020%)，top20 bid 119.13 / ask 77.35，买盘更厚，短线回踩承接较好
- 支撑：49,127-49,201
- 压力：51,300-51,750
- 判断：震荡。价格低于1h VWAP；价格站在4h VWAP上方；价格站上30d日线VWAP，中期修复质量更好
- 策略：区间交易或等待突破/跌破确认
- 触发条件：突破 51,300-51,750 或跌破 49,127-49,201 后等反抽/回踩确认。
- 失效条件：区间上下沿被放量突破。

## 5. ETH

- 实时价格：1,586，24h 相对 prevDay：+1.40%
- 成交/持仓：24h notional volume $921M，base volume 570K ETH，Hyperliquid OI 631K ETH；Coinalyze OI 24h 缺失/未验证。
- 7d/30d背景：短中期共振修复；7d +1.64%，区间 1,522-1,659，位置 47.0%，VWAP 1,578；30d -4.61%，区间 1,243-1,698，位置 75.4%，VWAP 1,483
- 1h结构：阴线 O:1,591 H:1,592 L:1,586 C:1,586，VWAP下方，VWAP 1,603
- 4h结构：阴线 O:1,591 H:1,592 L:1,586 C:1,586，VWAP上方，VWAP 1,575
- 1d结构：阴线 O:1,596 H:1,659 L:1,577 C:1,586，VWAP上方，VWAP 1,528
- funding/premium：funding +<0.1%，premium -<0.1%
- Coinalyze long/short：缺失/未验证
- 估算多/空持仓：总 OI $1.00B；估多仓 $0；估空仓 $0。估算：Hyperliquid OI × 标记价 × Coinalyze 多空占比；不等同真实仓位分布或强平热力图。
- 估算强平价带：10x 多/空 1,427 / 1,744；25x 多/空 1,522 / 1,649；50x 多/空 1,554 / 1,618。未计维护保证金、真实入场分布和逐仓/全仓差异。
- 近6小时强平流：long liq 0.0000，short liq 0.0000。这是已发生强平流，不是热力图。
- 盘口深度/spread：bid 1,586 / ask 1,586，spread 0.1000 (0.0063%)，top20 bid 4.61K / ask 4.82K，买卖盘接近平衡
- 支撑：1,578-1,579
- 压力：1,651-1,659
- 判断：震荡。价格低于1h VWAP；价格站在4h VWAP上方；价格站上30d日线VWAP，中期修复质量更好
- 策略：区间交易或等待突破/跌破确认
- 触发条件：突破 1,651-1,659 或跌破 1,578-1,579 后等反抽/回踩确认。
- 失效条件：区间上下沿被放量突破。

## 6. SOL

- 实时价格：59.33，24h 相对 prevDay：+0.63%
- 成交/持仓：24h notional volume $194M，base volume 3.20M SOL，Hyperliquid OI 4.92M SOL；Coinalyze OI 24h 缺失/未验证。
- 7d/30d背景：短中期仍弱；7d -3.07%，区间 58.03-63.08，位置 25.8%，VWAP 60.06；30d -18.10%，区间 51.97-73.71，位置 33.9%，VWAP 59.96
- 1h结构：阴线 O:59.47 H:59.50 L:59.32 C:59.33，VWAP下方，VWAP 60.51
- 4h结构：阴线 O:59.47 H:59.50 L:59.32 C:59.33，VWAP下方，VWAP 60.21
- 1d结构：阴线 O:60.41 H:63.08 L:59.04 C:59.33，VWAP下方，VWAP 62.43
- funding/premium：funding +<0.1%，premium -<0.1%
- Coinalyze long/short：缺失/未验证
- 估算多/空持仓：总 OI $292M；估多仓 $0；估空仓 $0。估算：Hyperliquid OI × 标记价 × Coinalyze 多空占比；不等同真实仓位分布或强平热力图。
- 估算强平价带：10x 多/空 53.40 / 65.26；25x 多/空 56.96 / 61.70；50x 多/空 58.14 / 60.52。未计维护保证金、真实入场分布和逐仓/全仓差异。
- 近6小时强平流：long liq 0.0000，short liq 0.0000。这是已发生强平流，不是热力图。
- 盘口深度/spread：bid 59.33 / ask 59.33，spread 0.0010 (0.0017%)，top20 bid 5.66K / ask 3.31K，买盘更厚，短线回踩承接较好
- 支撑：59.16-59.32
- 压力：62.84-63.08
- 判断：偏空。价格低于1h VWAP；价格低于4h VWAP；价格仍低于30d日线VWAP，中期反弹尚未确认反转
- 策略：反弹压力失败后做空，不在支撑位追空
- 触发条件：反弹 62.84-63.08 失败，1h 收不回 VWAP 后试空。
- 失效条件：放量站上 62.84-63.08 且 short liquidation 扩大。

## 7. 热门叙事币

| 币种 |热度分 |24h |成交额 |OI |funding |处理 |
| --- |--- |--- |--- |--- |--- |--- |
| HYPE |96.6 |+9.02% |$359M |$1.27B |-<0.1% |可交易：高成交/高OI/有波动，等待技术位确认 |
| ZEC |95.5 |+7.65% |$616M |$386M |+<0.1% |可交易：高成交/高OI/有波动，等待技术位确认 |
| WLD |94.9 |-7.53% |$16.3M |$25.4M |-<0.1% |只观察：衍生品拥挤或溢价异常 |
| PUMP |94.2 |+6.03% |$52.2M |$73.5M |+<0.1% |可交易：高成交/高OI/有波动，等待技术位确认 |
| ONDO |91.7 |-5.55% |$9.28M |$10.9M |-<0.1% |只观察：衍生品拥挤或溢价异常 |
| kPEPE |90.2 |-3.16% |$15.4M |$14.1M |-<0.1% |可交易：高成交/高OI/有波动，等待技术位确认 |
| CC |88.6 |+7.36% |$3.30M |$7.80M |+<0.1% |不碰：流动性/OI 偏低 |
| XMR |88.2 |+2.50% |$16.7M |$58.1M |+<0.1% |可交易：高成交/高OI/有波动，等待技术位确认 |

热门币结论：只把前排当候选，不直接追。优先选择“高成交 + 高OI + funding不过热 + 有新闻叙事”的币；被脚本标成“不碰”的币，即使涨幅大也先排除。

热门币相关新闻：
- Cointelegraph: Zcash nears $1K, heads for back-to-back annual gains despite crypto downturn (Wed, 30 Dec 2026 20:04:25 +0000)
- Cointelegraph: Zcash co-founder aims to make privacy proofs quantum-resistant within weeks (Wed, 30 Dec 2026 13:48:57 +0000)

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
