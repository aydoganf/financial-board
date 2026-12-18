# Yüklenebilir Web Uygulaması (PWA) — Design Spec
Date: 2026-12-18

## Overview

Uygulama Android'de Chrome'dan "Uygulamayı yükle" ile ana ekrana kendi ikonuyla eklenebilir, adres çubuğu olmadan tam ekran açılır ve çevrimdışı çalışır. Kod ve veri (localStorage) değişmez; değişiklik yalnız eklemedir ve geri alınabilir.

## Dosyalar

- `manifest.webmanifest`: `name`/`short_name` "Finansal Pano", `lang: tr`, `start_url: "./"`, `scope: "./"`, `display: standalone`, `theme_color: #2b3a8c` (lacivert), `background_color: #f5f6fa`, ikonlar: `icons/icon-192.png`, `icons/icon-512.png` (`purpose: any`), `icons/maskable-512.png` (`purpose: maskable`).
- `icons/`: lacivert zemin üzerinde beyaz cüzdan (sol menüdeki marka ikonu). "any" ikonlar yuvarlatılmış kare; maskable tam kare, simge güvenli alanın (%80 daire) içinde. `apple-touch-icon.png` (180) da eklenir.
- `sw.js` (service worker):
  - Kurulumda `./`, `./index.html`, manifest ve ikonlar önbelleğe alınır.
  - **Ağ öncelikli**: aynı kökenli GET istekleri önce ağdan; başarılı yanıt önbelleği günceller; ağ yoksa önbellekten. İnternet varken her zaman en güncel sürüm açılır.
  - Google Fonts (fonts.googleapis.com / fonts.gstatic.com): önbellek öncelikli (çevrimdışıyken de Manrope).
  - JSONBin ve diğer kökenler, GET dışı istekler: dokunulmaz.
  - Sürümlü önbellek adı; `activate`'te eski önbellekler silinir; `skipWaiting` + `clients.claim`.
- `index.html`: `<link rel="manifest">`, `<meta name="theme-color">`, favicon ve apple-touch-icon bağlantıları; yükte service worker kaydı (yalnız `http(s)` — `file://` açılışında değil).

## Geri alma

`docs/pwa-rollback.md`: commit'i geri almadan önce `sw.js`'yi kendini kaldıran sürümle değiştirme adımları (yalnız dosyayı silmek, siteyi daha önce açmış tarayıcılarda eski service worker'ı bırakır).

## Doğrulama

1. Manifest geçerli JSON, ikonlar doğru boyutta ve erişilebilir.
2. Service worker kaydolur, etkinleşir; önbellekte kabuk dosyaları var.
3. Çevrimdışı simülasyonda (`fetch` hata verirken) sayfa önbellekten gelir; çevrimiçiyken ağdan.
4. Uygulama davranışı ve veriler değişmemiş; konsol hatası yok.
5. GitHub Pages'te `/financial-board/` alt yolunda göreli yollar çalışır.
