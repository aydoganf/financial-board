# Finansal Pano

Kişisel gelir-gider takibi için tek dosyalı (`index.html`) bir web uygulaması. Bağımlılık yok, build adımı yok, kurulum yok — tarayıcıda açıp kullanmaya başlarsın.

## Özellikler

- **Aylık gelir & gider girişi** — her ay için ayrı gelir ve gider kalemleri
- **Tip sistemi** — özelleştirilebilir renk ve isimli tipler (Maaş, Kira, Market vb.)
- **Özet şerit** — toplam gelir, toplam gider ve kalan bakiye
- **Yıllık özet** — seçili yıldaki tüm aylar için kalan bakiye tablosu
- **Pasta grafikler** — gelir ve gider dağılımının tipe göre görselleştirilmesi
- **Raporlar — Tüm Zamanlar** — tüm aylık gelir, gider ve kalanın line chart'ı; yıl filtresi, tooltip ve tıklayınca aya gitme
- **Çoklu ay girişi** — bir kalemi otomatik olarak N aya yayma
- **Ay klonlama** — önceki bir ayın verilerini aktif aya kopyalama
- **Sürükle & bırak** — kalemler liste içinde yeniden sıralanabilir
- **Borçlar** — verilen/alınan borçlar, vade takibi ve parçalı ödemelerle kalan tutar; ay hesaplarından bağımsız
- **İşlemler** — her sayfadan hızlı gelir/gider ekleme: ay seçimi, tip, periyot, not; son eklenen kalemleri tek dokunuşla tekrar ekleme
- **Birikimler** — *Varlıklarım*: elde bulunan TL, döviz ve altın (güncel miktar, birim bazında toplamlar); *Planlarım*: oran ya da sabit tutarlı birikim planları, bağımlı alt planlar ve zincir toplamı
- **Bütçe planı** — yıl başına bir plan: zam senaryoları yan yana, aylık/yıllık kalemler, puana göre prim, bugüne göre fark ve aylık ortalama; yeni yıl planı önceki yılın gerçekleşen zammından devam eder
- **Sol menü + ay şeridi** — Aylar, İşlemler, Ara, Raporlar, Birikimler, Bütçe planı, Borçlar, Veri ve Ayarlar solda; ay sayfasının üstünde yıl seçici ve 12 aylık şerit
- **Mobil uyumlu** — ≤640px'te alt sekmeler (Aylar · İşlemler · Birikimler · Borçlar · Diğer), ay şeridi yatay kayar
- **JSON dışa/içe aktarım** — verileri dosyaya kaydet veya dosyadan yükle
- **Uzak senkronizasyon** — JSONBin üzerinden GET/PUT ile yedekle ve geri yükle
- **localStorage** — veriler tarayıcıda otomatik saklanır

## Kullanım

`index.html` dosyasını herhangi bir tarayıcıda aç. Sunucu gerekmez.

```bash
open index.html
```

## Telefona uygulama olarak yükleme (Android)

1. Telefonda Chrome ile `https://aydoganf.github.io/financial-board/` adresini aç.
2. Menü (⋮) › **Uygulamayı yükle** (ya da **Ana ekrana ekle**).
3. Ana ekrandaki **Finansal Pano** ikonu uygulamayı tam ekran açar; internet yokken de çalışır.

Veriler tarayıcıdakiyle aynıdır (aynı adres, aynı localStorage). Yeni bir sürüm push edildiğinde uygulama internete bağlanınca otomatik güncellenir. Geri alma adımları: `docs/pwa-rollback.md`.

## Veri Yönetimi

| Menü | İşlev |
|-------|-------|
| Veri › Dışa aktar | Tüm veriyi `.json` dosyası olarak indirir |
| Veri › İçe aktar | JSON dosyasından veri yükler (mevcut veriyi siler) |
| Veri › Uzaktan al | Uzak depodan veriyi çeker ve localStorage'ı günceller |
| Veri › Uzağa gönder | Mevcut veriyi uzak depoya gönderir |
| Veri › Temizle | localStorage'ı tamamen sıfırlar |

## Teknik

- Vanilla HTML5 / CSS3 / JavaScript
- Bağımlılık yok, build adımı yok
- PWA: `manifest.webmanifest`, `sw.js` (ağ öncelikli, çevrimdışı önbellek), `icons/`
- Yazı tipi: Manrope (Google Fonts); çevrimdışıyken sistem fontu kullanılır
- Renkler `:root` değişkenlerinde (Lacivert paleti)
- Veri anahtarı: `localStorage['financial-board-v1']`
- Uzak depo: [JSONBin.io](https://jsonbin.io)
