# İşlemler: Hızlı Gelir/Gider Ekleme — Design Spec
Date: 2026-12-21

## Overview

Gelir ve gideri herhangi bir sayfadan hızlıca eklemek için **İşlemler** menüsü. Kanvastaki `IslemA` (alttan açılan hızlı ekleme) ile `IslemB`'deki "Son eklenenlerden tekrarla" listesinin karışımı (https://claude.ai/artifact/7Th9QDt9cRW3W3g9ZgM7PH).

## Menü

- **Mobil sekmeler:** Aylar · **İşlemler** · Birikimler · Borçlar · Diğer. **Ara**, Diğer menüsünün en üstüne taşınır (Ara, Raporlar, ayraç, Veri…, Ayarlar). Ara veya Raporlar açıkken Diğer sekmesi aktif.
- **Masaüstü sol menü:** Aylar'ın altına **İşlemler**; aynı form ekranın ortasında pencere olarak açılır.
- İşlemler formu açıkken İşlemler sekmesi/öğesi aktif görünür (`sheetTab`: `'more' | 'tx' | null`, `moreSheetOpen`'ın yerini alır).

## Form (`openTxSheet`)

Alt menü (`#sheet`) olarak açılır; masaüstünde `#sheet` ortalanmış pencere olur (520 px, köşe 20 px, tutamak gizli).

1. **Başlık:** "Yeni işlem" + ay seçici (`<input type="month">`). Varsayılan ay: açık ay sayfası varsa o, yoksa en son açılan ay (`lastMonth`), o da yoksa bu ay.
2. **Son eklenenlerden tekrarla:** seçili ay dışındaki aylardan, en yeniden geriye, seçili ayda **henüz bulunmayan** (tür + ad aynı) en çok 4 kalem. Satır: tip rengi, ad, "Gider · Tip · Ay", tutar, **+**. **+** kalemi (ad, tutar, tip, not; ödenmemiş) seçili aya ekler, satır listeden düşer, "‹ad› ‹Ay›'a eklendi" bildirimi çıkar. Liste boşsa bölüm gizlenir.
3. **Gelir / Gider** seçimi (varsayılan Gider); değişince tip listesi o türün tiplerine döner, girilen tutar/ad/not korunur.
4. **Tutar:** büyük, biçimli tutar alanı (`onAmount*` işleyicileri).
5. **Tip:** yatay kayan çipler (tip rengiyle); seçilince ad boşsa ya da önceki tipin adıysa ad tip adıyla dolar.
6. **Ad** + **Periyot** (− N ay +, 1–60) yan yana; **Not** (opsiyonel).
7. **Geliri ekle / Gideri ekle** (türün renginde).

Kaydet: ad boş olamaz; tutar geçerli ve ≥ 0. Kalem seçili aya eklenir (giderde ödenmemişlerin sonuna — `insertUnpaid`), periyot > 1 ise sonraki aylara da (ödenmemiş). Form kapanır, açık sayfa yeniden çizilir, "Gider eklendi · Aralık 2026" bildirimi çıkar.

## Kapsam dışı

Tuş takımı (C), masaüstü üst bar butonu, kalem düzenleme (mevcut satır içi düzenleme kalır).

## Doğrulama

1. Mobil sekme sırası; Diğer'de Ara + Raporlar; Ara/Raporlar'da Diğer aktif.
2. Form: varsayılan ay, ay değiştirme, tür değiştirince girilenler korunur, tip çipi adı doldurur, periyot, doğrulama hataları, ekleme (ödenmiş sınırı), çoklu ay.
3. Tekrarla: yalnız seçili ayda olmayanlar, + ekler ve satırı düşürür.
4. Masaüstü pencere ve sol menü öğesi; Esc/arka plan kapatır.
5. 375/320 px taşma yok, konsol hatası yok.
