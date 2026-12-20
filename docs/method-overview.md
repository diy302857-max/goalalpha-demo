# Method Overview / 方法概览

A high-level description of the research approach behind GoalAlpha.
Production parameters, factor weights, and data pipelines are not disclosed
here and are not part of this repository.

本文为 GoalAlpha 研究方法的高层说明。生产参数、因子权重与数据管线
不在此公开，也不在本仓库内。

## 1. Market baseline / 市场基线

Bookmaker and exchange prices are de-vigged (the bookmaker margin is removed)
to recover the market's implied probabilities. The market is treated as a
strong prior, not as an opponent to dismiss.

博彩与交易所价格先去水（剔除庄家抽水），还原市场隐含概率。市场被视为
强先验，而不是可以轻视的对手。

## 2. Goal model / 进球模型

A Poisson goal model converts expected goals for each team into a full
score-line distribution. Every market — 1X2, handicap, half-time/full-time,
correct score, total goals — is derived from that one distribution, so the
markets stay mutually consistent instead of contradicting each other.

泊松进球模型把两队预期进球转化为完整的比分分布。胜平负、让球、半全场、
比分、总进球全部由同一分布导出，各玩法彼此一致，不互相打架。

## 3. Shrinkage before value judgement / 先收缩，再判价值

Model probabilities are shrunk toward the market before any value judgement,
and expected value is shrunk again with a penalty for long odds. An option
only enters the value-research zone when its shrunk expected value clears a
conservative threshold; otherwise the report says so plainly and the
suggested stake is zero. Each option also shows the price at which it would
enter the zone (its value line), so the judgement can be checked, not just
trusted.

模型概率先向市场收缩，期望值再收缩并对冷门赔率加惩罚。只有收缩后期望值
越过保守门槛，选项才进入价值研究区间；否则报告明说无价值，建议仓位为
零。每项同时标出进入区间的价格（价值线），判断可核对，而非只能相信。

## 4. Position discipline / 仓位纪律

Research positions are sized under hard caps: a per-match cap, a per-day
cap, and per-market caps, entered in batches and stopped if the price falls
back below the value line. No value means no position — sitting out is a
valid, recorded decision.

研究仓位受硬上限约束：单场上限、全天上限、玩法上限，分批进入，价格跌回
价值线下即停。无价值就不建仓，空仓是有效且被记录的决定。

## 5. Ledger and closing-line value / 账本与收盘线价值

Every position is locked into a ledger before kickoff with its probability,
price, and stake, then settled against the real result. Closing-line value
(locked price divided by closing price, minus one) is tracked separately
from win/loss, because beating the closing price over a large sample is the
honest test of whether the model knows anything the market does not.

每笔仓位开赛前锁定概率、价格与金额进账本，赛后按真实赛果结算。收盘线
价值（锁定赔率除以收盘赔率减一）与胜负分开记录，因为大样本下能否跑赢
收盘价，才是模型是否知道市场不知道之事的诚实检验。

## 6. Prediction-market cross-check / 预测市场对照

Model probabilities are compared with prediction-market prices over time.
Divergences beyond a set band are flagged with a reason (thin volume, wide
spread, stale snapshot, or genuine disagreement), never silently averaged
away.

模型概率与预测市场价格做时间对照。超过设定区间的分歧会被标出并写明原因
（量薄、价差宽、快照过期或真实分歧），不会被悄悄平均掉。

## 7. What is not claimed / 不宣称什么

- No guaranteed outcomes, no promised returns. 不保证结果，不承诺收益。
- Metrics with insufficient sample (VaR, Sharpe, PBO) are reported as
  not computed, never invented. 样本不足的指标（VaR、Sharpe、PBO）
  明说未计算，绝不编造。
- The demo in this repository uses synthetic data only.
  本仓库演示只用合成数据。
