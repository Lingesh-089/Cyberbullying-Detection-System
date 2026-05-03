# 🧠 Cyberbullying Detection System (NLP + ML)

A web-based **cyberbullying detection system** that analyzes user input text and classifies it as harmful or non-harmful using machine learning and natural language processing.

---

## 🚀 Overview

This project uses **TF-IDF vectorization** and trained machine learning models to detect cyberbullying in text.
A simple **Flask web interface** allows users to input text and get predictions in real time.

---

## ✨ Features

* 🔍 Real-time text classification
* 🧠 Machine learning-based prediction (SVM / Logistic Regression / etc.)
* 🧹 Custom stopword removal (supports Hinglish + English)
* 🌐 Simple web interface using Flask
* ⚡ Fast and lightweight execution

---

## 🧠 How It Works

1. User enters text in the web interface
2. Text is preprocessed using custom stopwords
3. Text is converted into numerical features using **TF-IDF**
4. The trained ML model predicts whether the text is:

   * Harmful (Cyberbullying)
   * Non-harmful

---

## 🛠️ Tech Stack

* **Python**
* **Flask**
* **Scikit-learn**
* **TF-IDF Vectorization**
* **Pickle (Model Storage)**
* **HTML (Frontend Templates)**

---

## 📂 Project Structure

```plaintext id="structure1"
project/
│
├── app.py
├── stopwords.txt
├── tfidfvectorizer.pkl
├── LinearSVC.pkl   (or your model file)
├── dataset.csv
├── Cyber Bulling Detection Using Python.ipynb
│
└── templates/
    └── index.html
```

---

## ▶️ How to Run

### ✅ Step 1: Install Dependencies

```bash id="install1"
pip install flask scikit-learn
```

---

### ✅ Step 2: Run the Application

```bash id="run1"
python app.py
```

---

### ✅ Step 3: Open in Browser

```id="browser1"
http://127.0.0.1:5000/
```

---

### ⚠️ Important Notes

* Make sure all `.pkl` files are in the same folder as `app.py`
* Ensure `templates/index.html` exists
* Allow the Flask server to run without interruption

---

## 🎯 Example Usage

* Input: `"You are so stupid"` → Prediction: **Harmful**
* Input: `"Have a nice day!"` → Prediction: **Non-harmful**

---

## 📊 Models Used

* Linear SVM
* Logistic Regression
* Naive Bayes
* Decision Tree
* Ensemble Models

*(Best performing model used for final prediction)*

---

## 🔥 Highlights

* End-to-end ML pipeline (data → model → deployment)
* Real-time inference using Flask
* Custom preprocessing for better accuracy
* Beginner-friendly yet practical NLP project

---

## 🧪 Future Improvements

* Deep learning (LSTM / Transformers)
* Real-time API deployment
* Multi-language support
* Integration with social media platforms

---

## 📄 License

MIT License


