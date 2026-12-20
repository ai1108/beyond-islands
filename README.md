# 不孤島 Beyond Islands
## 高齡生活風險評估與分級照護決策平台

[開啟正式網站](https://ai1108.github.io/beyond-islands/)

不孤島是東吳大學資料科學系第二十組的畢業專題。我們整合人口、照護與地理資料，比較臺北市與新北市共 41 個行政區的高齡生活條件及照護資源壓力，協助民眾、第一線服務人員和公部門找出值得優先查核的地區與議題。本專題獲畢業專題佳作。

## 平台功能

| 頁面 | 內容 |
| --- | --- |
| [首頁](https://ai1108.github.io/beyond-islands/) | 了解專題目的，從探索角色進入四個功能 |
| [雙北探索](https://ai1108.github.io/beyond-islands/explore.html) | 切換模型、期別與行政區，查看地圖、排名及指標明細 |
| [分級研判](https://ai1108.github.io/beyond-islands/assessment.html) | 依地區、期別與角色查看研究結果、優先查核議題及下一步 |
| [照護資源](https://ai1108.github.io/beyond-islands/resources.html) | 搜尋及篩選長照與醫療機構，查看地址與機構資訊 |
| [高齡風向](https://ai1108.github.io/beyond-islands/information.html) | 查閱官方發布的照護、政策與高齡生活相關消息 |
| [關於我們](https://ai1108.github.io/beyond-islands/about.html) | 查看研究流程、指標定義、資料來源、研究限制與團隊 |

## 研究方法

研究期別為 **2024 年 12 月 31 日、2025 年 12 月 31 日及 2026 年 6 月 30 日**。團隊以行政區為分析單位，透過 GIS 處理設施可近性，並以層級分析法（AHP）整理專家判斷，建立兩個獨立模型。

- **高齡生活風險**涵蓋 65 歲以上人口比例、65 歲以上低收入人口比例、65 歲以上列冊需關懷獨居人口比例、最近交通設施距離及最近生活機能設施距離
- **照護資源壓力**涵蓋高齡人口中 85 歲以上人口比例、每千名高齡者照護機構數及最近固定照護據點距離

兩個模型各自呈現分數與分級，使用跨期固定切點，支援跨區和跨期比較。分級研判將結果轉成三層照護決策參考，分別為生活支持與社區關懷、專業照護與服務協作，以及公共治理與政策決策。各指標的定義、計算與限制請見[網站研究說明](https://ai1108.github.io/beyond-islands/about.html#indicators)。

## 資料與使用限制

行政區分數反映研究資料期別的相對情形，適合用於區域比較與初步規劃。個人照護、資格及服務申請仍以主管機關或相關機構的正式評估為準。名冊聯絡方式、服務範圍與可用情形請向機構確認。高齡風向提供政策資訊，兩個模型的計分依據為各自所列指標。

## 團隊

東吳大學資料科學系畢業專題第二十組

- 組員：鍾嬡、吳沂霈、吳書儀、陳欣筠、蘇子惠
- 指導老師：何穗華
- 回饋與問題：[audrey.jongleee@gmail.com](mailto:audrey.jongleee@gmail.com)

## 網站維護

本站使用 HTML、CSS、JavaScript 與靜態資料，透過 GitHub Actions 發布至 GitHub Pages。儲存庫根目錄的 `site.zip` 為網站部署包，`.github/workflows/` 保存部署流程，本 README 顯示於 GitHub 儲存庫首頁。

在本機預覽時，將 `site.zip` 解壓縮到一個資料夾，進入包含 `index.html` 的該資料夾，執行：

```bash
python3 -m http.server 8000
```

再開啟 [http://localhost:8000/](http://localhost:8000/)。目前網站版本可查閱[版本資訊](https://ai1108.github.io/beyond-islands/version.json)。
