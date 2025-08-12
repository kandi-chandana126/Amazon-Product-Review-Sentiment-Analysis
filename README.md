# 🛍️ Amazon Product Review Classifier  
**DistilBERT + Focal Loss + Gradio UI**

![Python](https://img.shields.io/badge/Python-3.8%2B-blue)
![Transformers](https://img.shields.io/badge/HuggingFace-Transformers-orange)
![Gradio](https://img.shields.io/badge/UI-Gradio-green)
![License](https://img.shields.io/badge/License-MIT-green)

---

## 📖 Overview
This project is a **Sentiment Analysis model** for Amazon product reviews using **DistilBERT** fine-tuning with **Focal Loss** to handle class imbalance.  
It classifies reviews into three categories:
- **Positive** 😀
- **Neutral** 😐
- **Negative** 😡

The model is served through a **Gradio web interface**, making it easy to test with custom inputs.

---

## ✨ Features
- ✅ **DistilBERT** fine-tuned for Amazon reviews
- ✅ **Focal Loss** for better handling of class imbalance
- ✅ Balanced dataset sampling
- ✅ Custom **LabelEncoder** for label mapping
- ✅ **Gradio UI** for interactive predictions
- ✅ Save & reload model + tokenizer for inference

---

## 📂 Dataset
- **Path**: `/content/AmazonProductReviews_1000_balanced_complex.csv`
- **Columns**:
  - `review` – Review text
  - `sentiment` – Sentiment label (`positive`, `neutral`, `negative`)
- Dataset is **balanced to equal samples per class** (200 per label in this code).

---

## 🛠 Installation
```bash
git clone https://github.com/yourusername/amazon-product-review-classifier.git
cd amazon-product-review-classifier
pip install -r requirements.txt

