# 每日加密交易决策

生成时间：2026/12/02 19:49:35 北京时间
覆盖资产：BTC / ETH / SOL / 热门永续候选

## 1. 总判断

- 市场状态：偏空
- 今日主策略：主策略是反弹做空弱势币，避免在刚强平后追空。
- 风险偏好：risk-off。跨资产环境压制风险资产，crypto 反弹更容易被视为减仓/反弹做空窗口。
- 情绪代理：Fear & Greed 12 / Extreme Fear；ETH gas 0.0872 gwei，链上交易很便宜，gas 本身不是风险源。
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
- Cointelegraph: Bitcoin spot trading volume surged up to 46% in November: CryptoQuant data (Wed, 02 Dec 2026 11:05:55 +0000)
- Cointelegraph: Fireblocks claims 95% cut in quantum-safe Bitcoin computing costs (Wed, 02 Dec 2026 09:51:47 +0000)
- Cointelegraph: Bitcoin ETF outflow streak nears record as holders face 25% losses (Wed, 02 Dec 2026 08:32:09 +0000)
- Cointelegraph: Here’s what happened in crypto today (Wed, 02 Dec 2026 06:00:00 +0000)
- Cointelegraph: Bitcoin stalls at $61.4K as Iran strike fears push oil to 2-week high (Tue, 01 Dec 2026 17:09:16 +0000)

交易含义：新闻如果只带来短线拉升，但 OI 上升、long ratio 偏高且价格不再创新高，容易变成反弹末端；如果新闻后价格守住 VWAP 并且回踩缩量，则更像可交易的修复。

## 4. BTC

- 实时价格：59,990，24h 相对 prevDay：-2.17%
- 成交/持仓：24h notional volume $3.83B，base volume 63.3K BTC，Hyperliquid OI 35.0K BTC；Coinalyze OI 24h 缺失/未验证。
- 7d/30d背景：短线反弹，但仍低于30d成本区；7d -0.73%，区间 57,839-62,207，位置 49.3%，VWAP 59,833；30d -21.89%，区间 55,170-81,177，位置 18.5%，VWAP 65,088
- 1h结构：阳线 O:59,628 H:60,012 L:59,621 C:59,992，VWAP下方，VWAP 60,480
- 4h结构：阴线 O:60,164 H:60,743 L:59,563 C:59,992，VWAP上方，VWAP 59,911
- 1d结构：阳线 O:59,670 H:60,743 L:59,510 C:59,992，VWAP下方，VWAP 67,344
- funding/premium：funding +<0.1%，premium -<0.1%
- Coinalyze long/short：缺失/未验证
- 估算多/空持仓：总 OI $2.10B；估多仓 $0；估空仓 $0。估算：Hyperliquid OI × 标记价 × Coinalyze 多空占比；不等同真实仓位分布或强平热力图。
- 估算强平价带：10x 多/空 53,991 / 65,989；25x 多/空 57,590 / 62,390；50x 多/空 58,790 / 61,190。未计维护保证金、真实入场分布和逐仓/全仓差异。
- 近6小时强平流：long liq 0.0000，short liq 0.0000。这是已发生强平流，不是热力图。
- 盘口深度/spread：bid 59,992 / ask 59,993，spread 1.0000 (0.0017%)，top20 bid 50.31 / ask 98.57，卖盘更厚，反弹上方抛压更明显
- 支撑：59,780-59,929
- 压力：60,743-61,403
- 判断：震荡。24h 价格偏弱；价格低于1h VWAP；价格站在4h VWAP上方；价格仍低于30d日线VWAP，中期反弹尚未确认反转
- 策略：区间交易或等待突破/跌破确认
- 触发条件：突破 60,743-61,403 或跌破 59,780-59,929 后等反抽/回踩确认。
- 失效条件：区间上下沿被放量突破。

## 5. ETH

- 实时价格：1,679，24h 相对 prevDay：-1.89%
- 成交/持仓：24h notional volume $817M，base volume 485K ETH，Hyperliquid OI 650K ETH；Coinalyze OI 24h 缺失/未验证。
- 7d/30d背景：短线反弹，但仍低于30d成本区；7d -0.75%，区间 1,603-1,762，位置 47.7%，VWAP 1,665；30d -25.46%，区间 1,537-2,450，位置 15.6%，VWAP 1,865
- 1h结构：阳线 O:1,665 H:1,680 L:1,664 C:1,679，VWAP下方，VWAP 1,688
- 4h结构：阳线 O:1,676 H:1,698 L:1,663 C:1,679，VWAP上方，VWAP 1,675
- 1d结构：阳线 O:1,663 H:1,698 L:1,653 C:1,679，VWAP下方，VWAP 1,958
- funding/premium：funding +<0.1%，premium -<0.1%
- Coinalyze long/short：缺失/未验证
- 估算多/空持仓：总 OI $1.09B；估多仓 $0；估空仓 $0。估算：Hyperliquid OI × 标记价 × Coinalyze 多空占比；不等同真实仓位分布或强平热力图。
- 估算强平价带：10x 多/空 1,511 / 1,847；25x 多/空 1,612 / 1,746；50x 多/空 1,646 / 1,713。未计维护保证金、真实入场分布和逐仓/全仓差异。
- 近6小时强平流：long liq 0.0000，short liq 0.0000。这是已发生强平流，不是热力图。
- 盘口深度/spread：bid 1,679 / ask 1,679，spread 0.1000 (0.0060%)，top20 bid 6.40K / ask 6.68K，买卖盘接近平衡
- 支撑：1,666-1,677
- 压力：1,698-1,726
- 判断：震荡。价格低于1h VWAP；价格站在4h VWAP上方；价格仍低于30d日线VWAP，中期反弹尚未确认反转
- 策略：区间交易或等待突破/跌破确认
- 触发条件：突破 1,698-1,726 或跌破 1,666-1,677 后等反抽/回踩确认。
- 失效条件：区间上下沿被放量突破。

## 6. SOL

- 实时价格：72.48，24h 相对 prevDay：-1.74%
- 成交/持仓：24h notional volume $109M，base volume 1.49M SOL，Hyperliquid OI 3.89M SOL；Coinalyze OI 24h 缺失/未验证。
- 7d/30d背景：短线反弹，但仍低于30d成本区；7d +2.88%，区间 69.09-74.23，位置 66.0%，VWAP 71.68；30d -21.18%，区间 64.88-98.16，位置 22.8%，VWAP 76.82
- 1h结构：阳线 O:72.25 H:72.48 L:72.18 C:72.48，VWAP下方，VWAP 73.05
- 4h结构：阴线 O:72.77 H:73.71 L:72.18 C:72.48，VWAP上方，VWAP 70.95
- 1d结构：阳线 O:72.44 H:73.71 L:71.90 C:72.48，VWAP下方，VWAP 80.76
- funding/premium：funding +<0.1%，premium -<0.1%
- Coinalyze long/short：缺失/未验证
- 估算多/空持仓：总 OI $282M；估多仓 $0；估空仓 $0。估算：Hyperliquid OI × 标记价 × Coinalyze 多空占比；不等同真实仓位分布或强平热力图。
- 估算强平价带：10x 多/空 65.23 / 79.73；25x 多/空 69.58 / 75.38；50x 多/空 71.03 / 73.93。未计维护保证金、真实入场分布和逐仓/全仓差异。
- 近6小时强平流：long liq 0.0000，short liq 0.0000。这是已发生强平流，不是热力图。
- 盘口深度/spread：bid 72.48 / ask 72.48，spread 0.0010 (0.0014%)，top20 bid 5.57K / ask 6.86K，买卖盘接近平衡
- 支撑：72.28-72.40
- 压力：73.85-74.23
- 判断：震荡。价格低于1h VWAP；价格站在4h VWAP上方；价格仍低于30d日线VWAP，中期反弹尚未确认反转
- 策略：区间交易或等待突破/跌破确认
- 触发条件：突破 73.85-74.23 或跌破 72.28-72.40 后等反抽/回踩确认。
- 失效条件：区间上下沿被放量突破。

## 7. 热门叙事币

| 币种 |热度分 |24h |成交额 |OI |funding |处理 |
| --- |--- |--- |--- |--- |--- |--- |
| HYPE |94.0 |-5.47% |$433M |$1.26B |-<0.1% |可交易：高成交/高OI/有波动，等待技术位确认 |
| NEAR |92.7 |-5.00% |$70.0M |$116M |+<0.1% |可交易：高成交/高OI/有波动，等待技术位确认 |
| ZEC |92.7 |-4.64% |$301M |$327M |+<0.1% |可交易：高成交/高OI/有波动，等待技术位确认 |
| kPEPE |92.5 |-5.34% |$9.85M |$16.0M |-<0.1% |可交易：高成交/高OI/有波动，等待技术位确认 |
| XTEN |91.9 |-17.89% |$8.74M |$5.15M |+<0.1% |可交易：高成交/高OI/有波动，等待技术位确认 |
| MON |91.0 |+4.21% |$10.9M |$24.1M |-<0.1% |可交易：高成交/高OI/有波动，等待技术位确认 |
| WLFI |90.5 |-3.59% |$24.5M |$7.10M |-<0.1% |只观察：衍生品拥挤或溢价异常 |
| SKY |89.3 |-8.32% |$2.98M |$4.30M |-<0.1% |不碰：流动性/OI 偏低 |

热门币结论：只把前排当候选，不直接追。优先选择“高成交 + 高OI + funding不过热 + 有新闻叙事”的币；被脚本标成“不碰”的币，即使涨幅大也先排除。

热门币相关新闻：
- Cointelegraph: Cypherpunk brings Zcash mining home with $8M data center deal (Tue, 01 Dec 2026 19:26:48 +0000)
- Decrypt: Anthropic’s Cryptography Breakthrough Turns Out to Be More Theory Than Real Life (Tue, 01 Dec 2026 17:00:54 +0000)
- Cointelegraph: Blockstream researcher expects quantum-safe Bitcoin proposal in 2027 (Tue, 01 Dec 2026 11:51:15 +0000)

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
