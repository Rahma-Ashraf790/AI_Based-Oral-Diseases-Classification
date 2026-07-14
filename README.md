# 🔬 AI-Based Oral Diseases Classification

A deep learning system that classifies oral diseases from images into six categories: **Calculus, Caries, Gingivitis, Mouth Ulcer, Tooth Discoloration, and Hypodontia**. The project includes a complete training pipeline along with an interactive web demo for real-time predictions.

---

## 🎯 Project Goal

The goal of this project is to compare several deep learning architectures for oral disease classification and deploy the best-performing one as an interactive application.

Three models were trained and evaluated:

| Model | Type | Notes |
|---|---|---|
| Custom CNN | Trained from scratch | A lightweight architecture with a small number of convolutional blocks, sized for the dataset |
| EfficientNetB0 | Transfer learning | Pretrained ImageNet base with a custom classification head — best performing model, used in the final app |
| ResNet50 | Transfer learning | Pretrained ImageNet base with a custom classification head |

---

## ✨ Highlights

- **Data preparation:** The dataset was split into training, validation, and test sets before preprocessing.
- **Data augmentation:** Random rotation, translation, horizontal flip, Gaussian noise, and contrast adjustment were applied to improve generalization.
- **Hyperparameter tuning:** Learning rate and dropout rate were tuned for each of the three architectures.
- **Model comparison:** Models were evaluated on accuracy, parameter count, and per-class performance.
- **Deployment:** An interactive Gradio web app was built, supporting single or batch image uploads with prediction results and confidence scores.

---

## 📁 Project Structure

```
├── Oral Diseases Image Classification.ipynb   # Full training & evaluation pipeline
├── main.py                                    # Gradio web app for inference
├── best_efficientnet.keras                    # Trained EfficientNetB0 model (used in app)
└── README.md
```

---

## 🛠️ Built With

- TensorFlow / Keras — model building & training
- EfficientNetB0 / ResNet50 — transfer learning backbones
- Gradio — interactive web interface
- NumPy, Pandas, Matplotlib, Seaborn — data processing & visualization

---

## ▶️ How to Run

```bash
pip install gradio tensorflow pillow numpy
python main.py
```

Then upload one or more oral images to get instant predictions with confidence scores for the possible conditions.

---

## 🏁 Results

The EfficientNetB0 model outperformed both the custom CNN and ResNet50, particularly on the harder-to-classify categories, after class imbalance was addressed through oversampling.

