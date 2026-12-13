# 多臂老虎機實驗室 Bandit Lab

互動式 Multi-Armed Bandit 教學網站：親手設定各臂中獎率，比較四種探索／利用策略的累積後悔值（regret）。

## 功能

- 可編輯 2–10 支臂的 Bernoulli 中獎機率（滑桿＋數字輸入），含三組範例預設
- 四種策略：ε-greedy（可設定 ε 衰減 ε_t = ε/(1+k·t)）、UCB1（探索係數 c）、
  Thompson 抽樣（Beta–Bernoulli，先驗 α₀/β₀ 可調）、Softmax（溫度 τ）
- 種子化 RNG（mulberry32），相同種子可完整重現模擬
- 累積後悔值曲線（canvas）、各臂拉桿分布、總獎勵 vs 全知者期望獎勵、動畫重播
- 蒙地卡羅策略對決：四策略配對種子各跑多次，比較平均後悔值／獎勵／最佳臂比例

## 原理

- 每步依策略選臂，獎勵 ~ Bernoulli(p_arm)；後悔值採期望後悔（pseudo-regret）
  Σ(p* − p_所選臂)，曲線較平滑、便於比較。
- Thompson 抽樣以 Marsaglia–Tsang Gamma 抽樣實現 Beta 後驗抽樣。
- UCB1 先各拉一遍，之後選 mean + c·√(ln t / n) 最大者。

## 注意事項（簡化與假設）

- 機率固定不變、無上下文資訊、獎勵為二元；ε-greedy 與 Softmax 對未拉過的臂經驗平均以 0 計。
- 偽隨機產生器僅供教學重現，不適合密碼學用途。
- 本站僅供教育用途，不構成投資或博弈建議。

單一 `index.html`，CSS/JS 全內嵌，零外部依賴。
