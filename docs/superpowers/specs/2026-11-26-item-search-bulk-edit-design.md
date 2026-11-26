# Kalem Arama ve Toplu Düzenleme — Design Spec
Date: 2026-11-26

## Overview

Topbar'a, `📁 Veri`'nin soluna `🔍 Ara` butonu eklenir. Buton, gelir/gider kalemlerinin arandığı bir sayfa açar. Sonuçlar "aynı kalem" gruplarıdır; bir grup seçilince sağda düzenleyici açılır ve yapılan değişiklik, kalemin geçtiği aylardan seçilenlere toplu uygulanır.

## Eşleşme Kuralı

Kalem kopyaları (periyot/klon) ortak bir kimlik taşımadığı için gruplama ada göre yapılır:

- Grup anahtarı: `${kind}|${normItemName(name)}` — `kind` = `income` | `expense`, `normItemName` = `trim()` + `toLocaleLowerCase('tr')`.
- Tutar, tip, not farklı olsa da aynı tür + aynı ad → aynı grup.
- Kaydedilmemiş yeni kalemler (`_isNew`) gruplara dahil edilmez.

## Topbar

- `#btn-search`, `class="btn-secondary"`, `🔍 <span class="btn-label">Ara</span>`, Veri menüsünün solunda. Dropdown değil; `openSearch()` ile sayfa açar.
- Mobilde yalnızca ikon. 5 butonla 375px'te başlık üç satıra kırılıp ⚙ kenara dayandığı için mobil topbar sıkılaştırılır: padding `0 10px`, gap `6px`, buton padding `6px 9px`, başlık tek satır (`nowrap` + ellipsis); `≤400px`'te başlıkta yalnızca 💰 kalır.

Ek düzeltme: `.pkg-field label` kuralı `.pkg-month-check`'in `display:flex`'ini eziyordu (ay kutucuklarında tutar sağa yaslanmıyor, yazı kalın/gri). `.pkg-field label.pkg-month-check` ile düzeltilir — Birikimler düzenleyicisini de düzeltir.

## Navigasyon / State

- `activeSearchView` (bool), `searchQuery` (string), `searchKind` (`'all'|'income'|'expense'`), `searchSelectedKey` (grup anahtarı | null).
- `openSearch()`: açık bir kalem düzenlemesi varsa iptal eder, diğer görünüm bayraklarını sıfırlar, `activeSearchView = true`.
- `selectMonth`, `selectYearView`, `openPackages`, `openAllTimeReport` → `activeSearchView = false`.
- `renderContent()`: `activePackagesView` → `activeSearchView` → `activeReportView` → `activeYearView` → `activeMonth`.
- Arama metni, tür ve seçili grup sayfadan çıkıp dönünce korunur.

## Sayfa Düzeni

Birikimler sayfasının iki panelli düzeni (`.pkg-page`) kullanılır:
- **Sol (260px):** başlık, arama kutusu, `Tümü / Gelir / Gider` seçici, sonuç listesi.
- **Sağ:** seçili grubun düzenleyicisi; grup seçili değilse "Düzenlemek için soldan bir kalem seç."
- Mobil: paneller alt alta; sol panel en fazla `45vh`, sonuç listesi kendi içinde kayar.

## Arama ve Sonuçlar

- Arama kutusuna yazdıkça yalnızca sonuç listesi yeniden çizilir (input odağı korunur).
- Eşleşme: grup adında, Türkçe büyük/küçük harf duyarsız `includes`.
- Boş arama → tüm gruplar (seçili türe göre).
- Sıralama: ada göre (`localeCompare(…, 'tr')`).
- Satır: tür etiketi (GELİR yeşil / GİDER kırmızı) + ad (en son aydaki yazımıyla), altında `N ay · tutar`. Tutar: tüm aylarda aynıysa tek tutar, değilse `min – max`.
- Sonuç yoksa: "Sonuç yok."

## Düzenleyici

- Başlık: grup adı + tür etiketi.
- Alanlar en son ayın kaleminden doldurulur: **Ad**, **Tutar** (biçimli tutar input'u — `fmtAmountInput`/`parseAmountInput` ve aynı olay işleyicileri), **Tip** (türün tipleri), **Açıklama**.
- **Uygulanacak Aylar:** kalemin her geçişi (aynı ayda iki kez varsa iki satır) — ay etiketi, ödendiyse ` ✓`, mevcut tutar. Hepsi varsayılan seçili. `Tümünü kaldır / Tümünü seç` kestirmesi.
- **Buton:** `Seçili N ayı güncelle` (N = seçili geçişlerin farklı ay sayısı, seçim değiştikçe güncellenir).
- Uygulama: seçili kalemlerin `name`, `amount`, `typeId`, `note` alanları form değerleriyle değiştirilir. `paid`, `id` ve listedeki konum korunur.
- Doğrulama: ad boş olamaz; tutar geçerli ve ≥ 0; en az bir ay seçili. Hata düzenleyicinin altında gösterilir.
- Başarı: `saveState()`, sidebar yenilenir, seçim yeni ada göre güncellenir (aynı ada sahip başka grup varsa birleşirler), `N ay güncellendi` toast'u.
- Not: Açıklama da yazıldığı için seçili aylardaki farklı notlar form değeriyle değişir.

## Kapsam Dışı

Toplu silme, grup birleştirme aksiyonu, tarih aralığı filtresi, not/tip adında arama.

## Doğrulama (tarayıcıda)

1. 🔍 Ara sayfası açılır; diğer görünümlere geçiş ve geri dönüşte arama durumu korunur.
2. Gruplama: farklı tutarlı aynı adlı kalemler tek grup, "kira"/"KİRA"/" Kira " aynı grup; gelir ve gider aynı adla ayrı grup.
3. Arama ve tür filtresi; yazarken input odağı kaybolmaz.
4. Düzenle → yalnızca seçili aylar güncellenir; `paid` ve sıra korunur; toplamlar yeni tutarla güncellenir.
5. Ad değiştirme → seçim yeni grupta kalır; kısmi seçimde eski ad ayrı grup olarak kalır.
6. Doğrulama hataları (boş ad, geçersiz tutar, hiç ay seçili değil).
7. 375px / 320px mobil: topbar taşmaz, paneller alt alta, liste kayar.
