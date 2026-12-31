# math-for-ai

AI 數學學習計畫。目標：把 RAG、檢索、評估、fine-tuning 背後的數學補紮實，做到能用白話講清楚、能自己用 numpy 實作、能在技術討論中用數字說服人。

不用從零教程式，但數學要從直覺講起，不要跳步。

## 學習原則

1. **從實務往下挖**：每課都從一個工作上會遇到的問題開場（例如「為什麼向量資料庫用 dot product 和 cosine 結果一樣？」），再帶出需要的數學。
2. **順序固定**：直覺（圖） → 公式 → 程式。
3. **每課兩個產出**：
   - `viz.html`：互動視覺化，看懂。
   - `exercise.ipynb`：自己實作，學會。
4. **先求實用**：先求「實務上用得到的範圍」紮實，不求教科書完整。

## 資料夾結構

```
math-for-ai/
├── CLAUDE.md
├── STUDY_PLAN.md           # 24 週課程、驗收與階段專案
├── PROGRESS.md             # 實際學習進度、下一步與歷史紀錄
├── index.html              # 課程目錄，列出每課與完成狀態
└── lessons/
    └── NN-slug/
        ├── viz.html
        ├── exercise.ipynb
        └── notes.md        # 我自己的筆記與卡住的地方（由我寫，Claude 不要覆蓋）
```

新增一課時，同步更新 `index.html` 和本檔的「進度」。既有 lesson 編號不等於學習週次 W01–W24，保留舊路徑。新增教材時更新 PROGRESS.md 的教材狀態，不代表學習者完成該課。

## viz.html 規則

- **單一 HTML 檔**，不需建置，瀏覽器直接打開能跑。可從 cdnjs 載入函式庫，但能用原生 Canvas/SVG 就不要載。
- **一定要可互動**：拖曳向量、滑桿調參數、按鈕切換情境。看完還要能「玩」。
- **數字即時顯示完整計算式**，例如 `A·B = 3×1.5 + 1×3 = 7.50`，不要只給結果。
- **至少一段連到實務**，例如檢索排序、attention 權重、評估分數，用貼近實務的範例。
- **視覺風格沿用第一課**：
  - 冷調灰藍底，主色兩個向量色（藍 / 橘），語意色綠色表示「正確 / 最佳」。
  - 字型：標題 Noto Serif TC、內文 Noto Sans TC、數字 IBM Plex Mono（tabular-nums）。
  - 支援深淺色（`prefers-color-scheme` + CSS 變數），手機寬度可用。
- UI 文字用繁體中文；術語保留英文（embedding、softmax、attention），第一次出現可附中文。
- 結尾一個「帶走的三件事」區塊。

## exercise.ipynb 規則

- 只用 `numpy`（畫圖可加 `matplotlib`），不要用 PyTorch / sklearn 的現成函式代替我要練的東西。
- **給骨架，不給答案**：關鍵函式留 `# TODO`，附上提示與 `assert` 測試，讓我自己填。答案另外放在檔案最後一個摺起來的 cell，或我開口要才給。
- 最後一格用同樣的輸入跑一次，讓結果能跟 `viz.html` 上的數字對照。
- 每題標示難度：🟢 基本、🟡 需要想、🔴 挑戰。

## 互動方式

- 一律用繁體中文。
- 我問「為什麼」的時候，先簡短反問我目前的理解，再補我缺的那塊。
- 我寫錯或理解錯就直接指出，不用客氣。
- 解釋盡量用實務專案當例子（RAG 檢索、RAGAS 評估、fine-tuning）。

## 課程大綱

| # | 主題 | 從哪個實務問題切入 | 狀態 |
|---|------|------------------|------|
| 01 | 向量、內積、cosine similarity | 為什麼要正規化 embedding？ | ✅ viz 完成 |
| 02 | 矩陣乘法與線性變換 | embedding 經過一層 Linear 發生了什麼？ | ✅ viz 完成 |
| 03 | softmax 與 temperature | temperature 調高為什麼回答變亂？ | ⬜ |
| 04 | Scaled dot-product attention | Q、K、V 各是什麼？為什麼要除以 √d？ | ⬜ |
| 05 | 機率：條件機率與貝氏 | LLM 的 next-token 機率、reranker 分數怎麼解讀？ | ⬜ |
| 06 | 檢索評估指標 | Recall@k、MRR、nDCG 差在哪？該看哪個？ | ⬜ |
| 07 | 統計顯著與 bootstrap | 新版 RAG 分數高 2%，是真的變好還是雜訊？ | ⬜ |
| 08 | 梯度下降（反向傳播另待擴充） | fine-tuning 時 learning rate 為什麼這麼關鍵？ | ✅ viz / exercise 骨架完成 |
| 09 | 線性回歸與 MSE | 如何用 token 數預估延遲？ | ✅ viz / exercise 骨架完成 |
| 選修 | PCA 降維 | 怎麼把 embedding 畫成 2D 看分群？ | ⬜ |

節奏：依 [STUDY_PLAN.md](STUDY_PLAN.md) 的 W01–W24 學習順序，建議每週 12–15 小時，實際速度可依求職及工作調整。上述表格保留原有教材編號，不代表學習順序。

## 跨對話延續學習

- 每次開始或恢復學習前，先讀 STUDY_PLAN.md 和 PROGRESS.md 的「下次從這裡開始」。
- 暫停不需要重頭學或趕進度；先複習，再依記錄繼續。
- 每次學習結束更新 PROGRESS.md 的目前週次、日期、上次完成、卡住的問題與下一個具體任務。
- 只有學習者確認達成當週驗收標準才勾選學習完成。教材已存在不等於已掌握；保留使用者的 notes.md 與歷史紀錄。
- 基礎 exercise.ipynb 使用 NumPy；進階框架訓練可另新增 scikit-learn／PyTorch 實驗，避免以框架代替核心運算練習。

## 進度

- 2026-10-09：建立計畫；第 01 課 viz 完成，exercise 待做。

- 新增課程目錄、ML/DL 延伸學習路線（`ROADMAP.md`）及第 08、09 課互動教材與練習骨架；TODO 由學習者完成。

- 2026-12-31：建立 24 週正式學習計畫及可持續更新的續學紀錄，學習進度從 W01 開始（未確認完成）。
