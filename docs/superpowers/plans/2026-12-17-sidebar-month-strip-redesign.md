# Yeni Yerleşim (Sol Menü + Ay Şeridi, Teal) Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Kanvastaki A yerleşimini ve Teal paletini `index.html`'e uygulamak.

**Architecture:** Önce renkler değişkenlere toplanır (görünüm değişir, yapı aynı). Sonra topbar + yıl ağacı yerine statik sol menü gelir; `renderSidebar()` yalnız aktif durumu günceller. Ay şeridi `renderMonthStrip()` ile ay/yıl görünümlerinin başına eklenir. Son iki adım emoji/ikon temizliği ve mobil.

**Spec:** `docs/superpowers/specs/2026-12-17-sidebar-month-strip-redesign-design.md`

## Global Constraints

- Her task sonunda uygulama çalışır; her task ayrı commit (conventional + `Co-Authored-By: Claude Opus 5.5 <noreply@anthropic.com>`).
- Mevcut işlevler (ay işlemleri, birikimler, arama, raporlar, senkronizasyon) davranış olarak değişmez.
- Doğrulama tarayıcıda (`.claude/launch.json` → `static`, localhost:8765) panelin kendi localStorage'ı ile.

---

### Task 1: Teal renk değişkenleri ve Manrope
- [ ] `:root` değişkenlerini spec §1 tablosuna göre güncelle/ekle; Manrope `<link>`; `body` font.
- [ ] Gömülü renkleri değişkenlere bağla (CSS + şablonlar); `grep` ile kalan eski mavileri kontrol et.
- [ ] Tarayıcıda ay sayfası, birikimler, ara, raporlar, ayarlar ekran görüntüsü.
- [ ] Commit: `style: switch to teal palette and Manrope`

### Task 2: Sol menü iskeleti
- [ ] HTML: `#topbar` ve `#main` yerine `#mobile-bar`, `#sidebar` (statik menü), `#content`; Veri alt listesi menü içinde.
- [ ] JS: `renderSidebar()` → aktif durum; `lastMonth`; `openMonths()`; Raporlar doğrudan; `toggleDataMenu`/`closeDataMenu` yeni panel; `openYears`/`toggleYear`/reports menüsü kaldır; `init` dinleyicileri.
- [ ] CSS: sol menü, mobil çekmece (`#mobile-bar` + mevcut drawer kuralları).
- [ ] Doğrula: tüm menü öğeleri, aktif durum, Veri işlemleri, mobil çekmece.
- [ ] Commit: `feat: move top menu into a left sidebar`

### Task 3: Ay şeridi
- [ ] `stripYear`, `renderMonthStrip()`, `setStripYear(delta)`; ay ve yıl görünümlerinin başına ekle; `navigateMonth` ve başlık okları kaldır.
- [ ] Doğrula: ay seçimi, noktalar, yıl okları, Yıl özetini aç, klonla.
- [ ] Commit: `feat: add month strip above month and year views`

### Task 4: Sayfa stilleri ve ikonlar
- [ ] Özet kartları, bölüm kartları, butonlar; satır aksiyonları SVG; sayfa başlıklarından emoji.
- [ ] Doğrula: ay işlemleri, birikimler, ara, raporlar, ayarlar/tipler.
- [ ] Commit: `style: restyle pages and replace emoji with icons`

### Task 5: Mobil
- [ ] Şerit yatay kaydırma + seçili ayı ortalama; 375/320 px kontrol.
- [ ] Commit: `style: mobile month strip and sidebar drawer`
