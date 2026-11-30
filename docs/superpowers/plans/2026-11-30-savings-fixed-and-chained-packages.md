# Birikim Paketleri — Sabit Tutar ve Zincir Paketler Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Paketlere sabit tutar modu ve tek zincir halinde bağımlı alt paketler eklemek; paket ve zincir toplamlarını göstermek.

**Architecture:** `index.html` Savings Packages bölümünde. Zincir ilişkisi `parentId` ile saklanır; aylar, kullanılabilir tutarlar ve katkılar her çizimde hesaplanır (saklanmaz). Tüm hesaplar tek bir `pkgMonthRows(pkg)` fonksiyonundan geçer; `pkgTotal`, düzenleyici bilgi kutusu, detay tablosu ve zincir özeti onu kullanır.

**Spec:** `docs/superpowers/specs/2026-11-30-savings-fixed-and-chained-packages-design.md`

## Global Constraints

- Eski paketler migration'sız çalışır (`mode` yok → `'rate'`, `parentId` yok → kök).
- Sabit tutar `available` yetmese de aynen sayılır; ⚠ ile işaretlenir.
- Commit'ler conventional + `Co-Authored-By: Claude Opus 5.5 <noreply@anthropic.com>`.

---

### Task 1: Hesap modeli

**Interfaces (Produces):**
- `pkgParent(pkg): Pkg|null`, `pkgChild(pkg): Pkg|null`
- `pkgAncestry(pkg): Pkg[]` — kökten pakete kadar (dahil)
- `pkgChain(pkg): Pkg[]` — paketin bulunduğu tüm zincir (kök → son)
- `pkgMonthKeys(pkg): string[]` — kökün `months`'u
- `pkgContribution(pkg, available): number`
- `pkgMonthRows(pkg): { key, available, contrib, short }[]`
- `pkgAvailableAfter(pkg): { key, value }[]` — pakete ait katkı düşüldükten sonra kalan (alt paket düzenleyicisi için)
- `pkgTotal(pkg)` (yeniden yazılır), `pkgChainTotal(pkg)`, `pkgRateLabel(pkg)`

- [ ] Yardımcıları `pkgTotal`'ın yerine yaz.
- [ ] Konsolda doğrula: eski paket toplamı aynı; sabit mod 9 × 50.000; zincir hesapları elle hesapla eşleşir.

### Task 2: UI — liste, düzenleyici, detay, silme

- [ ] State: `newPkgParentId`; `pkgNewChild(parentId)`; `pkgNewPackage`/`pkgOpenEditor`/`pkgSelectItem` onu sıfırlar.
- [ ] Liste: kök → zincir sırası, `.pkg-list-item.child` + `--depth` girintisi, `↳` önek; mobilde girinti yok.
- [ ] Düzenleyici: mod segmenti (`.pkg-modes`/`.pkg-mode`, `.search-kinds` stilini paylaşır), oran/sabit alanı, alt pakette ay bilgisi kutusu, `#pkg-error`.
- [ ] `savePackage`: mod, oran, sabit tutar, doğrulama, `parentId`, alt pakette `months: []`.
- [ ] Detay: üst paket satırı, `+ Alt Paket Ekle`, yeni sütunlar ve ⚠, Zincir Özeti.
- [ ] `deletePackage`: zincirde aşağısını da sil, onay metni.
- [ ] Spec'teki 8 doğrulama maddesini tarayıcıda çalıştır.
- [ ] Commit — `feat: fixed-amount and chained savings packages`
