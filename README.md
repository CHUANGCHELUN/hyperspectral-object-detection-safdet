# SAFDet：基於光譜-空間特徵融合之 One-Stage 高光譜即時目標檢測

> 碩士論文研究專案。提出 SAFDet（Spectral-Attention Fusion Detector），將高光譜影像分析由分類任務延伸至物件級目標檢測，支援農產品瑕疵的類別辨識、位置定位與即時推論。

![SAFDet Architecture](images/architecture.png)

## 專案概要

高光譜影像（Hyperspectral Imaging, HSI）同時包含連續光譜資訊與二維空間資訊，能描述傳統 RGB 影像較難呈現的材料反射特性與細微外觀差異。然而，既有高光譜農產品檢測研究多以分類任務為主，通常只能判斷樣本類別，較難同時提供瑕疵位置與物件層級資訊。

本研究提出 SAFDet，一種基於光譜-空間特徵融合的 One-Stage 高光譜即時目標檢測方法。模型以 25 波段高光譜影像作為輸入，結合 Anchor-Free 檢測架構、光譜-空間雙分支特徵擷取、MS-SECA 光譜注意力模組與跨分支注意力融合，在維持即時推論效率的同時提升瑕疵辨識與定位能力。

## 研究亮點

- 建立適用於高光譜影像的 Anchor-Free One-Stage 目標檢測流程，可同時輸出瑕疵類別與 bounding box 位置。
- 設計光譜-空間雙分支架構，分別學習目標外觀結構與高光譜反射特徵。
- 提出 MS-SECA（Multi-Scale Spectral Efficient Channel Attention）模組，強化模型對關鍵波段的自適應表徵能力。
- 透過跨分支注意力融合整合光譜與空間特徵，提升農產品瑕疵檢測的辨識與定位穩定性。
- 於花生、咖啡豆與番茄三組高光譜瑕疵資料集驗證，mAP@0.5 分別達 99.80%、98.91% 與 98.43%，推論速度達 65-68 FPS。

## 方法架構

SAFDet 以 One-Stage 檢測器為基礎，避免 two-stage 方法中候選區域產生流程造成的推論負擔，並採用 Anchor-Free 定位機制降低 anchor 設計與匹配複雜度。

### 1. 光譜-空間雙分支特徵擷取

- 空間分支：學習目標外觀、紋理、邊界與結構資訊。
- 光譜分支：直接處理 25 波段高光譜輸入，學習不同波段間的反射差異與材料特性。
- 雙分支設計：避免僅使用 RGB 或固定降維後特徵造成光譜資訊流失。

### 2. MS-SECA 光譜注意力模組

MS-SECA 用於光譜分支中，透過多尺度通道注意力機制建模不同波段的重要性，使模型能在訓練過程中自適應強化具判別力的光譜波段。

### 3. 跨分支注意力融合

跨分支注意力融合模組用於整合空間分支與光譜分支特徵，使模型能以光譜資訊輔助空間定位，並以空間結構強化瑕疵區域辨識。

## 實驗資料集

| 資料集 | 類別設定 | 樣本數 | 輸入波段 | 任務 |
| --- | --- | ---: | ---: | --- |
| 花生 | Normal / Damaged | 1,168 | 25 | 瑕疵目標檢測 |
| 咖啡豆 | Normal / Insect-Damaged / Black / Shell | 1,026 | 25 | 多類別瑕疵目標檢測 |
| 番茄 | Normal / Damaged / Visually unappealing | 660 | 25 | 多類別瑕疵目標檢測 |

## 實驗結果

| Method | Input | Params (M) | FPS | Peanut mAP@0.5 | Coffee mAP@0.5 | Tomato mAP@0.5 |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| Faster R-CNN | RGB | 41.30 | 36-49 | 94.52 | 96.95 | 94.46 |
| FCOS | RGB | 32.11 | 43-46 | 90.78 | 95.04 | 94.58 |
| RetinaNet | RGB | 36.36 | 37-57 | 96.24 | 89.74 | 93.81 |
| YOLOv12n | RGB | 2.55 | 127-254 | 98.03 | 86.40 | 96.21 |
| **SAFDet** | **HSI** | **1.34** | **65-68** | **99.80** | **98.91** | **98.43** |

實驗結果顯示，SAFDet 在三組資料集上皆取得最高 mAP@0.5，且僅具 1.34M 參數量。相較於 RGB 目標檢測模型，SAFDet 透過高光譜資訊與光譜-空間特徵融合，在農產品瑕疵辨識與定位上具有更穩定的表現。

## 消融實驗

| Method | Spatial Branch | Spectral Branch | MS-SECA | Fusion | mAP@0.5 | FPS |
| --- | --- | --- | --- | --- | ---: | ---: |
| Spatial-only | Yes | No | No | No | 90.50 | 89.76 |
| Spectral-only w/o Attn | No | Yes | No | No | 88.92 | 80.15 |
| Spectral-only w/ Attn | No | Yes | Yes | No | 95.07 | 73.09 |
| Dual-branch Concat | Yes | Yes | Yes | Concat | 95.64 | 62.32 |
| **SAFDet** | **Yes** | **Yes** | **Yes** | **Cross-Attn** | **98.43** | **68.53** |

消融實驗顯示，MS-SECA 能有效提升光譜特徵表徵能力，而跨分支注意力融合相較於單純串接可進一步提升檢測表現。

## 專案結構

```text
object-detection/
├── coffee_model/              # 咖啡豆資料集模型訓練、驗證與推論
│   ├── train.py
│   ├── train_4seed.py
│   ├── eval_checkpoint.py
│   ├── result_all.py
│   ├── config.py
│   ├── models/
│   └── utils/
├── peanut_model/              # 花生資料集模型訓練、驗證與推論
│   ├── train.py
│   ├── train_4seed.py
│   ├── eval_checkpoint.py
│   ├── config.py
│   ├── models/
│   └── utils/
├── preprocess/                # 花生、咖啡豆、番茄資料前處理與標註轉換
│   ├── coffee_dataset/
│   ├── coffee_dataset_mix/
│   ├── peaunt_dataset/
│   ├── peaunt_test/
│   └── tomato dataset/
├── images/
│   └── architecture.png       # SAFDet 模型架構圖
└── README.md
```

## 執行方式

### 環境需求

- Python 3.10
- PyTorch 2.x
- CUDA 11.x
- NumPy
- OpenCV
- SciPy
- Pillow

### 資料前處理

```bash
cd preprocess
python coffee_dataset/box.py
python peaunt_dataset/box.py
```

### 模型訓練

```bash
cd coffee_model
python train.py

cd ../peanut_model
python train.py
```

### 多種子實驗

```bash
cd coffee_model
python train_4seed.py
```

### 模型評估

```bash
cd coffee_model
python eval_checkpoint.py
python result_all.py
```

實際路徑、資料集位置與類別數量可依各資料集設定於 `config.py` 中調整。

## 論文資訊

- 中文題目：基於光譜-空間特徵融合之 One-Stage 高光譜即時目標檢測
- 英文題目：A One-Stage Real-Time Hyperspectral Object Detection Method Based on Spectral-Spatial Feature Fusion
- 方法名稱：SAFDet（Spectral-Attention Fusion Detector）
- 研究領域：高光譜影像、目標檢測、農產品瑕疵檢測、光譜-空間特徵融合、即時檢測

## 個人貢獻

- 提出 SAFDet 高光譜目標檢測架構，將高光譜農產品分析由分類任務延伸至物件級檢測任務。
- 設計 MS-SECA 光譜注意力模組與跨分支注意力融合機制，提升高光譜瑕疵檢測中的辨識與定位能力。
- 完成花生、咖啡豆與番茄三組高光譜資料集之前處理、模型訓練、比較實驗、消融實驗與效率分析。


## 備註

本專案為碩士論文研究程式整理版本。若資料集或模型權重涉及授權限制，公開版本可僅保留方法說明、程式架構、實驗結果與可公開圖片，資料檔案與訓練權重則不放入公開倉庫。
