# 一個人有多少錢才會感到幸福？

## 關於我（About Me）
<<<<<<< HEAD:README (1).md
<<<<<<< HEAD:README (1).md
我是海大生科4A 黃昱翔
=======
海洋大學生科系4A黃昱翔
>>>>>>> 8d7c06cd00f4ab74cf3a8b4a4222244b7cf94da5:README.md
=======
海洋大學生科系4A黃昱翔
>>>>>>> 8d7c06cd00f4ab74cf3a8b4a4222244b7cf94da5:README.md
學號0123B008

## 研究問題（My Question）
各國人均 GDP 越高，人民的幸福程度是否越高？

## 資料來源（My Dataset）
本研究選取國際貨幣基金組織（IMF）於 2024 年 3 月發布的文章中 10 個國家的資料，涵蓋 2020–2022 年。人均 GDP 經購買力評價（PPP）調整，以 2017 年表示。幸福指數的範圍為 0 至 10 分。

- [IMF：Looking Beyond GDP](https://www.imf.org/-/media/files/publications/fandd/article/2024/03/picture-this0324.pdf)
- 原始資料來源：IMF 世界經濟展望（2023 年 10 月）及 2023 年世界幸福報告。
- [Our World in Data：幸福與生活滿意度](https://ourworldindata.org/happiness-and-life-satisfaction)（背景參考資料）
- [CSV 資料集](data/happiness_gdp.csv)

## Python 工具（Python Tools）
使用 pandas 讀取資料及計算相關係數，並使用 matplotlib 繪製圖表。

## 研究結果（Results）
### 圖一：人均 GDP 與幸福指數的關係
![散佈圖](images/gdp_vs_happiness.png)

相關係數為 0.32，表示在此小型樣本中，人均 GDP 與幸福指數呈正相關。然而，新加坡的人均 GDP 高於芬蘭，幸福指數卻低於芬蘭。

### 圖二：各國幸福指數比較
![長條圖](images/happiness_by_country.png)

在本研究樣本中，芬蘭的幸福指數最高（7.80），黎巴嫩最低（2.39），哥斯大黎加也具有相對較高的幸福指數（6.61）。

## 程式碼解釋（Code I Can Explain）
```python
df = pd.read_csv(path)
```
讀取 CSV 檔案，並將資料儲存為表格。

```python
df['GDP_per_capita'].corr(df['Happiness'])
```
計算人均 GDP 與幸福指數之間的相關係數。

```python
plt.scatter(df['GDP_per_capita'], df['Happiness'])
```
繪製散佈圖，呈現兩個變數之間的關係。

## 生成式 AI 的使用（How I Used GenAI）
我使用 ChatGPT 協助整理專題內容及撰寫簡單的 Python 程式碼，並了解到相關性不代表因果關係。

## 學習心得（What I Learned）
研究結果顯示，金錢與幸福感具有一定的關聯，但金錢並非唯一因素。本次研究僅選取少數國家，因此無法代表全球所有國家。此外，人均 GDP 不等於個人所得，因此無法直接推算一個人需要多少錢才會感到幸福。

## Python Notebook
[開啟 Python Notebook](notebook/happiness_analysis.ipynb)

## 專題示範影片（Project Demo Video）
<<<<<<< HEAD:README (1).md
[點擊觀看專題示範影片](video/project_demo.mp4)

