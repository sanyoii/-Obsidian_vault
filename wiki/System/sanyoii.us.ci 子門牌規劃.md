# sanyoii.us.ci 子門牌規劃

建立：2026-12-13
最後驗證：2026-12-13 21:16（Asia/Taipei）
網域：sanyoii.us.ci（DNSHE 免費網域，2026-12-13 20:01 註冊，到期 2027-12-13 20:01，免費續期窗口約 2027-06-16 起，費用 $0、未綁卡）

## 原則

- 主門牌只做個人入口，不放實驗內容。
- 一個專案一個子門牌，互不干擾，搬主機只改該子門牌的 DNS。
- 正式對外（履歷、求職）用主門牌；實驗與臨時專案用子門牌，失敗不影響主門牌信譽。
- 第一年不能換 NS，先用 DNSHE 的 DNS；2027-12-13 後可申請接 Cloudflare。

## 規劃表

| 門牌 | 用途 | 指向 | 狀態 |
|---|---|---|---|
| sanyoii.us.ci | 個人入口／portfolio | GitHub Pages（sanyoii.github.io repo） | 已完成並驗證：https 回 200，http 301 轉 https，Enforce HTTPS 已開啟 |
| www.sanyoii.us.ci | 同主門牌 | GitHub 自動保留並轉址 | http 已驗證 301 轉 https://sanyoii.us.ci；https 憑證尚未核發（2026-12-13 21:16 驗證仍無回應），2026-12-14 上午自動再驗證 |
| hd.sanyoii.us.ci | hd-decode 人類圖報告 | 待定（報告站主機） | 規劃 |
| qa.sanyoii.us.ci | QA demo／RiskQADemoSite | GitHub Pages | 規劃 |
| blog.sanyoii.us.ci | 文章／比較文 | 待定 | 規劃 |
| go.sanyoii.us.ci | 短連結轉址 | 轉址服務或靜態頁 | 規劃 |
| lab.sanyoii.us.ci | 實驗工具／臨時專案 | 視專案而定 | 規劃 |

## DNS 實際設定（DNSHE）

- `CNAME @ → sanyoii.github.io`（TTL 600）
- `CNAME www → sanyoii.github.io`（TTL 600）
- 重點教訓：`us.ci` 是共用後綴，GitHub 把 sanyoii.us.ci 當子網域，子網域只能用 CNAME；用 A／AAAA 紀錄會報 `InvalidARecordError`（2026-12-13 實測）。之後新增子門牌指向 GitHub Pages，一律用 CNAME 指向對應的 `*.github.io`。
- 舊址 sanyoii.github.io 已驗證 301 轉到新門牌，舊連結不會斷。

## www-redirect repo

- 2026-12-13 建立的公開 repo `www-redirect`（index.html／CNAME／README.md，Pages 已開啟），原本要把 www 轉到主門牌。
- 後來確認：portfolio repo 設定主門牌後，GitHub 會自動保留 www 並轉址，custom domain 無法再綁到 www-redirect，所以這個 repo 其實用不到。
- 決定（2026-12-13）：先保留，等 www https 憑證核發並驗證轉址正常後，再決定是否刪除。

## 待處理

- 站內舊門牌殘留：首頁 og:url 與 og 圖、resume.html 的 case study 連結、公開履歷 PDF 內的連結仍寫 sanyoii.github.io。點了會 301 轉址、功能正常，但分享預覽與履歷上看起來不一致。repo 連結本身正確，不用改。尚未決定是否修改。

## 注意事項

- 90 天未使用（無 DNS 查詢）可能被標記閒置／回收：主門牌已掛上 portfolio，有查詢紀錄。
- 免費網域不建議當正式信箱（信譽差、易進垃圾郵件），不設 MX。
- 續期：到期前 180 天開放免費續期，約 2027-06-16 起操作；寬限期 30 天、贖回期 30 天。
- 主門牌掛上後，sanyoii.github.io 的所有網址都會轉到 sanyoii.us.ci：網域到期或被回收而 GitHub Pages 設定沒先移除時，舊網址（含已寄出的履歷上的連結）會一起失效。續期不能漏；不續就先到 Pages 設定移除自訂網域。
- 免費額度已用 1/5，還可再申請 4 個免費網域（例如幫家人或新專案留一個）。
- 帳號資訊不放在這份公開文件，記在本機的記憶檔。
