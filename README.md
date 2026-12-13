# BMM4111 Makine Öğrenmesi Dönem Ödevi: Diamonds

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/silaispir/bmm4111-diamonds-ml/blob/main/Diamonds_ML_Odevi.ipynb)

**Bir veri kümesi, üç problem: sınıflandırma, regresyon ve kümeleme.**
Balıkesir Üniversitesi, Bilgisayar Mühendisliği Bölümü, BMM4111 Makine Öğrenmesi dönem ödevi.

## Amaç

Aynı veri kümesinde hedef değiştikçe problemin de değiştiğini göstermek ve her görevi doğru deney tasarımıyla çözmek:

| Bölüm | Hedef | Yöntemler |
|---|---|---|
| 3.1 Sınıflandırma | `cut` (kesim kalitesi, 5 sınıf) | Baseline (en sık sınıf), Lojistik Regresyon, Rastgele Orman, YSA (`MLPClassifier`); `StratifiedKFold(5)` + `GridSearchCV`; macro-F1 |
| 3.2 Regresyon | `price` (ABD doları) | Baseline (ortalama), Doğrusal Regresyon, Rastgele Orman; `KFold(5)`; MAE, MSE, RMSE, R², MAPE |
| 3.3 Kümeleme | yok (gözetimsiz) | KMeans, k = 2…10, dirsek + silhouette, küme profilleri, 2B PCA |
| 3.4 Sızıntı | bütün görevler | Önce bölme, `Pipeline` + `ColumnTransformer`, tekrarlı satır analizi, sabit seed |

Üç görevde de aynı 8 özellik kullanılır: `carat, color, clarity, depth, table, x, y, z`. Bir görevin hedefi diğer görevlerde özellik olarak kullanılmaz.

## Veri kaynağı

- **Diamonds** veri kümesi: 53.940 pırlanta, 10 sütun (7 sayısal, 3 kategorik).
- İlk olarak R'ın [ggplot2](https://ggplot2.tidyverse.org/reference/diamonds.html) paketiyle yayımlandı. **Lisans: MIT** (ggplot2 paketinin lisansı).
- Defter, veriyi şu ham linkten kodla indirir: https://raw.githubusercontent.com/mwaskom/seaborn-data/master/diamonds.csv
- Aynı veri OpenML'de de var: https://www.openml.org/d/42225

## Dosya yapısı

```
.
├── Diamonds_ML_Odevi.ipynb   # Bütün çalışma: EDA, 3.1, 3.2, 3.3, 3.4 (çıktılarıyla birlikte)
├── requirements.txt          # Gerekli Python kütüphaneleri
├── .gitignore                # Depoya girmemesi gereken dosyalar (sanal ortam, önbellek)
└── README.md                 # Bu dosya
```

## Google Colab'da çalıştırma

1. Yukarıdaki **Open in Colab** rozetine tıklayın ya da şu adresi açın:
   https://colab.research.google.com/github/silaispir/bmm4111-diamonds-ml/blob/main/Diamonds_ML_Odevi.ipynb
   (Alternatif: Colab'da **Dosya → Not defteri aç → GitHub** sekmesine `silaispir/bmm4111-diamonds-ml` yazın.)
2. Colab, GitHub'dan açılan defterler için bir uyarı gösterirse **Yine de çalıştır** deyin.
3. **Çalışma zamanı → Tümünü çalıştır**. Ek kurulum gerekmez; Colab'da gelen kütüphaneler yeterlidir. Veri internetten otomatik indirilir.
4. Bütün tablolar, grafikler ve sayılar yeniden hesaplanır. Toplam süre CPU çalışma zamanında birkaç dakikadır; en uzun kısım YSA ızgara aramasıdır.

## Yerelde çalıştırma

```bash
python -m venv .venv
.venv\Scripts\activate          # Linux/macOS: source .venv/bin/activate
pip install -r requirements.txt jupyter
jupyter notebook Diamonds_ML_Odevi.ipynb
```

## Yeniden üretilebilirlik

- Rastgelelik tohumu defterin başında bir kez sabitlenir (`SEED = 42`). Bölme, CV katları, modeller, KMeans ve PCA bu tohumu kullanır.
- Bütün ön işleme (`SimpleImputer`, `StandardScaler`, `OneHotEncoder`) bir `Pipeline` içindedir. Bu yüzden yalnız eğitim verisinden öğrenilir.
- Sonuçlar koda elle yazılmamıştır; her tablo ve yorum hesaplanan değerlerden üretilir.
