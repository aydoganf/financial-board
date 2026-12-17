# Yeni Yerleşim: Sol Menü + Üst Ay Şeridi (Teal) — Design Spec
Date: 2026-12-17

## Overview

Tasarım kanvasındaki **A · Sol menü + üst ay şeridi** yerleşimi ve **Teal** (Vennyx) paleti uygulamaya taşınır. Sağ üstteki topbar menüleri sol menüye, soldaki yıl/ay ağacı ay sayfasının üstünde yatay bir ay şeridine taşınır. Tüm sayfalar aynı renk değişkenlerini kullanır.

Referans: https://claude.ai/artifact/7Th9QDt9cRW3W3g9ZgM7PH (artboard `Main`, palet `Teal`).

## 1. Renk ve stil

`:root` değişkenleri Teal paletine geçer; mevcut değişken adları korunur, yenileri eklenir:

| Değişken | Değer | Not |
|---|---|---|
| `--bg` | `#f4f6f5` | kağıt |
| `--surface` | `#ffffff` | |
| `--border` | `#dcebe9` | tone-100 |
| `--border-strong` | `#86b9b5` | tone-300, kesikli/odak kenarları |
| `--text` | `#2c3334` | mürekkep |
| `--text-muted` | `#5e686a` | |
| `--brand` | `#2d5c65` | teal: ana buton, aktif öğe |
| `--on-brand` | `#ffffff` | |
| `--soft` | `#e1f0ee` | mint: seçili/aktif zemin |
| `--income` | `#1d6b45` | |
| `--expense` | `#a8321f` | |
| `--expense-soft` | `#f7e4e0` | silme hover |
| `--remaining` | `#2d5c65` | = brand (Kalan, vurgu) |

- Gömülü renkler değişkenlere bağlanır: `#eff6ff`→`--soft`, `#2563eb`→`--brand`, `#bfdbfe`→`--border-strong`, `#f8fafc`/`#f1f5f9`→`--bg`/`--soft`, `#fff` (zemin)→`--surface`, `#cbd5e1`→`--border-strong`, `#fee2e2`→`--expense-soft`, toast koyu `#1e293b`→`#152d32`, başarı toast'u→`--income`. Tip renkleri (kullanıcı verisi) değişmez.
- Yazı tipi: Manrope (Google Fonts `css2`, 400–800), yedek `system-ui, sans-serif`. Çevrimdışıyken sistem fontu.
- Köşeler 6/10/16/20 px ölçeğinde (rozet 6, küçük kutu 10, buton/satır 10–16, kart 16–20); kartlarda gölge yok, 1 px `--border`.

## 2. İskelet

```
body (flex row)
├── #mobile-bar      (yalnız ≤640px: ☰ + marka)
├── #sidebar         (sol menü, 232px)
└── #content         (sayfa)
```

- `#topbar`, yıl/ay ağacı (`renderSidebar`'ın eski içeriği, `openYears`, `toggleYear`), Raporlar dropdown'ı (`toggleReportsMenu`, `closeReportsMenu`, `#reports-menu-panel`) kaldırılır.
- **Sol menü** (statik HTML, aktif durum `renderSidebar()` ile güncellenir — fonksiyon adı korunur, tüm çağrılar çalışmaya devam eder):
  - Marka: teal kare içinde cüzdan ikonu + "Finansal Pano".
  - Ana grup: **Aylar** (ay veya yıl görünümünde aktif; tıklayınca son açılan ay, yoksa bu ay), **Ara**, **Raporlar** (doğrudan `openAllTimeReport()`), **Birikimler**.
  - Ayraç, ikincil grup (soluk): **Veri** (tıklayınca altında açılan alt liste: Dışa Aktar, İçe Aktar, Uzaktan Al, Uzağa Gönder, Temizle; dışarı tıklayınca kapanır), **Ayarlar** (`openSettings()`).
  - Aktif öğe: `--soft` zemin, `--brand` yazı, kalın.
  - İkonlar: inline çizgi SVG (Lucide şekilleri, 20 px, `currentColor`). Emoji yok.
- `lastMonth` değişkeni: `selectMonth` her çağrıldığında güncellenir; "Aylar" ona döner.

## 3. Ay şeridi

Ay ve yıl görünümlerinin en üstünde, içerik alanının üst kenarına yapışık beyaz bir şerit (`#content` padding'ini negatif margin ile taşar; altında 1 px `--border`):

- Üst satır: `‹ 2026 ›` yıl seçici (oklar `stripYear`'ı değiştirip yalnız şeridi yeniden çizer); sağda **Yıl özetini aç** bağlantısı (altı çizili, `selectYearView(stripYear)`; yıl görünümündeyken aktif görünür).
- Alt satır: 12 ay butonu (`Oca … Ara`), `grid-template-columns: repeat(12, minmax(0,1fr))`, 44 px yükseklik. Seçili ay `--brand` zemin/`--on-brand` yazı; verisi olan ayda nokta.
- `stripYear`: `selectMonth` → ayın yılı; `selectYearView(y)` → `y`; okla değişir.
- Ay başlığındaki ‹ › okları ve `navigateMonth` kaldırılır. Başlık satırında ay adı (h1) ve boş ayda Klonla aracı kalır.
- Yıl özeti başlığındaki 🗑 butonu SVG çöp ikonu ile kalır.

## 4. Sayfaların uyarlanması

- Ay sayfası: özet kartları (Kalan kartı `--brand` zemin, `--on-brand` yazı — negatifse beyaz kart üzerinde `--expense`), bölüm kartları 16 px köşe, "+ Yeni … Ekle" kesikli butonlar `--border-strong`.
- Satır aksiyonları ✏ / 🗑 / ✓ → SVG ikonlar (`aria-label`'lı).
- Sayfa başlıklarındaki emojiler (🔍 Ara, 🏦 Birikimler, 📋 paket, ✏️ Düzenle, ⚙ Ayarlar, 🗑 Temizle) kaldırılır; gerekirse SVG.
- Ara, Raporlar, Birikimler, Ayarlar ve Tipler stilleri yalnız değişkenler üzerinden yeni paleti alır; düzenleri değişmez.

## 5. Mobil (≤640px)

- `#mobile-bar` (52 px): ☰ + marka. Sol menü mevcut çekmece mantığıyla (`#btn-menu`, `drawer-open`, `#drawer-backdrop`) açılır; menüden seçim çekmeceyi kapatır.
- Ay şeridi yatay kaydırılır (`display:flex; overflow-x:auto`, buton min 56 px); seçili ay görünür alanın ortasına kaydırılır.
- Gelir/gider listeleri alt alta (mevcut `sections-grid` davranışı).

## Kapsam Dışı

Koyu tema, palet seçici, Lacivert/Zeytin/Gece paletleri; C yerleşimindeki ay çubukları.

## Doğrulama (tarayıcıda)

1. Masaüstü: sol menü öğeleri doğru sayfaları açar, aktif durum doğru; Veri alt listesi açılır/kapanır, işlemler çalışır.
2. Ay şeridi: ay seçimi, nokta göstergesi, yıl okları, Yıl özetini aç; yıl görünümünde şerit ve aktif bağlantı.
3. Ay sayfası işlevleri (ekle/düzenle/sil/ödendi/sürükle/klonla) bozulmamış.
4. Ara, Raporlar, Birikimler, Ayarlar/Tipler yeni renklerle, düzen bozulmadan.
5. 375 px ve 320 px: çekmece, şerit kaydırma, taşma yok.
6. Konsol hatası yok; `grep` ile eski mavi tonlar (`#2563eb`, `#eff6ff`) kalmamış.
