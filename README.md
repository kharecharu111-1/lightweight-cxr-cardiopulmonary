# Lightweight Explainable Deep Learning for Joint Cardiopulmonary Findings on Chest X-rays

Code for the paper on Cardiomegaly, Pleural Effusion and Edema detection with
MobileNetV3-Small, EfficientNet-B0 and ResNet18, with cross-dataset validation
(trained on NIH ChestX-ray14, tested on CheXpert).

## Data (not included)
- NIH ChestX-ray14: https://nihcc.app.box.com/v/ChestXray-NIHCC
- CheXpert (small): https://stanfordmlgroup.github.io/competitions/chexpert/
Download from the official sources and follow their terms.

## How to run
Open the notebook in Kaggle or Jupyter with a GPU. Run the setup cells first,
then the training and evaluation cells in order.

## Settings
PyTorch, AdamW (lr 3e-4), cosine schedule, batch size 64, 6 epochs,
224x224 input, seeds 42, 7 and 123.

## Results (AUC, mean over seeds)

| Model | NIH Cardio | NIH Effusion | NIH Edema | CheXpert Cardio | CheXpert Effusion | CheXpert Edema |
|---|---|---|---|---|---|---|
| MobileNetV3-Small | 0.888 | 0.821 | 0.856 | 0.767 | 0.772 | 0.614 |
| EfficientNet-B0 | 0.889 | 0.829 | 0.867 | 0.789 | 0.805 | 0.668 |
| ResNet18 | 0.901 | 0.835 | 0.863 | 0.800 | 0.822 | 0.662 |
| MobileNetV3-Small + strong aug | 0.890 | 0.831 | 0.869 | 0.786 | 0.792 | 0.676 |
| ResNet18 + strong aug | 0.901 | 0.826 | 0.863 | 0.805 | 0.816 | 0.644 |

CheXpert = 3,000-image sample. Baseline: 3 seeds (EfficientNet-B0: 1 seed);
strong augmentation: 2 seeds. Grad-CAM check: Cardiomegaly hit rate 88%, Effusion 33%.
