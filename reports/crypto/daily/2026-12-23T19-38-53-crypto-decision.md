# 每日加密交易决策

生成时间：2026/12/24 03:38:53 北京时间
覆盖资产：BTC / ETH / SOL / 热门永续候选

## 1. 总判断

- 市场状态：偏多
- 今日主策略：主策略是回踩做多 BTC/ETH/SOL 中结构最强者，热门币只做确认后的短线机会。
- 风险偏好：unavailable。宏观 ETF 代理行情有效样本不足，不能判断 risk-on/risk-off；crypto 报告应降低宏观置信度。
- 情绪代理：Fear & Greed 10 / Extreme Fear；ETH gas 0.1673 gwei，链上交易很便宜，gas 本身不是风险源。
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
- Cointelegraph: Bitcoin trades near $47K as US inflation fuels rate hike expectations (Wed, 23 Dec 2026 17:40:18 +0000)
- Decrypt: Welcome to The Trenches: Decrypt and Phantom's New Meme Coin Situation Room (Wed, 23 Dec 2026 12:40:51 +0000)
- Cointelegraph: Ethereum devs back PQ Orbit for post-quantum consensus upgrade (Wed, 23 Dec 2026 12:30:44 +0000)
- Cointelegraph: How to survive a merry little crypto interrogation this Christmas (Wed, 23 Dec 2026 11:00:00 +0000)
- Decrypt: Zcash, Bitcoin Surge As Anthropic Highlights Post-Quantum Cryptography Efforts (Wed, 23 Dec 2026 10:43:50 +0000)

交易含义：新闻如果只带来短线拉升，但 OI 上升、long ratio 偏高且价格不再创新高，容易变成反弹末端；如果新闻后价格守住 VWAP 并且回踩缩量，则更像可交易的修复。

## 4. BTC

- 实时价格：47,142，24h 相对 prevDay：+4.10%
- 成交/持仓：24h notional volume $4.16B，base volume 88.0K BTC，Hyperliquid OI 49.4K BTC；Coinalyze OI 24h 缺失/未验证。
- 7d/30d背景：短线反弹，但仍低于30d成本区；7d +7.08%，区间 43,804-49,593，位置 57.7%，VWAP 46,271；30d -23.02%，区间 40,806-62,207，位置 29.6%，VWAP 49,527
- 1h结构：阳线 O:46,903 H:47,153 L:46,881 C:47,145，VWAP上方，VWAP 46,938
- 4h结构：阳线 O:46,672 H:47,153 L:46,638 C:47,145，VWAP上方，VWAP 45,617
- 1d结构：阴线 O:48,031 H:48,145 L:46,138 C:47,145，VWAP下方，VWAP 52,834
- funding/premium：funding +<0.1%，premium -<0.1%
- Coinalyze long/short：缺失/未验证
- 估算多/空持仓：总 OI $2.33B；估多仓 $0；估空仓 $0。估算：Hyperliquid OI × 标记价 × Coinalyze 多空占比；不等同真实仓位分布或强平热力图。
- 估算强平价带：10x 多/空 42,427 / 51,856；25x 多/空 45,256 / 49,027；50x 多/空 46,199 / 48,084。未计维护保证金、真实入场分布和逐仓/全仓差异。
- 近6小时强平流：long liq 0.0000，short liq 0.0000。这是已发生强平流，不是热力图。
- 盘口深度/spread：bid 47,144 / ask 47,145，spread 1.0000 (0.0021%)，top20 bid 170.87 / ask 98.23，买盘更厚，短线回踩承接较好
- 支撑：47,027-47,133
- 压力：47,488-49,593
- 判断：偏多。24h 价格走强；价格站在1h VWAP上方；价格站在4h VWAP上方；价格仍低于30d日线VWAP，中期反弹尚未确认反转
- 策略：回踩支撑后做多，不追高
- 触发条件：回踩 47,027-47,133 不破，1h 重新站回 VWAP 后试多。
- 失效条件：跌破 47,027-47,133 且 OI 上升、价格不收回。

## 5. ETH

- 实时价格：1,517，24h 相对 prevDay：+2.65%
- 成交/持仓：24h notional volume $1.12B，base volume 730K ETH，Hyperliquid OI 657K ETH；Coinalyze OI 24h 缺失/未验证。
- 7d/30d背景：短中期共振修复；7d +11.54%，区间 1,355-1,589，位置 69.1%，VWAP 1,508；30d -11.28%，区间 1,243-1,762，位置 52.7%，VWAP 1,503
- 1h结构：阳线 O:1,511 H:1,519 L:1,511 C:1,517，VWAP下方，VWAP 1,519
- 4h结构：阳线 O:1,500 H:1,519 L:1,497 C:1,517，VWAP上方，VWAP 1,479
- 1d结构：阴线 O:1,546 H:1,549 L:1,482 C:1,517，VWAP下方，VWAP 1,572
- funding/premium：funding +<0.1%，premium -<0.1%
- Coinalyze long/short：缺失/未验证
- 估算多/空持仓：总 OI $997M；估多仓 $0；估空仓 $0。估算：Hyperliquid OI × 标记价 × Coinalyze 多空占比；不等同真实仓位分布或强平热力图。
- 估算强平价带：10x 多/空 1,365 / 1,669；25x 多/空 1,456 / 1,578；50x 多/空 1,487 / 1,547。未计维护保证金、真实入场分布和逐仓/全仓差异。
- 近6小时强平流：long liq 0.0000，short liq 0.0000。这是已发生强平流，不是热力图。
- 盘口深度/spread：bid 1,517 / ask 1,517，spread 0.1000 (0.0066%)，top20 bid 6.35K / ask 6.40K，买卖盘接近平衡
- 支撑：1,513-1,514
- 压力：1,530-1,585
- 判断：震荡。24h 价格走强；价格低于1h VWAP；价格站在4h VWAP上方；价格站上30d日线VWAP，中期修复质量更好
- 策略：区间交易或等待突破/跌破确认
- 触发条件：突破 1,530-1,585 或跌破 1,513-1,514 后等反抽/回踩确认。
- 失效条件：区间上下沿被放量突破。

## 6. SOL

- 实时价格：59.36，24h 相对 prevDay：+3.18%
- 成交/持仓：24h notional volume $222M，base volume 3.73M SOL，Hyperliquid OI 4.71M SOL；Coinalyze OI 24h 缺失/未验证。
- 7d/30d背景：短线反弹，但仍低于30d成本区；7d +9.54%，区间 54.00-62.47，位置 63.3%，VWAP 58.54；30d -17.54%，区间 51.97-74.23，位置 33.2%，VWAP 61.94
- 1h结构：阴线 O:59.56 H:59.71 L:59.24 C:59.36，VWAP上方，VWAP 59.30
- 4h结构：阳线 O:58.47 H:59.86 L:58.44 C:59.36，VWAP上方，VWAP 57.65
- 1d结构：阴线 O:60.40 H:60.50 L:57.90 C:59.36，VWAP下方，VWAP 65.15
- funding/premium：funding +<0.1%，premium -<0.1%
- Coinalyze long/short：缺失/未验证
- 估算多/空持仓：总 OI $279M；估多仓 $0；估空仓 $0。估算：Hyperliquid OI × 标记价 × Coinalyze 多空占比；不等同真实仓位分布或强平热力图。
- 估算强平价带：10x 多/空 53.42 / 65.29；25x 多/空 56.98 / 61.73；50x 多/空 58.17 / 60.55。未计维护保证金、真实入场分布和逐仓/全仓差异。
- 近6小时强平流：long liq 0.0000，short liq 0.0000。这是已发生强平流，不是热力图。
- 盘口深度/spread：bid 59.36 / ask 59.36，spread 0.0010 (0.0017%)，top20 bid 4.33K / ask 3.73K，买卖盘接近平衡
- 支撑：58.98-59.24
- 压力：59.86-62.47
- 判断：偏多。24h 价格走强；价格站在1h VWAP上方；价格站在4h VWAP上方；价格仍低于30d日线VWAP，中期反弹尚未确认反转
- 策略：回踩支撑后做多，不追高
- 触发条件：回踩 58.98-59.24 不破，1h 重新站回 VWAP 后试多。
- 失效条件：跌破 58.98-59.24 且 OI 上升、价格不收回。

## 7. 热门叙事币

| 币种 |热度分 |24h |成交额 |OI |funding |处理 |
| --- |--- |--- |--- |--- |--- |--- |
| ZEC |96.1 |+19.47% |$1.50B |$288M |+<0.1% |可交易：高成交/高OI/有波动，等待技术位确认 |
| ENA |95.4 |+11.83% |$31.1M |$49.2M |+<0.1% |可交易：高成交/高OI/有波动，等待技术位确认 |
| PUMP |95.1 |+8.24% |$40.8M |$53.0M |+<0.1% |可交易：高成交/高OI/有波动，等待技术位确认 |
| STRK |95.0 |+14.21% |$40.1M |$19.5M |+<0.1% |可交易：高成交/高OI/有波动，等待技术位确认 |
| WLD |94.7 |+8.44% |$17.1M |$27.1M |-<0.1% |可交易：高成交/高OI/有波动，等待技术位确认 |
| HYPE |94.1 |+6.33% |$484M |$1.30B |+<0.1% |可交易：高成交/高OI/有波动，等待技术位确认 |
| NEAR |93.6 |+6.42% |$54.8M |$63.5M |+<0.1% |可交易：高成交/高OI/有波动，等待技术位确认 |
| LIT |92.4 |+6.60% |$23.8M |$62.8M |+<0.1% |可交易：高成交/高OI/有波动，等待技术位确认 |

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
