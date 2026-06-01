VERİ MADENCİLİĞİ DERSİ DÖNEM ÖDEVİ
Konu: Telco Müşteri Kaybı (Churn) Analizi ve Tahminleme

Araç: Orange Data Mining Tool

<img width="1407" height="600" alt="image" src="https://github.com/user-attachments/assets/794006bb-6894-4283-97aa-74882e5582d4" />

Veri seti Orange içerisine yüklenmiştir.
Veri yapısı Data Table üzerinden incelenmiştir.
Eksik değerler Impute aracı kullanılarak doldurulmuştur.

Distributions widget'ı kullanılarak müşteri özelliklerinin dağılımları incelenmiştir.
<img width="1617" height="996" alt="image" src="https://github.com/user-attachments/assets/07d17dc4-53b7-400e-9df5-1b045e68599d" />

Scatter Plot ile değişkenler arasındaki ilişkiler analiz edilmiştir.
<img width="1638" height="971" alt="image" src="https://github.com/user-attachments/assets/d16d63ac-7154-41a7-83dd-141e61148644" />

Elde edilen bulgular: 
Aylık sözleşmeye sahip müşterilerin churn oranı daha yüksektir.
Uzun süreli abonelik süresine (tenure) sahip müşterilerin şirkette kalma olasılığı daha fazladır.

Data Sampler aracı kullanılarak veri seti:
%80 Eğitim Verisi (Training)
%20 Test Verisi (Testing) 
olarak ayırılmıştır.

Projede aşağıdaki makine öğrenmesi algoritmaları uygulanmıştır:
-Logistic regression
-Random forest
-Decision tree

Modeller Test & Score widget'ı ile değerlendirilmiştir.

<img width="189" height="94" alt="image" src="https://github.com/user-attachments/assets/448d41d1-e9c8-4b30-8e0a-89b76b81d029" />


Değerlendirmede kullanılan metrikler:

AUC (Area Under Curve)
CA (Classification Accuracy)

Random forest modeli en yüksek AUC ve doğruluk oranına sahiptir.

En başarılı model için Confusion Matrix çıktısı incelenmiştir.

<img width="409" height="183" alt="image" src="https://github.com/user-attachments/assets/a0b71003-4107-444e-b563-30b79d1aa0d0" />
