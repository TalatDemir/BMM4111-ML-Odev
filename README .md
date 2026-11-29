# BMM4111 Makine Öğrenmesi — Dönem Ödevi (F26)

**Bir veri kümesi, üç problem: sınıflandırma, regresyon ve kümeleme**

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/TalatDemir/BMM4111-ML-Odev/blob/main/ThreeMission_Steel_Data.ipynb)

Talat Demir · Balıkesir Üniversitesi, Bilgisayar Mühendisliği

## Veri kümesi

**Steel Industry Energy Consumption**, UCI Machine Learning Repository (ID 851)

- Kaynak: https://archive.ics.uci.edu/dataset/851/steel+industry+energy+consumption
- DOI: https://doi.org/10.24432/C52G8C · Lisans: CC BY 4.0
- Atıf: V E, S., Shin, C. ve Cho, Y. (2021). Steel Industry Energy Consumption. UCI Machine Learning Repository.

Güney Kore'deki DAEWOO Steel fabrikasının 2018 yılına ait 15 dakikalık enerji kayıtları: 35.040 gözlem, 11 sütun.
Veri depoda bulunmaz; defter çalışırken UCI'den otomatik olarak indirilir.

## Görevler ve sonuçlar

| Görev | Hedef | Seçilen model | Test sonucu |
|---|---|---|---|
| Sınıflandırma | `Load_Type` (Light / Medium / Maximum) | Karar Ağacı (max_depth = 16) | macro-F1 0,966 (baseline 0,227) |
| Regresyon | `Usage_kWh` (15 dakikalık tüketim) | Histogram Gradient Boosting | RMSE 6,50 kWh, R² 0,962 (baseline RMSE 33,17) |
| Kümeleme | yok (gözetimsiz) | K-Means, k = 9 | silhouette 0,421 |

Denenen modeller: lojistik regresyon, karar ağacı, Random Forest, yapay sinir ağı (MLP), SVM, doğrusal/polinom regresyon, Histogram Gradient Boosting ve K-Means.

## Çalıştırma

**Google Colab (önerilen):**

1. Yukarıdaki **Open in Colab** düğmesine tıklayın ya da `ThreeMission_Steel_Data.ipynb` dosyasını Colab'da açın.
2. `Runtime → Run all` ile tüm hücreleri çalıştırın. Ek kurulum gerekmez; toplam süre birkaç dakikadır.

**Yerel bilgisayar:**

```bash
pip install -r requirements.txt
jupyter notebook ThreeMission_Steel_Data.ipynb
```

İnternet bağlantısı yoksa UCI'den indirilen `Steel_industry_data.csv` dosyasını defterle aynı klasöre koyun; defter önce bu dosyayı arar.

## Yeniden üretilebilirlik ve veri sızıntısı önlemleri

- Tüm rastgelelik `SEED = 42` ile sabittir: bölme, çapraz doğrulama, modeller ve K-Means.
- Veri her şeyden önce %80 eğitim / %20 test olarak bir kez bölünmüştür (stratified); aynı bölme üç görevde de kullanılmıştır.
- Ön işleme (eksik doldurma, one-hot kodlama, ölçekleme) `Pipeline` içinde yalnız eğitim verisinden öğrenilir.
- Model seçimi yalnız eğitim kümesinde 5 katlı çapraz doğrulamayla yapılmış, test kümesi yalnız son değerlendirmede kullanılmıştır.
- Hedeften türetilen `CO2`, `Lagging_Current_Power_Factor` ve `Leading_Current_Power_Factor` sütunları sızıntıyı önlemek için tüm görevlerden çıkarılmıştır.
- Kütüphane sürümleri `requirements.txt` dosyasındadır. Defter çıktılarıyla birlikte kaydedilmiştir; sonuçlar çalıştırılmadan da görülebilir.

## Dosyalar

| Dosya | İçerik |
|---|---|
| `ThreeMission_Steel_Data.ipynb` | Tüm kod, açıklamalar ve çıktılar |
| `requirements.txt` | Sonuçların üretildiği kütüphane sürümleri |
| `README.md` | Bu dosya |
