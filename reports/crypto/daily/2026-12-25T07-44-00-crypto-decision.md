# 每日加密交易决策

生成时间：2026/12/25 15:44:00 北京时间
覆盖资产：BTC / ETH / SOL / 热门永续候选

## 1. 总判断

- 市场状态：偏多
- 今日主策略：主策略是回踩做多 BTC/ETH/SOL 中结构最强者，热门币只做确认后的短线机会。
- 风险偏好：unavailable。宏观 ETF 代理行情有效样本不足，不能判断 risk-on/risk-off；crypto 报告应降低宏观置信度。
- 情绪代理：Fear & Greed 15 / Extreme Fear；ETH gas 0.0819 gwei，链上交易很便宜，gas 本身不是风险源。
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
- Cointelegraph: Here’s what happened in crypto today (Fri, 25 Dec 2026 06:00:00 +0000)
- Cointelegraph: Bitcoin nears $50K as global tensions ease, but Christmas rally faces risks (Thu, 24 Dec 2026 16:26:00 +0000)
- Decrypt: Decrypt's Top 10 WTF Moments in Crypto and Tech 2026 (Thu, 24 Dec 2026 16:01:02 +0000)
- Decrypt: The Year in Solana 2026: Faster Than Ever, Despite a Brutal Market (Thu, 24 Dec 2026 14:01:03 +0000)
- Cointelegraph: Russia’s largest bank Sberbank rolls out crypto trading (Thu, 24 Dec 2026 12:24:16 +0000)

交易含义：新闻如果只带来短线拉升，但 OI 上升、long ratio 偏高且价格不再创新高，容易变成反弹末端；如果新闻后价格守住 VWAP 并且回踩缩量，则更像可交易的修复。

## 4. BTC

- 实时价格：49,454，24h 相对 prevDay：+3.46%
- 成交/持仓：24h notional volume $2.86B，base volume 58.5K BTC，Hyperliquid OI 47.9K BTC；Coinalyze OI 24h 缺失/未验证。
- 7d/30d背景：短中期共振修复；7d +8.15%，区间 44,456-49,945，位置 91.0%，VWAP 47,250；30d -18.18%，区间 40,806-62,207，位置 40.4%，VWAP 48,966
- 1h结构：阴线 O:49,721 H:49,815 L:49,391 C:49,450，VWAP上方，VWAP 48,632
- 4h结构：阳线 O:49,349 H:49,829 L:49,200 C:49,450，VWAP上方，VWAP 46,423
- 1d结构：阳线 O:49,193 H:49,829 L:49,090 C:49,450，VWAP下方，VWAP 52,075
- funding/premium：funding +<0.1%，premium -<0.1%
- Coinalyze long/short：缺失/未验证
- 估算多/空持仓：总 OI $2.37B；估多仓 $0；估空仓 $0。估算：Hyperliquid OI × 标记价 × Coinalyze 多空占比；不等同真实仓位分布或强平热力图。
- 估算强平价带：10x 多/空 44,509 / 54,399；25x 多/空 47,476 / 51,432；50x 多/空 48,465 / 50,443。未计维护保证金、真实入场分布和逐仓/全仓差异。
- 近6小时强平流：long liq 0.0000，short liq 0.0000。这是已发生强平流，不是热力图。
- 盘口深度/spread：bid 49,449 / ask 49,450，spread 1.0000 (0.0020%)，top20 bid 143.39 / ask 185.02，卖盘更厚，反弹上方抛压更明显
- 支撑：49,293-49,391
- 压力：49,829-49,945
- 判断：偏多。24h 价格走强；价格站在1h VWAP上方；价格站在4h VWAP上方；价格站上30d日线VWAP，中期修复质量更好；7d涨幅较大且接近区间上沿，追多性价比下降
- 策略：回踩支撑后做多，不追高
- 触发条件：回踩 49,293-49,391 不破，1h 重新站回 VWAP 后试多。
- 失效条件：跌破 49,293-49,391 且 OI 上升、价格不收回。

## 5. ETH

- 实时价格：1,566，24h 相对 prevDay：+0.93%
- 成交/持仓：24h notional volume $660M，base volume 421K ETH，Hyperliquid OI 662K ETH；Coinalyze OI 24h 缺失/未验证。
- 7d/30d背景：短中期共振修复；7d +3.31%，区间 1,446-1,603，位置 76.2%，VWAP 1,541；30d -7.44%，区间 1,243-1,762，位置 62.1%，VWAP 1,494
- 1h结构：阴线 O:1,573 H:1,577 L:1,564 C:1,566，VWAP上方，VWAP 1,552
- 4h结构：阳线 O:1,564 H:1,578 L:1,561 C:1,566，VWAP上方，VWAP 1,510
- 1d结构：阳线 O:1,561 H:1,578 L:1,555 C:1,566，VWAP上方，VWAP 1,554
- funding/premium：funding +<0.1%，premium -<0.1%
- Coinalyze long/short：缺失/未验证
- 估算多/空持仓：总 OI $1.04B；估多仓 $0；估空仓 $0。估算：Hyperliquid OI × 标记价 × Coinalyze 多空占比；不等同真实仓位分布或强平热力图。
- 估算强平价带：10x 多/空 1,409 / 1,723；25x 多/空 1,503 / 1,629；50x 多/空 1,535 / 1,597。未计维护保证金、真实入场分布和逐仓/全仓差异。
- 近6小时强平流：long liq 0.0000，short liq 0.0000。这是已发生强平流，不是热力图。
- 盘口深度/spread：bid 1,566 / ask 1,566，spread 0.1000 (0.0064%)，top20 bid 4.84K / ask 3.89K，买卖盘接近平衡
- 支撑：1,562-1,564
- 压力：1,578-1,603
- 判断：偏多。价格站在1h VWAP上方；价格站在4h VWAP上方；价格站上30d日线VWAP，中期修复质量更好
- 策略：回踩支撑后做多，不追高
- 触发条件：回踩 1,562-1,564 不破，1h 重新站回 VWAP 后试多。
- 失效条件：跌破 1,562-1,564 且 OI 上升、价格不收回。

## 6. SOL

- 实时价格：61.35，24h 相对 prevDay：+2.83%
- 成交/持仓：24h notional volume $165M，base volume 2.71M SOL，Hyperliquid OI 4.78M SOL；Coinalyze OI 24h 缺失/未验证。
- 7d/30d背景：短线反弹，但仍低于30d成本区；7d +6.30%，区间 56.47-62.47，位置 81.3%，VWAP 59.90；30d -12.92%，区间 51.97-74.23，位置 42.1%，VWAP 61.36
- 1h结构：阴线 O:61.68 H:61.85 L:61.26 C:61.35，VWAP上方，VWAP 60.56
- 4h结构：阴线 O:61.49 H:61.87 L:61.26 C:61.35，VWAP上方，VWAP 58.79
- 1d结构：阳线 O:61.21 H:61.87 L:61.00 C:61.35，VWAP下方，VWAP 64.29
- funding/premium：funding +<0.1%，premium -<0.1%
- Coinalyze long/short：缺失/未验证
- 估算多/空持仓：总 OI $293M；估多仓 $0；估空仓 $0。估算：Hyperliquid OI × 标记价 × Coinalyze 多空占比；不等同真实仓位分布或强平热力图。
- 估算强平价带：10x 多/空 55.21 / 67.48；25x 多/空 58.90 / 63.80；50x 多/空 60.12 / 62.58。未计维护保证金、真实入场分布和逐仓/全仓差异。
- 近6小时强平流：long liq 0.0000，short liq 0.0000。这是已发生强平流，不是热力图。
- 盘口深度/spread：bid 61.35 / ask 61.35，spread 0.0010 (0.0016%)，top20 bid 2.93K / ask 3.27K，买卖盘接近平衡
- 支撑：61.26-61.32
- 压力：61.87-62.23
- 判断：震荡。24h 价格走强；价格站在1h VWAP上方；价格站在4h VWAP上方；价格仍低于30d日线VWAP，中期反弹尚未确认反转；7d涨幅较大且接近区间上沿，追多性价比下降
- 策略：区间交易或等待突破/跌破确认
- 触发条件：突破 61.87-62.23 或跌破 61.26-61.32 后等反抽/回踩确认。
- 失效条件：区间上下沿被放量突破。

## 7. 热门叙事币

| 币种 |热度分 |24h |成交额 |OI |funding |处理 |
| --- |--- |--- |--- |--- |--- |--- |
| ZEC |95.8 |+10.72% |$490M |$286M |+<0.1% |可交易：高成交/高OI/有波动，等待技术位确认 |
| PUMP |94.8 |+7.64% |$56.0M |$71.9M |+<0.1% |可交易：高成交/高OI/有波动，等待技术位确认 |
| STRK |94.4 |+15.90% |$21.7M |$20.4M |+<0.1% |可交易：高成交/高OI/有波动，等待技术位确认 |
| XRP |92.9 |+3.15% |$55.7M |$73.4M |+<0.1% |可交易：高成交/高OI/有波动，等待技术位确认 |
| XMR |92.2 |+4.45% |$20.9M |$44.8M |+<0.1% |可交易：高成交/高OI/有波动，等待技术位确认 |
| LIT |91.9 |+4.22% |$15.8M |$66.7M |+<0.1% |可交易：高成交/高OI/有波动，等待技术位确认 |
| INIT |90.5 |+19.87% |$7.69M |$1.97M |-0.500% |不碰：流动性/OI 偏低 |
| ENA |90.4 |+3.49% |$16.6M |$46.1M |+<0.1% |可交易：高成交/高OI/有波动，等待技术位确认 |

热门币结论：只把前排当候选，不直接追。优先选择“高成交 + 高OI + funding不过热 + 有新闻叙事”的币；被脚本标成“不碰”的币，即使涨幅大也先排除。

热门币相关新闻：
- Decrypt: Morning Minute: Claude Calls Zcash 'Most Sophisticated Cryptography Ever' (Wed, 23 Dec 2026 13:16:26 +0000)
- Decrypt: Zcash, Bitcoin Surge As Anthropic Highlights Post-Quantum Cryptography Efforts (Wed, 23 Dec 2026 10:43:50 +0000)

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
