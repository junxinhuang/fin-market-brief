# 每日加密交易决策

生成时间：2026/12/30 04:49:49 北京时间
覆盖资产：BTC / ETH / SOL / 热门永续候选

## 1. 总判断

- 市场状态：偏空
- 今日主策略：主策略是反弹做空弱势币，避免在刚强平后追空。
- 风险偏好：unavailable。宏观 ETF 代理行情有效样本不足，不能判断 risk-on/risk-off；crypto 报告应降低宏观置信度。
- 情绪代理：Fear & Greed 12 / Extreme Fear；ETH gas 0.1013 gwei，链上交易很便宜，gas 本身不是风险源。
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
- Cointelegraph: Ethereum to pause attester slashing amid AI security concerns (Tue, 29 Dec 2026 20:35:54 +0000)
- Decrypt: One of the World's Top Bitcoin Mining Nations Is Now Mining for the State (Tue, 29 Dec 2026 19:16:03 +0000)
- Cointelegraph: Argentina rules out crypto payments for citizenship amid economic recession (Tue, 29 Dec 2026 19:07:10 +0000)
- Cointelegraph: Crypto exchange Brasil Bitcoin halts operations after suspected $6.7M hack (Tue, 29 Dec 2026 17:41:49 +0000)
- Cointelegraph: Bitcoin faces $45K downside risk as US Treasury yields climb (Tue, 29 Dec 2026 16:52:31 +0000)

交易含义：新闻如果只带来短线拉升，但 OI 上升、long ratio 偏高且价格不再创新高，容易变成反弹末端；如果新闻后价格守住 VWAP 并且回踩缩量，则更像可交易的修复。

## 4. BTC

- 实时价格：47,955，24h 相对 prevDay：-1.38%
- 成交/持仓：24h notional volume $2.51B，base volume 51.6K BTC，Hyperliquid OI 55.0K BTC；Coinalyze OI 24h 缺失/未验证。
- 7d/30d背景：短中期仍弱；7d -0.16%，区间 46,138-50,665，位置 40.2%，VWAP 48,836；30d -20.07%，区间 40,806-61,495，位置 34.6%，VWAP 48,202
- 1h结构：阳线 O:47,837 H:47,977 L:47,824 C:47,956，VWAP下方，VWAP 48,516
- 4h结构：阳线 O:47,837 H:47,977 L:47,824 C:47,956，VWAP下方，VWAP 48,207
- 1d结构：阴线 O:49,009 H:49,283 L:47,720 C:47,956，VWAP下方，VWAP 50,863
- funding/premium：funding +<0.1%，premium -<0.1%
- Coinalyze long/short：缺失/未验证
- 估算多/空持仓：总 OI $2.64B；估多仓 $0；估空仓 $0。估算：Hyperliquid OI × 标记价 × Coinalyze 多空占比；不等同真实仓位分布或强平热力图。
- 估算强平价带：10x 多/空 43,160 / 52,751；25x 多/空 46,037 / 49,874；50x 多/空 46,996 / 48,914。未计维护保证金、真实入场分布和逐仓/全仓差异。
- 近6小时强平流：long liq 0.0000，short liq 0.0000。这是已发生强平流，不是热力图。
- 盘口深度/spread：bid 47,956 / ask 47,957，spread 1.0000 (0.0021%)，top20 bid 50.44 / ask 102.74，卖盘更厚，反弹上方抛压更明显
- 支撑：47,824-47,881
- 压力：48,841-49,283
- 判断：偏空。价格低于1h VWAP；价格低于4h VWAP；价格仍低于30d日线VWAP，中期反弹尚未确认反转
- 策略：反弹压力失败后做空，不在支撑位追空
- 触发条件：反弹 48,841-49,283 失败，1h 收不回 VWAP 后试空。
- 失效条件：放量站上 48,841-49,283 且 short liquidation 扩大。

## 5. ETH

- 实时价格：1,535，24h 相对 prevDay：-1.18%
- 成交/持仓：24h notional volume $524M，base volume 337K ETH，Hyperliquid OI 681K ETH；Coinalyze OI 24h 缺失/未验证。
- 7d/30d背景：中期震荡修复；7d -0.76%，区间 1,482-1,625，位置 36.6%，VWAP 1,560；30d -7.31%，区间 1,243-1,726，位置 60.4%，VWAP 1,487
- 1h结构：阳线 O:1,531 H:1,535 L:1,530 C:1,535，VWAP下方，VWAP 1,549
- 4h结构：阳线 O:1,531 H:1,535 L:1,530 C:1,535，VWAP下方，VWAP 1,545
- 1d结构：阴线 O:1,574 H:1,587 L:1,524 C:1,535，VWAP上方，VWAP 1,534
- funding/premium：funding +<0.1%，premium -<0.1%
- Coinalyze long/short：缺失/未验证
- 估算多/空持仓：总 OI $1.05B；估多仓 $0；估空仓 $0。估算：Hyperliquid OI × 标记价 × Coinalyze 多空占比；不等同真实仓位分布或强平热力图。
- 估算强平价带：10x 多/空 1,381 / 1,688；25x 多/空 1,473 / 1,596；50x 多/空 1,504 / 1,565。未计维护保证金、真实入场分布和逐仓/全仓差异。
- 近6小时强平流：long liq 0.0000，short liq 0.0000。这是已发生强平流，不是热力图。
- 盘口深度/spread：bid 1,535 / ask 1,535，spread 0.1000 (0.0065%)，top20 bid 4.98K / ask 4.72K，买卖盘接近平衡
- 支撑：1,532-1,534
- 压力：1,566-1,587
- 判断：震荡。价格低于1h VWAP；价格低于4h VWAP；价格站上30d日线VWAP，中期修复质量更好
- 策略：区间交易或等待突破/跌破确认
- 触发条件：突破 1,566-1,587 或跌破 1,532-1,534 后等反抽/回踩确认。
- 失效条件：区间上下沿被放量突破。

## 6. SOL

- 实时价格：58.97，24h 相对 prevDay：-0.44%
- 成交/持仓：24h notional volume $83.9M，base volume 1.41M SOL，Hyperliquid OI 4.90M SOL；Coinalyze OI 24h 缺失/未验证。
- 7d/30d背景：短中期仍弱；7d -2.36%，区间 57.90-62.66，位置 22.6%，VWAP 60.16；30d -17.35%，区间 51.97-74.23，位置 31.5%，VWAP 60.41
- 1h结构：阳线 O:58.93 H:59.04 L:58.85 C:58.97，VWAP下方，VWAP 59.38
- 4h结构：阳线 O:58.93 H:59.04 L:58.85 C:58.97，VWAP下方，VWAP 59.82
- 1d结构：阴线 O:60.09 H:60.44 L:58.66 C:58.97，VWAP下方，VWAP 62.90
- funding/premium：funding +<0.1%，premium -<0.1%
- Coinalyze long/short：缺失/未验证
- 估算多/空持仓：总 OI $289M；估多仓 $0；估空仓 $0。估算：Hyperliquid OI × 标记价 × Coinalyze 多空占比；不等同真实仓位分布或强平热力图。
- 估算强平价带：10x 多/空 53.07 / 64.87；25x 多/空 56.61 / 61.33；50x 多/空 57.79 / 60.15。未计维护保证金、真实入场分布和逐仓/全仓差异。
- 近6小时强平流：long liq 0.0000，short liq 0.0000。这是已发生强平流，不是热力图。
- 盘口深度/spread：bid 58.97 / ask 58.97，spread 0.0010 (0.0017%)，top20 bid 2.88K / ask 2.99K，买卖盘接近平衡
- 支撑：58.71-58.85
- 压力：60.04-60.44
- 判断：偏空。价格低于1h VWAP；价格低于4h VWAP；价格仍低于30d日线VWAP，中期反弹尚未确认反转
- 策略：反弹压力失败后做空，不在支撑位追空
- 触发条件：反弹 60.04-60.44 失败，1h 收不回 VWAP 后试空。
- 失效条件：放量站上 60.04-60.44 且 short liquidation 扩大。

## 7. 热门叙事币

| 币种 |热度分 |24h |成交额 |OI |funding |处理 |
| --- |--- |--- |--- |--- |--- |--- |
| HYPE |95.5 |-5.26% |$467M |$1.23B |+<0.1% |可交易：高成交/高OI/有波动，等待技术位确认 |
| NEAR |95.2 |+5.24% |$30.9M |$79.7M |+<0.1% |可交易：高成交/高OI/有波动，等待技术位确认 |
| STRK |95.1 |+9.26% |$22.5M |$17.9M |-<0.1% |可交易：高成交/高OI/有波动，等待技术位确认 |
| LIT |94.9 |-13.59% |$34.1M |$59.9M |+<0.1% |可交易：高成交/高OI/有波动，等待技术位确认 |
| ZEC |94.5 |+5.17% |$336M |$316M |+<0.1% |可交易：高成交/高OI/有波动，等待技术位确认 |
| ZRO |91.0 |-6.49% |$4.07M |$16.0M |+<0.1% |不碰：流动性/OI 偏低 |
| BANANA |88.4 |+43.93% |$3.48M |$1.36M |-<0.1% |不碰：流动性/OI 偏低 |
| WLD |88.3 |-1.13% |$7.06M |$23.8M |-<0.1% |只观察：衍生品拥挤或溢价异常 |

热门币结论：只把前排当候选，不直接追。优先选择“高成交 + 高OI + funding不过热 + 有新闻叙事”的币；被脚本标成“不碰”的币，即使涨幅大也先排除。

热门币相关新闻：
- Cointelegraph: Crypto’s biggest market winners and losers of 2026 (Tue, 29 Dec 2026 11:00:00 +0000)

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
