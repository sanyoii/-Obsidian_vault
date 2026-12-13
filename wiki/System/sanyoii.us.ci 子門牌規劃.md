# sanyoii.us.ci 子門牌規劃

建立：2026-12-13
網域：sanyoii.us.ci（DNSHE 免費網域，到期 2027-12-13，續期窗口約 2027-06-16 起）

## 原則

- 主門牌只做個人入口，不放實驗內容。
- 一個專案一個子門牌，互不干擾，搬主機只改該子門牌的 DNS。
- 正式對外（履歷、求職）用主門牌；實驗與臨時專案用子門牌，失敗不影響主門牌信譽。
- 第一年不能換 NS，先用 DNSHE 的 DNS；2027-12-13 後可申請接 Cloudflare。

## 規劃表

| 門牌 | 用途 | 指向 | 狀態 |
|---|---|---|---|
| sanyoii.us.ci | 個人入口／portfolio | sanyoii.github.io | 設定中 |
| www.sanyoii.us.ci | 同主門牌 | sanyoii.github.io | 設定中 |
| hd.sanyoii.us.ci | hd-decode 人類圖報告 | 待定（報告站主機） | 規劃 |
| qa.sanyoii.us.ci | QA demo／RiskQADemoSite | GitHub Pages | 規劃 |
| blog.sanyoii.us.ci | 文章／比較文 | 待定 | 規劃 |
| go.sanyoii.us.ci | 短連結轉址 | 轉址服務或靜態頁 | 規劃 |
| lab.sanyoii.us.ci | 實驗工具／臨時專案 | 視專案而定 | 規劃 |

## 注意事項

- 90 天未使用（無 DNS 查詢）可能被標記閒置／回收：主門牌掛上 portfolio 後即有查詢紀錄。
- 免費網域不建議當正式信箱（信譽差、易進垃圾郵件），不設 MX。
- 續期：到期前 180 天開放免費續期，約 2027-06-16 起操作；寬限期 30 天、贖回期 30 天。
- 免費額度已用 1/5，還可再申請 4 個免費網域（例如幫家人或新專案留一個）。
