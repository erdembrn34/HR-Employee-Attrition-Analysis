# HR Employee Attrition Analysis

## Proje Amacı

Bu proje, IBM HR Analytics Employee Attrition veri seti kullanılarak çalışanların işten ayrılma riskini analiz etmeyi ve tahmin etmeyi amaçlamaktadır. Amaç, HR yöneticilerine veri odaklı içgörüler sunarak çalışan kaybını azaltmaktır.

## Veri Seti

* Kaynak: Kaggle (IBM HR Analytics Employee Attrition Dataset)
* Özellikler:

  * Demografik bilgiler: Yaş, Cinsiyet, Department, JobLevel vs.
  * İşle ilgili bilgiler: JobSatisfaction, PerformanceRating, OverTime, WorkLifeBalance vs.
  * Hedef değişken: `Attrition` (0 = Kalacak, 1 = Ayrılacak)

## Proje Adımları

### 1. Veri Temizleme ve Ön İşleme

* Kategorik değişkenler Label Encoding ile sayısal hâle getirildi.
* Veri seti train/test olarak %80/%20 oranında bölündü.
* Özellikler StandardScaler ile ölçeklendirildi.

### 2. Temel Analiz ve Görselleştirme

* `Attrition` dağılımı ve departman bazlı ayrılma analizi yapıldı.
* Korelasyon matrisi ile önemli özellikler incelendi.

### 3. Modelleme

* Random Forest Classifier ile işten ayrılma tahmini yapıldı.
* Model doğruluğu ve performansı ölçüldü (Accuracy, Classification Report, Confusion Matrix).

### 4. SHAP Analizi

* Modelin tahminlerini yorumlamak için SHAP kullanıldı.
* Feature importance ve hangi özelliklerin işten ayrılmayı en çok etkilediği görselleştirildi.
* Dependence plot ile önemli özellik etkileşimleri incelendi (JobLevel & JobSatisfaction).

### 5. Risk Analizi

* İşten ayrılma olasılığı yüksek 10 çalışan belirlendi.
* Departman bazlı ortalama risk analizi ile hangi departmanların daha yüksek risk taşıdığı görselleştirildi.
* Performance vs Job Satisfaction vs Risk scatter plot ile yüksek riskli çalışanlar daha iyi analiz edildi.

## İçgörüler (Insights)

* İş yükü ve çalışan memnuniyeti, attrition riskini en çok etkileyen faktörlerdir.
* Bazı departmanlar diğerlerine göre daha yüksek risk taşımaktadır.
* Üst yönetim, yüksek riskli çalışanlar için aksiyon planları geliştirebilir.

## Görselleştirmeler

* SHAP summary plot: Önemli özellikler ve etkileri
* Departman bazlı risk bar chart
* Performance vs Job Satisfaction scatter plot
* Top 10 riskli çalışan tablosu
* SHAP dependence plot (JobLevel & JobSatisfaction)

## Teknik Detaylar

* Python, Jupyter Notebook
* Kütüphaneler: pandas, numpy, matplotlib, seaborn, scikit-learn, shap
* Model: RandomForestClassifier

