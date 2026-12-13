# Y700 LINE 26.11.0 — 加上「逛逛」隱藏（2026-12-13）

## 變更
- Andrew patches 1.6.0 → **1.8.0**（`757669144255bb802e19dd2c879d898bd2333a92`）。1.8.0 是最後一版仍以 LINE 26.11.0 為目標、且已含 `Hide Shopping tab` 的版本（2.0.0 起目標改為 26.14.0）。
- included-patches 加入 `Hide Shopping tab`：在主分頁清單建構函式中略過 `COMMERCE` 與 `COMMERCE_TW`（台灣「逛逛」）的 `sget-object`＋`ArrayList.add`。
- 其餘 patch 不變：Hide ad views、Remove banner ads、Hide Home modules、Disable VOOM、Hide VOOM tab、Unlock Secondary native dark mode。
- stock 26.11.0 已無法從 archive／apkmirror／uptodown 下載；改由 patched-apps Release 8 取出 stock splits（zip 與四個 split 皆 SHA-256 釘選，與 2026-11-20 Y700 復原時安裝的 stock 相同）。

## 結果
| 狀態 | 內容 |
|---|---|
| SOURCE VERIFIED | 1.8.0 `HideShoppingTabPatch` 同時比對 `COMMERCE`／`COMMERCE_TW`；`COMPATIBILITY_LINE` = 26.11.0 |
| CI VERIFIED | run 49062560146：7 個 patch 全部 `Applied`（含 Hide Shopping tab） |
| 產物 | `line-meowgod-andrew-module-v26.11.0-arm64-v8a.zip` SHA-256 `9bd3c5e289701a4e909b4fc422354ed774d78a92bc42f96c96e4679a35df6d55`；module id `line-andrew-arm64`；patched base.apk `2375aea7a2c86931912d399200ccb58e5cca84c65e2155e06368dbe7dffb991a` |
| 安裝路徑 | `customize.sh`：已安裝版本 = 26.11.0 = `PKG_VER` → `INS=false`，不會重裝或解除安裝 stock |
| DEVICE VERIFIED（owner 回報，2026-12-13 11:48） | 刷入後逛逛分頁已消失；consumer namespace hash 與深色模式回歸尚未另行記錄 |

## 實機驗收
1. 逛逛分頁消失；主頁、聊天、通話仍在。
2. 原生深色模式仍可用。
3. LINE process 看到的 base.apk hash = 上方 patched base.apk（依 DEVELOPMENT_CONTRACT，以 consumer namespace 為準）。

CI log 中 `Patching revanced-integrations failed` 為 prebuilts 步驟訊息，不影響 patch 套用（7/7 Applied）。
