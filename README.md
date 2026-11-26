# Sahte ve Gerçek Haber Sınıflandırma (Fake News Classification)

Bu proje, haber metinlerini doğal dil işleme ön adımları ve **TF-IDF** vektörleştirme ile sayısallaştırarak temel makine öğrenmesi algoritmalarıyla **gerçek (1)** veya **sahte (0)** olarak sınıflandırmak amacıyla geliştirilmiştir.

## Projenin Amacı

`WELFake_Dataset.csv` veri seti üzerinde metin temizleme, özellik çıkarma ve sınıflandırma modellerinin uygulanması; elde edilen sonuçların **Accuracy**, **Precision**, **Recall**, **F1-Score** metrikleri ve **Confusion Matrix** üzerinden karşılaştırılması amaçlanmıştır.

## Veri Seti ve Ön İşleme

- **Veri Seti:** `WELFake_Dataset.csv` (çalışmada hız ve denge için `%20` örnekleme ile **14.427** satır kullanılmıştır).
- **Metin Temizleme:** Küçük harfe çevirme, URL temizleme, yalnızca alfabetik karakter ve boşluk bırakma, İngilizce `stopwords` filtreleme.
- **Özellik Çıkarma:** `TfidfVectorizer(max_features=5000)` ile eğitim (`%80`) ve test (`%20`) setlerinin dönüştürülmesi.

## Kullanılan Teknolojiler

- Python
- Pandas, NumPy
- NLTK, Scikit-learn
- Matplotlib, Seaborn
- Jupyter Notebook

## Kullanılan Modeller

Projede aşağıdaki sınıflandırma algoritmaları eğitilmiş ve test seti üzerinde karşılaştırılmıştır:

- Logistic Regression
- Passive Aggressive Classifier
- Multinomial Naive Bayes
- Random Forest Classifier

## Deney Sonuçları

Test seti (**2.886** örnek) üzerindeki performans sonuçları:

| Model | Accuracy | Precision | Recall | F1-Score |
| :--- | :---: | :---: | :---: | :---: |
| **Logistic Regression** | **0.9293** | **0.9247** | **0.9362** | **0.9304** |
| Passive Aggressive | 0.9252 | 0.9259 | 0.9259 | 0.9259 |
| Random Forest | 0.9203 | 0.9159 | 0.9272 | 0.9216 |
| Naive Bayes | 0.8389 | 0.8276 | 0.8600 | 0.8435 |

### En İyi Model Confusion Matrix (`Logistic Regression`)

| | Tahmin 0 (Fake) | Tahmin 1 (Real) |
| :--- | :---: | :---: |
| **Gerçek 0 (Fake)** | 1321 | 108 |
| **Gerçek 1 (Real)** | 108 | 1349 |

## Proje İçeriği

- `makine öğrenmesi sunum.ipynb` — Veri ön işleme, model eğitimi ve değerlendirme kodları
- `Fake News Sunumu 2.pptx` — Proje sunum dosyası

## Not

Bu çalışma eğitim ve akademik ödev amacıyla hazırlanmış temel düzeyde bir makine öğrenmesi uygulamasıdır.
