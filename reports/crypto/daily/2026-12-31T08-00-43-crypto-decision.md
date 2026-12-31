# 每日加密交易决策

生成时间：2026/12/31 16:00:43 北京时间
覆盖资产：BTC / ETH / SOL / 热门永续候选

## 1. 总判断

- 市场状态：偏多
- 今日主策略：主策略是回踩做多 BTC/ETH/SOL 中结构最强者，热门币只做确认后的短线机会。
- 风险偏好：unavailable。宏观 ETF 代理行情有效样本不足，不能判断 risk-on/risk-off；crypto 报告应降低宏观置信度。
- 情绪代理：Fear & Greed 19 / Extreme Fear；ETH gas 0.5015 gwei，链上交易很便宜，gas 本身不是风险源。
- 杠杆状态：Coinalyze 多空比和 OI history 已纳入；强平使用已发生强平流，不使用伪 heatmap。
- 仓位建议：总仓位 20%-35%，单笔 5%-10%，只在回踩确认后加仓。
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
- Cointelegraph: Here’s what happened in crypto today (Thu, 31 Dec 2026 06:00:00 +0000)
- Cointelegraph: Bitcoin dev stands by Waystone compromise despite NSA warning (Thu, 31 Dec 2026 05:09:07 +0000)
- Cointelegraph: Bitcoin briefly tops $51K as $350M in BTC shorts liquidated (Thu, 31 Dec 2026 02:14:05 +0000)
- Cointelegraph: NSA names cryptographic algorithms at risk from AI advances (Wed, 30 Dec 2026 23:26:58 +0000)
- Cointelegraph: Fed officials float larger rate hikes as inflation progress stalls (Wed, 30 Dec 2026 21:46:13 +0000)

交易含义：新闻如果只带来短线拉升，但 OI 上升、long ratio 偏高且价格不再创新高，容易变成反弹末端；如果新闻后价格守住 VWAP 并且回踩缩量，则更像可交易的修复。

## 4. BTC

- 实时价格：51,252，24h 相对 prevDay：+5.44%
- 成交/持仓：24h notional volume $3.87B，base volume 77.8K BTC，Hyperliquid OI 54.3K BTC；Coinalyze OI 24h 缺失/未验证。
- 7d/30d背景：短中期共振修复；7d +4.19%，区间 47,668-51,750，位置 87.8%，VWAP 49,490；30d -14.11%，区间 40,806-60,743，位置 52.4%，VWAP 47,597
- 1h结构：阴线 O:51,260 H:51,263 L:51,250 C:51,252，VWAP上方，VWAP 49,551
- 4h结构：阴线 O:51,260 H:51,263 L:51,250 C:51,252，VWAP上方，VWAP 49,020
- 1d结构：阳线 O:49,992 H:51,750 L:49,948 C:51,252，VWAP上方，VWAP 50,308
- funding/premium：funding +<0.1%，premium -<0.1%
- Coinalyze long/short：缺失/未验证
- 估算多/空持仓：总 OI $2.78B；估多仓 $0；估空仓 $0。估算：Hyperliquid OI × 标记价 × Coinalyze 多空占比；不等同真实仓位分布或强平热力图。
- 估算强平价带：10x 多/空 46,127 / 56,377；25x 多/空 49,202 / 53,302；50x 多/空 50,227 / 52,277。未计维护保证金、真实入场分布和逐仓/全仓差异。
- 近6小时强平流：long liq 0.0000，short liq 0.0000。这是已发生强平流，不是热力图。
- 盘口深度/spread：bid 51,251 / ask 51,252，spread 1.0000 (0.0020%)，top20 bid 78.91 / ask 131.82，卖盘更厚，反弹上方抛压更明显
- 支撑：51,101-51,250
- 压力：51,455-51,750
- 判断：偏多。24h 价格走强；价格站在1h VWAP上方；价格站在4h VWAP上方；价格站上30d日线VWAP，中期修复质量更好
- 策略：回踩支撑后做多，不追高
- 触发条件：回踩 51,101-51,250 不破，1h 重新站回 VWAP 后试多。
- 失效条件：跌破 51,101-51,250 且 OI 上升、价格不收回。

## 5. ETH

- 实时价格：1,646，24h 相对 prevDay：+4.53%
- 成交/持仓：24h notional volume $932M，base volume 583K ETH，Hyperliquid OI 670K ETH；Coinalyze OI 24h 缺失/未验证。
- 7d/30d背景：短中期共振修复；7d +5.45%，区间 1,522-1,659，位置 90.3%，VWAP 1,584；30d -1.03%，区间 1,243-1,698，位置 88.5%，VWAP 1,483
- 1h结构：阳线 O:1,645 H:1,646 L:1,645 C:1,646，VWAP上方，VWAP 1,592
- 4h结构：阳线 O:1,645 H:1,646 L:1,645 C:1,646，VWAP上方，VWAP 1,568
- 1d结构：阳线 O:1,596 H:1,659 L:1,596 C:1,646，VWAP上方，VWAP 1,528
- funding/premium：funding +<0.1%，premium -<0.1%
- Coinalyze long/short：缺失/未验证
- 估算多/空持仓：总 OI $1.10B；估多仓 $0；估空仓 $0。估算：Hyperliquid OI × 标记价 × Coinalyze 多空占比；不等同真实仓位分布或强平热力图。
- 估算强平价带：10x 多/空 1,481 / 1,810；25x 多/空 1,580 / 1,711；50x 多/空 1,613 / 1,678。未计维护保证金、真实入场分布和逐仓/全仓差异。
- 近6小时强平流：long liq 0.0000，short liq 0.0000。这是已发生强平流，不是热力图。
- 盘口深度/spread：bid 1,646 / ask 1,646，spread 0.1000 (0.0061%)，top20 bid 3.49K / ask 4.60K，卖盘更厚，反弹上方抛压更明显
- 支撑：1,644-1,645
- 压力：1,655-1,659
- 判断：偏多。24h 价格走强；价格站在1h VWAP上方；价格站在4h VWAP上方；价格站上30d日线VWAP，中期修复质量更好；7d涨幅较大且接近区间上沿，追多性价比下降
- 策略：回踩支撑后做多，不追高
- 触发条件：回踩 1,644-1,645 不破，1h 重新站回 VWAP 后试多。
- 失效条件：跌破 1,644-1,645 且 OI 上升、价格不收回。

## 6. SOL

- 实时价格：61.02，24h 相对 prevDay：+1.61%
- 成交/持仓：24h notional volume $158M，base volume 2.63M SOL，Hyperliquid OI 4.78M SOL；Coinalyze OI 24h 缺失/未验证。
- 7d/30d背景：中期震荡修复；7d -0.33%，区间 58.03-62.66，位置 64.4%，VWAP 60.29；30d -15.78%，区间 51.97-73.71，位置 41.6%，VWAP 59.99
- 1h结构：阳线 O:61.00 H:61.04 L:61.00 C:61.01，VWAP上方，VWAP 60.12
- 4h结构：阳线 O:61.00 H:61.04 L:61.00 C:61.01，VWAP上方，VWAP 60.14
- 1d结构：阳线 O:60.41 H:62.13 L:60.30 C:61.01，VWAP下方，VWAP 62.48
- funding/premium：funding +<0.1%，premium -<0.1%
- Coinalyze long/short：缺失/未验证
- 估算多/空持仓：总 OI $291M；估多仓 $0；估空仓 $0。估算：Hyperliquid OI × 标记价 × Coinalyze 多空占比；不等同真实仓位分布或强平热力图。
- 估算强平价带：10x 多/空 54.92 / 67.12；25x 多/空 58.58 / 63.46；50x 多/空 59.80 / 62.24。未计维护保证金、真实入场分布和逐仓/全仓差异。
- 近6小时强平流：long liq 0.0000，short liq 0.0000。这是已发生强平流，不是热力图。
- 盘口深度/spread：bid 61.01 / ask 61.01，spread 0.0010 (0.0016%)，top20 bid 2.96K / ask 5.08K，卖盘更厚，反弹上方抛压更明显
- 支撑：60.90-61.00
- 压力：61.59-62.13
- 判断：偏多。价格站在1h VWAP上方；价格站在4h VWAP上方；价格站上30d日线VWAP，中期修复质量更好
- 策略：回踩支撑后做多，不追高
- 触发条件：回踩 60.90-61.00 不破，1h 重新站回 VWAP 后试多。
- 失效条件：跌破 60.90-61.00 且 OI 上升、价格不收回。

## 7. 热门叙事币

| 币种 |热度分 |24h |成交额 |OI |funding |处理 |
| --- |--- |--- |--- |--- |--- |--- |
| ZEC |96.0 |+11.29% |$595M |$397M |+<0.1% |可交易：高成交/高OI/有波动，等待技术位确认 |
| NEAR |95.1 |+11.65% |$93.6M |$111M |+<0.1% |可交易：高成交/高OI/有波动，等待技术位确认 |
| STRK |94.7 |+26.72% |$48.9M |$24.2M |+<0.1% |可交易：高成交/高OI/有波动，等待技术位确认 |
| LIT |94.3 |+13.54% |$28.9M |$65.7M |+<0.1% |可交易：高成交/高OI/有波动，等待技术位确认 |
| HYPE |93.9 |+8.22% |$294M |$1.27B |+<0.1% |可交易：高成交/高OI/有波动，等待技术位确认 |
| PUMP |91.1 |+5.18% |$57.2M |$80.6M |+<0.1% |可交易：高成交/高OI/有波动，等待技术位确认 |
| UNI |89.9 |+7.22% |$10.2M |$18.6M |+<0.1% |可交易：高成交/高OI/有波动，等待技术位确认 |
| CC |89.0 |+8.57% |$2.46M |$8.00M |-<0.1% |不碰：流动性/OI 偏低 |

热门币结论：只把前排当候选，不直接追。优先选择“高成交 + 高OI + funding不过热 + 有新闻叙事”的币；被脚本标成“不碰”的币，即使涨幅大也先排除。

热门币相关新闻：
- Cointelegraph: Zcash nears $1K, heads for back-to-back annual gains despite crypto downturn (Wed, 30 Dec 2026 20:04:25 +0000)
- Cointelegraph: Zcash co-founder aims to make privacy proofs quantum-resistant within weeks (Wed, 30 Dec 2026 13:48:57 +0000)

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
