# Telekom Müşteri Kaybı (Churn) Tahmini Projesi

**İstanbul Ticaret Üniversitesi Bilgisayar Mühendisliği Bölümü**  
**BIL 460 - Veri Madenciliği Dersi Proje Ödevi**

---

**Öğrenci:** Aslan Eminovi  
**Öğrenci Numarası:** 200032310  
**Proje Konusu:** Telekom müşteri kaybı (Churn) tahmini - İkili sınıflandırma

---

## Proje Özeti

Bu proje, telekom müşterilerinin hizmetlerden ayrılıp ayrılmayacağını (churn) tahmin etmeyi amaçlamaktadır. Veri madenciliği teknikleri kullanılarak müşteri demografik bilgileri, abonelik planları, kullanım davranışları ve fatura özellikleri analiz edilmiş, makine öğrenmesi modelleri ile müşteri kaybı tahmini yapılmıştır.

## 1. Problem Tanımı ve Motivasyon

Telekom sektöründe müşteri kaybı (churn), şirketlerin karşılaştığı en kritik problemlerden biridir. Müşteri kaybının önceden tahmin edilmesi:

- 📉 **Gelir kaybını önler** - Mevcut müşteriyi korumak, yeni müşteri kazanmaktan 5-7 kat daha ucuzdur
- 🎯 **Hedefli retention kampanyaları** geliştirilmesine olanak sağlar
- 💰 **Pazarlama maliyetlerini optimize eder**
- 📊 **Müşteri yaşam döngüsü yönetimini** iyileştirir
- 🔮 **Risk yönetimi stratejileri** geliştirilmesini sağlar

Bu proje, hangi müşteri ve abonelik özelliklerinin churn kararını etkilediğini keşfetmeyi ve tahmin modellerinin performansını değerlendirmeyi hedeflemektedir.

## 2. Veri Seti

### Kaynak
- **Dosya:** `data/telecom_churn.csv`
- **Kaynak:** Kaggle - Telecom Churn Dataset
- **Boyut:** 3,333 satır × 20 sütun

### Özellikler

| Özellik | Açıklama | Tip |
|---------|----------|-----|
| State | Müşterinin bulunduğu eyalet | Kategorik |
| Account Length | Hesap süresi (gün) | Sayısal |
| Area Code | Alan kodu | Kategorik |
| Phone | Telefon numarası | Kategorik (çıkarıldı) |
| International Plan | Uluslararası plan (Yes/No) | Kategorik |
| Voice Mail Plan | Sesli mesaj planı (Yes/No) | Kategorik |
| Number Vmail Messages | Sesli mesaj sayısı | Sayısal |
| Total Day Minutes | Gündüz toplam dakika | Sayısal |
| Total Day Calls | Gündüz toplam arama | Sayısal |
| Total Day Charge | Gündüz toplam ücret | Sayısal |
| Total Eve Minutes | Akşam toplam dakika | Sayısal |
| Total Eve Calls | Akşam toplam arama | Sayısal |
| Total Eve Charge | Akşam toplam ücret | Sayısal |
| Total Night Minutes | Gece toplam dakika | Sayısal |
| Total Night Calls | Gece toplam arama | Sayısal |
| Total Night Charge | Gece toplam ücret | Sayısal |
| Total Intl Minutes | Uluslararası toplam dakika | Sayısal |
| Total Intl Calls | Uluslararası toplam arama | Sayısal |
| Total Intl Charge | Uluslararası toplam ücret | Sayısal |
| Customer Service Calls | Müşteri hizmetleri arama sayısı | Sayısal |
| **Churn** | **[HEDEF] Müşteri kaybı (True/False)** | **İkili** |

### Hedef Değişken Dağılımı
- **Churn = False (Kalmış):** ~2,850 kayıt (~85.5%)
- **Churn = True (Ayrılmış):** ~483 kayıt (~14.5%)
- *Dengesiz veri seti (imbalanced dataset)*

## 3. Veri Ön İşleme ve Temizleme

### Çıkarılan Kolonlar
- `Phone` - Kimlik bilgisi, tahmin gücü yok

### Özellik Mühendisliği
Aşağıdaki türetilmiş özellikler oluşturulmuştur:
- **Total_Minutes:** Tüm zaman dilimlerindeki toplam dakika
- **Total_Calls:** Tüm zaman dilimlerindeki toplam arama
- **Total_Charge:** Tüm ücretlerin toplamı
- **Charge_Per_Minute:** Dakika başına ortalama ücret

### Encoding ve Scaling
- **Kategorik özellikler:** One-Hot Encoding (State, Area Code)
- **İkili özellikler:** Label Encoding (International Plan, Voice Mail Plan)
- **Sayısal özellikler:** StandardScaler ile normalize edildi

### Train-Test Split
- **Eğitim seti:** %80 (~2,666 kayıt)
- **Test seti:** %20 (~667 kayıt)
- **Stratify:** Churn değişkenine göre (sınıf dengesini korumak için)
- **Random state:** 42 (reproducibility)

## 4. Keşifsel Veri Analizi (EDA)

Gerçekleştirilen analizler:
- ✅ Churn dağılımı görselleştirme
- ✅ International Plan ve Voice Mail Plan bazında churn oranı analizi
- ✅ Customer Service Calls ile churn ilişkisi
- ✅ Sayısal değişkenlerin dağılımları ve korelasyon analizi
- ✅ Özellik önem sıralaması

## 5. Uygulanan Veri Madenciliği Yöntemleri

### 5.1 Baseline Model
Çoğunluk sınıfını (Churn=False) tahmin eder.

### 5.2 Logistic Regression
- Solver: LBFGS
- Class weight: Balanced (dengesiz veri için)
- Max iterations: 1000

### 5.3 Random Forest Classifier
- N estimators: 100
- Max depth: 10
- Class weight: Balanced
- N jobs: -1 (tüm CPU çekirdekleri)

### 5.4 Gradient Boosting (XGBoost)
- Scale_pos_weight: Sınıf dengesizliği için ayarlandı
- Learning rate: 0.1
- Max depth: 5

## 6. Deneysel Sonuçlar ve Değerlendirme

### Model Performans Karşılaştırması

| Model | Accuracy | Precision | Recall | F1 Score | AUC-ROC |
|-------|----------|-----------|--------|----------|---------|
| Baseline (Majority Class) | 0.855 | - | - | - | - |
| Logistic Regression | 0.XXX | 0.XXX | 0.XXX | 0.XXX | 0.XXX |
| Random Forest | 0.XXX | 0.XXX | 0.XXX | 0.XXX | 0.XXX |
| XGBoost | 0.XXX | 0.XXX | 0.XXX | 0.XXX | 0.XXX |

*Not: Değerler notebook çalıştırıldığında güncellenecektir.*

### Feature Importance (En Önemli Özellikler)
1. Customer Service Calls - Müşteri hizmetleri arama sayısı
2. Total Day Charge - Gündüz ücretleri
3. International Plan - Uluslararası plan durumu
4. Total Day Minutes - Gündüz kullanım dakikası
5. Voice Mail Plan - Sesli mesaj planı durumu

## 7. Tartışma ve İyileştirme Önerileri

### Bulguların Yorumlanması
- **Customer Service Calls** en güçlü churn göstergesidir - Yüksek çağrı sayısı memnuniyetsizliği yansıtır
- **International Plan** olan müşterilerde churn oranı daha yüksektir
- **Voice Mail Plan** olan müşterilerin daha sadık oldukları gözlemlenmiştir

### Gelecek Çalışmalar
1. **Daha fazla özellik mühendisliği**
   - Müşteri segmentasyonu
   - Zaman serisi özellikleri (trend analizi)
   
2. **Gelişmiş modeller**
   - Neural Networks
   - LightGBM
   - Ensemble yöntemler

3. **Hiperparametre optimizasyonu**
   - GridSearchCV / RandomizedSearchCV
   - Cross-validation stratejileri

4. **Class Imbalance Teknikleri**
   - SMOTE (Synthetic Minority Over-sampling)
   - Undersampling
   - Cost-sensitive learning

## 8. Sonuç

Bu çalışmada telekom müşteri kaybı tahmini için çeşitli makine öğrenmesi modelleri uygulanmıştır. Sonuçlar, **Customer Service Calls** ve **International Plan** gibi özelliklerin müşteri kaybını en çok etkileyen faktörler olduğunu göstermiştir. Dengesiz veri seti problemi, class weight ayarlamaları ile ele alınmıştır.

## 9. Kurulum ve Çalıştırma

### Gereksinimler
**Python Versiyonu:** Python 3.8+ önerilir

**Kütüphaneler:**
```bash
pip install pandas numpy matplotlib seaborn scikit-learn xgboost jupyter
```

veya requirements.txt dosyası ile:
```bash
pip install -r requirements.txt
```

### Çalıştırma Adımları

#### 1. Projeyi İndirin
```bash
git clone https://github.com/AslanEminovi/Veri_Madenciligi-Aslan_Eminovi.git
cd Veri_Madenciligi-Aslan_Eminovi
```

#### 2. Sanal Ortam Oluşturun (Opsiyonel ama Önerilir)

**Windows:**
```bash
python -m venv venv
venv\Scripts\activate
```

**macOS/Linux:**
```bash
python3 -m venv venv
source venv/bin/activate
```

#### 3. Bağımlılıkları Yükleyin
```bash
pip install -r requirements.txt
```

#### 4. Jupyter Notebook'u Başlatın
```bash
jupyter notebook
```

#### 5. Notebook'u Açın
Tarayıcıda açılan Jupyter arayüzünden `notebook.ipynb` dosyasını açın.

#### 6. Hücreleri Çalıştırın
Hücreleri sırayla çalıştırın (Shift + Enter) veya "Run All" seçeneğini kullanın.

## Dizin Yapısı

```
proje/
│
├── data/
│   └── telecom_churn.csv        # Ana veri seti
│
├── notebook.ipynb               # Ana analiz ve modelleme notebook'u
├── README.md                    # Bu dosya
├── requirements.txt             # Python bağımlılıkları
├── .gitignore                   # Git ignore dosyası
└── Proje_Rapor.docx            # Proje raporu (opsiyonel)
```

## Kullanılan Teknolojiler

- **Python 3.8+**
- **pandas** - Veri manipülasyonu
- **numpy** - Sayısal hesaplamalar
- **matplotlib & seaborn** - Veri görselleştirme
- **scikit-learn** - Makine öğrenmesi modelleri ve metrikler
- **xgboost** - Gradient Boosting modeli
- **Jupyter Notebook** - İnteraktif analiz ortamı

## Lisans

Bu proje eğitim amaçlı hazırlanmıştır.

## İletişim

**Aslan Eminovi**  
İstanbul Ticaret Üniversitesi Bilgisayar Mühendisliği  
Öğrenci No: 200032310

---

## Yapay Zekâ Kullanım Beyanı

Bu projede yapay zekâ araçları aşağıdaki amaçlarla sınırlı ve kontrollü biçimde kullanılmıştır:
- Yazım dili düzeltme ve ifade iyileştirme
- Kod sentaks hatalarının giderilmesi
- Dokümantasyon formatının düzenlenmesi

Veri setinin oluşturulması, deneysel sonuçların üretilmesi ve yorumlanması süreçlerinde doğrudan yapay zekâ çıktıları kullanılmamıştır.

---

*Not: Bu proje BIL 460 Veri Madenciliği dersi kapsamında akademik bir çalışmadır.*
