# 分支與工作樹整理（2026-12-01，177 與 104）

使用者要求：各專案 main 要保留並合併該有的功能，未提交的內容與分支要檢查有沒有跟要求的功能衝突，處理完或清掉，並留下紀錄。

## 判斷與處理

- `PROGRESS.md`（177 的 `/mnt/ZFS14T/projects/LaTeX_render`、104 的 `D:\Claude\LaTeX_render` 與 `D:\vibe\LaTeX_render`，三份同一個檔）→ **不進 git**：2026-04 的舊進度報告，還寫 v1.9.0、`D:\` 路徑，main 已是 v1.11.0。三處都加進 `.git/info/exclude`（只在本機，檔案留著）。
- `local/177-all-urls`（177）→ **保留，不合併**：本機 Edge 開發安裝沿用 `<all_urls>`，main 是 Chrome Web Store 收窄版；已推上遠端當備份，基底就是目前的 main。
- 104 盤點時推的 `wip/104-20261201/LaTeX_render`（9cdf60c）只有上面那份 PROGRESS.md → **刪**。
- 104 的 `backup/104-*-20261130` 本機分支：commit 寫明「僅本機，不可推」，沒有推、沒有動。

## 刪掉的分支

| 分支 | SHA | 說明 |
|---|---|---|
| `wip/104-20261201/LaTeX_render`（遠端） | `9cdf60c` | 只有 PROGRESS.md |
