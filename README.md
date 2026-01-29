# Iris Flower Classification using KNN

## 📌 Project Overview
Project ini adalah tugas akhir mata kuliah Data Mining. Tujuannya adalah membangun model Machine Learning untuk mengklasifikasikan spesies bunga Iris (*Setosa, Versicolor, Virginica*) berdasarkan fitur morfologi (panjang dan lebar sepal/petal).

Model ini dibangun menggunakan algoritma **K-Nearest Neighbors (KNN)** dan mencapai akurasi **100%** pada data uji.

## 📂 Dataset
Dataset yang digunakan adalah **Iris Dataset** publik dari UCI Machine Learning Repository.
- **Sumber:** [Kaggle - Iris Species](https://www.kaggle.com/uciml/iris)
- **Jumlah Data:** 150 baris
- **Fitur:** Sepal Length, Sepal Width, Petal Length, Petal Width
- **Target:** Species (Setosa, Versicolor, Virginica)

## 🛠️ Tech Stack
- **Language:** Python
- **Libraries:** Pandas, NumPy, Scikit-Learn, Matplotlib, Seaborn
- **Algorithm:** K-Nearest Neighbors (KNN) with `k=3`

## 📊 Model Performance
Evaluasi dilakukan menggunakan 20% data testing (30 sampel).
- **Accuracy:** 100%
- **Precision:** 1.00
- **Recall:** 1.00
- **F1-Score:** 1.00

## 🚀 How to Use the Model
Untuk menggunakan model ini pada data baru, Anda bisa menggunakan kode Python berikut:

```python
import joblib
import numpy as np

# 1. Load Model
model = joblib.load('iris_knn_model.pkl')

# 2. Data Baru (Contoh: Sepal Length=5.1, Sepal Width=3.5, Petal Length=1.4, Petal Width=0.2)
new_data = np.array([[5.1, 3.5, 1.4, 0.2]])

# 3. Prediksi
prediction = model.predict(new_data)
print(f"Prediksi Spesies: {prediction[0]}")
