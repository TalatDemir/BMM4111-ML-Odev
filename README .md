# BMM4111 Makine Öğrenmesi — Dönem Ödevi (F26)

### Bir veri kümesi, üç problem: sınıflandırma · regresyon · kümeleme

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/TalatDemir/BMM4111-ML-Odev/blob/main/ThreeMission_Steel_Data.ipynb)

**Talat Demir** · Balıkesir Üniversitesi, Bilgisayar Mühendisliği Bölümü

---

## Proje hakkında

Bu çalışmada bir çelik fabrikasının enerji verisi kullanılarak aynı veri kümesinden üç farklı makine öğrenmesi problemi kuruldu. Satırlar üç görevde de aynı; değişen tek şey sorulan soru:

| Görev | Sorulan soru | Hedef (y) | Türü |
|---|---|---|---|
| **Sınıflandırma** | Fabrika şu an hangi yük seviyesinde? | `Load_Type` (Light / Medium / Maximum) | Kategorik |
| **Regresyon** | Bu 15 dakikada kaç kWh enerji harcanacak? | `Usage_kWh` | Sürekli sayısal |
| **Kümeleme** | Fabrikanın kendiliğinden oluşan çalışma düzenleri neler? | Hedef yok | Gözetimsiz |

Her görevde önce bir **baseline** (hiçbir şey öğrenmeyen kıyas modeli) kuruldu. Ardından birden fazla algoritma denendi ve her algoritmada bir hiperparametre değiştirilerek etkisi yorumlandı. Model seçimi yalnız eğitim kümesinde **5 katlı çapraz doğrulamayla** yapıldı; test kümesi yalnız en sonda kullanıldı.

## Veri kümesi

**Steel Industry Energy Consumption** — UCI Machine Learning Repository (ID 851)

- **Kaynak:** https://archive.ics.uci.edu/dataset/851/steel+industry+energy+consumption
- **DOI:** https://doi.org/10.24432/C52G8C · **Lisans:** CC BY 4.0
- **Atıf:** V E, S., Shin, C. ve Cho, Y. (2021). *Steel Industry Energy Consumption* [Veri kümesi]. UCI Machine Learning Repository.

Güney Kore'deki DAEWOO Steel fabrikasının (Gwangyang) 2018 yılı boyunca **15 dakikada bir** kaydedilen enerji ölçümleri: **35.040 gözlem, 11 sütun**, eksik değer yok.

| Sütun | Anlamı | Kullanımı |
|---|---|---|
| `Usage_kWh` | 15 dakikada harcanan enerji (kWh) | Regresyon hedefi |
| `Load_Type` | Yük tipi: Light / Medium / Maximum | Sınıflandırma hedefi |
| `Lagging_Current_Reactive.Power_kVarh` | Geri (endüktif) reaktif enerji | Özellik |
| `Leading_Current_Reactive_Power_kVarh` | İleri (kapasitif) reaktif enerji | Özellik |
| `NSM` | Gece yarısından beri geçen saniye (günün saati) | Özellik |
| `WeekStatus`, `Day_of_week` | Hafta içi / sonu, haftanın günü | Özellik |
| `date` | Ölçüm zamanı | Ay bilgisi türetmek için |
| `CO2(tCO2)`, `Lagging/Leading_Current_Power_Factor` | Tüketimden hesaplanan değerler | **Çıkarıldı** (veri sızıntısı) |

> Veri dosyası depoda bulunmaz. Defter çalışırken veri UCI'den otomatik olarak indirilir ve doğru yüklendiği otomatik kontrollerle doğrulanır.

## Sonuçlar

| Görev | Seçilen model | Test sonucu | Baseline |
|---|---|---|---|
| Sınıflandırma | Karar Ağacı (`max_depth = 16`) | macro-F1 **0,966** · accuracy 0,965 | macro-F1 0,227 |
| Regresyon | Histogram Gradient Boosting (`learning_rate = 0,1`) | RMSE **6,50 kWh** · R² 0,962 | RMSE 33,17 kWh |
| Kümeleme | K-Means, **k = 9** (silhouette ile seçildi) | silhouette **0,421** | — |

**Denenen algoritmalar**
- **Sınıflandırma:** Lojistik Regresyon, Karar Ağacı (+ GridSearchCV), Random Forest, Yapay Sinir Ağı (MLP), SVM.
- **Regresyon:** Doğrusal ve polinom regresyon, Karar Ağacı, Random Forest, Histogram Gradient Boosting, Yapay Sinir Ağı (MLP).
- **Kümeleme:** K-Means (ölçeksiz ve ölçekli), dirsek yöntemi ve silhouette ile küme sayısı seçimi.

## Nasıl çalıştırılır?

### Seçenek 1 — Google Colab (önerilen, kurulum gerektirmez)

1. Bu sayfanın en üstündeki **Open in Colab** düğmesine tıklayın. Defter Colab'da açılır.
2. Google hesabınızla giriş yapın (gerekirse).
3. Üst menüden **Runtime → Run all** (Çalışma zamanı → Tümünü çalıştır) seçin.
4. "Bu defter Google tarafından yazılmadı" uyarısı çıkarsa **Run anyway** (Yine de çalıştır) deyin.
5. Defter yukarıdan aşağıya kendi kendine çalışır. Toplam süre Colab'da yaklaşık **5–10 dakikadır**. En uzun süren kısımlar Random Forest, SVM ve GridSearchCV.

Çalıştırma bitince tüm tablolar, grafikler ve yorumlar hücrelerin altında görünür. Seed sabit olduğu için sonuçlar bu sayfadaki değerlerle aynı çıkar.

### Seçenek 2 — Kendi bilgisayarınızda

Python 3.10 veya üzeri gerekir.

```bash
git clone https://github.com/TalatDemir/BMM4111-ML-Odev.git
cd BMM4111-ML-Odev
pip install -r requirements.txt jupyter
jupyter notebook ThreeMission_Steel_Data.ipynb
```

Açılan defterde **Kernel → Restart & Run All** seçin.

### Veri indirilemezse

Defter veriyi sırayla şu yollarla almaya çalışır: (1) klasördeki `Steel_industry_data.csv` dosyası, (2) `ucimlrepo` paketi, (3) UCI'den doğrudan zip indirme. İnternet bağlantısı yoksa ya da UCI erişilemiyorsa, veri dosyasını [UCI sayfasından](https://archive.ics.uci.edu/dataset/851/steel+industry+energy+consumption) indirip `Steel_industry_data.csv` adıyla defterle aynı klasöre koyun. Colab'da bu dosyayı sol paneldeki **Dosyalar** bölümüne yüklemeniz yeterli.

## Defterin yapısı

| Bölüm | İçerik |
|---|---|
| 0–2 | Veri kümesinin tanıtımı, kütüphaneler, verinin yüklenmesi ve otomatik doğrulama |
| 3 | Veri tanıma: eksik/duplicate/tutarsız değer kontrolü, aykırı değer analizi (IQR ve Z-score), sızıntı kanıtı, görsel analiz |
| 4–5 | Özellik seçimi ve görev izolasyonu, eğitim/test bölmesi, ön işleme pipeline'ı |
| 6 | **Sınıflandırma:** baseline, 14 deneme, sonuç tablosu, karmaşıklık matrisi, ROC/AUC, hata analizi, öğrenme eğrisi |
| 7 | **Regresyon:** baseline, 10 deneme, sonuç tablosu, gerçek–tahmin grafiği, artık analizi, özellik önemi |
| 8 | **Kümeleme:** ölçeklemenin etkisi, dirsek ve silhouette ile küme sayısı seçimi, kümelerin yorumu |
| 9–11 | Veri sızıntısı ve deney tasarımı özeti, savunma notları, kütüphane sürümleri |

Her denemenin altında **neden bu ayarı denediğimiz**, **ne beklediğimiz** ve **gerçekte ne olduğu** kısaca açıklanmıştır.

## Veri sızıntısı önlemleri ve yeniden üretilebilirlik

- **Tek bölme:** veri her şeyden önce bir kez %80 eğitim / %20 test olarak bölündü (stratified); aynı bölme üç görevde de kullanıldı.
- **Yalnız eğitimden öğrenme:** eksik doldurma, one-hot kodlama ve ölçekleme `Pipeline` içinde yalnız eğitim verisinden öğrenildi; test verisine yalnız uygulandı.
- **Test kümesi kilitli:** model ve hiperparametre seçimi yalnız eğitim kümesinde çapraz doğrulamayla yapıldı.
- **Sızıntı yapan sütunlar çıkarıldı:** `CO2` ve iki güç faktörü, tüketimden formülle hesaplandığı için (korelasyon 0,99) tüm görevlerden çıkarıldı. Bir görevin hedefi diğer görevlerde özellik olarak kullanılmadı.
- **Sabit rastgelelik:** `SEED = 42` ile bölme, çapraz doğrulama, tüm modeller ve K-Means sabitlendi.
- **Sabit sürümler:** sonuçların üretildiği kütüphane sürümleri `requirements.txt` dosyasında.

## Depodaki dosyalar

| Dosya | İçerik |
|---|---|
| `ThreeMission_Steel_Data.ipynb` | Tüm kod, açıklamalar ve çıktılar (çalıştırılmadan da okunabilir) |
| `requirements.txt` | Kullanılan kütüphaneler ve sürümleri |
| `README.md` | Bu açıklama dosyası |
| `.gitignore` | Depoya eklenmeyecek dosyalar (veri dosyası, geçici dosyalar) |
