# E-Ticaret Verisiyle Veri Temizleme ve Analiz

Türkiye Yapay Zeka Akademisi, Veri Bilimi eğitimi ara ve final ödevleri

**Hazırlayan:** Rıza Can Akgün

## Projenin Amacı
Dağınık bir e-ticaret veri setini analize hazır hâle getirmek ve temiz veriyle iş sorularını cevaplamak.

| Defter | İçerik |
|---|---|
| [1_veri_temizleme.ipynb](1_veri_temizleme.ipynb) | Eksik değerler, tekrarlar, yazım farkları, hatalı kayıtlar ve aykırı değerler |
| [2_is_analizi.ipynb](2_is_analizi.ipynb) | Kategori, şehir, ödeme türü ve zaman bazlı beş iş sorusu |

## Veri Seti
Veriler Türkiye Yapay Zeka Akademisi'nin Veri Bilimi eğitiminde paylaşılmıştır.

| Dosya | Satır | Kullanıldığı yer |
|---|---|---|
| `e_ticaret_veri_seti.csv` | 1428 | 1. defter (ham veri) |
| `e_ticaret_veri_seti_aykiri_degerler_duzenlendi.csv` | 1095 | 2. defter (eğitimde temizlenen veri) |

İkinci dosyada aykırı değerler de çıkarılmıştır. Bu yüzden iki defterdeki ortalamalar farklıdır. Örneğin Elektronik'te ortalama sipariş tutarı ilk defterde 3178, ikincide 1521'dir.

## Veri Temizleme Özeti
- 28 tekrarlayan kayıt silindi (1428 → 1400).
- Şehir isimleri 19 farklı yazımdan 14 şehre, kategoriler 15 yazımdan 6 kategoriye indirildi.
- Müşteri puanı 5'ten büyük olan 2 hatalı kayıt çıkarıldı.
- Fiyatı aykırı görünen 92 kaydın 87'si iki pahalı üründen (Mekanik Klavye, Akıllı Saat) geldiği için bu kayıtlar silinmedi.

## Öne Çıkan Bulgular
- **Kategori:** Gelirde Elektronik birinci. Gelir ve memnuniyet birlikte değerlendirildiğinde Kozmetik öne çıkıyor.
- **Şehir:** İstanbul gelirin yaklaşık %26'sını getiriyor. Samsun, Gaziantep ve Kayseri büyüme adayı.
- **Ödeme türü:** En yüksek geliri Kredi Kartı, en yüksek memnuniyeti Kapıda Ödeme sağlıyor.
- **Zaman:** En çok sipariş Nisan'da, en yüksek gelir Mayıs'ta. Satılan ürünlerin türü geliri etkiliyor.
- **En güçlü kombinasyon:** İstanbul - Elektronik (gelirin %7,8'i).

![Kategoriye göre toplam gelir](grafikler/kategori_gelir.png)

![En yüksek gelirli 10 şehir-kategori kombinasyonu](grafikler/sehir_kategori.png)

**Sınırlılık:** Temizlenmiş veride 3'ün altında müşteri puanı yok. Bu yüzden memnuniyet ortalamaları gerçekte olduğundan yüksek olabilir.

## Nasıl Çalıştırılır?
Defterler çıktılarıyla birlikte GitHub'da görüntülenebilir. Bilgisayarda çalıştırmak için:
```bash
python -m pip install -r requirements.txt
python -m notebook
```

## Not
Bu proje eğitim amacıyla, yapay zekâ desteğiyle hazırlanmıştır.
