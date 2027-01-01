# Math for AI｜學習進度與續學紀錄

> 這是學習者的實際進度，與教材開發進度不同。只有經過實際學習或經學習者確認，才能更新學習狀態。教材已存在並不代表掌握該主題。

## 下次從這裡開始

- 目前週次：W01（進行中；已先看過 W02 矩陣入門）
- 目前主題：向量、內積、Norm、Cosine Similarity
- 最後更新：2027-01-01
- 上次完成：看過「什麼是向量」與「為什麼要寫成矩陣」，學習者自述大概了解；正確回答房價矩陣新增一個條件時，左邊的表多一行、權重多一列。尚未確認任何一週通過驗收。
- 下一步：操作 [什麼是內積](lessons/01-vectors/dot-product.html) 並完成頁尾三題；手算 (3, 1) 與 (6, 0) 的內積，說明為什麼分數高不代表更適合。之後看 [內積與 cosine 算式](lessons/01-vectors/viz.html)。
- 待處理：補上第一課的 NumPy exercise.ipynb；先給 TODO、提示與測試，不直接代替學習者完成。
- 卡住的問題：原本不解為何聯立方程式、圖片都叫矩陣；學習者現已能用自己的話說明「矩陣是省略標籤的數字表，相乘是乘完再加的簡寫，不用矩陣也算得出來」。目前沒有新的卡點。
- 課程順序：[STUDY_PLAN.md](STUDY_PLAN.md)

## 24 週學習清單

進度：0 / 24 週（尚未確認完成）

### 線性代數

- [ ] W01｜純量、向量、內積、Norm、Cosine Similarity
- [ ] W02｜矩陣、轉置、矩陣乘法、Tensor
- [ ] W03｜線性變換、基底、Rank
- [ ] W04｜特徵值、特徵向量、SVD 入門

### 微積分與機率統計

- [ ] W05｜函數、極限、微分、Chain Rule
- [ ] W06｜偏微分、梯度、Gradient Descent
- [ ] W07｜條件機率、貝氏定理
- [ ] W08｜期望值、變異數、機率分布、Bootstrap

### Machine Learning

- [ ] W09｜Linear Regression、MSE、MAE
- [ ] W10｜Logistic Regression、Sigmoid、Cross Entropy
- [ ] W11｜Decision Tree、Random Forest
- [ ] W12｜KNN、SVM
- [ ] W13｜K-Means、PCA
- [ ] W14｜模型評估、Cross Validation、Overfitting、Regularization

### Deep Learning

- [ ] W15｜Perceptron、Activation Function
- [ ] W16｜MLP、Forward Propagation
- [ ] W17｜Backpropagation、Chain Rule
- [ ] W18｜SGD、Adam、Batch、Epoch、PyTorch
- [ ] W19｜CNN、Convolution、Pooling
- [ ] W20｜RNN、Dropout、模型訓練與驗證

### Transformer 與 LLM

- [ ] W21｜Tokenization、Embedding、Softmax
- [ ] W22｜Q、K、V、Self-Attention、Multi-Head Attention
- [ ] W23｜Transformer Block、Positional Encoding
- [ ] W24｜LoRA、Fine-tuning、模型評估

## 教材狀態（與學習進度分開）

| 主題 | 現有教材 | 學習狀態 |
|---|---|---|
| W01 向量 | [向量入門](lessons/01-vectors/what-is-a-vector.html)、[內積入門](lessons/01-vectors/dot-product.html)、[viz](lessons/01-vectors/viz.html)，exercise 待製作 | 未確認 |
| W02 矩陣（部分線性變換） | [入門](lessons/02-matrix/why-matrix.html)、[viz](lessons/02-matrix/viz.html)，exercise 待製作 | 未確認 |
| W06 梯度下降 | [viz](lessons/08-gradient-descent/viz.html)、[exercise](lessons/08-gradient-descent/exercise.ipynb) | 未確認 |
| W09 線性回歸 | [viz](lessons/09-linear-regression/viz.html)、[exercise](lessons/09-linear-regression/exercise.ipynb) | 未確認 |
| LLM 補充 | [LLM Pipeline](../llm-pipeline.html)、[Token Journey](../token-journey.html) | 未確認 |

## 續學流程

1. 開始任何新學習 session 前先讀「下次從這裡開始」、STUDY_PLAN.md 和相關 lesson。
2. 暫停數日或數月都不需要補進度；先用 5～10 分鐘回顧上次的一個核心觀念，再做記錄中的下一步。
3. 每次結束更新目前週次、上次完成、下一步、卡住的問題以及最後更新日期；下一步應是具體可執行的單一任務。
4. 新教材完成後更新教材狀態，但不要自動勾選學習完成。
5. 只有學習者確認通過該週驗收後才勾選對應 Wxx，並更新完成數。
6. 保留歷史學習紀錄，不覆蓋學習者撰寫的 notes.md。每週時間可彈性調整，週次順序不因日期改變。

### 學習紀錄

| 日期 | 週次 | 本次實際完成 | 理解／待複習 | 下一步 |
|---|---|---|---|---|
| 2026-12-31 | W01 前 | 建立 24 週學習路線與續學紀錄 | 尚未正式學習 | 開始向量第一課 |
| 2027-01-01 | W01、W02 入門 | 看過向量與矩陣入門頁，答對矩陣形狀的延伸題 | 直覺大致建立；內積、Norm、cosine 與 NumPy 實作尚未開始 | 內積與 cosine similarity |

### 教材與文件歷史

- 2026-10-09：建立計畫，第 01 課 viz 完成，exercise 待做。
- 後續新增矩陣 viz、LLM 補充教材、梯度下降與線性回歸的 viz 及 exercise 骨架。
- 2026-12-31：建立 24 週學習計畫與續學紀錄；將重複的學習路線和教學規則合併至 STUDY_PLAN.md。學習者尚未確認完成 W01。
- 2026-12-31：新增 W01 入門互動頁「什麼是向量」；依學習者偏好，教材改以生活化畫面與操作先行。
- 2026-12-31：新增 W02 入門互動頁「為什麼要寫成矩陣」（飲料收據、房價、成績配分、像素圖片）。
- 2027-01-01：新增 W01 互動頁「什麼是內積」（口味配飲料、數格子、箭頭正負、cosine、文件檢索）。

### 每次可以交給 AI 或 Codex 的續學指令

> 請先讀取 根目錄 README.md、math-for-ai/STUDY_PLAN.md 和 math-for-ai/PROGRESS.md，根據「下次從這裡開始」延續學習。先確認我的理解，再逐步講解、實作或測驗；不要提前替我勾選完成。結束前更新 PROGRESS.md，記下下一個具體任務。
