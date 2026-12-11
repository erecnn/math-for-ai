# math-for-ai

Yapay zekânın matematiğini sıfırdan, kod yazarak öğrenme günlüğüm.
Her konu, onu kullanan somut bir uygulamaya bağlı; her uygulama da matematiği doğrulayan testlerle kontrol ediliyor.

**Hedef:** Sonunda sıfırdan küçük bir GPT yazmak ve içindeki her satırın matematiğini bilmek.

## İlerleme

| Adım | Konu | Somut görev | Durum |
|---|---|---|---|
| 00 | Ortam | NumPy ile matris çarpımı vs. elle yazılmış döngü | ⏳ |
| 01 | Lineer cebir | SVD ile fotoğraf sıkıştırma | ⏳ |
| 01 | Lineer cebir | MNIST üzerinde PCA, 2B görselleştirme | ⏳ |
| 02 | Çok değişkenli kalkülüs | Sıfırdan otomatik türev motoru (micrograd), PyTorch ile karşılaştırma | ⏳ |
| 03 | Olasılık ve istatistik | Lojistik regresyonu MLE'den türetip kodlamak | ⏳ |
| 03 | Olasılık ve istatistik | Temperature ile örnekleme | ⏳ |
| 04 | Optimizasyon | Kendi SGD ve Adam'ım ile MNIST eğitimi | ⏳ |
| 05 | Bilgi teorisi | Karakter düzeyinde dil modeli + perplexity | ⏳ |
| 06 | Bitirme | Sıfırdan küçük bir GPT | ⏳ |

Durum: ⏳ başlanmadı · 🚧 devam ediyor · ✅ tamamlandı

## Çalışma döngüsü

1. Her görev bir GitHub issue'su olarak açılır.
2. Çözümü ben yazarım.
3. Matematiği kontrol eden testler yazılır (ör. gradyanlarım PyTorch'unkilerle aynı mı?).
4. Pull request açılır, incelenir, düzeltilir.
5. Birleştirilir ve yukarıdaki tabloda ✅ olur.

## Klasör yapısı

Her adım klasöründe:
- `notlar.md`: konunun kendi cümlelerimle özeti
- `*.ipynb` / `*.py`: uygulamalar
- `tests/`: matematiği doğrulayan testler

`data/` klasörü veri setleri içindir ve GitHub'a gönderilmez.

## Kurulum

```bash
pip install -r requirements.txt
pytest
```

## Kaynaklar

- *Mathematics for Machine Learning*, Deisenroth, Faisal, Ong (ücretsiz)
- 3Blue1Brown: Essence of Linear Algebra, Essence of Calculus, Neural Networks
- Andrej Karpathy: Neural Networks: Zero to Hero
- Gilbert Strang, MIT 18.06 Linear Algebra
