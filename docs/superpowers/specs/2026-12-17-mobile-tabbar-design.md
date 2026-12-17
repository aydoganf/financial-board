# Mobil Görünüm — Alt Sekme Çubuğu — Design Spec
Date: 2026-12-17

## Overview

Kanvastaki mobil öneriler (`MobilAy`, `MobilYil`, `MobilMenu` artboard'ları, https://claude.ai/artifact/7Th9QDt9cRW3W3g9ZgM7PH) ≤640 px için uygulanır. Masaüstü değişmez.

## 1. Gezinme: alt sekme çubuğu + alt menü (sheet)

- `#mobile-bar` (☰ + marka), çekmece (`#drawer-backdrop`, `drawer-open`, `toggleDrawer`, `#btn-menu`) kaldırılır. Mobilde `#sidebar` gizlenir.
- `#tabbar` (yalnız mobilde, ekranın altında, 68 px): **Aylar · Ara · Raporlar · Birikimler · Diğer**. İkon + etiket; aktif sekme `--brand` yazı, ikon `--soft` hap içinde. Aktif durum `renderSidebar()` ile sol menüyle birlikte güncellenir.
- **Alt menü (sheet)**: `#sheet` + `#sheet-backdrop`; alttan açılır, üst köşeleri 24 px, tutamak çizgisi; arka plana ya da Esc'e basınca kapanır. `openSheet(html)` / `closeSheet()`. `closeDrawer()` çağrıları `closeSheet()` olur.
  - **Diğer**: "Veri" başlığı altında Dışa aktar, İçe aktar, Uzaktan al, Uzağa gönder, Temizle (kırmızı); ayraç; Ayarlar. Her satır 52 px, ikonlu. Sheet açıkken "Diğer" sekmesi aktif görünür.
  - **Kalem işlemleri** (satırdaki ⋯): başlıkta tip etiketi, ad, tutar; Düzenle, Yukarı taşı, Aşağı taşı, Sil (kırmızı). Taşıma `moveItem(kind, idx, delta)`: aynı listede komşuyla yer değiştirir; giderlerde ödenmiş/ödenmemiş sınırını geçmez (sürükle-bırak kuralıyla aynı); sınırdaysa ilgili düğme pasif.

## 2. Ay sayfası (mobil)

- **Özet**: üç kart yerine tek kart (`.summary-mobile`, masaüstünde gizli): "Kalan" + büyük tutar; gelir > 0 ise ince harcama çubuğu ve altında "Harcama oranı %N" (Türkçe ek uyumu sayıya göre değiştiği için ekli cümle yerine); altta yan yana Gelir / Gider. Kart `--brand` zemin; kalan negatifse `--expense` zemin. `#summary-strip` mobilde gizlenir.
- **Kalem satırı**: sürükleme tutamağı, ✏ ve 🗑 gizlenir; ✓ (yalnız giderde) ve ⋯ kalır, 36 px. Not satırı soldan 12 px hizalı.
- **Pasta grafikler**: grafik üstte ortalı, açıklama altta tam genişlik (tip adları kesilmez).

## 3. Yıl özeti (mobil)

Tablo yerine (`.year-mobile`, masaüstünde gizli; tablo mobilde gizli):
- Üstte yıl toplamı kartı (`--brand`): "Yılın kalanı · N ay", büyük tutar, yan yana Gelir / Gider.
- Ay kartları listesi: ay adı, altında kısa biçimde "Gelir ₺224B · Gider ₺120,5B" (`fmtShort`, tek satıra sığsın diye), sağda kalan (negatifse `--expense`) ve ›; dokununca o ay açılır.
- "Verisini temizle" düğmesi başlıkta kalır.

## Kapsam Dışı

Masaüstü değişiklikleri; Ara, Raporlar, Birikimler sayfalarının iç düzeni (yalnız sekme çubuğu eklenir); dokunmatik sürükle-bırak.

## Doğrulama (375 ve 320 px, tarayıcıda)

1. Sekmeler doğru sayfaları açar, aktif sekme doğru; Diğer menüsü işlemleri ve Ayarlar çalışır; arka plana dokununca kapanır.
2. Kalem ⋯ menüsü: Düzenle, Yukarı/Aşağı taşı (ödenmiş sınırı dahil), Sil.
3. Özet kartı (pozitif/negatif, gelir 0), pasta grafik açıklamaları tam.
4. Yıl özeti kartları, dokununca ay açılır.
5. Masaüstü (1280 px) değişmemiş; yatay taşma ve konsol hatası yok.
