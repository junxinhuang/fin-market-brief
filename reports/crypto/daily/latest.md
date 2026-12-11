# 每日加密交易决策

生成时间：2026/12/12 00:30:58 北京时间
覆盖资产：BTC / ETH / SOL / 热门永续候选

## 1. 总判断

- 市场状态：震荡偏空但不追空
- 今日主策略：主策略是反弹做空弱势币，避免在刚强平后追空。
- 风险偏好：risk-on。美股/信用/美元组合偏支持风险资产，crypto 多头信号质量可上调一级，但仍需合约数据确认。
- 情绪代理：Fear & Greed 5 / Extreme Fear；ETH gas 1.8808 gwei，链上交易很便宜，gas 本身不是风险源。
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
- Decrypt: Bitcoin Slides Under $46K as Dollar Strength and Fed Rate Hikes Weigh on Crypto (Fri, 11 Dec 2026 15:03:37 +0000)
- Cointelegraph: Here’s what happened in crypto today (Fri, 11 Dec 2026 13:38:21 +0000)
- Decrypt: Morning Minute: Crypto’s Race to Post-Quantum Accelerates (Fri, 11 Dec 2026 13:33:44 +0000)
- Cointelegraph: Ledger says Bitcoin Taproot flaw was patched in November (Fri, 11 Dec 2026 11:52:08 +0000)
- Decrypt: Baltimore Sues Two Bitcoin ATM Firms as Crypto Kiosk Crackdown Spreads (Fri, 11 Dec 2026 11:35:15 +0000)

交易含义：新闻如果只带来短线拉升，但 OI 上升、long ratio 偏高且价格不再创新高，容易变成反弹末端；如果新闻后价格守住 VWAP 并且回踩缩量，则更像可交易的修复。

## 4. BTC

- 实时价格：46,669，24h 相对 prevDay：-1.93%
- 成交/持仓：24h notional volume $2.53B，base volume 54.2K BTC，Hyperliquid OI 41.9K BTC；Coinalyze OI 24h 缺失/未验证。
- 7d/30d背景：短线反弹，但仍低于30d成本区；7d +2.53%，区间 40,806-51,039，位置 57.1%，VWAP 46,292；30d -36.94%，区间 40,806-74,180，位置 17.5%，VWAP 55,329
- 1h结构：阴线 O:46,684 H:46,938 L:46,540 C:46,654，VWAP下方，VWAP 47,246
- 4h结构：阴线 O:46,684 H:46,938 L:46,540 C:46,649，VWAP下方，VWAP 47,358
- 1d结构：阴线 O:46,896 H:47,436 L:45,652 C:46,649，VWAP下方，VWAP 58,103
- funding/premium：funding +<0.1%，premium -<0.1%
- Coinalyze long/short：缺失/未验证
- 估算多/空持仓：总 OI $1.96B；估多仓 $0；估空仓 $0。估算：Hyperliquid OI × 标记价 × Coinalyze 多空占比；不等同真实仓位分布或强平热力图。
- 估算强平价带：10x 多/空 42,002 / 51,336；25x 多/空 44,802 / 48,536；50x 多/空 45,736 / 47,602。未计维护保证金、真实入场分布和逐仓/全仓差异。
- 近6小时强平流：long liq 0.0000，short liq 0.0000。这是已发生强平流，不是热力图。
- 盘口深度/spread：bid 46,648 / ask 46,649，spread 1.0000 (0.0021%)，top20 bid 123.99 / ask 227.00，卖盘更厚，反弹上方抛压更明显
- 支撑：46,570-46,651
- 压力：47,116-47,646
- 判断：偏空。价格低于1h VWAP；价格低于4h VWAP；价格仍低于30d日线VWAP，中期反弹尚未确认反转
- 策略：反弹压力失败后做空，不在支撑位追空
- 触发条件：反弹 47,116-47,646 失败，1h 收不回 VWAP 后试空。
- 失效条件：放量站上 47,116-47,646 且 short liquidation 扩大。

## 5. ETH

- 实时价格：1,442，24h 相对 prevDay：-1.83%
- 成交/持仓：24h notional volume $787M，base volume 544K ETH，Hyperliquid OI 759K ETH；Coinalyze OI 24h 缺失/未验证。
- 7d/30d背景：短线反弹，但仍低于30d成本区；7d +1.90%，区间 1,243-1,540，位置 66.6%，VWAP 1,414；30d -29.89%，区间 1,243-2,066，位置 24.0%，VWAP 1,619
- 1h结构：阳线 O:1,439 H:1,449 L:1,437 C:1,441，VWAP下方，VWAP 1,453
- 4h结构：阳线 O:1,439 H:1,449 L:1,437 C:1,441，VWAP上方，VWAP 1,441
- 1d结构：阴线 O:1,449 H:1,467 L:1,411 C:1,441，VWAP下方，VWAP 1,730
- funding/premium：funding +<0.1%，premium -0.105%
- Coinalyze long/short：缺失/未验证
- 估算多/空持仓：总 OI $1.09B；估多仓 $0；估空仓 $0。估算：Hyperliquid OI × 标记价 × Coinalyze 多空占比；不等同真实仓位分布或强平热力图。
- 估算强平价带：10x 多/空 1,297 / 1,586；25x 多/空 1,384 / 1,499；50x 多/空 1,413 / 1,470。未计维护保证金、真实入场分布和逐仓/全仓差异。
- 近6小时强平流：long liq 0.0000，short liq 0.0000。这是已发生强平流，不是热力图。
- 盘口深度/spread：bid 1,441 / ask 1,441，spread 0.1000 (0.0069%)，top20 bid 8.14K / ask 6.28K，买盘更厚，短线回踩承接较好
- 支撑：1,437-1,439
- 压力：1,467-1,477
- 判断：震荡。价格低于1h VWAP；价格站在4h VWAP上方；价格仍低于30d日线VWAP，中期反弹尚未确认反转
- 策略：区间交易或等待突破/跌破确认
- 触发条件：突破 1,467-1,477 或跌破 1,437-1,439 后等反抽/回踩确认。
- 失效条件：区间上下沿被放量突破。

## 6. SOL

- 实时价格：56.94，24h 相对 prevDay：-3.83%
- 成交/持仓：24h notional volume $159M，base volume 2.76M SOL，Hyperliquid OI 4.43M SOL；Coinalyze OI 24h 缺失/未验证。
- 7d/30d背景：短中期仍弱；7d -1.11%，区间 53.04-63.22，位置 38.3%，VWAP 59.02；30d -31.59%，区间 51.97-83.86，位置 15.6%，VWAP 67.57
- 1h结构：阳线 O:56.88 H:57.33 L:56.72 C:56.94，VWAP下方，VWAP 58.31
- 4h结构：阳线 O:56.88 H:57.33 L:56.72 C:56.94，VWAP下方，VWAP 60.04
- 1d结构：阴线 O:57.95 H:58.72 L:55.95 C:56.94，VWAP下方，VWAP 72.03
- funding/premium：funding +<0.1%，premium -<0.1%
- Coinalyze long/short：缺失/未验证
- 估算多/空持仓：总 OI $252M；估多仓 $0；估空仓 $0。估算：Hyperliquid OI × 标记价 × Coinalyze 多空占比；不等同真实仓位分布或强平热力图。
- 估算强平价带：10x 多/空 51.25 / 62.64；25x 多/空 54.66 / 59.22；50x 多/空 55.80 / 58.08。未计维护保证金、真实入场分布和逐仓/全仓差异。
- 近6小时强平流：long liq 0.0000，short liq 0.0000。这是已发生强平流，不是热力图。
- 盘口深度/spread：bid 56.94 / ask 56.94，spread 0.0010 (0.0018%)，top20 bid 12.2K / ask 2.03K，买盘更厚，短线回踩承接较好
- 支撑：56.65-56.72
- 压力：58.35-59.49
- 判断：偏空。24h 价格偏弱；价格低于1h VWAP；价格低于4h VWAP；价格仍低于30d日线VWAP，中期反弹尚未确认反转
- 策略：反弹压力失败后做空，不在支撑位追空
- 触发条件：反弹 58.35-59.49 失败，1h 收不回 VWAP 后试空。
- 失效条件：放量站上 58.35-59.49 且 short liquidation 扩大。

## 7. 热门叙事币

| 币种 |热度分 |24h |成交额 |OI |funding |处理 |
| --- |--- |--- |--- |--- |--- |--- |
| LIT |95.3 |-7.51% |$12.7M |$48.2M |-<0.1% |可交易：高成交/高OI/有波动，等待技术位确认 |
| STRK |95.1 |-9.16% |$16.8M |$11.8M |-<0.1% |只观察：衍生品拥挤或溢价异常 |
| XMR |94.3 |-5.20% |$25.2M |$35.3M |-<0.1% |可交易：高成交/高OI/有波动，等待技术位确认 |
| ZEC |94.2 |-8.14% |$200M |$169M |+<0.1% |可交易：高成交/高OI/有波动，等待技术位确认 |
| NEAR |94.0 |-6.65% |$32.3M |$71.4M |-<0.1% |可交易：高成交/高OI/有波动，等待技术位确认 |
| VVV |92.3 |-14.39% |$17.8M |$50.7M |+<0.1% |可交易：高成交/高OI/有波动，等待技术位确认 |
| AAVE |92.0 |-4.72% |$18.0M |$29.9M |-<0.1% |可交易：高成交/高OI/有波动，等待技术位确认 |
| ALGO |91.4 |+9.60% |$7.50M |$5.01M |-<0.1% |只观察：衍生品拥挤或溢价异常 |

热门币结论：只把前排当候选，不直接追。优先选择“高成交 + 高OI + funding不过热 + 有新闻叙事”的币；被脚本标成“不碰”的币，即使涨幅大也先排除。

热门币相关新闻：
- Cointelegraph: Zcash testnet adds post-quantum addresses, freezes Sapling deposits (Fri, 11 Dec 2026 12:41:31 +0000)
- Decrypt: Zcash Activates Quantum-Resistant Signatures on Testnet as Mainnet Upgrade Nears (Fri, 11 Dec 2026 12:37:49 +0000)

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
