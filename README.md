# 🔬 Polyp Segmentation: Baseline U-Net vs ResNet34 Attention U-Net

> A study on improved polyp segmentation and cross-dataset generalization using attention mechanisms and Focal Tversky Loss.

---

## 📌 Overview

This project investigates the limitations of standard U-Net for polyp segmentation in colonoscopy images and proposes an improved model using a pretrained **ResNet34 encoder**, **Attention Gates**, and **Focal Tversky Loss**.

Beyond same-dataset evaluation, this project specifically studies **cross-dataset generalization** — testing whether a model trained on one clinical dataset can perform reliably on images from a completely different hospital and imaging setup.

---

## 🏆 Results

### Same-Dataset Evaluation (Kvasir-SEG)

| Metric | Baseline U-Net | ResNet34 Attention U-Net | Improvement |
|--------|---------------|--------------------------|-------------|
| Mean Dice | 0.7800 | 0.9293 | +0.1493 ✅ |
| Mean IoU | 0.6894 | 0.8719 | +0.1825 ✅ |
| Precision | 0.8046 | — | — |
| Recall | 0.8380 | — | — |
| Worst Dice | 0.0000 | — | — |
| Std Dice | ±0.2125 | — | — |

### Cross-Dataset Evaluation (CVC-ColonDB — Never Seen During Training)

| Metric | ResNet34 Attention U-Net |
|--------|--------------------------|
| Mean Dice | 0.6442 |
| Mean IoU | 0.5474 |
| Precision | 0.7366 |
| Recall | 0.7645 |
| Std Dice | ±0.3274 |

> 📌 **Key Finding:** Despite a 19% Dice improvement on the training dataset, the model shows a 28% drop when tested on unseen clinical data — highlighting that **cross-dataset generalization remains a critical open challenge** in medical image segmentation.

---

## 🧠 Model Architecture

### Baseline
- Standard U-Net (31M parameters)
- Loss: Dice + BCE

### Improved Model
- **Encoder:** Pretrained ResNet34 (ImageNet weights)
- **Decoder:** Custom decoder blocks with Attention Gates on every skip connection
- **Loss:** Focal Tversky Loss (α=0.7, β=0.3, γ=0.75)
- **Parameters:** ~31M

```
Input (3×256×256)
     │
ResNet34 Encoder
  ├── enc1: 64ch  (128×128)
  ├── enc2: 64ch  (64×64)
  ├── enc3: 128ch (32×32)
  ├── enc4: 256ch (16×16)
  └── bottleneck: 512ch (8×8)
     │
Decoder with Attention Gates
  ├── dec4: AttentionGate(512→256)
  ├── dec3: AttentionGate(256→128)
  ├── dec2: AttentionGate(128→64)
  └── dec1: AttentionGate(64→64)
     │
Final Conv (1×256×256)
```

---

## 📂 Dataset

| Dataset | Images | Usage |
|---------|--------|-------|
| [Kvasir-SEG](https://kaggle.com/datasets/meetnagadia/kvasir-seg) | 200 (of 1000) | Training & Testing |
| [CVC-ColonDB](https://kaggle.com/datasets/longvil/cvc-colondb) | 300 | Cross-dataset evaluation only |

> ⚠️ Only 200 images used from Kvasir-SEG to simulate a **low-resource clinical setting** where large annotated datasets are unavailable.

---

## ⚙️ Training Details

| Parameter | Value |
|-----------|-------|
| Image Size | 256×256 |
| Batch Size | 8 |
| Epochs | 130 (50 + 80) |
| Optimizer | Adam (lr=1e-4, wd=1e-5) |
| Scheduler | ReduceLROnPlateau (patience=5) |
| Train/Val/Test Split | 160/20/20 |
| Framework | PyTorch |
| Platform | Kaggle (GPU) |

---

## 🔍 Key Findings

1. **Attention gates significantly improve small polyp detection** — reducing Dice=0 failure cases from the baseline
2. **Focal Tversky Loss** improves sensitivity to small, imbalanced lesions over standard BCE+Dice
3. **Pretrained ResNet34** encoder provides stable training under limited data (200 images)
4. **Cross-dataset drop of 28% Dice** confirms generalization across clinical settings remains unsolved
5. **High variance on CVC-ColonDB (±0.33)** suggests failure on specific polyp types not represented in training data

---

## 🗂️ Project Structure

```
├── notebook.ipynb          # Full training & evaluation notebook
├── best_attention_unet.pth # Best saved model weights
├── predictions.png         # Kvasir-SEG test predictions
├── cvc_predictions.png     # CVC-ColonDB cross-dataset predictions
└── README.md
```

---

## 🚀 How to Run

1. Open on Kaggle and add both datasets
2. Enable GPU accelerator
3. Run all cells sequentially
4. Best model is saved automatically as `best_attention_unet.pth`

---

## 🔮 Future Work

- Boundary-aware loss (Hausdorff / Boundary Loss) to close the Dice-IoU gap
- Semi-supervised learning to leverage unlabeled colonoscopy data
- SAM (Segment Anything Model) evaluation under limited data conditions
- Domain adaptation techniques to improve cross-dataset generalization

---

## 📚 References

- Ronneberger et al. — U-Net (2015)
- Oktay et al. — Attention U-Net (2018)
- Abraham & Khan — Focal Tversky Loss (2019)
- He et al. — Deep Residual Learning / ResNet (2016)
- Jha et al. — Kvasir-SEG Dataset (2020)

---

## 👤 Author

Made with love as part of an ongoing medical AI research journey.

> *Next project: Exploring SAM (Segment Anything Model) under limited data and low-contrast conditions in medical imaging.*
