# Test Ledger — LINE Root Patches

| ID | Baseline | 唯一變數 | 結果 | 結論 | 狀態 |
|---|---|---|---|---|---|
| LINE-26.11-BUILD | LINE 26.11.0 / Andrew module config | module build/install | build、安裝可用 | build chain 成立 | FROZEN；版本/config 改變再測 |
| NS-WLUM | Magisk Alpha + Zygisk Next | child namespace mount behavior | classic mount 到 master/zygote 後，LINE specialization 看回 stock APK | blocker 是 consumer namespace，不是 patch payload 本身 | FROZEN diagnosis |
| NS-LINE-SHIM | 同環境 + LINE-only shim | consumer-view mount | MASTER / RVHC / LINE PROCESS 皆看到 `683853...` patched payload | LINE-only mount shim 已解 namespace blocker | FROZEN；Root/Zygisk 更新後再驗 |
| PAY-MERCHANT | Redirect LINE Pay enabled | merchant `pay/payment/<reserveId>` | 可拉起台灣 standalone LINE Pay | merchant checkout route 已通 | FROZEN |
| PAY-WALLET | 現行 LINE + standalone LINE Pay | Wallet → standalone 首頁 | 尚未完整封箱 | route 仍開放研究 | OPEN |
| PAY-TRANSFER | 聊天室好友轉帳 | standalone transfer flow | static evidence 指向 `epiTransferSendMoney` server-config link；未證實固定公開 scheme | 不猜 `upay://sendmoney` | OPEN / offline-first |
| XML-GUARD | `line_xml_guard_turbo_alpha` 歷史 | boot patch + inotifyd watcher | boot patch/SHA/watcher 有 runtime 證據 | 模組本身曾可運作 | HISTORICAL；Andrew 驗證期間 disabled |
| FUNCTION-MATRIX | 26.11.0 patched payload | 首頁/廣告/Home/VOOM/Pay/社群/行事曆/外鏈/收回/通知 | 部分已日用驗證，Pay Wallet/transfer 仍待補 | 每次 LINE 更新只重測受影響矩陣，不整套無目的重跑 | ACTIVE MATRIX |

Consumer namespace hash 是 mount 成功的必要證據；root/master hash 不能替代。


## Y700 recovery — 2026-11-20

| ID | Baseline | 唯一變數 | 結果 | 結論 | 狀態 |
|---|---|---|---|---|---|
| Y700-LINE-CODEPATH-LOSS-20261120 | Y700 ColorOS 16 / LINE 26.11.0 / PackageSetting+UID+data survive / physical `/data/app` path missing | preservation-only stock package reconstruction | Release 8 stock splits installed via replace-only PackageInstaller; commit Success; appId 10353, CE/DE inode and ≈153M data unchanged | package-code loss can be recovered without uninstall/data loss when PackageSetting/signing state survives | COMPLETE |
| Y700-LINE-ANDREW-REMOUNT-20261120 | recovered stock LINE / existing `line-andrew-arm64` module / payload `8e65e24b...` | module Action re-bind only | `Enabled successfully`; base view became payload hash; package identity/data unchanged | current Y700 Andrew payload can be restored after safe stock reconstruction | COMPLETE |

| Y700-LINE-POST-REBOOT-20261120 | recovered LINE 26.11.0 after preservation-first codePath reconstruction | controlled normal reboot + read-only audit | boot ID `1fc770fe-4cc7-40e3-89c9-c8f8fc485683`; appId 10353 and CE/DE inodes 53745/53742 preserved; user confirmed LINE normal | recovery survives clean reboot; baseline closed | COMPLETE |
| LINE-ANDREW-VERSION-MISMATCH-20261220 | 平板（截圖推定 Y700，裝置未另行確認）/ Root manager 模組頁 / Andrew 官方模組 v26.19.2 (patches 4.4.0) / LINE 被 Play 自動更新到 26.20.0 | 模組頁按「更新」→ Andrew 官方 v26.20.0 (patches 5.0.0, versionCode 109) | 更新前：模組顯示 `Needs reflash: Version mismatch (installed:26.20.0, module:26.19.2)`，逛逛分頁回來（LINE 跑原版）。更新後：使用者回報有效（逛逛再度消失） | 原因 = LINE 自動更新使 stock 版本與模組 payload 不一致；patches 5.0.0 的 `[Tab] Hide Shopping tab` 預設開啟且列 26.20.0 為支援版本（SOURCE VERIFIED）。LINE 自動更新需關閉，等對應模組出後再一起更新 | DEVICE VERIFIED（使用者回報「結案：有效」，2026-12-20；consumer namespace hash、深色模式、聊天回歸未另行記錄；裝置版本資訊除上述外 UNKNOWN） |
