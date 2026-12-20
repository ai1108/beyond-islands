# 不孤島 Beyond Islands

[正式網站](https://ai1108.github.io/beyond-islands/) · [English](#english)

## 中文

**高齡生活風險評估與分級照護決策平台**  
東吳大學資料科學系畢業專題第 20 組｜成果發表佳作

住得離公車站或商店較遠的長輩，是否也住在照護資源最吃緊的地方？我們以臺北市、新北市 **41 個行政區**為範圍，分別評估日常生活條件與照護資源壓力，並把研究結果做成互動式地圖與分級照護決策平台

### 我們發現什麼

- **兩種高分級只在兩區重疊**。截至 2026 年 6 月底，高齡生活風險屬高分級的 7 區中，只有坪林、雙溪同時屬於照護資源壓力高分級
- **烏來的例子說明了差異**。烏來生活風險得分 68.05，居雙北首位，其中交通與日常生活設施的距離合計貢獻 55.73 分，約占 81.9%。同一期的照護資源壓力得分 28.03，為低分級
- **兩項結果可以指向不同的優先議題**。以烏來為例，可先檢視交通與日常採買的可近性，再結合在地資料判斷需要哪種支持

### 研究怎麼做

我們整合 **2024 年底、2025 年底及 2026 年 6 月底**共 123 筆行政區觀測資料，用 GIS 衡量設施可近性。雙模型共有六個構面與八項指標。團隊以六份專家問卷及層級分析法（AHP）決定權重，再以共同的標準化基準與固定分級切點，讓各區與各期結果可以比較

### 怎麼使用網站

1. **選區比較**：在「雙北探索」選行政區、期別和模型，查看地圖、排名與各指標對分數的貢獻。[雙北探索](https://ai1108.github.io/beyond-islands/explore.html)
2. **找下一步**：在「分級研判」選擇身分，查看適合的優先查核方向及行動參考。三級架構涵蓋生活支持與社區關懷、專業照護與服務協作、公共治理與政策決策。[分級研判](https://ai1108.github.io/beyond-islands/assessment.html)
3. **查在地資源**：從 **8,331 筆**長照及醫療資源中查找機構，或瀏覽官方高齡政策與服務消息。[照護資源](https://ai1108.github.io/beyond-islands/resources.html) · [高齡風向](https://ai1108.github.io/beyond-islands/information.html)

模型結果供區域比較與資源規劃參考。個人的照護需求與申請資格請洽主管機關，機構是否有名額或提供特定服務請直接向機構確認。[研究方法、資料來源與限制](https://ai1108.github.io/beyond-islands/about.html#indicators)

**團隊**｜鍾嬡、吳沂霈、吳書儀、陳欣筠、蘇子惠  
**指導老師**｜何穗華助理教授  
**回饋信箱**｜[audrey.jongleee@gmail.com](mailto:audrey.jongleee@gmail.com)

如要在本機預覽，解壓此儲存庫的 `site.zip`，在含有 `index.html` 的資料夾執行 `python3 -m http.server 8000`，再開啟 [localhost:8000](http://localhost:8000/)

---

## English

**Beyond Islands**  
**An Assessment and Decision-Support Platform for Older Adults’ Living Conditions and Care Resources**  
Soochow University, Department of Data Science · Capstone Team 20 · Honorable Mention

Do places where older adults face greater barriers in daily life also experience greater pressure on care resources? We assessed **41 districts in Taipei and New Taipei** with two independent models and built an interactive platform to make the findings usable.

### What we found

- **Only two districts ranked high on both models.** In June 2026, seven districts were in the high tier for risks in older adults’ daily living conditions. Of those, only Pinglin and Shuangxi were also in the high tier for care resource pressure.
- **Wulai illustrates why the distinction matters.** Its daily living risk score was 68.05, the highest across the two cities. Distances to transport and everyday amenities contributed 55.73 points, or about 81.9% of the score. Its care resource pressure score was 28.03, in the low tier.
- **The results point to different priorities.** In Wulai, access to transport and everyday amenities is an issue to investigate first, with local evidence informing what support would help.

### How we studied it

We used **123 district-level observations** from December 2024, December 2025, and June 2026. GIS measured access to facilities. The two models covered six dimensions and eight indicators. We used six expert questionnaires and the Analytic Hierarchy Process (AHP) to estimate weights. Common normalization and fixed tier thresholds enabled comparisons across districts and periods.

### How to use the platform

1. **Explore districts.** Select a district, period, and model to see the map, rankings, and how individual indicators contribute to each score. [District Explorer](https://ai1108.github.io/beyond-islands/explore.html)
2. **Identify what to check next.** Choose a user role to see suggested checks and actions across three levels: daily living and community support, professional care and service coordination, and public policy and planning. [Care Decision Support](https://ai1108.github.io/beyond-islands/assessment.html)
3. **Find local services.** Browse **8,331 long-term care and medical resource records**, or read government updates on aging-related policies and services. Detailed listings and search are available in Chinese. [Care Resources](https://ai1108.github.io/beyond-islands/resources.html) · [Policy and Service Updates](https://ai1108.github.io/beyond-islands/information.html)

The results support district-level comparison and resource planning. For individual care needs or eligibility, consult the appropriate authority. Check availability and service details directly with providers. [Methods, Data Sources, and Limitations](https://ai1108.github.io/beyond-islands/about.html#indicators)

**Team** · 鍾嬡、吳沂霈、吳書儀、陳欣筠、蘇子惠  
**Faculty advisor** · Assistant Professor 何穗華  
**Feedback** · [audrey.jongleee@gmail.com](mailto:audrey.jongleee@gmail.com)

To preview locally, extract `site.zip`. In the folder containing `index.html`, run `python3 -m http.server 8000` and open [localhost:8000](http://localhost:8000/).
