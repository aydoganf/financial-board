# İlk Açılışta Örnek Veri — Design Spec
Date: 2026-12-17

## Overview

localStorage'da hiç kayıt yokken (ilk açılış) uygulama 3 aylık örnek veriyle açılır; ay sayfaları, birikimler ve borçlar boş görünmez.

## Ne zaman

- Yalnız `localStorage['financial-board-v1']` anahtarı **hiç yoksa** (`getItem === null`). Bozuk veri (JSON okunamıyor) ya da localStorage erişilemiyorsa örnek veri yazılmaz; eski davranış (boş başlangıç) sürer.
- Örnek veri hemen kaydedilir ve `state.isDemo = true` taşır.

## İçerik (tarihler açılış gününe göre)

- **Aylar**: içinde bulunulan ay ve önceki iki ay. Gelir: Maaş (Düzenli Maaş), Kira geliri, iki ayda Serbest iş. Gider: Kira (not: "Ev kirası"), Market, Faturalar, Akaryakıt, Spor salonu (üç ayda aynı — periyotla girilmiş gibi). Geçmiş iki ayda tüm giderler ödendi; bu ay Kira ve Faturalar ödendi (ödenmemişler önce).
- **Birikimler**: "Acil durum fonu" (oran %30, üç ay) → alt paket "Tatil" (sabit ₺5.000, son iki ay); "Araba" (sabit ₺10.000, üç ay, ekstra kalem "Eski araç satışı" ₺150.000).
- **Borçlar**: Ahmet — verdim ₺20.000, vadesi geçmiş, iki ödeme (₺5.000 + ₺5.000); Ayşe — aldım $1.000, vadesi 5 gün sonra, bir ödeme ($250, "İlk taksit"); Mehmet — verdim 2 çeyrek altın, iki ödemeyle kapanmış.

## Bilgi şeridi

- `state.isDemo` iken içerik sütununun üstünde ince şerit: "Örnek verilerle açıldı. Kendi verilerine başlamak için: **Örnek verileri temizle**".
- Düğme onay ister, ardından boş başlangıç (`emptyState()`), bu ayın sayfası açılır.
- İçe aktarma, uzaktan alma ve Temizle state'i değiştirdiği için şerit kalkar.

## Koruma ve düzeltmeler

- **Uzağa gönder**: `state.isDemo` ise önce onay ("uzak depodaki veriler örnek verilerle değiştirilecek").
- **Veri › Temizle**: artık boş başlangıç verisini kaydeder (anahtarı silmek bir sonraki açılışta örnek veriyi geri getirirdi). Eski hata da giderilir: `state = initState()` state'i `undefined` yapıyor ve sayfa hata veriyordu.
- İskelet: `#content` bir `#main-col` sütununa alınır (şerit + içerik); masaüstü ve mobil yerleşim değişmez.

## Doğrulama

1. Anahtar yokken açılış: 3 ay, birikim zinciri, 3 borç; şerit görünür; veri kaydedilmiş.
2. Örnek verileri temizle → boş başlangıç, şerit yok; yenileyince örnek veri geri gelmez.
3. Temizle → boş başlangıç, hata yok, yenileyince örnek veri gelmez.
4. Mevcut veriyle açılış değişmez; bozuk veride örnek yazılmaz.
5. isDemo iken Uzağa gönder onay ister; vazgeçince istek gitmez.
6. Masaüstü/mobil yerleşim bozulmamış, konsol hatası yok.
