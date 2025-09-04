# CNN-based Medical Image Classification

## Overview
Convolutional Neural Network (CNN) for detecting anomalies in medical scans. Demonstrates end-to-end workflow: data prep, model training, evaluation, and inference.

## Tech Stack
Python · TensorFlow/Keras · OpenCV · NumPy · Pandas · Matplotlib

## Features
- Preprocessing: resize/normalize/augment
- CNN model with callbacks (EarlyStopping, ModelCheckpoint)
- Evaluation: Confusion Matrix, ROC-AUC, PR Curve
- Saved model + simple inference script

## Dataset
Use a public dataset like NIH Chest X-ray or Kaggle alternatives. Do **not** commit large data files—use links instead.

## Metrics (example placeholders — replace with your results)
- Accuracy: 0.94
- ROC-AUC: 0.96

## How to Run
```bash
pip install -r requirements.txt
jupyter notebook notebooks/cnn_medical_image_classification.ipynb
# or run a training script if you add one:
# python scripts/train.py
```
