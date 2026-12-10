# 每日加密交易决策

生成时间：2026/12/10 12:09:54 北京时间
覆盖资产：BTC / ETH / SOL / 热门永续候选

## 1. 总判断

- 市场状态：震荡
- 今日主策略：主策略是等待确认，围绕支撑/压力做小仓区间，不做方向重注。
- 风险偏好：risk-off。跨资产环境压制风险资产，crypto 反弹更容易被视为减仓/反弹做空窗口。
- 情绪代理：Fear & Greed 5 / Extreme Fear；ETH gas 0.0716 gwei，链上交易很便宜，gas 本身不是风险源。
- 杠杆状态：Coinalyze 多空比和 OI history 已纳入；强平使用已发生强平流，不使用伪 heatmap。
- 仓位建议：总仓位 0%-15%，单笔 2%-5%，优先减风险或等反弹失败。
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
- Cointelegraph: Here’s what happened in crypto today (Wed, 09 Dec 2026 22:26:52 +0000)
- Cointelegraph: Fed’s Warsh holds hawkish line as inflation outlook shows signs of relief (Wed, 09 Dec 2026 22:23:37 +0000)
- Decrypt: Ethereum Foundation Enters 'War Mode' Against Quantum Threat, Eyes Early 2027 Upgrade (Wed, 09 Dec 2026 20:46:04 +0000)
- Decrypt: Solana Recruits Coinbase, Mastercard and Stripe for a 60-Member Quantum Defense Squad (Wed, 09 Dec 2026 19:46:03 +0000)
- Decrypt: Fed Raises Interest Rates by 25 Basis Points as Bitcoin Again Trades Above $50K (Wed, 09 Dec 2026 19:10:07 +0000)

交易含义：新闻如果只带来短线拉升，但 OI 上升、long ratio 偏高且价格不再创新高，容易变成反弹末端；如果新闻后价格守住 VWAP 并且回踩缩量，则更像可交易的修复。

## 4. BTC

- 实时价格：48,817，24h 相对 prevDay：+2.98%
- 成交/持仓：24h notional volume $5.02B，base volume 101K BTC，Hyperliquid OI 45.0K BTC；Coinalyze OI 24h 缺失/未验证。
- 7d/30d背景：短线反弹，但仍低于30d成本区；7d -7.64%，区间 40,806-53,633，位置 62.4%，VWAP 46,003；30d -33.83%，区间 40,806-74,778，位置 23.6%，VWAP 55,963
- 1h结构：阴线 O:48,880 H:48,908 L:48,810 C:48,815，VWAP下方，VWAP 49,207
- 4h结构：阴线 O:48,880 H:48,908 L:48,810 C:48,815，VWAP下方，VWAP 49,021
- 1d结构：阴线 O:50,412 H:50,412 L:48,727 C:48,815，VWAP下方，VWAP 58,561
- funding/premium：funding +<0.1%，premium -<0.1%
- Coinalyze long/short：缺失/未验证
- 估算多/空持仓：总 OI $2.20B；估多仓 $0；估空仓 $0。估算：Hyperliquid OI × 标记价 × Coinalyze 多空占比；不等同真实仓位分布或强平热力图。
- 估算强平价带：10x 多/空 43,935 / 53,698；25x 多/空 46,864 / 50,769；50x 多/空 47,840 / 49,793。未计维护保证金、真实入场分布和逐仓/全仓差异。
- 近6小时强平流：long liq 0.0000，short liq 0.0000。这是已发生强平流，不是热力图。
- 盘口深度/spread：bid 48,808 / ask 48,809，spread 1.0000 (0.0020%)，top20 bid 54.69 / ask 52.61，买卖盘接近平衡
- 支撑：48,798-48,810
- 压力：51,015-51,039
- 判断：震荡。24h 价格走强；价格低于1h VWAP；价格低于4h VWAP；价格仍低于30d日线VWAP，中期反弹尚未确认反转
- 策略：区间交易或等待突破/跌破确认
- 触发条件：突破 51,015-51,039 或跌破 48,798-48,810 后等反抽/回踩确认。
- 失效条件：区间上下沿被放量突破。

## 5. ETH

- 实时价格：1,478，24h 相对 prevDay：+4.11%
- 成交/持仓：24h notional volume $1.19B，base volume 803K ETH，Hyperliquid OI 742K ETH；Coinalyze OI 24h 缺失/未验证。
- 7d/30d背景：短线反弹，但仍低于30d成本区；7d -8.42%，区间 1,243-1,627，位置 61.3%，VWAP 1,410；30d -27.96%，区间 1,243-2,103，位置 27.3%，VWAP 1,633
- 1h结构：阴线 O:1,480 H:1,481 L:1,478 C:1,478，VWAP上方，VWAP 1,471
- 4h结构：阴线 O:1,480 H:1,481 L:1,478 C:1,478，VWAP上方，VWAP 1,473
- 1d结构：阴线 O:1,509 H:1,510 L:1,466 C:1,478，VWAP下方，VWAP 1,742
- funding/premium：funding +<0.1%，premium -<0.1%
- Coinalyze long/short：缺失/未验证
- 估算多/空持仓：总 OI $1.10B；估多仓 $0；估空仓 $0。估算：Hyperliquid OI × 标记价 × Coinalyze 多空占比；不等同真实仓位分布或强平热力图。
- 估算强平价带：10x 多/空 1,331 / 1,626；25x 多/空 1,419 / 1,538；50x 多/空 1,449 / 1,508。未计维护保证金、真实入场分布和逐仓/全仓差异。
- 近6小时强平流：long liq 0.0000，short liq 0.0000。这是已发生强平流，不是热力图。
- 盘口深度/spread：bid 1,478 / ask 1,478，spread 0.1000 (0.0068%)，top20 bid 7.92K / ask 7.33K，买卖盘接近平衡
- 支撑：1,477-1,478
- 压力：1,517-1,540
- 判断：偏多。24h 价格走强；价格站在1h VWAP上方；价格站在4h VWAP上方；价格仍低于30d日线VWAP，中期反弹尚未确认反转
- 策略：回踩支撑后做多，不追高
- 触发条件：回踩 1,477-1,478 不破，1h 重新站回 VWAP 后试多。
- 失效条件：跌破 1,477-1,478 且 OI 上升、价格不收回。

## 6. SOL

- 实时价格：60.74，24h 相对 prevDay：+1.99%
- 成交/持仓：24h notional volume $213M，base volume 3.46M SOL，Hyperliquid OI 4.20M SOL；Coinalyze OI 24h 缺失/未验证。
- 7d/30d背景：短线反弹，但仍低于30d成本区；7d -11.67%，区间 51.97-69.87，位置 49.0%，VWAP 58.78；30d -27.09%，区间 51.97-85.79，位置 25.9%，VWAP 68.23
- 1h结构：阴线 O:60.78 H:60.84 L:60.72 C:60.74，VWAP下方，VWAP 61.07
- 4h结构：阴线 O:60.78 H:60.84 L:60.72 C:60.74，VWAP下方，VWAP 61.95
- 1d结构：阴线 O:62.32 H:62.38 L:60.23 C:60.74，VWAP下方，VWAP 72.64
- funding/premium：funding +<0.1%，premium -<0.1%
- Coinalyze long/short：缺失/未验证
- 估算多/空持仓：总 OI $255M；估多仓 $0；估空仓 $0。估算：Hyperliquid OI × 标记价 × Coinalyze 多空占比；不等同真实仓位分布或强平热力图。
- 估算强平价带：10x 多/空 54.66 / 66.81；25x 多/空 58.31 / 63.17；50x 多/空 59.52 / 61.95。未计维护保证金、真实入场分布和逐仓/全仓差异。
- 近6小时强平流：long liq 0.0000，short liq 0.0000。这是已发生强平流，不是热力图。
- 盘口深度/spread：bid 60.74 / ask 60.74，spread 0.0010 (0.0016%)，top20 bid 2.75K / ask 6.74K，卖盘更厚，反弹上方抛压更明显
- 支撑：60.70-60.72
- 压力：62.55-63.22
- 判断：偏空。价格低于1h VWAP；价格低于4h VWAP；价格仍低于30d日线VWAP，中期反弹尚未确认反转
- 策略：反弹压力失败后做空，不在支撑位追空
- 触发条件：反弹 62.55-63.22 失败，1h 收不回 VWAP 后试空。
- 失效条件：放量站上 62.55-63.22 且 short liquidation 扩大。

## 7. 热门叙事币

| 币种 |热度分 |24h |成交额 |OI |funding |处理 |
| --- |--- |--- |--- |--- |--- |--- |
| LIT |95.2 |+12.04% |$21.4M |$55.3M |-<0.1% |可交易：高成交/高OI/有波动，等待技术位确认 |
| STRK |94.7 |-10.12% |$17.4M |$11.5M |-<0.1% |可交易：高成交/高OI/有波动，等待技术位确认 |
| HYPE |92.2 |+6.37% |$460M |$1.17B |+<0.1% |可交易：高成交/高OI/有波动，等待技术位确认 |
| ZEC |92.2 |+6.63% |$216M |$206M |+<0.1% |可交易：高成交/高OI/有波动，等待技术位确认 |
| VVV |91.6 |+14.14% |$16.5M |$57.2M |+<0.1% |可交易：高成交/高OI/有波动，等待技术位确认 |
| ENA |90.5 |-6.10% |$31.7M |$38.1M |+<0.1% |可交易：高成交/高OI/有波动，等待技术位确认 |
| FET |90.4 |+11.60% |$7.04M |$2.41M |-<0.1% |只观察：衍生品拥挤或溢价异常 |
| PUMP |90.2 |+5.72% |$17.9M |$42.5M |+<0.1% |可交易：高成交/高OI/有波动，等待技术位确认 |

热门币结论：只把前排当候选，不直接追。优先选择“高成交 + 高OI + funding不过热 + 有新闻叙事”的币；被脚本标成“不碰”的币，即使涨幅大也先排除。

热门币相关新闻：
- Cointelegraph: Cypherpunk moves to shore up share price with reverse stock split (Wed, 09 Dec 2026 21:19:34 +0000)
- Cointelegraph: Hyperliquid weekly fees hit record $39M as HYPE price falls (Wed, 09 Dec 2026 10:51:03 +0000)

## 8. 仓位与执行

- 今日总仓位上限：总仓位 0%-15%，单笔 2%-5%，优先减风险或等反弹失败。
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
