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
