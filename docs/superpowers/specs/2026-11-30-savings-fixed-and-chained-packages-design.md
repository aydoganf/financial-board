# Birikim Paketleri — Sabit Tutar ve Bağımlı (Zincir) Paketler — Design Spec
Date: 2026-11-30

## Overview

1. Paket birikimi **oran (%)** ya da **sabit tutar (₺)** ile tanımlanabilir. Sabit modda her seçili ay için sabit tutar katkı sayılır.
2. Bir pakete **bağımlı alt paket** oluşturulabilir. Alt paket, üst paketin aylarından dilediklerini seçer; seçtiği her ay, üst paketlerin katkısı düşüldükten sonra kalan tutar üzerinden kendi oranı ya da sabit tutarıyla hesaplanır. Paketler ayrı ayrı ve zincirin genel toplamı olarak görülür.

## Veri Modeli

```js
{ id, name,
  mode: 'rate' | 'fixed',      // yoksa 'rate'
  effectiveRate: number,       // oran modunda kullanılır; sabit modda da saklanır (geri dönünce korunur)
  fixedAmount: number,         // sabit modda kullanılır; yoksa 0
  months: string[],            // ana pakette seçili aylar; alt pakette üst paketin aylarından seçilenler ([] = eski kayıt → üstün tüm ayları)
  extraItems: [{ label, amount }],
  parentId: string | null }    // yoksa null (ana paket)
```

Mevcut paketler migration gerektirmez: `mode` yok → oran, `parentId` yok → ana paket.

## Yapı: Tek Zincir

- Her paketin en fazla **bir** alt paketi olur; alt paketin de alt paketi olabilir (Ev → Mobilya → Tatil).
- Alt paketin etkin ayları = kendi `months`'u ∩ üst paketin etkin ayları (üst paketin sırasıyla). Üst paket bir ayı çıkarırsa alt paketten de düşer.
- Ay seçimi eklenmeden önce kaydedilmiş alt paketlerde `months` boştur → üst paketin tüm ayları (toplamları değişmez). Yeni kayıtta alt paket için en az bir ay seçmek zorunludur, böylece boş liste yalnızca eski kayıtlarda kalır.
- Üst paketi bulunamayan paket (ör. dışarıdan bozuk veri) kök gibi davranır.

## Hesaplama

Zincir `[P0 (kök), P1, …, Pn]`, her kök ayı `k` için:

```
available(P0, k) = ayın kalanı (gelir − gider)
contrib(P, k)    = P.mode === 'fixed' ? P.fixedAmount : available(P, k) × P.effectiveRate / 100
available(Pi, k) = available(Pi−1, k) − contrib(Pi−1, k)
```

- Paket toplamı = Σ contrib(P, k) + P'nin ekstra kalemleri. Ekstra kalemler alt paketlerin `available` değerini etkilemez.
- Genel toplam = zincirdeki paket toplamlarının toplamı.
- **Sabit tutar aynen sayılır**: `available` yetmese de katkı = sabit tutar; alt pakete negatif `available` düşer.
- Oran modunda negatif `available` → negatif katkı (bugünkü davranış).
- **Uyarı (⚠)**: `available < 0` ya da `contrib > available` olan aylar.

## UI

### Liste (sol panel)
- Kökler mevcut sırayla; her kökün altında zinciri, girintili ve `↳` önekiyle (`--depth` ile `padding-left`). Mobilde (yatay şerit) girinti yok, önek kalır.
- Her satırda paketin kendi toplamı.

### Düzenleyici
- **Birikim Türü:** `Oran (%) | Sabit Tutar (₺)` segment seçici. Oran → mevcut sayı alanı (0–100). Sabit → biçimli tutar alanı (`fmtAmountInput`/`parseAmountInput` + `onAmount*` işleyicileri).
- **Ana pakette:** ay listesi bugünkü gibi (geçmiş aylar gizli, pakette seçili olanlar hariç).
- **Alt pakette:** üst paketin aylarından seçim (onay kutuları). Not: "Üst paketin (*Ad*) aylarından seç"; her ayın yanında bu pakete kalan kullanılabilir tutar (üst zincirin katkıları düşülmüş). Yeni alt pakette hepsi seçili gelir; `Tümünü kaldır / seç` kestirmesi. Üst pakette ay yoksa "Üst pakette seçili ay yok." Hiç ay seçilmeden kaydedilemez ("En az bir ay seçin.").
- Yeni alt paket düzenleyicisinin başlığı: "Yeni Alt Paket".
- Doğrulama (kaydette): oran 0–100; sabit tutar geçerli ve ≥ 0. Hata kaydet çubuğunda gösterilir.

### Detay
- Başlık altında bilgi satırı: `Oran: 50%` ya da `Sabit: ₺50.000,00 / ay`; alt paketse ` · ↳ Üst paket: *Ad*` (tıklanabilir).
- Zincirin son paketiyse **+ Alt Paket Ekle** butonu (Düzenle'nin yanında).
- Tablo: `Kalem | Kullanılabilir | Genel Kalan Miktar | Katkı`; ⚠ olan aylarda kullanılabilir hücresinde ⚠ (title: "Bu ayın kalanı yetersiz"). Ekstra kalemler ve Toplam. (Oran/sabit her satırda aynı olduğu için sütun yerine bilgi satırında bir kez gösterilir — 375px'te dört sütunlu tablo taşıyordu.)
- Mobil: düzenleyici padding 16px, tablo hücrelerinde yatay padding 6px.
- **Genel Kalan Miktar** sütunu (Kullanılabilir ile Katkı arasında): ay bazında `ayın kalanı − bu zincirdeki paketlerin o ay ayırdığı katkıların toplamı` (o ayı seçmemiş alt paketler sayılmaz; zincir dışındaki paketler düşülmez). Negatifse kırmızı; ekstra kalem satırlarında `—`. Zincirdeki her paketin detayında aynı ay için aynı değer. Mobilde son sütun (Katkı) kart içinde yatay kaydırılarak görülür.
- Zincirde 1'den fazla paket varsa **Zincir Özeti** kartı: her paket (girintili, mevcut paket kalın, tıklanınca o pakete gider) ve toplamı; altta **Genel Toplam**. Zincirdeki her paketin detayında aynı özet.

### Silme
- Alt paketleri olan paket silinince altındaki tüm paketler de silinir. Onay: "Bu paket ve altındaki N paket silinecek. Emin misiniz?"; alt paketi yoksa mevcut mesaj.

## Kapsam Dışı

Mevcut paketi başka paketin altına taşıma, alt paketi köke çevirme, bir pakete birden fazla alt paket.

## Doğrulama (tarayıcıda)

1. Eski formatlı paket (mode/parentId yok) oran modunda açılır, toplamı değişmez.
2. Sabit mod: 9 ay × ₺50.000 = ₺450.000 (+ ekstralar); kalanı yetmeyen ayda ⚠.
3. Mod değiştirip kaydetme; oran/sabit değeri diğer moda geçince korunur.
4. Alt paket: üst paketin aylarından bir alt küme seçilir, düzenleyicide kullanılabilir tutarlar = kalan − üst katkı; oran ve sabit modla doğru toplam.
5. 3 halkalı zincir: her halka üstündekilerin katkısını düşer; Zincir Özeti ve Genel Toplam doğru.
6. Üst paketten ay çıkar → alt paketlerden de düşer; eski (months boş) alt paket toplamı değişmez.
7. Ortadaki paketi sil → altındakiler de silinir (onay metni doğru).
8. Doğrulama hataları; 375px mobil görünüm.
