# 🚗 Car Evaluation Classification (Araç Değerlendirme Sınıflandırması)

This repository contains a **Machine Learning** project designed to classify the final acceptability or unacceptability of a car based on its six core attributes (buying price, maintenance cost, number of doors, passenger capacity, luggage size, and safety).

The project focuses on detailed data analysis, feature engineering, and classification model development using the popular **UCI Car Evaluation** dataset.

---

## 🇬🇧 English (English)

### 🌟 Project Goal and Algorithm Used

The main goal is to build a robust classification model that accurately predicts a car's suitability (evaluation class) for potential buyers or users based on its input attributes.

| Category | Detail |
| :--- | :--- |
| **Problem Type** | Multi-Class Classification |
| **Algorithm Used** | **Decision Tree Classifier** and Other Classifiers for Benchmarking |

Project objectives include: Data Preprocessing, Exploratory Data Analysis (EDA), Training various classification algorithms, and Evaluating the performance of the best model.

### 🛠️ Technologies Used

This project was developed using Python in a Jupyter Notebook environment:

* **Language:** Python
* **Environment:** Jupyter Notebook (`data.ipynb`)
* **Core Libraries:** Pandas, NumPy, Matplotlib/Seaborn, Scikit-learn (sklearn).

### 🗃️ Dataset

The dataset used is the famous **Car Evaluation Data Set**, sourced from the **UCI Machine Learning Repository**.

| Resource | Link |
| :--- | :--- |
| **Kaggle Dataset Link** | [Car Evaluation Data Set](https://www.kaggle.com/datasets/elikplim/car-evaluation-data-set/data) |
| **File in Repository** | `13-car_evaluation.csv` |

| Feature | Description |
| :--- | :--- |
| **Input Features** | `buying`, `maint`, `doors`, `persons`, `lug_boot`, `safety` |
| **Target (Class)** | Car acceptability evaluation (`unacc`, `acc`, `good`, `vgood`) |

### 🚀 Setup and Run

Follow these steps to run the project on your local machine:

1.  **Clone the Repository:**
    ```bash
    git clone [https://github.com/Tunahanclrr/CAR-EVALUATION-CLASSIFICATION.git](https://github.com/Tunahanclrr/CAR-EVALUATION-CLASSIFICATION.git)
    cd CAR-EVALUATION-CLASSIFICATION
    ```

2.  **Install Required Libraries:**
    ```bash
    pip install pandas numpy scikit-learn matplotlib seaborn jupyter
    ```

3.  **Run the Notebook:**
    ```bash
    jupyter notebook
    ```
    In the resulting web interface, select the `data.ipynb` file to sequentially run and review the data analysis and model training steps.

---
---

## 🇹🇷 Türkçe (Turkish)

### 🌟 Proje Amacı ve Kullanılan Algoritma

Temel amaç, girdi olarak verilen araç özelliklerini kullanarak, bir aracın potansiyel alıcılar veya kullanıcılar için uygunluğunu (değerlendirme sınıfını) doğru bir şekilde tahmin eden bir sınıflandırma modeli oluşturmaktır.

| Kategori | Detay |
| :--- | :--- |
| **Problem Tipi** | Çok Sınıflı Sınıflandırma (Multi-Class Classification) |
| **Kullanılan Algoritma** | **Karar Ağacı (Decision Tree Classifier)** ve Karşılaştırma Amaçlı Diğer Sınıflandırıcılar |

Proje hedefleri şunları içerir: Veri Ön İşleme, Keşifçi Veri Analizi (EDA), Çeşitli sınıflandırma algoritmalarını eğitme ve en iyi modelin performansını değerlendirme.

### 🛠️ Kullanılan Teknolojiler

Bu proje, bir Jupyter Notebook ortamında Python kullanılarak geliştirilmiştir:

* **Dil:** Python
* **Ortam:** Jupyter Notebook (`data.ipynb`)
* **Temel Kütüphaneler:** Pandas, NumPy, Matplotlib/Seaborn, Scikit-learn (sklearn).

### 🗃️ Veri Seti

Kullanılan veri seti, **UCI Machine Learning Repository**'den türetilmiş **Car Evaluation Data Set**'idir.

| Kaynak | Link |
| :--- | :--- |
| **Kaggle Veri Seti Linki** | [Car Evaluation Data Set](https://www.kaggle.com/datasets/elikplim/car-evaluation-data-set/data) |
| **Depodaki Dosya** | `13-car_evaluation.csv` |

| Özellik | Açıklama |
| :--- | :--- |
| **Girdi Özellikleri** | `buying`, `maint`, `doors`, `persons`, `lug_boot`, `safety` |
| **Hedef (Sınıf)** | Aracın kabul edilebilirlik değerlendirmesi (`unacc`, `acc`, `good`, `vgood`) |

### 🚀 Kurulum ve Çalıştırma

Projeyi yerel makinenizde çalıştırmak için aşağıdaki adımları takip edin:

1.  **Depoyu Klonlama:**
    ```bash
    git clone [https://github.com/Tunahanclrr/CAR-EVALUATION-CLASSIFICATION.git](https://github.com/Tunahanclrr/CAR-EVALUATION-CLASSIFICATION.git)
    cd CAR-EVALUATION-CLASSIFICATION
    ```

2.  **Gerekli Kütüphaneleri Yükleme:**
    ```bash
    pip install pandas numpy scikit-learn matplotlib seaborn jupyter
    ```

3.  **Notebook'u Çalıştırma:**
    ```bash
    jupyter notebook
    ```
    Açılan arayüzde `data.ipynb` dosyasını seçerek tüm analiz ve modelleme adımlarını sırasıyla çalıştırabilirsiniz.

---

### ✍️ Author & License (Yazar & Lisans)

* **Yazar/Author:** [Tunahanclrr](https://github.com/Tunahanclrr)
* **Lisans/License:** (Lütfen uygun bir lisans ekleyin / Please add a suitable license)
