# Anonymous Supplementary Material for ICML Rebuttal

This repository contains the figures and tables referenced in the rebuttal. It is prepared for anonymous review and does not include any author-identifying information.

## Tables

### Table 1. Performance under multiple random seeds

| Backbone | Near-OOD AUROC | Near-OOD FPR95 | Far-OOD AUROC | Far-OOD FPR95 | All AUROC | All FPR95 |
| --- | --- | --- | --- | --- | --- | --- |
| Cifar10 | 90.14 +/- 0.60 | 40.88 +/- 2.49 | 92.94 +/- 0.57 | 27.22 +/- 1.97 | 92.01 +/- 0.60 | 31.77 +/- 2.10 |
| Cifar100 | 78.63 +/- 0.16 | 54.98 +/- 0.38 | 84.76 +/- 0.43 | 49.11 +/- 1.26 | 82.72 +/- 0.28 | 51.07 +/- 0.77 |
| ImageNet200 | 83.33 +/- 0.03 | 55.71 +/- 0.09 | 94.97 +/- 0.03 | 20.96 +/- 0.00 | 90.31 +/- 0.01 | 34.86 +/- 0.02 |
| ImageNet1k | 80.06 +/- 0.27 | 64.10 +/- 0.50 | 96.67 +/- 0.05 | 77.30 +/- 0.22 | 90.02 +/- 0.13 | 34.28 +/- 0.31 |

### Table 2. KPCA and KHE performance on ImageNet-200

| Method | Near-OOD AUROC | Near-OOD FPR95 | Far-OOD AUROC | Far-OOD FPR95 | All AUROC | All FPR95 |
| --- | --- | --- | --- | --- | --- | --- |
| PCA | 65.79 +/- 0.50 | 76.73 +/- 0.11 | 74.89 +/- 0.30 | 60.78 +/- 0.29 | 71.25 +/- 0.17 | 67.16 +/- 0.22 |
| **KPCA** | **81.43 +/- 0.17** | **58.91 +/- 0.57** | **92.44 +/- 0.17** | **31.44 +/- 1.49** | **88.04 +/- 0.14** | **42.43 +/- 1.00** |
| HE | 79.72 +/- 0.38 | 67.5 +/- 1.11 | 87.85 +/- 0.77 | 48.48 +/- 1.92 | 84.60 +/- 0.60 | 56.09 +/- 1.40 |
| **KHE** | **81.70 +/- 0.18** | **61.03 +/- 0.74** | **93.42 +/- 0.18** | **25.76 +/- 0.79** | **88.72 +/- 0.17** | **39.86 +/- 0.71** |

### Table 3. Classification accuracy on ID samples using the retrained classification head

| Backbone | Before | After |
| --- | --- | --- |
| Cifar10 | 95.06 | 95.06 |
| Cifar100 | 77.24 | 77.25 |
| ImageNet200 | 86.38 | 86.37 |
| ImageNet1k | 76.18 | 76.19 |

### Table 4. CKE performance on CIFAR-10

| Backbone | Near-OOD AUROC | Near-OOD FPR95 | Far-OOD AUROC | Far-OOD FPR95 | All AUROC | All FPR95 |
| --- | --- | --- | --- | --- | --- | --- |
| Cifar10 | 90.60 +/- 0.47 | 38.88 +/- 2.99 | 93.73 +/- 0.65 | 24.78 +/- 1.84 | 92.69 +/- 0.53 | 29.48 +/- 2.21 |

### Table 5. Ablation on different classification heads

| Head | Near-OOD AUROC | Near-OOD FPR95 | Far-OOD AUROC | Far-OOD FPR95 | All AUROC | All FPR95 |
| --- | --- | --- | --- | --- | --- | --- |
| Linear | 73.04 +/- 0.87 | 76.21 +/- 0.74 | 83.27 +/- 0.98 | 60.86 +/- 0.89 | 79.20 +/- 0.93 | 67.0 +/- 0.36 |
| Cosine | 82.70 +/- 0.27 | 45.44 +/- 1.17 | 92.79 +/- 0.25 | 26.93 +/- 0.79 | 88.75 +/- 0.23 | 38.79 +/- 0.65 |
| **Kernel** | **83.34 +/- 0.32** | **55.59 +/- 0.77** | **94.95 +/- 0.22** | **21.04 +/- 0.96** | **90.30 +/- 0.18** | **34.86 +/- 0.79** |

### Table 6. CKE performance on ViT backbones

| Method | Near-OOD AUROC | Near-OOD FPR95 | Far-OOD AUROC | Far-OOD FPR95 | All AUROC | All FPR95 |
| --- | --- | --- | --- | --- | --- | --- |
| ViTb16(CE) | 77.03 | 66.88 | 92.25 | 27.68 | 86.16 | 43.36 |
| ViTb16(CLIP) | 72.59 | 73.10 | 93.83 | 24.82 | 85.33 | 44.13 |
| ViTs14(DINO) | 81.00 | 66.97 | 97.37 | 12.08 | 90.82 | 34.03 |

### Table 7. Ablation of RP and TopK in the explicit model

| Method | AUROC | FPR95 |
| --- | --- | --- |
| RP | 86.65 +/- 0.22 | 41.63 +/- 0.42 |
| TopK | 87.42 +/- 0.42 | 40.60 +/- 0.38 |
| **RP+TopK** | **89.96 +/- 0.18** | **35.57 +/- 0.54** |

### Table 8. Comparison on ImageNet-1K standard OOD

| Method | Near-OOD AUROC | Near-OOD FPR95 | Far-OOD AUROC | Far-OOD FPR95 | All AUROC | All FPR95 |
| --- | --- | --- | --- | --- | --- | --- |
| FDBD (2024) | 76.03 | 65.65 | 92.27 | 27.60 | 85.75 | 42.82 |
| SCALE (2024) | **81.36** | **59.76** | 96.53 | 16.53 | **90.28** | 34.96 |
| NCI (2025) | 78.68 | 63.58 | 95.45 | 23.03 | 88.56 | 39.25 |
| CKE (ours) | 80.43 | 62.59 | **96.63** | **14.59** | 90.15 | **33.79** |

### Table 9. Comparison on ImageNet-200 standard OOD

| Method | Near-OOD AUROC | Near-OOD FPR95 | Far-OOD AUROC | Far-OOD FPR95 | All AUROC | All FPR95 |
| --- | --- | --- | --- | --- | --- | --- |
| FDBD (2024) | 84.17 | **53.24** | 93.39 | 24.54 | 89.70 | 36.0 |
| SCALE (2024) | **87.37** | 58.18 | 94.10 | 27.0 | **90.34** | 39.47 |
| NCI (2025) | 83.46 | 56.82 | 93.65 | 23.62 | 89.57 | 36.9 |
| CKE (ours) | 83.23 | 55.68 | **94.96** | **20.75** | 90.27 | **34.70** |

### Table 10. Comparison on ImageNet-1K FS-OOD

| Method | Near-OOD AUROC | Near-OOD FPR95 | Far-OOD AUROC | Far-OOD FPR95 | All AUROC | All FPR95 |
| --- | --- | --- | --- | --- | --- | --- |
| FDBD (2024) | 56.49 | 79.56 | 77.59 | 52.46 | 69.15 | 63.30 |
| SCALE (2024) | 64.30 | **75.45** | 88.52 | 38.33 | 78.83 | 53.18 |
| NAC (2024) | 59.48 | 83.03 | 87.48 | 41.52 | 76.28 | 62.47 |
| NCI (2025) | 61.58 | 77.90 | 86.71 | 43.41 | 76.66 | 57.21 |
| KAN (2025) | 62.71 | 82.11 | 89.05 | 49.37 | 78.52 | 62.47 |
| CKE (ours) | **66.04** | 77.72 | **91.64** | **31.59** | **81.40** | **50.04** |

### Table 11. Comparison on ImageNet-200 FS-OOD

| Method | Near-OOD AUROC | Near-OOD FPR95 | Far-OOD AUROC | Far-OOD FPR95 | All AUROC | All FPR95 |
| --- | --- | --- | --- | --- | --- | --- |
| FDBD (2024) | 53.07 | **84.31** | 70.91 | 68.03 | 63.78 | 74.54 |
| SCALE (2024) | 57.40 | 85.1 | 76.34 | 67.14 | 68.76 | 74.31 |
| NAC (2024) | 49.61 | 90.79 | 67.01 | 73.73 | 60.05 | 80.56 |
| NCI (2025) | 51.35 | 85.83 | 70.28 | 68.08 | 62.70 | 75.18 |
| KAN (2025) | **59.74** | 91.01 | 79.28 | 70.83 | 71.46 | 78.90 |
| CKE (ours) | 57.83 | 84.33 | **82.85** | **61.21** | **72.84** | **70.95** |

## Figures

### Figure 1. Sensitivity analysis of the TopK ratio `s` on CIFAR-100

![Figure 1](./assets/fig1_topk_ratio_sensitivity_cifar100.png)

### Figure 2. Spectrum decay plot

![Figure 2](./assets/fig2_spectrum_decay.png)

### Figure 3. Cumulative explanation of class information by TopK feature directions

![Figure 3](./assets/fig3_class_alignment_topk.png)

### Figure 4. KPCA projection residual distributions

![Figure 4](./assets/fig4_kpca_residual_distribution.png)
