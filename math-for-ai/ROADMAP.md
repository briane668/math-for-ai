# AI / ML / DL 學習路線

以實際 AI 工程問題出發，將數學公式與模型原理轉化為可操作的實驗。

- [詳細 24 週學習計畫](STUDY_PLAN.md)
- [實際學習進度與續學紀錄](PROGRESS.md)

本頁為主題總覽；正式學習順序以 STUDY_PLAN.md 為準。

| 階段 | 主題 | 視覺化實驗 |
|---|---|---|
| 數學 | 向量、矩陣、微分、機率統計 | 向量拖曳、線性變換、梯度下降、bootstrap |
| 傳統 ML | 線性回歸、邏輯斯回歸 | 殘差、決策邊界 |
| 傳統 ML | 決策樹、Random Forest、SVM | 分裂、投票、margin |
| 非監督式學習 | K-means、PCA | 分群、降維 |
| 評估 | train/test split、交叉驗證、過擬合 | confusion matrix、learning curve |
| 深度學習 | Perceptron、MLP、反向傳播、激活函數 | 神經元、梯度、參數更新 |
| 深度學習 | CNN、序列模型 | 卷積、feature map、循環狀態 |
| Transformer | Embedding、softmax、Attention、位置編碼 | token 關聯、attention heatmap |
| 模型訓練 | PyTorch、LoRA、fine-tuning、部署及評估 | 小型訓練實驗、loss 與資源消耗 |

## 學習循環

1. 由一個實務問題開場。
2. 從互動圖理解直覺，再看公式。
3. 先預測調參結果，再實際操作。
4. 親自完成 NumPy 的 TODO 與 assert，對照 viz 數字。
5. 在 notes.md 記錄自己的理解、疑問與限制。
6. 有基礎後，使用 scikit-learn / PyTorch 比較實際模型。

基礎實驗使用單一 HTML + NumPy/Jupyter，不需要建置前後端。未來可考慮 Matplotlib、Plotly、Streamlit。遵循 CLAUDE.md 的既有課程規則；這份延伸路線是待辦主題，不代表全部已完成。

每課完成標準：能用白話解釋、手寫核心運算、說出假設與失敗情境，並對照視覺化結果。不要把 AI 產出的畫面誤當作自己的理解。
