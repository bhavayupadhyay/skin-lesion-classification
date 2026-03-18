# Skin Lesion Classification with Attention-Enhanced EfficientNet

## CS273P Final Project

Multi-class skin lesion classification using EfficientNet-B0 + CBAM + Focal Loss on ISIC 2019 (25,331 images, 8 classes).

## Setup
1. Upload SkinLesionClassification.ipynb to Google Colab
2. Set runtime to GPU (Runtime > Change runtime type > T4 GPU)
3. Download ISIC 2019 from [Kaggle](https://www.kaggle.com/datasets/andrewmvd/isic-2019)
4. Run all cells sequentially

## Install Dependencies
```
pip install -r requirements.txt
```

## How to Train
1. Configure DATA_DIR to point to your dataset
2. Run cells 1-7 sequentially
3. Training takes ~20 min on T4/L4 GPU

## How to Evaluate
1. Best model saved as best_model.pth
2. Run cells 8-12 for test metrics, confusion matrix, Grad-CAM, per-class analysis

## Results
| Configuration | Balanced Acc | Macro F1 |
|---|---|---|
| Baseline (CE) | 0.780 | 0.762 |
| CBAM + CE | 0.777 | 0.750 |
| CBAM + Focal Loss | 0.757 | 0.628 |
| Weighted CE | 0.737 | 0.636 |

## References
- ISIC 2019: [isic-archive.com](https://www.isic-archive.com)
- CBAM: Woo et al. (ECCV 2018)
- Focal Loss: Lin et al. (ICCV 2017)
- EfficientNet: Tan & Le (ICML 2019)
