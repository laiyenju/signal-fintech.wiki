# SIGNAL 選稿日誌（Newsroom）

自動金融科技摘要的**編輯稽核台**：每 3 小時一輪，含 published / no_change / fail_safe。

- 站點：[laiyenju.github.io/signal-fintech](https://laiyenju.github.io/signal-fintech/)
- 主 repo：[laiyenju/signal-fintech](https://github.com/laiyenju/signal-fintech)
- 規則與排程見 repo 的 `README.md`、`排程任務指令.md`

## 最近日誌

- [2026-07-19](2026-07-19)
- [2026-07-18](2026-07-18)

## 怎麼讀一頁日誌

1. **本日一覽** — 當日輪次與 outcome 計數、最新頭條  
2. **每輪** — UTC + 台北時間、outcome  
3. **頭條旁漏斗** — `候選 N → 合格 M`（區分沒料 vs 沒過門檻）  
4. **資料源** — 靜默源（數量 + 最多 3 名）、最活躍、**本輪有貢獻**  
5. **編輯決策** — class / impact / volume / score / source + reason  

同名的 `.json` 是機器可讀完整紀錄（結構與 MD 同源）；人讀以 `.md` 為主。

## Outcome 圖例

| outcome | 意義 |
|---------|------|
| `published` | 本輪有更新並寫入 `data.json` |
| `no_change` | 審過但內容不變更 |
| `fail_safe` | 把關多次未過，保留原 `data.json` |

## 常見維運訊號

- **多源長期靜默**（Finextra、PYMNTS、CoinDesk、NYT、HN 等）→ 多半是執行環境 egress / proxy 403，不是「今天沒新聞」。  
- **`contributed` 長期為 0 但 window 很高** → 該源可考慮汰換。  
- **同一事件反复 dropped** → 查 score 拆解與是否單源。
