# Mobil Alt Sekme Çubuğu Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** ≤640 px için alt sekme çubuğu, alt menüler, kompakt ay özeti, mobil kalem işlemleri ve kart listeli yıl özeti.

**Architecture:** Mobil ile masaüstü farklı işaretleme gerektirdiğinde ikisi birden çizilir ve CSS ile biri gizlenir (`.summary-mobile`, `.year-mobile`, `.item-more`). Alt menüler tek bir `#sheet` öğesine `openSheet(html)` ile yazılır.

**Spec:** `docs/superpowers/specs/2026-12-17-mobile-tabbar-design.md`

## Global Constraints

- Masaüstü (>640 px) görünüm ve davranış değişmez.
- Her task ayrı commit (conventional + `Co-Authored-By: Claude Opus 5.5 <noreply@anthropic.com>`); her task sonunda uygulama çalışır.

---

### Task 1: Sekme çubuğu ve alt menü
- [ ] `#mobile-bar`, çekmece CSS/JS'i kaldır; `#tabbar`, `#sheet`, `#sheet-backdrop` ekle; `openSheet`/`closeSheet`/`openMoreSheet`; `closeDrawer` → `closeSheet`; `renderSidebar` sekmeleri de işaretler; Esc kapatır.
- [ ] Doğrula (375/320/1280), commit: `feat: bottom tab bar and sheets on mobile`

### Task 2: Ay sayfası mobil
- [ ] `.summary-mobile` kartı; satırda `.item-more` (⋯) + `openItemSheet`; `moveItem`; mobilde tutamak/✏/🗑 gizli; pasta grafik `.pie-body` dikey.
- [ ] Doğrula, commit: `feat: compact month page on mobile`

### Task 3: Yıl özeti mobil
- [ ] `.year-mobile` (toplam kartı + ay kartları); mobilde tablo gizli.
- [ ] Doğrula, commit: `feat: card list year summary on mobile`
