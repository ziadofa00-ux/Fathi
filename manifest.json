self.addEventListener('install', e => {
  e.waitUntil(caches.open('videocloud-v1').then(c => c.addAll(['videocloud.html','manifest.json'])));
});
self.addEventListener('fetch', e => {
  e.respondWith(caches.match(e.request).then(r => r || fetch(e.request)));
});