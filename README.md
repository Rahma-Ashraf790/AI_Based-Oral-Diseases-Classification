# 🦷 Oral Disease Image Classification

An AI-based image classification system that identifies six common oral health conditions — **Calculus, Caries, Gingivitis, Mouth Ulcer, Tooth Discoloration, and Hypodontia** — from photos of the mouth and teeth. The repository includes the full model training workflow as well as an interactive web app for real-time predictions.

> ⚠️ **Disclaimer:** This project is built for educational and demonstration purposes only and should not be used as a substitute for a professional dental diagnosis.

---

## 📌 Overview

This project explores and compares multiple deep learning approaches for classifying oral diseases from images, with the strongest-performing model deployed as an interactive application.

Three different models were built and tested:

| Model | Approach | Notes |
|---|---|---|
| Custom CNN | Built and trained from scratch | A lightweight, multi-block network sized to fit the dataset |
| EfficientNetB0 | Transfer learning | Pretrained ImageNet backbone with a custom classifier head on top |
| ResNet50 | Transfer learning | Delivered the strongest results and was chosen for the deployed app |

---

## 🧠 Key Features

- **Data preparation:** The raw dataset was organized into separate training, validation, and test sets.
- **Data augmentation:** Techniques such as random rotation, translation, horizontal flipping, noise injection, and contrast adjustment were applied to improve generalization.
- **Handling class imbalance:** Oversampling was applied directly within the data pipeline; an initial attempt at class-weighting was dropped after it led to unstable training.
- **Hyperparameter tuning:** Learning rate and dropout values were tuned across all three architectures to find the best-performing configuration.
- **Model comparison:** Each architecture was evaluated on overall accuracy, model size, and per-class performance to select the best candidate for deployment.
- **Deployment:** A Gradio-based web app was built to allow single or batch image uploads, returning the top predicted conditions along with confidence scores.

---

## 🗂️ Project Structure

```
├── oral-diseases-image-classification.ipynb   # End-to-end training and evaluation pipeline
├── app.py                                      # Web app used for running predictions
├── best_model.keras                            # Final trained model used by the app
└── README.md
```

---

## ⚙️ Tech Stack

- TensorFlow / Keras — building and training the models
- ResNet50 / EfficientNetB0 — pretrained backbones used for transfer learning
- Gradio — interactive web interface for inference
- NumPy, Pandas, Matplotlib, Seaborn — data handling and visualization

---

## 🚀 Running the App

```bash
pip install gradio tensorflow pillow numpy
python app.py
```

Once running, upload one or more oral images through the interface to receive instant predictions along with confidence scores for the most likely conditions.

---

## 📊 Results

The ResNet50-based model outperformed both the custom CNN and EfficientNetB0, showing the clearest improvement on harder-to-classify categories once the class imbalance issue was addressed through oversampling.
