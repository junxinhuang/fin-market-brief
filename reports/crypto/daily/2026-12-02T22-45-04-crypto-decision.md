# 每日加密交易决策

生成时间：2026/12/03 06:45:04 北京时间
覆盖资产：BTC / ETH / SOL / 热门永续候选

## 1. 总判断

- 市场状态：偏空
- 今日主策略：主策略是反弹做空弱势币，避免在刚强平后追空。
- 风险偏好：mixed。跨资产信号混合，crypto 方向主要看 BTC 结构、funding/OI 和新闻催化。
- 情绪代理：Fear & Greed 12 / Extreme Fear；ETH gas 0.0681 gwei，链上交易很便宜，gas 本身不是风险源。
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
- Cointelegraph: Here’s what happened in crypto today (Wed, 02 Dec 2026 22:18:54 +0000)
- Cointelegraph: Bitcoin may stay in $60K–$90K range until inflation eases: CoinShares (Wed, 02 Dec 2026 22:04:48 +0000)
- Decrypt: The Record Bitcoin ETF Exodus Isn’t Entirely What It Looks Like, Analysts Say (Wed, 02 Dec 2026 21:16:04 +0000)
- Cointelegraph: Metaplanet expands into US as Bitcoin treasury firms face growing pressure (Wed, 02 Dec 2026 19:54:42 +0000)
- Decrypt: You've Been Served: Binance Sends Court Orders to Hackers Using Bitcoin Dust (Wed, 02 Dec 2026 17:36:03 +0000)

交易含义：新闻如果只带来短线拉升，但 OI 上升、long ratio 偏高且价格不再创新高，容易变成反弹末端；如果新闻后价格守住 VWAP 并且回踩缩量，则更像可交易的修复。

## 4. BTC

- 实时价格：59,230，24h 相对 prevDay：-0.73%
- 成交/持仓：24h notional volume $2.41B，base volume 40.4K BTC，Hyperliquid OI 35.8K BTC；Coinalyze OI 24h 缺失/未验证。
- 7d/30d背景：短中期仍弱；7d -1.99%，区间 57,839-62,207，位置 31.9%，VWAP 59,764；30d -22.88%，区间 55,170-81,177，位置 15.6%，VWAP 65,011
- 1h结构：阳线 O:59,142 H:59,423 L:59,139 C:59,234，VWAP下方，VWAP 60,332
- 4h结构：阴线 O:59,782 H:59,832 L:58,953 C:59,234，VWAP下方，VWAP 59,903
- 1d结构：阴线 O:59,670 H:60,743 L:58,953 C:59,234，VWAP下方，VWAP 67,257
- funding/premium：funding +<0.1%，premium -<0.1%
- Coinalyze long/short：缺失/未验证
- 估算多/空持仓：总 OI $2.12B；估多仓 $0；估空仓 $0。估算：Hyperliquid OI × 标记价 × Coinalyze 多空占比；不等同真实仓位分布或强平热力图。
- 估算强平价带：10x 多/空 53,307 / 65,153；25x 多/空 56,861 / 61,599；50x 多/空 58,045 / 60,415。未计维护保证金、真实入场分布和逐仓/全仓差异。
- 近6小时强平流：long liq 0.0000，short liq 0.0000。这是已发生强平流，不是热力图。
- 盘口深度/spread：bid 59,234 / ask 59,235，spread 1.0000 (0.0017%)，top20 bid 124.00 / ask 31.64，买盘更厚，短线回踩承接较好
- 支撑：59,207-59,218
- 压力：60,196-60,743
- 判断：偏空。价格低于1h VWAP；价格低于4h VWAP；价格仍低于30d日线VWAP，中期反弹尚未确认反转
- 策略：反弹压力失败后做空，不在支撑位追空
- 触发条件：反弹 60,196-60,743 失败，1h 收不回 VWAP 后试空。
- 失效条件：放量站上 60,196-60,743 且 short liquidation 扩大。

## 5. ETH

- 实时价格：1,659，24h 相对 prevDay：+0.46%
- 成交/持仓：24h notional volume $650M，base volume 389K ETH，Hyperliquid OI 643K ETH；Coinalyze OI 24h 缺失/未验证。
- 7d/30d背景：短中期仍弱；7d -1.94%，区间 1,603-1,762，位置 35.1%，VWAP 1,663；30d -26.36%，区间 1,537-2,450，位置 13.4%，VWAP 1,862
- 1h结构：阳线 O:1,657 H:1,664 L:1,657 C:1,659，VWAP下方，VWAP 1,682
- 4h结构：阴线 O:1,677 H:1,680 L:1,648 C:1,659，VWAP下方，VWAP 1,674
- 1d结构：阴线 O:1,663 H:1,698 L:1,648 C:1,659，VWAP下方，VWAP 1,955
- funding/premium：funding +<0.1%，premium -<0.1%
- Coinalyze long/short：缺失/未验证
- 估算多/空持仓：总 OI $1.07B；估多仓 $0；估空仓 $0。估算：Hyperliquid OI × 标记价 × Coinalyze 多空占比；不等同真实仓位分布或强平热力图。
- 估算强平价带：10x 多/空 1,493 / 1,825；25x 多/空 1,593 / 1,725；50x 多/空 1,626 / 1,692。未计维护保证金、真实入场分布和逐仓/全仓差异。
- 近6小时强平流：long liq 0.0000，short liq 0.0000。这是已发生强平流，不是热力图。
- 盘口深度/spread：bid 1,659 / ask 1,659，spread 0.1000 (0.0060%)，top20 bid 6.35K / ask 5.75K，买卖盘接近平衡
- 支撑：1,655-1,657
- 压力：1,687-1,698
- 判断：偏空。价格低于1h VWAP；价格低于4h VWAP；价格仍低于30d日线VWAP，中期反弹尚未确认反转
- 策略：反弹压力失败后做空，不在支撑位追空
- 触发条件：反弹 1,687-1,698 失败，1h 收不回 VWAP 后试空。
- 失效条件：放量站上 1,687-1,698 且 short liquidation 扩大。

## 6. SOL

- 实时价格：71.37，24h 相对 prevDay：-1.07%
- 成交/持仓：24h notional volume $131M，base volume 1.81M SOL，Hyperliquid OI 4.31M SOL；Coinalyze OI 24h 缺失/未验证。
- 7d/30d背景：短中期仍弱；7d +1.29%，区间 69.09-74.23，位置 44.2%，VWAP 71.60；30d -22.39%，区间 64.88-98.16，位置 19.5%，VWAP 76.75
- 1h结构：阴线 O:71.58 H:71.77 L:71.33 C:71.36，VWAP下方，VWAP 72.63
- 4h结构：阴线 O:72.73 H:72.87 L:71.27 C:71.36，VWAP上方，VWAP 71.25
- 1d结构：阴线 O:72.44 H:73.71 L:71.27 C:71.36，VWAP下方，VWAP 80.66
- funding/premium：funding +<0.1%，premium -<0.1%
- Coinalyze long/short：缺失/未验证
- 估算多/空持仓：总 OI $308M；估多仓 $0；估空仓 $0。估算：Hyperliquid OI × 标记价 × Coinalyze 多空占比；不等同真实仓位分布或强平热力图。
- 估算强平价带：10x 多/空 64.23 / 78.50；25x 多/空 68.51 / 74.22；50x 多/空 69.94 / 72.79。未计维护保证金、真实入场分布和逐仓/全仓差异。
- 近6小时强平流：long liq 0.0000，short liq 0.0000。这是已发生强平流，不是热力图。
- 盘口深度/spread：bid 71.37 / ask 71.37，spread 0.0010 (0.0014%)，top20 bid 6.05K / ask 4.91K，买卖盘接近平衡
- 支撑：71.27-71.33
- 压力：72.91-73.71
- 判断：震荡。价格低于1h VWAP；价格站在4h VWAP上方；价格仍低于30d日线VWAP，中期反弹尚未确认反转
- 策略：区间交易或等待突破/跌破确认
- 触发条件：突破 72.91-73.71 或跌破 71.27-71.33 后等反抽/回踩确认。
- 失效条件：区间上下沿被放量突破。

## 7. 热门叙事币

| 币种 |热度分 |24h |成交额 |OI |funding |处理 |
| --- |--- |--- |--- |--- |--- |--- |
| XMR |94.8 |+2.55% |$31.6M |$48.1M |+<0.1% |只观察：衍生品拥挤或溢价异常 |
| TRUMP |94.5 |-4.00% |$28.3M |$12.8M |-<0.1% |只观察：衍生品拥挤或溢价异常 |
| ZEC |93.6 |-5.57% |$220M |$310M |+<0.1% |可交易：高成交/高OI/有波动，等待技术位确认 |
| WLFI |93.3 |-6.95% |$8.65M |$7.00M |-<0.1% |只观察：衍生品拥挤或溢价异常 |
| MEME |91.4 |+87.71% |$17.1M |$2.15M |-0.500% |只观察：衍生品拥挤或溢价异常 |
| HYPE |91.1 |-2.59% |$339M |$1.25B |+<0.1% |可交易：高成交/高OI/有波动，等待技术位确认 |
| VVV |90.4 |-4.89% |$6.21M |$53.5M |+<0.1% |可交易：高成交/高OI/有波动，等待技术位确认 |
| APE |89.1 |-16.70% |$13.5M |$2.57M |+<0.1% |可交易：高成交/高OI/有波动，等待技术位确认 |

热门币结论：只把前排当候选，不直接追。优先选择“高成交 + 高OI + funding不过热 + 有新闻叙事”的币；被脚本标成“不碰”的币，即使涨幅大也先排除。

热门币相关新闻：
- Decrypt: Why the Clock Is Ticking on Trump's SEC Picks That Could Cement Crypto’s Rules (Wed, 02 Dec 2026 18:36:03 +0000)
- Cointelegraph: Bitcoin just touched the price level to go long again: Kaizen’s Brian Jung (Wed, 02 Dec 2026 13:30:00 +0000)
- Decrypt: OCC to 'Look Into' World Liberty's USD1 Depeg, Comptroller Tells Congress (Wed, 02 Dec 2026 10:53:15 +0000)
- Cointelegraph: Trump-backed World Liberty faces OCC review over USD1 depeg (Wed, 02 Dec 2026 10:32:23 +0000)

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
