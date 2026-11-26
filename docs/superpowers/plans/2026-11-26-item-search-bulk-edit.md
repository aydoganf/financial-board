# Kalem Arama ve Toplu Düzenleme Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** `🔍 Ara` sayfası: gelir/gider kalemlerini ada göre gruplayıp aramak, bir grubu seçip seçili aylardaki tüm geçişlerini tek seferde düzenlemek.

**Architecture:** `index.html` içinde yeni `/* ── Search ── */` bölümü. Gruplar her çizimde `state.months`'tan hesaplanır (`getItemGroups()`), saklanmaz. Görünüm, Raporlar/Birikimler kalıbıyla global bayrak (`activeSearchView`) + `renderContent()` dalı. Sayfa `.pkg-page` iki panelli düzenini yeniden kullanır. Arama kutusuna yazarken yalnızca `#search-results` yeniden çizilir (odak korunur). Düzenleyici, tutar alanı için mevcut `fmtAmountInput` / `parseAmountInput` / `onAmount*` işleyicilerini kullanır.

**Tech Stack:** Vanilla HTML/CSS/JS, tek dosya.

**Spec:** `docs/superpowers/specs/2026-11-26-item-search-bulk-edit-design.md`

## Global Constraints

- Grup anahtarı `${kind}|${name.trim().toLocaleLowerCase('tr')}`; `_isNew` kalemler hariç.
- Toplu güncelleme yalnızca `name`, `amount`, `typeId`, `note` değiştirir; `paid`, `id`, sıra korunur.
- UI metinleri Türkçe. Commit'ler conventional + `Co-Authored-By: Claude Opus 5.5 <noreply@anthropic.com>`.

---

### Task 1: Arama sayfası ve toplu düzenleme

**Files:** Modify `index.html` — CSS (`/* Search */` bloğu + mobil kurallar), topbar (`#btn-search`), state değişkenleri, görünüm sıfırlamaları (`selectMonth`, `selectYearView`, `openPackages`, `openAllTimeReport`), `renderContent`, yeni Search JS bölümü (Reports bölümünden önce).

**Interfaces (Produces):**
- State: `activeSearchView: boolean`, `searchQuery: string`, `searchKind: 'all'|'income'|'expense'`, `searchSelectedKey: string|null`, `lastSearchGroups: Group[]`
- `normItemName(name: string): string`
- `getItemGroups(): Group[]` — `Group = { key, kind, name, latest: Item, occurrences: [{ monthKey, item }], monthCount, min, max }`; `occurrences` ay sırasına göre, `latest` son geçiş.
- `filterItemGroups(groups): Group[]` — tür + arama filtresi, ada göre sıralı.
- `openSearch()`, `setSearchQuery(v)`, `setSearchKind(k)`, `selectSearchGroup(i)` (index → `lastSearchGroups`)
- `renderSearchPage()`, `renderSearchResults()`, `renderSearchEditor()`
- `onSearchOccChange(cb)`, `toggleAllSearchOcc()`, `updateSearchSaveLabel()`, `applySearchEdit()`

- [ ] **Step 1:** CSS — arama kutusu, tür seçici, sonuç satırları, `.search-occ-grid` (`repeat(auto-fill, minmax(200px, 1fr))`), `.pkg-field` için `select`/`textarea`/`.amount-field` stilleri; mobilde sol panel `width:100%; max-height:45vh`.
- [ ] **Step 2:** Topbar butonu + state + görünüm sıfırlamaları + `renderContent` dalı.
- [ ] **Step 3:** Gruplama/filtre yardımcıları ve sayfa/sonuç/düzenleyici çizimi.
- [ ] **Step 4:** `applySearchEdit()` — doğrulama, seçili geçişlere `Object.assign(item, { name, amount, typeId, note })`, `saveState`, sidebar, seçimi yeni anahtara taşı, toast.
- [ ] **Step 5:** Topbar'ı 375/320px'te ölç; taşıyorsa mobil başlığı küçült.
- [ ] **Step 6:** Spec'teki 7 doğrulama maddesini tarayıcıda çalıştır (konsol + ekran görüntüsü).
- [ ] **Step 7:** Commit — `feat: add item search with bulk edit across months`
