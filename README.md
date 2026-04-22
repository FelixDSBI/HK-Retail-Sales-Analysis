# 香港超市零售銷售數據分析（Beginner-friendly Open Data Project）

## 問題背景
香港零售業是本地經濟重要支柱，受季節、節日、旅遊及經濟環境影響。超市是市民日常消費核心，本專案利用香港政府開放數據，分析不同產品類別的銷售表現，回答以下商業問題：
- 哪些產品類別最「賺錢」（銷售額最高）？
- 哪個月是銷售高峰？
- 整體趨勢及商業建議（地區差異因官方數據限制無法分析）。

## 數據來源
- **官方來源**：香港政府統計處 (Census and Statistics Department)
- **數據集**：Table 620-67011 : Value of Retail Sales in Supermarkets by Broad Product Category
- **下載連結**：https://www.censtatd.gov.hk/en/web_table.html?id=620-67011&full_series=1&download_csv=1 （選擇 English CSV）
- **更新頻率**：每月
- **數據格式**：每月銷售額（HK$ million），涵蓋多個產品類別（如食品、飲料、化妝品等）
- **時間範圍**：最新數據通常涵蓋 2019 年至今（以最新下載為準）

> 注意：這是全港整體數據，**沒有地區（district）分佈**。這是真實 Open Data 的常見限制，我們在 EDA 中會清楚標註。

## 數據清洗過程（使用 Pandas）
1. 載入 CSV 並處理多語言標頭 / 註腳
2. 轉換日期格式（Year-Month）
3. 將寬格式（wide）轉成長格式（long）方便分析
4. 移除 preliminary estimate 標記、處理缺失值
5. 計算 YoY 變化率、每月總銷售等衍生指標
6. 輸出 `cleaned_supermarkets_sales.csv`

詳細程式碼見 `scripts/data_cleaning_eda.py`。

## 關鍵洞見（執行程式後會自動產生圖表）
- **最賺錢產品類別**：通常以「食品及非酒精飲料」最高，其次是化妝品及個人護理品（視最新數據而定）。
- **銷售高峰月份**：農曆新年（1-2 月）及聖誕節前（11-12 月）明顯高峰。
- **趨勢**：2024-2025 年整體零售復蘇，特定類別（如化妝品）YoY 增長強勁。
- **圖表**（見 `figures/` 資料夾）：
  - 各產品類別總銷售額長條圖
  - 每月總銷售趨勢線圖
  - YoY 變化熱圖

## 商業建議
- 超市應在 1-2 月及 11-12 月增加高銷售類別（如食品、禮品）庫存與促銷。
- 化妝品及個人護理品是高增長類別，建議擴大貨架空間並與品牌合作。
- 由於無地區數據，建議商家自行結合 POS 系統數據做區域分析，或參考其他開放數據（如人口普查區數據）做進一步分層。

## 如何運行專案
1. `git clone` 本 repo
2. 下載官方 CSV 放入 `data/supermarkets_sales.csv`
3. `pip install -r requirements.txt`
4. `cd scripts && python data_cleaning_eda.py` （會產生 cleaned csv + figures）
5. 打開 Power BI → Get Data → Text/CSV → 匯入 `cleaned_supermarkets_sales.csv` 製作 dashboard（見 powerbi_dashboard_guide.md）

## 技術棧
- Python 3 + Pandas + Matplotlib/Seaborn（EDA）
- Power BI（互動 dashboard）
  
**Author**：Yat Yi Felix
