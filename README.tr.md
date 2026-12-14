# modular-etl-pipeline

[English](README.md) | **Türkçe**

Python ile yazılmış modüler bir web veri toplama hattı (data ingestion pipeline). [mahfiegilmez.com](https://www.mahfiegilmez.com) üzerindeki blog yazılarını çeker, HTML'i yapılandırılmış kayıtlara dönüştürür ve JSON olarak saklar.

Mevcut sürüm, temel ayrıştırma ve JSON çıktısıyla **Extract** (veri çekme) aşamasını kapsıyor. Hedef, projeyi bir veri ambarını besleyen uçtan uca bir ETL hattına dönüştürmek.

## Nasıl Çalışır?

```text
Ana sayfa ──► Yazı linkleri ──► Yazı sayfaları ──► Ayrıştırılmış kayıtlar ──► data/articles.json
network.py      parser.py          network.py            parser.py                 storage.py
```

1. Blogun ana sayfası çekilir.
2. Sayfadaki yazı linkleri toplanır.
3. Her yazı çekilir; sunucuyu yormamak için istekler arasında rastgele 0,8–1,5 saniye beklenir.
4. Başlık, yayın tarihi, URL ve içerik ayıklanır.
5. Tüm kayıtlar tek bir JSON dosyasına yazılır.

## Proje Yapısı

```text
modular-etl-pipeline/
├── src/
│   ├── config.py       # URL, CSS seçicileri, dosya yolları, istek ayarları
│   ├── logger.py       # Konsol ve dosya loglaması
│   ├── network.py      # HTTP istekleri ve hata yönetimi
│   ├── parser.py       # BeautifulSoup ile HTML ayrıştırma
│   └── storage.py      # JSON olarak kayıt
├── main.py             # Akışı yöneten ana dosya
├── requirements.txt    # Bağımlılıklar
└── pyproject.toml      # Proje bilgileri
```

`data/` klasörü çalışma sırasında oluşturulur ve Git'e dahil edilmez.

## Kurulum

Python 3 ve Git gereklidir.

```bash
git clone https://github.com/YusufAliRencuz/modular-etl-pipeline.git
cd modular-etl-pipeline

python -m venv .venv
source .venv/bin/activate        # Windows: .venv\Scripts\activate

pip install -r requirements.txt
python main.py
```

## Çıktılar

| Dosya | İçerik |
|---|---|
| `data/articles.json` | Çekilen yazılar (her çalıştırmada üzerine yazılır) |
| `data/scraper.log` | Uygulama logları (her çalıştırmada sona eklenir) |

Kayıt formatı:

```json
[
    {
        "title": "Yazı başlığı",
        "date": "Yayın zamanı",
        "url": "Yazı adresi",
        "content": "Yazı metni"
    }
]
```

Bulunamayan tarih ve URL `"Unknown"`, bulunamayan içerik boş metin olarak kaydedilir. Başlığı bulunamayan sayfalar atlanır.

## Tasarım Kararları

- **Sorumlulukların ayrılması:** ağ, ayrıştırma, kayıt ve yapılandırma ayrı modüllerdedir.
- **Merkezi yapılandırma:** seçiciler ve istek ayarları `config.py` içinde tutulur.
- **İki seviyeli loglama:** `INFO` ve üzeri konsola, `DEBUG` ve üzeri log dosyasına yazılır.
- **Hata toleransı:** başarısız istek veya ayrıştırılamayan sayfa loglanıp atlanır, çalışma devam eder.

## Mevcut Sınırlamalar

- Yalnızca ana sayfada bağlantısı bulunan yazılar toplanır (sayfalama yok).
- Artımlı yükleme yok; her çalıştırma çıktı dosyasını baştan yazar.
- Ayrıştırma, sitenin mevcut HTML yapısına bağlıdır.
- Başarısız yazma işlemi loglanır ama ana akışa bildirilmez.
- Henüz otomatik test yok.

## Sorumluluk Reddi

Bu proje eğitim amaçlıdır. Yazı içerikleri özgün yazarına aittir ve bu depoda dağıtılmaz.

## Geliştirici

[YusufAliRencuz](https://github.com/YusufAliRencuz)
