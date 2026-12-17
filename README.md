# 基於深度學習之胸腔 X 光肺炎影像分類研究

國立屏東科技大學 資訊管理系｜數位醫學與影像導論 期末專題（115 學年度第 1 學期）

> 本專案僅供教學研究，不作為臨床診斷依據。

## 內容

以公開的兒童胸腔 X 光資料集做正常／肺炎二元分類，比較以下模型：

| 角色 | 模型 |
|---|---|
| Baseline 1（傳統） | HOG + 線性 SVM |
| Baseline 2 | 小型 CNN |
| 預訓練對照 | DenseNet121 |
| 提出方法 | EfficientNet-B0 遷移學習 |

實驗包含模型比較（E1）、消融（E2）、切分方式與外部驗證（E3）、錯誤分析與 Grad-CAM（E4），以及 Gradio 原型系統。

## 主要結果

病患層級切分之內部測試集，三個隨機種子平均：

| 模型 | 敏感度 | 特異度 | F1 | AUC |
|---|---|---|---|---|
| HOG + SVM | 0.932 | 0.925 | 0.951 | 0.980 |
| 小型 CNN | 0.929 | 0.871 | 0.940 | 0.968 |
| DenseNet121 | 0.976 | 0.977 | 0.984 | 0.997 |
| EfficientNet-B0 | 0.954 | 0.956 | 0.968 | 0.991 |

EfficientNet-B0 在外部 NIH 資料的 AUC 為 0.734、特異度為 0.418，內部高分不代表臨床可用。完整表格與圖片在 `results/`。

## 執行環境

- Google Colab，GPU 執行階段（T4 即可）
- Python、TensorFlow／Keras、scikit-learn、scikit-image、Gradio
- 實際版本與 GPU 型號由程式寫入 `environment.json`

## 執行步驟

1. 在 Colab 開啟 `期末補實驗_胸腔X光肺炎_v3.ipynb`。
2. 執行階段 → 變更執行階段類型 → 選 GPU。
3. 先把設定格的 `QUICK` 改成 `True`，全部執行一次，確認流程沒有錯誤。
4. 把 `QUICK` 改回 `False`，重新全部執行。結果會存到 Google Drive 的 `cxr_final_outputs_v3`，中斷後重新執行會跳過已完成的部分。
5. 執行完會下載 `final_results.zip`，內含所有表格（CSV）與圖片（PNG）。

`QUICK = True` 只用少量資料，數字不可用於報告。

## 資料取得

資料由程式透過 `kagglehub` 自動下載，本儲存庫不存放原始資料集；`results/figures` 的圖片只含少量公開、去識別化的範例影像。

| 用途 | 資料集 |
|---|---|
| 訓練、驗證、內部測試 | [Chest X-Ray Images (Pneumonia)](https://www.kaggle.com/datasets/paultimothymooney/chest-xray-pneumonia)（Kermany et al., 2018） |
| 外部驗證 | [NIH Chest X-rays 抽樣版](https://www.kaggle.com/datasets/nih-chest-xrays/sample)（Wang et al., 2017） |

資料依檔名中的病患編號分組切分，約 70／15／15，同一編號不會跨訓練、驗證與測試集。隨機種子為 42、43、44。

## 輸出與報告的對應

| 檔案 | 報告位置 |
|---|---|
| `dataset.json`、`split.csv`、`fig3-2_samples.png` | 表 3-1、圖 3-2 |
| `environment.json` | 表 3-5 |
| `E1_models.csv`、`fig4-3_roc.png` | 表 4-2、圖 4-3 |
| `learning_curves.csv`、`fig4-4_learning.png` | 圖 4-4 |
| `E2_ablation.csv` | 表 4-3 |
| `E3a_split_schemes.csv`、`E3b_subgroups.csv` | 表 4-4、表 4-5 |
| `fig4-5_confusion.png`、`fig4-6_gradcam.png`、`E4_errors.csv` | 圖 4-5、圖 4-6 |
| `system.json`、`system_tests.csv` | 表 5-3 |

## 限制

- 資料來自單一機構的一至五歲兒童，結果不宜推論至成人。
- 病患編號由檔名推得，並非資料提供者正式說明的欄位。
- 資料集沒有病灶標註，Grad-CAM 熱區不能證明模型看到的就是病灶。
- 請勿上傳任何可識別病人身分的影像。
