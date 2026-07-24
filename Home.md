# SIGNAL 選稿日誌（Newsroom）

自動金融科技摘要的**編輯稽核台**：每 3 小時一輪，含 published / no_change / fail_safe。

- 站點：[laiyenju.github.io/signal-fintech](https://laiyenju.github.io/signal-fintech/)
- 主 repo：[laiyenju/signal-fintech](https://github.com/laiyenju/signal-fintech)
- 規則與排程見 repo 的 `README.md`、`排程任務指令.md`

## 最近日誌

- [2026-07-24](2026-07-24)
- [2026-07-19](2026-07-19)
- [2026-07-18](2026-07-18)

## 怎麼讀一頁日誌

可比欄位皆用 **表格**（GFM），方便橫比：

1. **本日一覽** — outcome 計數表 + 最新 TW/Global 頭條表  
2. **每輪標題** — UTC + 台北時間、outcome  
3. **頭條表** — Scope / 頭條 / tier / eventKey / 候選 / 合格  
4. **資料源表**（一張）— 類型（最活躍／靜默前3／其餘／有貢獻）+ 源 + 視窗／貢獻  
5. **編輯決策表** — 決策 / eventKey / class / impact / volume / score / source / **reason（末欄）**  
6. **編輯註記** — 折疊長文（不成表）

同名的 `.json` 是機器可讀完整紀錄；人讀以 `.md` 為主。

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
