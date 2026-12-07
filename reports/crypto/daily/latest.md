# 每日加密交易决策

生成时间：2026/12/07 17:51:02 北京时间
覆盖资产：BTC / ETH / SOL / 热门永续候选

## 1. 总判断

- 市场状态：震荡
- 今日主策略：主策略是等待确认，围绕支撑/压力做小仓区间，不做方向重注。
- 风险偏好：mixed。跨资产信号混合，crypto 方向主要看 BTC 结构、funding/OI 和新闻催化。
- 情绪代理：Fear & Greed 6 / Extreme Fear；ETH gas 0.1675 gwei，链上交易很便宜，gas 本身不是风险源。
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
- Cointelegraph: Bitcoin ETF assets plunge 21% in a week amid quantum, AI scare (Mon, 07 Dec 2026 08:40:22 +0000)
- Cointelegraph: BN254 explained: What Ethereum’s warning means for crypto (Mon, 07 Dec 2026 06:00:11 +0000)
- Cointelegraph: Cryptography behind Tornado Cash can ‘no longer be trusted,’ EF says (Sun, 06 Dec 2026 23:49:31 +0000)
- Decrypt: This a16z-Backed Project Says It Can Shield Bitcoin From Quantum Attacks Today—With a Laptop (Sun, 06 Dec 2026 16:01:03 +0000)
- Decrypt: Tornado Cash Users Told to 'Calmly' Withdraw Funds as Ethereum Foundation Flags BN254 Flaw (Sun, 06 Dec 2026 15:18:20 +0000)

交易含义：新闻如果只带来短线拉升，但 OI 上升、long ratio 偏高且价格不再创新高，容易变成反弹末端；如果新闻后价格守住 VWAP 并且回踩缩量，则更像可交易的修复。

## 4. BTC

- 实时价格：48,166，24h 相对 prevDay：+7.93%
- 成交/持仓：24h notional volume $4.71B，base volume 101K BTC，Hyperliquid OI 48.6K BTC；Coinalyze OI 24h 缺失/未验证。
- 7d/30d背景：短中期仍弱；7d -19.17%，区间 40,806-61,495，位置 35.6%，VWAP 49,027；30d -36.50%，区间 40,806-76,173，位置 20.8%，VWAP 57,506
- 1h结构：阴线 O:48,554 H:48,732 L:48,111 C:48,165，VWAP上方，VWAP 45,992
- 4h结构：阳线 O:47,841 H:48,732 L:47,840 C:48,165，VWAP下方，VWAP 51,214
- 1d结构：阳线 O:46,405 H:48,732 L:45,872 C:48,165，VWAP下方，VWAP 60,431
- funding/premium：funding -<0.1%，premium -<0.1%
- Coinalyze long/short：缺失/未验证
- 估算多/空持仓：总 OI $2.34B；估多仓 $0；估空仓 $0。估算：Hyperliquid OI × 标记价 × Coinalyze 多空占比；不等同真实仓位分布或强平热力图。
- 估算强平价带：10x 多/空 43,349 / 52,983；25x 多/空 46,239 / 50,093；50x 多/空 47,203 / 49,129。未计维护保证金、真实入场分布和逐仓/全仓差异。
- 近6小时强平流：long liq 0.0000，short liq 0.0000。这是已发生强平流，不是热力图。
- 盘口深度/spread：bid 48,165 / ask 48,166，spread 1.0000 (0.0021%)，top20 bid 34.92 / ask 52.51，卖盘更厚，反弹上方抛压更明显
- 支撑：47,840-48,111
- 压力：48,644-48,732
- 判断：震荡。24h 价格走强；价格站在1h VWAP上方；价格低于4h VWAP；价格仍低于30d日线VWAP，中期反弹尚未确认反转
- 策略：区间交易或等待突破/跌破确认
- 触发条件：突破 48,644-48,732 或跌破 47,840-48,111 后等反抽/回踩确认。
- 失效条件：区间上下沿被放量突破。

## 5. ETH

- 实时价格：1,505，24h 相对 prevDay：+6.99%
- 成交/持仓：24h notional volume $1.20B，base volume 829K ETH，Hyperliquid OI 795K ETH；Coinalyze OI 24h 缺失/未验证。
- 7d/30d背景：短线反弹，但仍低于30d成本区；7d -9.59%，区间 1,243-1,726，位置 54.3%，VWAP 1,485；30d -32.78%，区间 1,243-2,245，位置 26.2%，VWAP 1,690
- 1h结构：阳线 O:1,504 H:1,518 L:1,501 C:1,505，VWAP上方，VWAP 1,431
- 4h结构：阳线 O:1,489 H:1,518 L:1,488 C:1,505，VWAP下方，VWAP 1,508
- 1d结构：阳线 O:1,431 H:1,518 L:1,416 C:1,505，VWAP下方，VWAP 1,808
- funding/premium：funding +<0.1%，premium -<0.1%
- Coinalyze long/short：缺失/未验证
- 估算多/空持仓：总 OI $1.20B；估多仓 $0；估空仓 $0。估算：Hyperliquid OI × 标记价 × Coinalyze 多空占比；不等同真实仓位分布或强平热力图。
- 估算强平价带：10x 多/空 1,355 / 1,656；25x 多/空 1,445 / 1,565；50x 多/空 1,475 / 1,535。未计维护保证金、真实入场分布和逐仓/全仓差异。
- 近6小时强平流：long liq 0.0000，short liq 0.0000。这是已发生强平流，不是热力图。
- 盘口深度/spread：bid 1,505 / ask 1,505，spread 0.1000 (0.0066%)，top20 bid 5.96K / ask 6.35K，买卖盘接近平衡
- 支撑：1,488-1,501
- 压力：1,510-1,518
- 判断：震荡。24h 价格走强；价格站在1h VWAP上方；价格低于4h VWAP；价格仍低于30d日线VWAP，中期反弹尚未确认反转
- 策略：区间交易或等待突破/跌破确认
- 触发条件：突破 1,510-1,518 或跌破 1,488-1,501 后等反抽/回踩确认。
- 失效条件：区间上下沿被放量突破。

## 6. SOL

- 实时价格：62.75，24h 相对 prevDay：+5.62%
- 成交/持仓：24h notional volume $253M，base volume 4.12M SOL，Hyperliquid OI 4.37M SOL；Coinalyze OI 24h 缺失/未验证。
- 7d/30d背景：短中期仍弱；7d -13.48%，区间 51.97-74.23，位置 48.5%，VWAP 62.84；30d -30.08%，区间 51.97-90.00，位置 28.4%，VWAP 70.36
- 1h结构：阳线 O:62.58 H:62.94 L:62.39 C:62.77，VWAP上方，VWAP 60.39
- 4h结构：阳线 O:61.68 H:62.94 L:61.67 C:62.77，VWAP下方，VWAP 63.57
- 1d结构：阳线 O:61.18 H:62.94 L:60.31 C:62.77，VWAP下方，VWAP 74.96
- funding/premium：funding -<0.1%，premium -<0.1%
- Coinalyze long/short：缺失/未验证
- 估算多/空持仓：总 OI $274M；估多仓 $0；估空仓 $0。估算：Hyperliquid OI × 标记价 × Coinalyze 多空占比；不等同真实仓位分布或强平热力图。
- 估算强平价带：10x 多/空 56.47 / 69.02；25x 多/空 60.24 / 65.25；50x 多/空 61.49 / 64.00。未计维护保证金、真实入场分布和逐仓/全仓差异。
- 近6小时强平流：long liq 0.0000，short liq 0.0000。这是已发生强平流，不是热力图。
- 盘口深度/spread：bid 62.77 / ask 62.77，spread 0.0010 (0.0016%)，top20 bid 13.9K / ask 2.17K，买盘更厚，短线回踩承接较好
- 支撑：61.67-62.39
- 压力：62.94-62.95
- 判断：震荡。24h 价格走强；价格站在1h VWAP上方；价格低于4h VWAP；价格仍低于30d日线VWAP，中期反弹尚未确认反转
- 策略：区间交易或等待突破/跌破确认
- 触发条件：突破 62.94-62.95 或跌破 61.67-62.39 后等反抽/回踩确认。
- 失效条件：区间上下沿被放量突破。

## 7. 热门叙事币

| 币种 |热度分 |24h |成交额 |OI |funding |处理 |
| --- |--- |--- |--- |--- |--- |--- |
| STRK |95.6 |-14.54% |$62.1M |$18.6M |-<0.1% |可交易：高成交/高OI/有波动，等待技术位确认 |
| kPEPE |95.4 |+16.81% |$21.6M |$13.7M |-<0.1% |只观察：衍生品拥挤或溢价异常 |
| XRP |92.7 |+8.78% |$51.8M |$52.2M |-<0.1% |可交易：高成交/高OI/有波动，等待技术位确认 |
| XMR |90.6 |+11.89% |$32.5M |$36.8M |+<0.1% |可交易：高成交/高OI/有波动，等待技术位确认 |
| WLD |88.4 |+7.07% |$7.26M |$18.4M |-<0.1% |可交易：高成交/高OI/有波动，等待技术位确认 |
| LIT |86.4 |-6.88% |$16.1M |$54.9M |+<0.1% |可交易：高成交/高OI/有波动，等待技术位确认 |
| MET |86.3 |+19.71% |$2.71M |$1.76M |-<0.1% |不碰：流动性/OI 偏低 |
| DOGE |86.1 |+8.43% |$17.3M |$20.7M |-<0.1% |可交易：高成交/高OI/有波动，等待技术位确认 |

热门币结论：只把前排当候选，不直接追。优先选择“高成交 + 高OI + funding不过热 + 有新闻叙事”的币；被脚本标成“不碰”的币，即使涨幅大也先排除。

热门币相关新闻：
- Decrypt: Ripple CEO Says 2028 'No Longer Soon Enough' for Quantum-Safe XRP (Sat, 05 Dec 2026 17:01:02 +0000)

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
