# 每日加密交易决策

生成时间：2026/12/09 20:46:55 北京时间
覆盖资产：BTC / ETH / SOL / 热门永续候选

## 1. 总判断

- 市场状态：震荡
- 今日主策略：主策略是等待确认，围绕支撑/压力做小仓区间，不做方向重注。
- 风险偏好：mixed。跨资产信号混合，crypto 方向主要看 BTC 结构、funding/OI 和新闻催化。
- 情绪代理：Fear & Greed 5 / Extreme Fear；ETH gas 0.4043 gwei，链上交易很便宜，gas 本身不是风险源。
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
- Cointelegraph: Bitcoin’s realized price fell for a month before crash to $40.8K (Wed, 09 Dec 2026 11:05:16 +0000)
- Decrypt: GameStop Sells $329M in Bitcoin, Exiting the Treasury It Built for $500M (Wed, 09 Dec 2026 09:49:02 +0000)
- Cointelegraph: Ethereum Foundation declares ‘war mode’ to fast-track quantum security (Wed, 09 Dec 2026 08:56:39 +0000)
- Cointelegraph: Bitcoin ETFs draw $632M after six weeks of $7.8B in outflows (Wed, 09 Dec 2026 08:20:00 +0000)
- Cointelegraph: Here’s what happened in crypto today (Wed, 09 Dec 2026 06:00:00 +0000)

交易含义：新闻如果只带来短线拉升，但 OI 上升、long ratio 偏高且价格不再创新高，容易变成反弹末端；如果新闻后价格守住 VWAP 并且回踩缩量，则更像可交易的修复。

## 4. BTC

- 实时价格：49,315，24h 相对 prevDay：+3.21%
- 成交/持仓：24h notional volume $2.96B，base volume 62.3K BTC，Hyperliquid OI 45.4K BTC；Coinalyze OI 24h 缺失/未验证。
- 7d/30d背景：短线反弹，但仍低于30d成本区；7d -16.29%，区间 40,806-59,627，位置 45.2%，VWAP 47,675；30d -34.55%，区间 40,806-75,401，位置 24.6%，VWAP 56,451
- 1h结构：阳线 O:48,556 H:49,523 L:48,504 C:49,305，VWAP上方，VWAP 47,521
- 4h结构：阳线 O:48,556 H:49,523 L:48,504 C:49,305，VWAP下方，VWAP 49,478
- 1d结构：阳线 O:47,305 H:49,523 L:46,810 C:49,306，VWAP下方，VWAP 59,191
- funding/premium：funding +<0.1%，premium -<0.1%
- Coinalyze long/short：缺失/未验证
- 估算多/空持仓：总 OI $2.24B；估多仓 $0；估空仓 $0。估算：Hyperliquid OI × 标记价 × Coinalyze 多空占比；不等同真实仓位分布或强平热力图。
- 估算强平价带：10x 多/空 44,384 / 54,247；25x 多/空 47,342 / 51,288；50x 多/空 48,329 / 50,301。未计维护保证金、真实入场分布和逐仓/全仓差异。
- 近6小时强平流：long liq 0.0000，short liq 0.0000。这是已发生强平流，不是热力图。
- 盘口深度/spread：bid 49,305 / ask 49,306，spread 1.0000 (0.0020%)，top20 bid 86.46 / ask 30.47，买盘更厚，短线回踩承接较好
- 支撑：48,418-48,504
- 压力：49,523-49,523
- 判断：震荡。24h 价格走强；价格站在1h VWAP上方；价格低于4h VWAP；价格仍低于30d日线VWAP，中期反弹尚未确认反转
- 策略：区间交易或等待突破/跌破确认
- 触发条件：突破 49,523-49,523 或跌破 48,418-48,504 后等反抽/回踩确认。
- 失效条件：区间上下沿被放量突破。

## 5. ETH

- 实时价格：1,463，24h 相对 prevDay：+0.56%
- 成交/持仓：24h notional volume $827M，base volume 578K ETH，Hyperliquid OI 746K ETH；Coinalyze OI 24h 缺失/未验证。
- 7d/30d背景：短线反弹，但仍低于30d成本区；7d -11.17%，区间 1,243-1,671，位置 51.3%，VWAP 1,453；30d -31.47%，区间 1,243-2,136，位置 24.5%，VWAP 1,650
- 1h结构：阳线 O:1,442 H:1,469 L:1,439 C:1,462，VWAP上方，VWAP 1,435
- 4h结构：阳线 O:1,442 H:1,469 L:1,439 C:1,462，VWAP下方，VWAP 1,479
- 1d结构：阳线 O:1,429 H:1,469 L:1,402 C:1,462，VWAP下方，VWAP 1,762
- funding/premium：funding +<0.1%，premium -<0.1%
- Coinalyze long/short：缺失/未验证
- 估算多/空持仓：总 OI $1.09B；估多仓 $0；估空仓 $0。估算：Hyperliquid OI × 标记价 × Coinalyze 多空占比；不等同真实仓位分布或强平热力图。
- 估算强平价带：10x 多/空 1,316 / 1,609；25x 多/空 1,404 / 1,521；50x 多/空 1,433 / 1,492。未计维护保证金、真实入场分布和逐仓/全仓差异。
- 近6小时强平流：long liq 0.0000，short liq 0.0000。这是已发生强平流，不是热力图。
- 盘口深度/spread：bid 1,462 / ask 1,462，spread 0.1000 (0.0068%)，top20 bid 2.72K / ask 3.44K，卖盘更厚，反弹上方抛压更明显
- 支撑：1,439-1,441
- 压力：1,469-1,469
- 判断：震荡。价格站在1h VWAP上方；价格低于4h VWAP；价格仍低于30d日线VWAP，中期反弹尚未确认反转
- 策略：区间交易或等待突破/跌破确认
- 触发条件：突破 1,469-1,469 或跌破 1,439-1,441 后等反抽/回踩确认。
- 失效条件：区间上下沿被放量突破。

## 6. SOL

- 实时价格：61.75，24h 相对 prevDay：+2.72%
- 成交/持仓：24h notional volume $171M，base volume 2.85M SOL，Hyperliquid OI 4.22M SOL；Coinalyze OI 24h 缺失/未验证。
- 7d/30d背景：短线反弹，但仍低于30d成本区；7d -12.41%，区间 51.97-71.48，位置 50.2%，VWAP 61.41；30d -28.74%，区间 51.97-86.78，位置 28.1%，VWAP 68.73
- 1h结构：阳线 O:60.68 H:62.00 L:60.56 C:61.76，VWAP上方，VWAP 59.93
- 4h结构：阳线 O:60.68 H:62.00 L:60.56 C:61.76，VWAP下方，VWAP 62.23
- 1d结构：阳线 O:59.68 H:62.00 L:58.86 C:61.76，VWAP下方，VWAP 73.34
- funding/premium：funding +<0.1%，premium -<0.1%
- Coinalyze long/short：缺失/未验证
- 估算多/空持仓：总 OI $261M；估多仓 $0；估空仓 $0。估算：Hyperliquid OI × 标记价 × Coinalyze 多空占比；不等同真实仓位分布或强平热力图。
- 估算强平价带：10x 多/空 55.58 / 67.93；25x 多/空 59.28 / 64.22；50x 多/空 60.52 / 62.99。未计维护保证金、真实入场分布和逐仓/全仓差异。
- 近6小时强平流：long liq 0.0000，short liq 0.0000。这是已发生强平流，不是热力图。
- 盘口深度/spread：bid 61.76 / ask 61.76，spread 0.0010 (0.0016%)，top20 bid 10.5K / ask 1.54K，买盘更厚，短线回踩承接较好
- 支撑：60.39-60.56
- 压力：62.00-62.00
- 判断：震荡。24h 价格走强；价格站在1h VWAP上方；价格低于4h VWAP；价格仍低于30d日线VWAP，中期反弹尚未确认反转
- 策略：区间交易或等待突破/跌破确认
- 触发条件：突破 62.00-62.00 或跌破 60.39-60.56 后等反抽/回踩确认。
- 失效条件：区间上下沿被放量突破。

## 7. 热门叙事币

| 币种 |热度分 |24h |成交额 |OI |funding |处理 |
| --- |--- |--- |--- |--- |--- |--- |
| STRK |95.4 |-20.09% |$23.6M |$11.9M |-<0.1% |只观察：衍生品拥挤或溢价异常 |
| ENA |90.9 |+13.33% |$70.4M |$42.2M |+<0.1% |可交易：高成交/高OI/有波动，等待技术位确认 |
| FET |90.2 |-8.98% |$6.09M |$1.81M |-0.120% |不碰：流动性/OI 偏低 |
| HYPE |89.2 |+5.21% |$295M |$1.15B |-<0.1% |可交易：高成交/高OI/有波动，等待技术位确认 |
| NEAR |89.2 |-4.77% |$68.0M |$87.0M |+<0.1% |可交易：高成交/高OI/有波动，等待技术位确认 |
| ZEC |89.0 |+3.56% |$169M |$188M |+<0.1% |可交易：高成交/高OI/有波动，等待技术位确认 |
| XMR |88.4 |+2.48% |$18.6M |$37.5M |+<0.1% |可交易：高成交/高OI/有波动，等待技术位确认 |
| LIT |88.2 |-4.91% |$10.2M |$50.1M |+<0.1% |可交易：高成交/高OI/有波动，等待技术位确认 |

热门币结论：只把前排当候选，不直接追。优先选择“高成交 + 高OI + funding不过热 + 有新闻叙事”的币；被脚本标成“不碰”的币，即使涨幅大也先排除。

热门币相关新闻：
- Cointelegraph: Hyperliquid weekly fees hit record $39M as HYPE price falls (Wed, 09 Dec 2026 10:51:03 +0000)
- Decrypt: ETH, HYPE, BTC, SILVER, NVDA: Most Traded Perps On Decrypt (Tue, 08 Dec 2026 17:54:43 +0000)
- Cointelegraph: Zcash poll sees near-unanimous support for quantum security measures (Tue, 08 Dec 2026 13:43:40 +0000)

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
