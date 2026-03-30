# 🧠 Cats vs Dogs Classification using Transfer Learning (MobileNetV2)

## 🚀 Overview

This project implements an image classification model using **Transfer Learning** with a pretrained **MobileNetV2** architecture to classify images of cats and dogs.

The project demonstrates a complete deep learning pipeline including:

* Data cleaning
* Data preprocessing
* Transfer learning
* Fine-tuning
* Model optimization

---

## 📊 Dataset

* **Dataset:** Cats vs Dogs (Microsoft)
* **Total Images:** ~25,000
* **Classes:**

  * Cat 🐱
  * Dog 🐶

### ⚠️ Note:

* Dataset contains some **corrupted images**
* These were handled using:

  * Data cleaning (PIL verification)
  * Error handling (`ignore_errors()`)

---

## 🧠 Model Architecture

### 🔹 Base Model

* **MobileNetV2 (Pretrained on ImageNet)**
* Used as feature extractor

### 🔹 Custom Layers

* GlobalAveragePooling
* Batch Normalization
* Dense (128 units, ReLU)
* Dropout (0.5)
* Output layer (Sigmoid)

---

## ⚙️ Techniques Used

### 🔹 Data Preprocessing

* Image resizing (160×160)
* Normalization handled internally

### 🔹 Data Augmentation

* Random Flip
* Random Rotation
* Random Zoom

### 🔹 Training Strategy

#### Phase 1 — Frozen Base Model

* Base model frozen
* Only top layers trained

#### Phase 2 — Fine-Tuning

* Unfroze last layers of MobileNetV2
* Low learning rate training

---

## 📈 Results

| Phase                      | Accuracy       |
| -------------------------- | -------------- |
| Transfer Learning (Frozen) | ~81–82%        |
| Fine-Tuned Model           | **~85–86% 🚀** |

---

## 💡 Key Learnings

* Transfer learning significantly reduces training time
* Pretrained models capture powerful image features
* Fine-tuning improves performance by adapting to specific tasks
* Data cleaning is critical for real-world datasets
* Learning rate and number of trainable layers affect performance

---

## 🛠️ Tech Stack

* Python 🐍
* TensorFlow / Keras
* NumPy
* PIL (for data cleaning)

---

## 📁 Project Structure

```
Cats-vs-Dogs-Transfer-Learning/
│
├── notebooks/
├── models/
├── dataset/
├── results/
└── README.md
```

---

## 🚀 Future Improvements

* Try ResNet50 / EfficientNet
* Hyperparameter tuning
* Add confusion matrix & classification report
* Deploy using Flask/Django
* Convert model to TensorFlow Lite

---

## 🙌 Conclusion

This project demonstrates a real-world application of **Transfer Learning**, achieving high accuracy with minimal training time by leveraging pretrained models and fine-tuning techniques.

---

## ⭐ If you found this useful

Give it a ⭐ and feel free to connect!
