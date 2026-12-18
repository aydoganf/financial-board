# PWA'yı geri alma

Service worker, siteyi bir kez açmış tarayıcılara yerleşir. Yalnızca `sw.js`'yi silip commit'i geri almak, o tarayıcılarda eski service worker'ı çalışır bırakabilir. Doğru sıra:

1. `sw.js`'nin içeriğini aşağıdakiyle değiştir, push et. Bu sürüm yüklendiğinde kendi önbelleklerini siler, kaydını kaldırır ve açık sekmeleri yeniler.

   ```js
   self.addEventListener('install', () => self.skipWaiting());
   self.addEventListener('activate', event => {
     event.waitUntil((async () => {
       const keys = await caches.keys();
       await Promise.all(keys.map(k => caches.delete(k)));
       await self.registration.unregister();
       const clients = await self.clients.matchAll({ type: 'window' });
       clients.forEach(client => client.navigate(client.url));
     })());
   });
   ```

2. `index.html`'deki service worker kayıt satırını (`navigator.serviceWorker.register('sw.js')`) kaldır; manifest ve ikon bağlantıları kalsa da zararsızdır, istersen onları da kaldır.
3. Birkaç gün (cihazlar siteyi en az bir kez açana kadar) bu kendini kaldıran `sw.js`'yi yayında tut; sonra dosyayı tamamen silebilirsin.

Veriler (localStorage) bu adımlardan etkilenmez. Ana ekrana eklenmiş ikon, siteyi tarayıcıda açan bir kısayol olarak kalır.
