# math-for-ai

Yapay zekânın matematiğini sıfırdan, kod yazarak öğrenme günlüğüm.
Her konu, onu kullanan somut bir uygulamaya bağlı; her uygulama da matematiği doğrulayan testlerle kontrol ediliyor.

**Hedef:** Sonunda sıfırdan küçük bir GPT yazmak ve içindeki her satırın matematiğini bilmek.

## İlerleme

| Adım | Konu | Somut görev | Issue | Durum |
|---|---|---|---|---|
| 00 | Ortam | NumPy ile matris çarpımı vs. elle yazılmış döngü | [#1](https://github.com/erecnn/math-for-ai/issues/1) | ⏳ |
| 01 | Lineer cebir | SVD ile fotoğraf sıkıştırma | [#2](https://github.com/erecnn/math-for-ai/issues/2) | ⏳ |
| 01 | Lineer cebir | MNIST üzerinde PCA, 2B görselleştirme | [#3](https://github.com/erecnn/math-for-ai/issues/3) | ⏳ |
| 02 | Çok değişkenli kalkülüs | Sıfırdan otomatik türev motoru (micrograd), PyTorch ile karşılaştırma | [#4](https://github.com/erecnn/math-for-ai/issues/4) | ⏳ |
| 03 | Olasılık ve istatistik | Lojistik regresyonu MLE'den türetip kodlamak | [#5](https://github.com/erecnn/math-for-ai/issues/5) | ⏳ |
| 03 | Olasılık ve istatistik | Temperature ile örnekleme | [#6](https://github.com/erecnn/math-for-ai/issues/6) | ⏳ |
| 04 | Optimizasyon | Kendi SGD ve Adam'ım ile MNIST eğitimi | [#7](https://github.com/erecnn/math-for-ai/issues/7) | ⏳ |
| 05 | Bilgi teorisi | Karakter düzeyinde dil modeli + perplexity | [#8](https://github.com/erecnn/math-for-ai/issues/8) | ⏳ |
| 06 | Bitirme | Sıfırdan küçük bir GPT | [#9](https://github.com/erecnn/math-for-ai/issues/9) | ⏳ |

Durum: ⏳ başlanmadı · 🚧 devam ediyor · ✅ tamamlandı

## Çalışma döngüsü

1. Her görev bir GitHub issue'su olarak açılır.
2. Çözümü ben yazarım.
3. Matematiği kontrol eden testler yazılır (ör. gradyanlarım PyTorch'unkilerle aynı mı?).
4. Pull request açılır, incelenir, düzeltilir.
5. Birleştirilir ve yukarıdaki tabloda ✅ olur.

## Bu depoda yapay zekâ kullanımı

Çözümlerin tamamını ben yazıyorum. Claude (Anthropic) matematiği doğrulayan testleri yazıyor, kodumu inceliyor ve depo iskeletini/README güncellemelerini yapıyor. Commit'lerde Claude'un ortak yazar (`Co-Authored-By`) olarak göründüğü yerler onun yaptığı işlerdir; çözüm commit'leri bana aittir.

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
