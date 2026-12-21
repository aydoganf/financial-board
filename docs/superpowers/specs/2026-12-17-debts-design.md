# Borçlar Sayfası — Design Spec
Date: 2026-12-17

## Overview

Verilen ve alınan borçları, vadelerini ve parçalı ödemelerini izleyen yeni bir **Borçlar** sayfası. Borçlar aylık gelir/gider tablolarından, yıl özetinden, raporlardan ve birikimlerden **bağımsızdır**.

## Veri Modeli

`state.debts: Debt[]`

```js
Debt    = { id, direction: 'lent' | 'borrowed', person, amount, unit, date, dueDate, note, payments: Payment[] }
Payment = { id, date, amount, note }
```

- `unit`: `TRY` | `USD` | `EUR` | `GRAM` | `CEYREK` | `YARIM` | `TAM` (TL, Dolar, Euro, Gram/Çeyrek/Yarım/Tam altın). Yoksa `TRY` (birimden önce kaydedilmiş borçlar). Ödemeler borcun birimindedir. Biçim: `₺1.250,00`, `$1.250,00`, `€1.250,00`; altın `12,5 gr altın`, `3 çeyrek altın` (en çok 2 ondalık, gereksiz sıfırsız). Ödemesi olan borcun birimi değiştirilemez (seçici pasif + açıklama).
- `lent` = **Verdim** (karşı taraf bana borçlu, alacak), `borrowed` = **Aldım** (ben borçluyum).
- `date`, `dueDate`: `YYYY-MM-DD`; `dueDate` boş olabilir (`''`).
- `paid = Σ payments.amount`, `remaining = amount − paid`; `remaining ≤ 0` → **Kapandı**.
- Ödemenin anlamı yönden gelir: `lent` → "Geri aldım", `borrowed` → "Geri ödedim".
- `normalizeState()`: `savingsPackages` ve `debts` yoksa `[]`; `initState`, `importData` ve `syncFromRemote` sonrası çağrılır (eski yedekler ve uzak veri sorunsuz yüklenir; eski içe aktarmada eksik `savingsPackages` hatası da giderilir).

## Kurallar

- Yeni/düzenle: kişi boş olamaz; tutar > 0; düzenlerken tutar `paid` altına inemez.
- Ödeme: tarih zorunlu; tutar > 0 ve ≤ `remaining`.
- Borç silme onayı: "‹kişi› ile olan borç ödemeleriyle birlikte silinecek. Emin misiniz?"; ödeme silme onaysız.
- Vade (yalnız açık borç): `dueDate < bugün` → kırmızı **Vadesi geçti**; 0–7 gün → **N gün kaldı** (0 → **Bugün**).

## Sayfa (masaüstü)

`.pkg-page` iki panel düzeni (`.debt-page`):

- **Sol**: başlık "Borçlar"; **Açık / Kapanan / Tümü** filtresi (birimler karışık olduğu için genel Alacaklarım/Borçlarım toplamı gösterilmez) (varsayılan Açık); liste; altta **+ Yeni borç**.
- Liste satırı: kişi (kalın), yön etiketi (Verdim/Aldım), sağda kalan; altında "₺toplam · vade 23.10.2026" ve vade rozeti; kapalılarda "Kapandı". Sıralama: açıklar vadeye göre artan (vadesiz sonda, eşitse tarih), kapananlar son ödeme/borç tarihine göre azalan.
- **Sağ**:
  - Seçim yok → "Bir borç seç ya da yeni borç ekle."
  - **Detay**: kişi + yön etiketi + vade rozeti; Düzenle / Sil; "Tutar · Ödenen · Kalan" üç sayı; ilerleme çubuğu; borç tarihi, vade, not; **Ödemeler** listesi (tarih, tutar, not, sil) — tarih artan; boşsa "Henüz ödeme yok."; açık borçta **ödeme ekle** formu (Tarih [bugün], Tutar [biçimli], Not, "Geri aldım/Geri ödedim olarak ekle").
  - **Editör** (yeni/düzenle): Verdim/Aldım segmenti (yön düzenlemede de değiştirilebilir), Kişi, Tutar + Birim, Borç tarihi [bugün], Vade (ops.), Not; Kaydet / Vazgeç.
- State: `activeDebtsView`, `debtFilter` ('open'|'closed'|'all'), `selectedDebtId`, `debtEditing` (null | 'new' | id).

## Mobil (≤640 px)

- Liste ve detay ayrı ekran: seçim/editör yokken sol panel tam ekran; varken yalnız sağ panel ve üstte **‹ Borçlar** geri düğmesi.
- ≤400 px: detaydaki Tutar / Ödenen / Kalan kutuları alt alta (etiket solda, tutar sağda); üç sütunda 320 px'e sığmıyordu.
- Sekme çubuğu: **Aylar · Birikimler · Borçlar · Ara · Diğer** (2026-12-21'den itibaren **Aylar · İşlemler · Birikimler · Borçlar · Diğer**; Ara Diğer'e taşındı — bkz. `2026-12-21-transactions-sheet-design.md`). **Diğer** menüsünün en üstünde **Raporlar**; raporlar açıkken Diğer sekmesi aktif.

## Masaüstü menü

Sol menüde Birikimler'in altına **Borçlar** (ikon: el/handshake yerine `hand-coins`).

## Kapsam Dışı

Faiz, taksit planı, hatırlatma, ödemeyi ay sayfasına kalem yapma, aramada borçlar.

## Doğrulama (tarayıcıda)

1. Yeni borç (verdim/aldım), doğrulama hataları, düzenleme (tutar < ödenen engeli), silme.
2. Parçalı ödeme ekle/sil; kalan ve ilerleme; kalan 0 → Kapandı, filtrelerde doğru yerde; fazla ödeme engeli.
3. Birimler (TL/Dolar/Euro/altın) biçimi ve kilidi, sıralama, vade rozetleri (geçmiş / ≤7 gün / bugün).
4. Eski yedek (debts ve savingsPackages yok) içe aktarılınca hata yok.
5. Mobil: sekme çubuğu, Diğer › Raporlar, liste ↔ detay ↔ editör geçişleri, 320 px taşma yok.
6. Masaüstünde diğer sayfalar etkilenmemiş; konsol hatası yok.
