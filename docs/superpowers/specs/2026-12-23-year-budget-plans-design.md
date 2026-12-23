# Bütçe planı (yıllık) — Design Spec
Date: 2026-12-23

## Overview

Her yıl için bir maaş/bütçe planı: farklı zam oranları yan yana senaryo olarak denenir. Üç ekran: **liste → yeni yıl planı → planı görüp düzenleme**. Kanvas: `ButcePlanlar`, `ButceYeniPlan`, `ButcePlan` ve mobil karşılıkları, https://claude.ai/artifact/7Th9QDt9cRW3W3g9ZgM7PH. Ay hesaplarını, birikimleri ve borçları etkilemez.

## Veri

`state.budgetPlans: Plan[]` (`normalizeState` boş dizi ekler):

- `Plan = { id, year, base, benefits, selectedId, scenarios, ratePoints, items }` — yıl başına bir plan. `base` bugünkü baz maaş, `benefits` mevcut yan haklar toplamı.
- `scenarios: { id, raise, score, rate }` — `rate` null ise prim oranı puandan hesaplanır, sayı ise elle girilmiştir (%).
- `ratePoints: { id, score, rate }` — puan → prim oranı (%) tablosu; aradaki puanlar doğrusal, uçlarda sabit.
- `items: { id, name, kind, amount, per, on, counted }` — `kind`: `monthly` | `yearly` | `bonus`. `per[scenarioId]` tek senaryoya özel tutar. Primde `on`: `new` | `old` maaş, `counted: false` = toplam dışı.

## Hesap

- Yeni baz maaş = `base × (1 + zam)`
- Maaş ödemesi = yeni baz maaş + aylık kalemler
- Fark = maaş ödemesi − `base` − `benefits`
- Prim = (yeni ya da eski maaş) × prim oranı
- Yıllık ek gelir = aylık kalemler × 12 + yılda bir kalemler + sayılan primler
- Toplam aylık ortalama = yeni baz maaş + yıllık ek gelir / 12

## Ekranlar

- **Liste:** yıl (yeniden eskiye), baz maaş, seçili zam, her ay yatan, aylık ortalama; silme satır içinde onaylanır.
- **Yeni yıl planı:** planı olmayan yıllardan biri; "Önceki plandan devam et" (kaynak plan + gerçekleşen zam → yeni baz maaş ve mevcut yan haklar, ikisi de değiştirilebilir; kalem adlarındaki yıllar ilerler) ya da "Boş plan". Kopya kaynağa bağlı kalmaz.
- **Düzenleme (masaüstü):** senaryo tablosu; sütunlar zam oranına göre sıralı, ilk sütun yatay kaydırmada sabit. Kalem ekleme ve prim ayarı pencerede. Boşaltılan senaryo hücresi "Hepsi için" tutarına, boşaltılan prim oranı puandan gelen orana döner.
- **Düzenleme (≤640 px):** senaryo çipleri + form; seçili senaryoyu düzenler.
- Her giriş anında kaydedilir; hesaplar yazarken yerinde güncellenir (sayfa yeniden çizilmez, odak kaybolmaz).
- Navigasyon: masaüstünde sol menü, mobilde **Diğer**.

## Gizlilik

Repo herkese açık: örnek veride yalnız uydurma tutarlar kullanılır.
