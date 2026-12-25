# SAFDet — 高光譜即時目標檢測

**Spectral-Attention Fusion Detector | Master's Thesis Project**

SAFDet 是一套以光譜–空間特徵融合為核心的輕量化 Anchor-Free One-Stage 目標檢測模型，直接處理 25 波段高光譜影像，同時完成農產品品質類別辨識與物件邊界框定位。

**98.43–99.80% mAP@0.5 ｜ 1.34M Parameters ｜ 約 65–68 FPS**

本倉庫為碩士論文研究成果展示，主要呈現模型架構、技術設計與實驗結果。目前未公開程式碼、模型權重及資料集。

![SAFDet Architecture](images/architecture.png)

## 研究動機與目標

傳統 RGB 影像對外觀相近但光譜反射特性不同的物件，可能缺乏足夠的判別資訊。高光譜影像可提供額外的光譜資訊，但既有農產品高光譜分析多以分類任務為主，較難同時提供物件位置與類別資訊。

本研究希望在保留光譜資訊的同時，建立具備物件級辨識、定位與高效推論能力的檢測架構。

## 個人貢獻

- 設計並實作 SAFDet 光譜–空間雙分支目標檢測模型，整合 FCOS 式 Anchor-Free 檢測頭。
- 設計 MS-SECA 光譜注意力模組與多頭交叉注意力融合機制，強化光譜判別與空間定位特徵。
- 建立高光譜資料前處理及邊界框生成流程，並進行人工標註檢查與修正。
- 完成三組資料集的模型訓練、比較實驗、消融實驗與效能分析，驗證架構設計及推論效率。

## 實驗結果

### 與現有目標檢測模型比較

| Method | Input | Params (M) | FPS (approx.) | Peanut mAP@0.5 (%) | Coffee mAP@0.5 (%) | Tomato mAP@0.5 (%) |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| Faster R-CNN | RGB | 41.30 | 36–49 | 94.52 | 96.95 | 94.46 |
| FCOS | RGB | 32.11 | 43–46 | 90.78 | 95.04 | 94.58 |
| RetinaNet | RGB | 36.36 | 37–57 | 96.24 | 89.74 | 93.81 |
| YOLOv12n | RGB | 2.55 | 127–254 | 98.03 | 90.17 | 96.21 |
| **SAFDet** | **HSI** | **1.34** | **65–68** | **99.80** | **98.91** | **98.43** |

### SAFDet 詳細效能

| Dataset | mAP@0.5 (%) | mAP@0.5:0.95 (%) | FPS |
| --- | ---: | ---: | ---: |
| Peanut | 99.80 ± 0.19 | 91.38 ± 0.31 | 65.51 |
| Coffee Bean | 98.91 ± 0.84 | 88.67 ± 1.35 | 68.23 |
| Tomato | 98.43 ± 1.22 | 88.46 ± 2.47 | 68.23 |

SAFDet 在三組資料集上均取得比較方法中最高的 mAP@0.5 與 mAP@0.5:0.95，並維持 1.34M 參數量。相比 YOLOv12n，SAFDet 的推論速度較低，但在本研究的檢測場景中取得更高的整體 mAP。

**實驗條件：** NVIDIA GeForce RTX 4090、Python 3.10.9、PyTorch 2.5.1、CUDA 11.8；主要檢測指標為四組隨機種子的平均值，FPS 為論文實驗環境中的推論速度，不代表相機至系統輸出的端到端速度。

RGB 比較模型使用從相同高光譜影像選取三個代表性波段產生的三通道影像，與 SAFDet 使用相同影像來源、資料切分與標註框。此比較反映輸入表示及模型設計的綜合效益，而非相同輸入維度下的純架構比較。

## 方法架構

### 1. 光譜–空間雙分支特徵擷取

- **Spatial Branch：** 透過輕量化殘差區塊（LRB）及階層式 CNN 擷取外觀、紋理、邊界與多尺度空間特徵。
- **Spectral Branch：** 採用輕量化光譜殘差區塊（LSRB）、Depthwise Convolution 與 MS-SECA，學習波段及特徵通道間的關聯。
- 直接使用整理後的 25 波段高光譜輸入，不需在模型輸入前額外進行 PCA 降維。

### 2. MS-SECA 光譜注意力

Multi-Scale Spectral Efficient Channel Attention 結合 Global Average Pooling（GAP）、Global Max Pooling（GMP）與多尺度 1D Convolution，建模不同鄰域範圍的光譜通道關聯，自適應加權具判別性的特徵通道。

### 3. 跨分支注意力融合

以 Multi-Head Cross-Attention 為核心，使用空間特徵作為 Query、光譜特徵作為 Key 與 Value，在 1/4、1/8、1/16 三個特徵尺度整合光譜與空間資訊。透過局部特徵細化及門控殘差融合，保留空間定位資訊並調整光譜增強特徵的貢獻。

### 4. Anchor-Free Detection Head

採用 FCOS 式多尺度檢測頭，直接預測物件類別、邊界框與 Centerness，無須預先定義 Anchor Boxes。訓練採用 Focal Loss 與 DIoU Loss，推論使用 NMS 進行後處理。

## 消融實驗與模型分析

以下實驗以番茄資料集進行，分析不同特徵設計對檢測效能的影響。

### 1. 雙分支架構與融合方式

| Method | Fusion | mAP@0.5 (%) | mAP@0.5:0.95 (%) | FPS |
| --- | --- | ---: | ---: | ---: |
| Spatial-only | — | 89.22 | 80.28 | 89.76 |
| Spectral-only (MS-SECA) | — | 95.50 | 83.59 | 81.64 |
| Dual-branch | Concat | 95.98 | 87.54 | 62.32 |
| **SAFDet** | **Cross-Attention** | **98.43** | **88.46** | **68.23** |

相較於簡單特徵串接，跨分支注意力融合使 mAP@0.5 提升 **2.45 個百分點**，支持光譜與空間特徵的互補性。

### 2. 光譜注意力模組比較

| Attention | mAP@0.5 (%) | mAP@0.5:0.95 (%) | FPS |
| --- | ---: | ---: | ---: |
| SE | 95.98 | 84.89 | 66.45 |
| ECA | 95.02 | 82.35 | 67.39 |
| GAP + Multi-scale | 97.15 | 85.24 | 70.24 |
| **MS-SECA** | **98.43** | **88.46** | **68.23** |

MS-SECA 在本實驗中取得最高 mAP，並保有高效推論能力。

### 3. 高光譜輸入與特徵設計的影響

| Method | Input | mAP@0.5 (%) |
| --- | --- | ---: |
| FCOS | RGB (3 ch) | 94.58 |
| FCOS | HSI (25 ch) | 89.78 |
| **SAFDet** | **HSI (25 ch)** | **98.43** |

單純將 FCOS 輸入從三通道擴充至 25 波段，並未帶來效能提升。SAFDet 在相同高光譜輸入條件下較 FCOS (HSI) 提升 **8.65 個百分點**，顯示針對光譜資料特性進行特徵學習與融合設計的重要性。

## 資料集與前處理

| Dataset | Classes | Annotated Objects | Train / Test |
| --- | --- | ---: | ---: |
| Peanut | Normal, Damaged | 1,176 | 232 / 944 |
| Coffee Bean | Normal, Insect-Damaged, Black, Shell | 1,026 | 202 / 824 |
| Tomato | Normal, Damaged, Visually unappealing | 660 | 120 / 540 |

- 統一模型輸入格式：216 × 409 × 25，光譜範圍 600–1000 nm。
- 利用前景遮罩、形態學處理及連通元件分析生成候選邊界框，再進行人工檢查與修正。
- 使用影像層級切分（Image-level Split），避免同張影像中的物件分別進入訓練集與測試集。
- 表中數量為標註物件數，而非影像張數。

<!-- 若已取得公開許可並將結果圖上傳至 images/，建議在此加入 Detection Results 區塊：
     花生、咖啡豆與番茄的 Ground Truth / SAFDet / RGB baseline 比較圖。
     不要引用尚未存在的圖片路徑。 -->

## 研究限制

目前於三組農產品資料集進行驗證；對不同感測器、光源、背景與其他應用場景的泛化能力仍需進一步評估。部分外觀與光譜特徵相近的類別亦存在少量誤檢及漏檢。

## 論文資訊

- **中文題目：** 基於光譜–空間特徵融合之 One-Stage 高光譜即時目標檢測
- **英文題目：** A One-Stage Real-Time Hyperspectral Object Detection Method Based on Spectral–Spatial Feature Fusion
- **作者：** 莊哲綸（Che-Lun Chuang）
- **學校：** 國立雲林科技大學 資訊工程系
- **研究時間：** 2026 年 6 月（碩士論文）
- **技術領域：** Computer Vision、Deep Learning、Hyperspectral Imaging、Object Detection、Attention Mechanisms、Model Evaluation
