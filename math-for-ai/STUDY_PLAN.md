# Math for AI｜24 週學習計畫

建立日期：2026-12-31

## 目的

從基礎數學、矩陣、機器學習一路到深度學習和 Transformer，逐步補齊 AI 工程師的模型原理與訓練實作能力。以 RAG、檢索、評估、fine-tuning 為實務出發點，做到能用白話解釋、手寫核心運算、以數字驗證。這是唯一的正式課程規劃與教學規範；實際進度由 PROGRESS.md 獨立維護。

以 24 個「學習週」為順序，預計 2027 年 1～6 月進行。週次代表學習單元，不是硬性截止日；如果因求職、上班、生活而暫停，直接從 [PROGRESS.md](PROGRESS.md) 記載的下一步接續，不需要重新開始或趕進度。

每週建議 12～15 小時（參考分配：觀念與推導 4 小時、視覺化實驗 3 小時、程式實作 4 小時、複習與測驗 2 小時，共 13 小時）。忙碌時可只做 1～2 小時的小單元，維持連續性；求職與學習可並行。

## 01–04｜線性代數

**目標：** 理解 AI 的資料表示、相似度、矩陣運算與神經網路 Linear Layer。

| 週次 | 主題 | 視覺化／實作 | 驗收 |
|---|---|---|---|
| W01 | 純量、向量、向量運算、內積、Norm、Cosine Similarity | 向量拖曳、Embedding 檢索 | 手算內積與 cosine，使用 NumPy 比較相似度排序 |
| W02 | 矩陣、轉置、矩陣乘法、Tensor 形狀 | 矩陣乘法與 Linear Layer | 正確判斷 shape、手算小矩陣乘法 |
| W03 | 線性變換、線性獨立、基底、Rank | 旋轉、縮放、剪切 | 解釋矩陣如何改變空間，辨別線性相依 |
| W04 | 特徵值、特徵向量、SVD 入門 | 特徵方向、降維 | 說明特徵向量與 SVD 的直覺及用途 |

現成教材：[什麼是向量（入門）](lessons/01-vectors/what-is-a-vector.html)、[什麼是內積（入門）](lessons/01-vectors/dot-product.html)、[內積與 cosine](lessons/01-vectors/viz.html)、[為什麼要寫成矩陣（入門）](lessons/02-matrix/why-matrix.html)、[矩陣與空間變換](lessons/02-matrix/viz.html)（教材已存在，但不代表學習者已完成）。

## 05–08｜微積分與機率統計

**目標：** 理解模型為何能更新參數、機率如何表示不確定性。

| 週次 | 主題 | 視覺化／實作 | 驗收 |
|---|---|---|---|
| W05 | 函數、極限直覺、微分、Chain Rule | 切線斜率、複合函數 | 手算簡單導數、用有限差分驗證 |
| W06 | 偏微分、梯度、Gradient Descent | 2D/3D loss surface、學習率調整 | 從零實作梯度下降，辨識收斂、震盪、發散 |
| W07 | 機率、條件機率、貝氏定理 | 貝氏更新、分類機率模擬 | 手算條件機率，辨識 P(A given B) 與 P(B given A) |
| W08 | 期望值、變異數、常見分布、抽樣與 Bootstrap | 分布、抽樣、估計不確定性 | 用 NumPy 做抽樣，理解估計量波動與評估差異的統計不確定性 |

現成教材：[梯度下降](lessons/08-gradient-descent/viz.html) · [NumPy 練習](lessons/08-gradient-descent/exercise.ipynb)。

## 09–14｜Machine Learning

**目標：** 掌握回歸、分類、非監督式學習與可靠的模型評估。

| 週次 | 主題 | 視覺化／實作 | 驗收 |
|---|---|---|---|
| W09 | Linear Regression、MSE、MAE | 回歸線、殘差、梯度更新 | 手寫 predict、loss、gradient descent |
| W10 | Logistic Regression、Sigmoid、Cross Entropy | 分類決策邊界 | 解釋分類機率與交叉熵 |
| W11 | Decision Tree、Random Forest | 特徵分裂、投票 | 解釋 impurity、分裂與 ensemble |
| W12 | KNN、SVM | 鄰近分類與 Margin | 比較距離分類與最大間隔 |
| W13 | K-Means、PCA | 分群、主成分投影 | 實作 K-means 核心更新，解釋 PCA |
| W14 | Train/validation/test、Cross Validation、Precision、Recall、F1、Overfitting、Regularization | Confusion matrix、learning curves | 避免資料洩漏，正確比較模型；補充檢索指標 Recall@k、MRR、nDCG |

現成教材：[線性回歸](lessons/09-linear-regression/viz.html) · [NumPy 練習](lessons/09-linear-regression/exercise.ipynb)。

**階段專案：分類模型比較平台。** 用同一資料集及一致的資料切分比較不同模型，呈現分類指標、決策邊界及限制。重要演算法先理解／手寫核心，再用 scikit-learn 比較成熟實作。

## 15–20｜Deep Learning

**目標：** 理解神經網路如何計算預測、反向傳播與訓練參數。

| 週次 | 主題 | 視覺化／實作 | 驗收 |
|---|---|---|---|
| W15 | Perceptron、Sigmoid、Tanh、ReLU | 人工神經元與激活函數 | 手算 weighted sum 與 activation |
| W16 | MLP、Forward Propagation | 多層神經網路資料流 | 用 NumPy 完成 forward pass |
| W17 | Backpropagation、Chain Rule | 梯度傳遞 | 手推小型網路梯度，使用有限差分核對 |
| W18 | SGD、Adam、Batch、Epoch、PyTorch | loss curve、訓練迴圈 | 正確撰寫 forward/backward/step |
| W19 | CNN、Convolution、Padding、Stride、Pooling | Kernel、feature map | 手算小卷積，訓練簡易 CNN |
| W20 | RNN 入門、Dropout、模型訓練與驗證 | 序列狀態、泛化曲線 | 理解基本序列處理和驗證方法 |

**階段專案：** 以 NumPy 實作小型神經網路，再用 PyTorch 訓練 MNIST 手寫數字辨識模型，記錄訓練與驗證成效。基礎 notebook 仍以 NumPy 為主，PyTorch 訓練另設實驗，不以框架取代核心推導。

## 21–24｜Transformer 與 LLM

**目標：** 將數學、ML、DL 與既有 LLM、RAG、Agent 實務經驗連結。

| 週次 | 主題 | 視覺化／實作 | 驗收 |
|---|---|---|---|
| W21 | Tokenization、Embedding、Softmax、Temperature | Token 機率分布 | 實作數值穩定 softmax，理解 temperature |
| W22 | Q、K、V、Scaled Dot-Product Attention、Multi-Head Attention | Attention heatmap | 手算小型 attention 並以 NumPy 驗證 |
| W23 | Transformer Block、Positional Encoding、Residual、LayerNorm | Transformer 資料流 | 解釋向量如何在各層流動 |
| W24 | LoRA、Fine-tuning、模型評估 | 低秩矩陣更新、小型訓練實驗 | 說明 LoRA 作用，完成可重現的微調或小型訓練實驗 |

可參考既有 [LLM Pipeline](../llm-pipeline.html) 與 [Token Journey](../token-journey.html)，並於哲學 LLM 專案嘗試模型、檢索品質與評估比較。W24 的微調實驗須依硬體資源與模型大小調整，並記錄模型評估、推論資源需求與部署限制。

## 每課怎麼進行

不用重學 Python，但數學要從直覺講起、不跳步。全程繁體中文，術語保留英文。當學習者問「為什麼」，先確認其目前理解，再補缺漏；理解或計算有誤就直接指出，並善用 RAG、RAGAS、embedding、fine-tuning 等實務例子。

1. 以一個實際 AI 工程問題開場。
2. 從直覺與圖像解釋，逐步推導數學公式。
3. 操作或新增單一 HTML 互動視覺化，先預測結果再觀察，例如從正規化 embedding、Linear layer、attention 或模型評估切入。
4. 用 NumPy 自己完成核心運算，完成 assert 檢查；必要時另做 scikit-learn / PyTorch 實驗。
5. 用自己的話說出原理、假設、適用情境及限制，在 notes.md 記錄理解與疑問。
6. 完成小測驗、記錄心得，更新 PROGRESS.md，只在理解與實作達到驗收標準後標記完成。

## 教材與程式規則

每課以兩個核心產出為主：`viz.html`（看懂）及 `exercise.ipynb`（自己練習）。學習者自行撰寫 `notes.md`，AI 不覆蓋。進階框架實驗可另設檔案，不用複雜前後端。

### viz.html

- 單一 HTML 檔，不需要建置，瀏覽器直接開啟。可從 cdnjs 載入函式庫，但優先使用原生 Canvas / SVG。
- 學習者偏好用平易近人的畫面理解抽象數學：先用生活情境（例如小貓找魚、手搖飲口味）和可操作的圖建立直覺，再出現術語與公式。觀念跨度大時，可在 `viz.html` 前另加一頁入門互動頁。
- 必須可互動，例如拖曳向量、滑桿調參數、按鈕切換情境。
- 即時展示完整計算式與數字，例如 `A·B = 3×1.5 + 1×3 = 7.50`，不只顯示結果。
- 至少一段連結實務用途，例如檢索排序、attention 權重、評估分數。
- 沿用第一課的冷調灰藍底、藍／橘主色、綠色表示最佳或正確；標題 Noto Serif TC、內文 Noto Sans TC、數字 IBM Plex Mono（tabular-nums）。
- 支援深淺色（prefers-color-scheme + CSS 變數）與手機排版。結尾整理「帶走的三件事」。

### exercise.ipynb

- 基礎練習只使用 NumPy（繪圖可加 Matplotlib）；不要以 sklearn 或 PyTorch 現成函式取代核心演算法。
- 給骨架、TODO、提示、assert，不直接替學習者填完；答案應另置於最後可摺疊 cell，或學習者開口才給。
- 每題標示難度：🟢 基本、🟡 需要想、🔴 挑戰。
- 最後使用相同輸入跑一遍，與 viz.html 數字核對。
- 進階實驗可用 scikit-learn / PyTorch；視覺化可考慮 Plotly 或 Streamlit，但不把 UI 開發當成理解原理。

## 學習順序與實際目錄

課程週次 W01～W24 與既有 lessons/NN-slug 的編號不同。既有教材不重新命名、不移動；新教材依實際未使用的 lesson 編號新增，在課程索引標明對應週次。新增或修正教材時同步維護 index.html 連結及 PROGRESS.md 的教材狀態；不要把教材完成當成學習完成。

每次學習開始前讀 PROGRESS.md 的續學位置；學習結束前記錄上次完成內容、疑問、日期及下一個具體任務。只有學習者確認理解並達到驗收標準後，才勾選完成。暫停後先複習，不必趕進度或重學整套。

### 關於研究所

本計畫是 AI 工程師技術進修，不等同於台大資工研究所考科的完整準備。若正式決定報考，另依招生簡章規劃資料結構、演算法及指定資工基礎考科，不讓備考目標混淆這個學習專案。
