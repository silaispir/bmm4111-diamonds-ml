# BMM4111 Makine Öğrenmesi Dönem Ödevi: Melbourne Konut Satışları

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/silaispir/bmm4111-melbourne-ml/blob/main/Melbourne_Housing_ML.ipynb)

**Bir veri kümesi, üç problem: sınıflandırma, regresyon ve kümeleme.**
Balıkesir Üniversitesi, Bilgisayar Mühendisliği Bölümü, BMM4111 Makine Öğrenmesi dönem ödevi.

## Amaç

Aynı veri kümesinde hedef değiştikçe problemin de değiştiğini göstermek ve her görevi sızıntısız bir deney tasarımıyla çözmek.

| Bölüm | Hedef | Yöntemler |
|---|---|---|
| 2 Veri tanıma | — | Eksik değer örüntüsü, tutarsız/imkânsız değerler, tekrar satışlar, aykırı değerler |
| 3.1 Sınıflandırma | `Type` (müstakil ev / daire / şehir evi) | Baseline, Lojistik Regresyon, Rastgele Orman, YSA (`MLPClassifier`); macro F1 |
| 3.2 Regresyon | `Price` (AUD) | Baseline, Ridge, Rastgele Orman, Gradient Boosting, YSA (`MLPRegressor`); log-hedef; MAE, MSE, RMSE, R², MAPE |
| 3.3 Kümeleme | yok | KMeans; dirsek, silhouette ve kararlılık (ARI) ile k seçimi; küme profilleri |
| 3.4 Sızıntı denetimi | hepsi | Gruplu ve tabakalı bölme, `Pipeline`, dört ölçülen sızıntı deneyi |

Sınıflandırma ve regresyon aynı 15 özelliği, kümeleme bunlardan 7 sayısal özelliği kullanır. Bir görevin hedefi diğer görevlerde özellik değildir.

## Veri kaynağı

- **Melbourne Housing Snapshot**: 13.580 konut satışı, 21 sütun (sayısal ve kategorik), 2016–2017.
- Domain.com.au'daki açık satış sonuçlarından Tony Pino tarafından derlenmiş, Kaggle'da Dan Becker tarafından paylaşılmıştır.
- OpenML: https://www.openml.org/d/43447 (defter veriyi buradan kodla indirir)
- Kaggle: https://www.kaggle.com/datasets/dansbecker/melbourne-housing-snapshot
- Lisans: CC BY-NC-SA 4.0
- `data/melbourne_housing_raw.csv`, OpenML'den inen dosyanın değiştirilmemiş bir yedeğidir (OpenML'e ulaşılamazsa kullanılır).

## Dosya yapısı

```
.
├── Melbourne_Housing_ML.ipynb      # Bütün çalışma, çıktılarıyla birlikte
├── data/melbourne_housing_raw.csv  # Ham verinin yedeği
├── requirements.txt                # Gerekli Python kütüphaneleri
└── README.md
```

## Google Colab'da çalıştırma

1. Yukarıdaki **Open in Colab** rozetine tıklayın.
2. Colab, GitHub'dan açılan defter için uyarı gösterirse **Yine de çalıştır** deyin.
3. **Çalışma zamanı → Tümünü çalıştır**. Ek kurulum gerekmez; veri otomatik indirilir.
4. Bütün tablolar ve grafikler yeniden hesaplanır. Colab'ın CPU çalışma zamanında tam çalıştırma yaklaşık 15 dakika sürer.

## Yerelde çalıştırma

```bash
python -m venv .venv
.venv\Scripts\activate          # Linux/macOS: source .venv/bin/activate
pip install -r requirements.txt jupyter
jupyter notebook Melbourne_Housing_ML.ipynb
```

## Deney tasarımı ve yeniden üretilebilirlik

- **Önce bölme:** veri, tabakalı (sınıf oranları korunur) ve gruplu (aynı evin bütün satışları aynı tarafta) biçimde %80 eğitim / %20 test olarak ayrılır. İki denetimli görev aynı bölmeyi kullanır.
- **Yalnız eğitimden öğrenme:** doldurma, ölçekleme, kodlama ve hedef dönüşümü `Pipeline` içindedir; çapraz doğrulamada her katın kendi eğitim kısmından öğrenilir.
- **Model seçimi** yalnız eğitim kümesindeki 5 katlı çapraz doğrulama ile yapılır; test kümesi en sonda bir kez kullanılır.
- **Tek tohum:** `SEED = 42`.
- Tablolardaki ve grafiklerdeki sayılar koda elle yazılmamıştır; defter her çalıştırıldığında yeniden hesaplanır. Yorum hücreleri ve depodaki çıktılar `SEED = 42` ve Colab'daki kütüphane sürümleriyle (scikit-learn 1.6) alınmıştır; farklı sürümlerde bölme ve sayılar küçük ölçüde değişebilir.
