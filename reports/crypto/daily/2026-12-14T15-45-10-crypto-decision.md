# 每日加密交易决策

生成时间：2026/12/14 23:45:10 北京时间
覆盖资产：BTC / ETH / SOL / 热门永续候选

## 1. 总判断

- 市场状态：偏空
- 今日主策略：主策略是反弹做空弱势币，避免在刚强平后追空。
- 风险偏好：mixed。跨资产信号混合，crypto 方向主要看 BTC 结构、funding/OI 和新闻催化。
- 情绪代理：Fear & Greed 6 / Extreme Fear；ETH gas 0.1948 gwei，链上交易很便宜，gas 本身不是风险源。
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
- Decrypt: Strategy Buys $23.8M in Bitcoin, Adds Another 500 BTC to Holdings (Mon, 14 Dec 2026 13:28:36 +0000)
- Cointelegraph: Strategy buys 500 Bitcoin, raises preferred stock buyback limit to $5B (Mon, 14 Dec 2026 13:22:54 +0000)
- Decrypt: Morning Minute: Washington Turns AI on the Hackers (Mon, 14 Dec 2026 13:03:28 +0000)
- Decrypt: Bitcoin Back Under $47K as ETFs Snap Six-Week Losing Streak (Mon, 14 Dec 2026 11:28:37 +0000)
- Decrypt: Vitalik Buterin: Crypto Lets You 'Choose Your Own Reversibility' (Mon, 14 Dec 2026 11:08:52 +0000)

交易含义：新闻如果只带来短线拉升，但 OI 上升、long ratio 偏高且价格不再创新高，容易变成反弹末端；如果新闻后价格守住 VWAP 并且回踩缩量，则更像可交易的修复。

## 4. BTC

- 实时价格：47,196，24h 相对 prevDay：-1.49%
- 成交/持仓：24h notional volume $2.27B，base volume 47.9K BTC，Hyperliquid OI 43.9K BTC；Coinalyze OI 24h 缺失/未验证。
- 7d/30d背景：短中期仍弱；7d -0.45%，区间 45,652-51,039，位置 28.8%，VWAP 48,007；30d -26.39%，区间 40,806-66,134，位置 25.3%，VWAP 53,935
- 1h结构：阳线 O:46,641 H:47,290 L:46,622 C:47,202，VWAP下方，VWAP 47,575
- 4h结构：阳线 O:46,886 H:47,290 L:46,577 C:47,202，VWAP下方，VWAP 47,751
- 1d结构：阴线 O:47,573 H:47,999 L:46,577 C:47,202，VWAP下方，VWAP 57,235
- funding/premium：funding +<0.1%，premium -<0.1%
- Coinalyze long/short：缺失/未验证
- 估算多/空持仓：总 OI $2.07B；估多仓 $0；估空仓 $0。估算：Hyperliquid OI × 标记价 × Coinalyze 多空占比；不等同真实仓位分布或强平热力图。
- 估算强平价带：10x 多/空 42,476 / 51,916；25x 多/空 45,308 / 49,084；50x 多/空 46,252 / 48,140。未计维护保证金、真实入场分布和逐仓/全仓差异。
- 近6小时强平流：long liq 0.0000，short liq 0.0000。这是已发生强平流，不是热力图。
- 盘口深度/spread：bid 47,202 / ask 47,203，spread 1.0000 (0.0021%)，top20 bid 47.03 / ask 173.32，卖盘更厚，反弹上方抛压更明显
- 支撑：47,107-47,135
- 压力：47,999-48,154
- 判断：偏空。价格低于1h VWAP；价格低于4h VWAP；价格仍低于30d日线VWAP，中期反弹尚未确认反转
- 策略：反弹压力失败后做空，不在支撑位追空
- 触发条件：反弹 47,999-48,154 失败，1h 收不回 VWAP 后试空。
- 失效条件：放量站上 47,999-48,154 且 short liquidation 扩大。

## 5. ETH

- 实时价格：1,466，24h 相对 prevDay：-1.20%
- 成交/持仓：24h notional volume $626M，base volume 426K ETH，Hyperliquid OI 778K ETH；Coinalyze OI 24h 缺失/未验证。
- 7d/30d背景：短线反弹，但仍低于30d成本区；7d +1.69%，区间 1,402-1,540，位置 46.7%，VWAP 1,466；30d -17.05%，区间 1,243-1,866，位置 35.8%，VWAP 1,580
- 1h结构：阳线 O:1,453 H:1,475 L:1,453 C:1,467，VWAP下方，VWAP 1,473
- 4h结构：阳线 O:1,452 H:1,475 L:1,445 C:1,467，VWAP上方，VWAP 1,462
- 1d结构：阴线 O:1,469 H:1,490 L:1,445 C:1,467，VWAP下方，VWAP 1,703
- funding/premium：funding +<0.1%，premium -<0.1%
- Coinalyze long/short：缺失/未验证
- 估算多/空持仓：总 OI $1.14B；估多仓 $0；估空仓 $0。估算：Hyperliquid OI × 标记价 × Coinalyze 多空占比；不等同真实仓位分布或强平热力图。
- 估算强平价带：10x 多/空 1,320 / 1,613；25x 多/空 1,408 / 1,525；50x 多/空 1,437 / 1,496。未计维护保证金、真实入场分布和逐仓/全仓差异。
- 近6小时强平流：long liq 0.0000，short liq 0.0000。这是已发生强平流，不是热力图。
- 盘口深度/spread：bid 1,467 / ask 1,467，spread 0.1000 (0.0068%)，top20 bid 8.71K / ask 7.96K，买卖盘接近平衡
- 支撑：1,459-1,465
- 压力：1,489-1,490
- 判断：震荡。价格低于1h VWAP；价格站在4h VWAP上方；价格仍低于30d日线VWAP，中期反弹尚未确认反转
- 策略：区间交易或等待突破/跌破确认
- 触发条件：突破 1,489-1,490 或跌破 1,459-1,465 后等反抽/回踩确认。
- 失效条件：区间上下沿被放量突破。

## 6. SOL

- 实时价格：57.90，24h 相对 prevDay：+0.43%
- 成交/持仓：24h notional volume $94.9M，base volume 1.65M SOL，Hyperliquid OI 4.55M SOL；Coinalyze OI 24h 缺失/未验证。
- 7d/30d背景：短中期仍弱；7d -2.06%，区间 55.95-63.22，位置 26.7%，VWAP 58.97；30d -17.57%，区间 51.97-78.43，位置 22.4%，VWAP 66.12
- 1h结构：阳线 O:57.59 H:58.16 L:57.55 C:57.89，VWAP上方，VWAP 57.67
- 4h结构：阳线 O:57.15 H:58.16 L:56.94 C:57.89，VWAP下方，VWAP 59.68
- 1d结构：阳线 O:57.43 H:58.26 L:56.83 C:57.89，VWAP下方，VWAP 70.46
- funding/premium：funding +<0.1%，premium -<0.1%
- Coinalyze long/short：缺失/未验证
- 估算多/空持仓：总 OI $264M；估多仓 $0；估空仓 $0。估算：Hyperliquid OI × 标记价 × Coinalyze 多空占比；不等同真实仓位分布或强平热力图。
- 估算强平价带：10x 多/空 52.11 / 63.69；25x 多/空 55.59 / 60.22；50x 多/空 56.74 / 59.06。未计维护保证金、真实入场分布和逐仓/全仓差异。
- 近6小时强平流：long liq 0.0000，short liq 0.0000。这是已发生强平流，不是热力图。
- 盘口深度/spread：bid 57.90 / ask 57.90，spread 0.0010 (0.0017%)，top20 bid 1.10K / ask 4.83K，卖盘更厚，反弹上方抛压更明显
- 支撑：57.65-57.88
- 压力：58.16-58.26
- 判断：震荡。价格站在1h VWAP上方；价格低于4h VWAP；价格仍低于30d日线VWAP，中期反弹尚未确认反转
- 策略：区间交易或等待突破/跌破确认
- 触发条件：突破 58.16-58.26 或跌破 57.65-57.88 后等反抽/回踩确认。
- 失效条件：区间上下沿被放量突破。

## 7. 热门叙事币

| 币种 |热度分 |24h |成交额 |OI |funding |处理 |
| --- |--- |--- |--- |--- |--- |--- |
| TRUMP |94.7 |+7.69% |$11.0M |$10.1M |-<0.1% |可交易：高成交/高OI/有波动，等待技术位确认 |
| ZEC |93.9 |-3.73% |$83.2M |$178M |+<0.1% |可交易：高成交/高OI/有波动，等待技术位确认 |
| MON |93.3 |+12.78% |$7.15M |$20.3M |+<0.1% |可交易：高成交/高OI/有波动，等待技术位确认 |
| NEAR |92.7 |-2.56% |$16.1M |$68.2M |+<0.1% |可交易：高成交/高OI/有波动，等待技术位确认 |
| WLFI |92.6 |+5.24% |$5.33M |$6.44M |-<0.1% |只观察：衍生品拥挤或溢价异常 |
| TAO |91.5 |+6.53% |$6.78M |$15.4M |+<0.1% |可交易：高成交/高OI/有波动，等待技术位确认 |
| PUMP |90.5 |+3.11% |$9.05M |$43.8M |+<0.1% |可交易：高成交/高OI/有波动，等待技术位确认 |
| XTEN |89.2 |-9.74% |$1.44M |$5.35M |+<0.1% |不碰：流动性/OI 偏低 |

热门币结论：只把前排当候选，不直接追。优先选择“高成交 + 高OI + funding不过热 + 有新闻叙事”的币；被脚本标成“不碰”的币，即使涨幅大也先排除。

热门币相关新闻：
- Decrypt: What Are Hash-Based Signatures? Crypto's Back-to-Basics Quantum Fix (Sun, 13 Dec 2026 15:01:03 +0000)
- Cointelegraph: Zcash testnet adds post-quantum addresses, freezes Sapling deposits (Fri, 11 Dec 2026 12:41:31 +0000)
- Decrypt: Zcash Activates Quantum-Resistant Signatures on Testnet as Mainnet Upgrade Nears (Fri, 11 Dec 2026 12:37:49 +0000)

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
