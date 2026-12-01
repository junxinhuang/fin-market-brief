# 每日加密交易决策

生成时间：2026/12/01 11:52:52 北京时间
覆盖资产：BTC / ETH / SOL / 热门永续候选

## 1. 总判断

- 市场状态：偏多
- 今日主策略：主策略是回踩做多 BTC/ETH/SOL 中结构最强者，热门币只做确认后的短线机会。
- 风险偏好：mixed。跨资产信号混合，crypto 方向主要看 BTC 结构、funding/OI 和新闻催化。
- 情绪代理：Fear & Greed 12 / Extreme Fear；ETH gas 0.0705 gwei，链上交易很便宜，gas 本身不是风险源。
- 杠杆状态：Coinalyze 多空比和 OI history 已纳入；强平使用已发生强平流，不使用伪 heatmap。
- 仓位建议：总仓位 20%-35%，单笔 5%-10%，只在回踩确认后加仓。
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
- Decrypt: Bitcoin Researchers Propose Quantum-Resistant Signatures That Preserve Wallet Features (Mon, 30 Nov 2026 23:26:02 +0000)
- Cointelegraph: Here’s what happened in crypto today (Mon, 30 Nov 2026 22:54:35 +0000)
- Cointelegraph: Mercado Bitcoin restores more trading services after $49M hack (Mon, 30 Nov 2026 22:37:43 +0000)
- Decrypt: Bitcoin Heads for Worst Month Since June 2022 as Price Crashes 25% in November (Mon, 30 Nov 2026 20:26:02 +0000)
- Decrypt: SpaceX-Tesla Merger Is Getting Closer—And With It, a $1.8 Billion Bitcoin Pile (Mon, 30 Nov 2026 18:48:50 +0000)

交易含义：新闻如果只带来短线拉升，但 OI 上升、long ratio 偏高且价格不再创新高，容易变成反弹末端；如果新闻后价格守住 VWAP 并且回踩缩量，则更像可交易的修复。

## 4. BTC

- 实时价格：60,483，24h 相对 prevDay：+0.11%
- 成交/持仓：24h notional volume $4.76B，base volume 80.4K BTC，Hyperliquid OI 38.3K BTC；Coinalyze OI 24h 缺失/未验证。
- 7d/30d背景：短线反弹，但仍低于30d成本区；7d +1.15%，区间 57,257-62,207，位置 65.2%，VWAP 60,016；30d -22.78%，区间 55,170-81,177，位置 20.4%，VWAP 65,582
- 1h结构：阳线 O:60,221 H:60,608 L:60,201 C:60,483，VWAP上方，VWAP 59,524
- 4h结构：阳线 O:59,588 H:60,608 L:59,248 C:60,483，VWAP上方，VWAP 60,144
- 1d结构：阳线 O:59,588 H:60,608 L:59,248 C:60,483，VWAP下方，VWAP 67,962
- funding/premium：funding +<0.1%，premium -<0.1%
- Coinalyze long/short：缺失/未验证
- 估算多/空持仓：总 OI $2.32B；估多仓 $0；估空仓 $0。估算：Hyperliquid OI × 标记价 × Coinalyze 多空占比；不等同真实仓位分布或强平热力图。
- 估算强平价带：10x 多/空 54,435 / 66,531；25x 多/空 58,064 / 62,902；50x 多/空 59,273 / 61,693。未计维护保证金、真实入场分布和逐仓/全仓差异。
- 近6小时强平流：long liq 0.0000，short liq 0.0000。这是已发生强平流，不是热力图。
- 盘口深度/spread：bid 60,482 / ask 60,483，spread 1.0000 (0.0017%)，top20 bid 160.77 / ask 62.87，买盘更厚，短线回踩承接较好
- 支撑：59,335-60,201
- 压力：60,605-60,608
- 判断：震荡。价格站在1h VWAP上方；价格站在4h VWAP上方；价格仍低于30d日线VWAP，中期反弹尚未确认反转
- 策略：区间交易或等待突破/跌破确认
- 触发条件：突破 60,605-60,608 或跌破 59,335-60,201 后等反抽/回踩确认。
- 失效条件：区间上下沿被放量突破。

## 5. ETH

- 实时价格：1,702，24h 相对 prevDay：+1.59%
- 成交/持仓：24h notional volume $802M，base volume 484K ETH，Hyperliquid OI 676K ETH；Coinalyze OI 24h 缺失/未验证。
- 7d/30d背景：短线反弹，但仍低于30d成本区；7d +1.33%，区间 1,603-1,762，位置 61.9%，VWAP 1,673；30d -25.19%，区间 1,537-2,450，位置 18.1%，VWAP 1,884
- 1h结构：阳线 O:1,689 H:1,707 L:1,688 C:1,702，VWAP上方，VWAP 1,659
- 4h结构：阳线 O:1,665 H:1,707 L:1,654 C:1,702，VWAP上方，VWAP 1,690
- 1d结构：阳线 O:1,665 H:1,707 L:1,654 C:1,702，VWAP下方，VWAP 1,975
- funding/premium：funding +<0.1%，premium -<0.1%
- Coinalyze long/short：缺失/未验证
- 估算多/空持仓：总 OI $1.15B；估多仓 $0；估空仓 $0。估算：Hyperliquid OI × 标记价 × Coinalyze 多空占比；不等同真实仓位分布或强平热力图。
- 估算强平价带：10x 多/空 1,531 / 1,872；25x 多/空 1,634 / 1,770；50x 多/空 1,668 / 1,736。未计维护保证金、真实入场分布和逐仓/全仓差异。
- 近6小时强平流：long liq 0.0000，short liq 0.0000。这是已发生强平流，不是热力图。
- 盘口深度/spread：bid 1,702 / ask 1,702，spread 0.1000 (0.0059%)，top20 bid 6.15K / ask 6.12K，买卖盘接近平衡
- 支撑：1,658-1,688
- 压力：1,707-1,707
- 判断：震荡。价格站在1h VWAP上方；价格站在4h VWAP上方；价格仍低于30d日线VWAP，中期反弹尚未确认反转
- 策略：区间交易或等待突破/跌破确认
- 触发条件：突破 1,707-1,707 或跌破 1,658-1,688 后等反抽/回踩确认。
- 失效条件：区间上下沿被放量突破。

## 6. SOL

- 实时价格：73.80，24h 相对 prevDay：+2.53%
- 成交/持仓：24h notional volume $133M，base volume 1.85M SOL，Hyperliquid OI 3.91M SOL；Coinalyze OI 24h 缺失/未验证。
- 7d/30d背景：短线反弹，但仍低于30d成本区；7d +5.95%，区间 65.81-74.04，位置 97.0%，VWAP 71.33；30d -21.90%，区间 64.88-98.16，位置 26.8%，VWAP 77.50
- 1h结构：阳线 O:73.65 H:74.00 L:73.53 C:73.80，VWAP上方，VWAP 71.67
- 4h结构：阳线 O:72.55 H:74.04 L:71.94 C:73.80，VWAP上方，VWAP 71.44
- 1d结构：阳线 O:72.55 H:74.04 L:71.94 C:73.80，VWAP下方，VWAP 81.26
- funding/premium：funding +<0.1%，premium -<0.1%
- Coinalyze long/short：缺失/未验证
- 估算多/空持仓：总 OI $288M；估多仓 $0；估空仓 $0。估算：Hyperliquid OI × 标记价 × Coinalyze 多空占比；不等同真实仓位分布或强平热力图。
- 估算强平价带：10x 多/空 66.42 / 81.18；25x 多/空 70.84 / 76.75；50x 多/空 72.32 / 75.27。未计维护保证金、真实入场分布和逐仓/全仓差异。
- 近6小时强平流：long liq 0.0000，short liq 0.0000。这是已发生强平流，不是热力图。
- 盘口深度/spread：bid 73.80 / ask 73.80，spread 0.0010 (0.0014%)，top20 bid 8.97K / ask 4.81K，买盘更厚，短线回踩承接较好
- 支撑：71.97-73.53
- 压力：74.00-74.04
- 判断：震荡。24h 价格走强；价格站在1h VWAP上方；价格站在4h VWAP上方；价格仍低于30d日线VWAP，中期反弹尚未确认反转；7d涨幅较大且接近区间上沿，追多性价比下降
- 策略：区间交易或等待突破/跌破确认
- 触发条件：突破 74.00-74.04 或跌破 71.97-73.53 后等反抽/回踩确认。
- 失效条件：区间上下沿被放量突破。

## 7. 热门叙事币

| 币种 |热度分 |24h |成交额 |OI |funding |处理 |
| --- |--- |--- |--- |--- |--- |--- |
| ZEC |96.8 |+10.04% |$475M |$358M |+<0.1% |可交易：高成交/高OI/有波动，等待技术位确认 |
| NEAR |95.4 |+10.70% |$43.2M |$122M |+<0.1% |可交易：高成交/高OI/有波动，等待技术位确认 |
| WLFI |94.5 |+12.53% |$25.6M |$7.20M |-<0.1% |只观察：衍生品拥挤或溢价异常 |
| PUMP |92.5 |+11.55% |$19.4M |$52.1M |+<0.1% |可交易：高成交/高OI/有波动，等待技术位确认 |
| ENA |92.0 |+9.12% |$9.97M |$32.1M |+<0.1% |可交易：高成交/高OI/有波动，等待技术位确认 |
| kPEPE |91.8 |+7.64% |$15.8M |$17.4M |+<0.1% |可交易：高成交/高OI/有波动，等待技术位确认 |
| UNI |90.7 |+6.97% |$4.72M |$22.8M |+<0.1% |不碰：流动性/OI 偏低 |
| FARTCOIN |89.6 |+8.72% |$4.79M |$10.7M |+<0.1% |不碰：流动性/OI 偏低 |

热门币结论：只把前排当候选，不直接追。优先选择“高成交 + 高OI + funding不过热 + 有新闻叙事”的币；被脚本标成“不碰”的币，即使涨幅大也先排除。

热门币相关新闻：
- Cointelegraph: WLFI crash puts World Liberty’s Dolomite borrowing under scrutiny (Mon, 30 Nov 2026 12:02:54 +0000)
- Decrypt: What Happened to WLFI? Trump-Backed Token Halves in Weekend Plunge (Mon, 30 Nov 2026 10:29:56 +0000)

## 8. 仓位与执行

- 今日总仓位上限：总仓位 20%-35%，单笔 5%-10%，只在回踩确认后加仓。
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
