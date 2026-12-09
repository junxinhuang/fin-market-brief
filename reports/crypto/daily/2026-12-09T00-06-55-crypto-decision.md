# 每日加密交易决策

生成时间：2026/12/09 08:06:55 北京时间
覆盖资产：BTC / ETH / SOL / 热门永续候选

## 1. 总判断

- 市场状态：偏空
- 今日主策略：主策略是反弹做空弱势币，避免在刚强平后追空。
- 风险偏好：mixed。跨资产信号混合，crypto 方向主要看 BTC 结构、funding/OI 和新闻催化。
- 情绪代理：Fear & Greed 5 / Extreme Fear；ETH gas 0.1112 gwei，链上交易很便宜，gas 本身不是风险源。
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
- Cointelegraph: GameStop empties Bitcoin holdings less than 18 months after first buy (Tue, 08 Dec 2026 23:35:03 +0000)
- Cointelegraph: Here’s what happened in crypto today (Tue, 08 Dec 2026 22:34:51 +0000)
- Decrypt: 'Can You Shut Up Already?': Crypto World Turns on Cloudflare's 'Serial Vagueposter' Over Another Bitcoin Warning (Tue, 08 Dec 2026 21:46:03 +0000)
- Cointelegraph: Nexo eyes two crypto exchange deals before year-end as funding tightens (Tue, 08 Dec 2026 21:19:13 +0000)
- Decrypt: Bitcoin Developers Have a Plan B if AI or Quantum Computers Break Its Future Security (Tue, 08 Dec 2026 20:36:02 +0000)

交易含义：新闻如果只带来短线拉升，但 OI 上升、long ratio 偏高且价格不再创新高，容易变成反弹末端；如果新闻后价格守住 VWAP 并且回踩缩量，则更像可交易的修复。

## 4. BTC

- 实时价格：47,387，24h 相对 prevDay：-0.29%
- 成交/持仓：24h notional volume $2.73B，base volume 57.8K BTC，Hyperliquid OI 46.5K BTC；Coinalyze OI 24h 缺失/未验证。
- 7d/30d背景：短中期仍弱；7d -19.56%，区间 40,806-59,627，位置 35.0%，VWAP 47,625；30d -37.10%，区间 40,806-75,401，位置 19.0%，VWAP 56,540
- 1h结构：阳线 O:47,305 H:47,408 L:47,288 C:47,385，VWAP上方，VWAP 47,228
- 4h结构：阳线 O:47,305 H:47,408 L:47,288 C:47,385，VWAP下方，VWAP 49,804
- 1d结构：阳线 O:47,305 H:47,408 L:47,288 C:47,384，VWAP下方，VWAP 59,298
- funding/premium：funding +<0.1%，premium -<0.1%
- Coinalyze long/short：缺失/未验证
- 估算多/空持仓：总 OI $2.20B；估多仓 $0；估空仓 $0。估算：Hyperliquid OI × 标记价 × Coinalyze 多空占比；不等同真实仓位分布或强平热力图。
- 估算强平价带：10x 多/空 42,648 / 52,126；25x 多/空 45,492 / 49,282；50x 多/空 46,439 / 48,335。未计维护保证金、真实入场分布和逐仓/全仓差异。
- 近6小时强平流：long liq 0.0000，short liq 0.0000。这是已发生强平流，不是热力图。
- 盘口深度/spread：bid 47,384 / ask 47,385，spread 1.0000 (0.0021%)，top20 bid 45.28 / ask 50.36，买卖盘接近平衡
- 支撑：47,330-47,374
- 压力：47,860-48,154
- 判断：震荡。价格站在1h VWAP上方；价格低于4h VWAP；价格仍低于30d日线VWAP，中期反弹尚未确认反转
- 策略：区间交易或等待突破/跌破确认
- 触发条件：突破 47,860-48,154 或跌破 47,330-47,374 后等反抽/回踩确认。
- 失效条件：区间上下沿被放量突破。

## 5. ETH

- 实时价格：1,431，24h 相对 prevDay：-0.96%
- 成交/持仓：24h notional volume $705M，base volume 491K ETH，Hyperliquid OI 755K ETH；Coinalyze OI 24h 缺失/未验证。
- 7d/30d背景：短中期仍弱；7d -13.06%，区间 1,243-1,671，位置 44.0%，VWAP 1,452；30d -32.93%，区间 1,243-2,136，位置 21.1%，VWAP 1,653
- 1h结构：阳线 O:1,429 H:1,432 L:1,428 C:1,431，VWAP下方，VWAP 1,445
- 4h结构：阳线 O:1,429 H:1,432 L:1,428 C:1,431，VWAP下方，VWAP 1,487
- 1d结构：阳线 O:1,429 H:1,432 L:1,428 C:1,431，VWAP下方，VWAP 1,766
- funding/premium：funding -<0.1%，premium -<0.1%
- Coinalyze long/short：缺失/未验证
- 估算多/空持仓：总 OI $1.08B；估多仓 $0；估空仓 $0。估算：Hyperliquid OI × 标记价 × Coinalyze 多空占比；不等同真实仓位分布或强平热力图。
- 估算强平价带：10x 多/空 1,288 / 1,574；25x 多/空 1,374 / 1,488；50x 多/空 1,402 / 1,460。未计维护保证金、真实入场分布和逐仓/全仓差异。
- 近6小时强平流：long liq 0.0000，short liq 0.0000。这是已发生强平流，不是热力图。
- 盘口深度/spread：bid 1,431 / ask 1,431，spread 0.1000 (0.0070%)，top20 bid 7.84K / ask 7.16K，买卖盘接近平衡
- 支撑：1,428-1,430
- 压力：1,457-1,466
- 判断：偏空。价格低于1h VWAP；价格低于4h VWAP；价格仍低于30d日线VWAP，中期反弹尚未确认反转
- 策略：反弹压力失败后做空，不在支撑位追空
- 触发条件：反弹 1,457-1,466 失败，1h 收不回 VWAP 后试空。
- 失效条件：放量站上 1,457-1,466 且 short liquidation 扩大。

## 6. SOL

- 实时价格：59.77，24h 相对 prevDay：+0.84%
- 成交/持仓：24h notional volume $157M，base volume 2.62M SOL，Hyperliquid OI 4.20M SOL；Coinalyze OI 24h 缺失/未验证。
- 7d/30d背景：短中期仍弱；7d -15.24%，区间 51.97-71.48，位置 39.9%，VWAP 61.39；30d -31.04%，区间 51.97-86.78，位置 22.4%，VWAP 68.81
- 1h结构：阳线 O:59.68 H:59.83 L:59.62 C:59.75，VWAP下方，VWAP 60.03
- 4h结构：阳线 O:59.68 H:59.83 L:59.62 C:59.76，VWAP下方，VWAP 62.47
- 1d结构：阳线 O:59.68 H:59.83 L:59.62 C:59.76，VWAP下方，VWAP 73.46
- funding/premium：funding -<0.1%，premium -<0.1%
- Coinalyze long/short：缺失/未验证
- 估算多/空持仓：总 OI $251M；估多仓 $0；估空仓 $0。估算：Hyperliquid OI × 标记价 × Coinalyze 多空占比；不等同真实仓位分布或强平热力图。
- 估算强平价带：10x 多/空 53.79 / 65.74；25x 多/空 57.37 / 62.16；50x 多/空 58.57 / 60.96。未计维护保证金、真实入场分布和逐仓/全仓差异。
- 近6小时强平流：long liq 0.0000，short liq 0.0000。这是已发生强平流，不是热力图。
- 盘口深度/spread：bid 59.76 / ask 59.76，spread 0.0010 (0.0017%)，top20 bid 7.12K / ask 1.79K，买盘更厚，短线回踩承接较好
- 支撑：59.66-59.72
- 压力：60.77-61.11
- 判断：偏空。价格低于1h VWAP；价格低于4h VWAP；价格仍低于30d日线VWAP，中期反弹尚未确认反转
- 策略：反弹压力失败后做空，不在支撑位追空
- 触发条件：反弹 60.77-61.11 失败，1h 收不回 VWAP 后试空。
- 失效条件：放量站上 60.77-61.11 且 short liquidation 扩大。

## 7. 热门叙事币

| 币种 |热度分 |24h |成交额 |OI |funding |处理 |
| --- |--- |--- |--- |--- |--- |--- |
| STRK |95.6 |-8.55% |$37.2M |$15.6M |-<0.1% |可交易：高成交/高OI/有波动，等待技术位确认 |
| ENA |92.0 |+24.23% |$52.3M |$41.7M |+<0.1% |可交易：高成交/高OI/有波动，等待技术位确认 |
| ZETA |91.9 |+23.23% |$8.42M |$2.42M |-0.110% |只观察：衍生品拥挤或溢价异常 |
| XPL |91.2 |-7.06% |$5.54M |$9.65M |-<0.1% |可交易：高成交/高OI/有波动，等待技术位确认 |
| XMR |90.0 |+8.86% |$20.6M |$37.4M |+<0.1% |可交易：高成交/高OI/有波动，等待技术位确认 |
| ZEC |88.4 |+3.19% |$194M |$192M |+<0.1% |可交易：高成交/高OI/有波动，等待技术位确认 |
| ADA |86.3 |-1.50% |$6.44M |$20.1M |-<0.1% |可交易：高成交/高OI/有波动，等待技术位确认 |
| VVV |86.0 |-3.50% |$7.84M |$49.2M |+<0.1% |可交易：高成交/高OI/有波动，等待技术位确认 |

热门币结论：只把前排当候选，不直接追。优先选择“高成交 + 高OI + funding不过热 + 有新闻叙事”的币；被脚本标成“不碰”的币，即使涨幅大也先排除。

热门币相关新闻：
- Cointelegraph: Zcash poll sees near-unanimous support for quantum security measures (Tue, 08 Dec 2026 13:43:40 +0000)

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
