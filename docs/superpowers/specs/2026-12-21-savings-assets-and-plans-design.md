# Birikimler: Varlıklarım + Planlarım — Design Spec
Date: 2026-12-21

## Overview

Birikimler sayfası iki sekmeye ayrılır: **Varlıklarım** (elde bulunan TL, döviz, altın) ve **Planlarım** (bugünkü birikim paketleri). Mobilde Planlarım, Borçlar gibi **liste → detay** akışına geçer (yatay kayan şerit kalkar). Kanvas: `BirikimA` (Planlarım) ve `BirikimD` (Varlıklarım), https://claude.ai/artifact/7Th9QDt9cRW3W3g9ZgM7PH.

## Sekmeler

- Sol panelin başlığında (mobilde liste ekranının üstünde) **Varlıklarım | Planlarım** segmenti. Seçim `savingsTab`'ta tutulur; ilk açılışta varlık varsa Varlıklarım, yoksa Planlarım.
- İki sekme de `.pkg-page` iki panel düzenini kullanır: solda liste, sağda detay/editör.

## Planlarım

- Paket kodu ve hesaplar değişmez.
- Liste zincir zincir gruplanır: her zincir bir kutu; alt planlar girintili (↳); zincirde birden çok plan varsa altta **Genel toplam** satırı. Satırda plan adı, altında kısa açıklama ("Oran %30 · 3 ay" / "Sabit ₺5.000 / ay · 2 ay"), sağda toplam.
- Masaüstünde davranış aynı (ilk açılışta ilk plan seçili).
- Mobil (≤640 px): seçim yokken yalnız liste (tam genişlik, dikey); bir plana dokununca, yeni plan/alt plan ya da düzenle açılınca yalnız sağ panel ve üstte **‹ Birikimler** geri düğmesi. Sayfa her açılışta listeden başlar. Eski yatay şerit kuralları kaldırılır.

## Varlıklarım

- `state.assets: Asset[]`, `Asset = { id, name, unit, amount, note, updatedAt }`; `unit` borçlardaki birimlerle aynı (`TRY`, `USD`, `EUR`, `GRAM`, `CEYREK`, `YARIM`, `TAM`), biçim `fmtDebt`. Yalnız güncel miktar tutulur (hareket geçmişi yok). `normalizeState` boş dizi ekler; örnek veriye 5 varlık eklenir.
- Grup birimden: TL → **Nakit (TL)**, Dolar/Euro → **Döviz**, altınlar → **Altın**.
- Sol panel: üç özet kutusu (TL, Döviz, Altın) — her birim kendi toplamıyla, aynı gruptaki birimler " · " ile (kur çevirisi yok); gruplanmış liste (ad, altında not ya da "Güncellendi gg.aa.yyyy", sağda miktar); **+ Varlık ekle**.
- Sağ panel: editör (Ad, Tutar + Birim, Not; Kaydet / Sil; "Son güncelleme"). Tutar ya da birim değişince `updatedAt` bugün olur. Ad boş olamaz, tutar ≥ 0; silme onaylı.
- Mobilde liste ↔ editör, **‹ Birikimler** ile geri.
- Varlıklar ay hesaplarını, planları ve borçları etkilemez.

## Doğrulama

1. Sekme geçişi ve hatırlanması; varsayılan sekme.
2. Planlar: zincir gruplama, genel toplam, masaüstü davranışı aynı; mobil liste ↔ detay ↔ editör, yeni plan/alt plan, silme sonrası listeye dönüş.
3. Varlıklar: ekle/düzenle/sil, birim değişimi, updatedAt, özet kutuları, gruplar, doğrulama.
4. 1280/375/320 px, konsol hatası yok.
