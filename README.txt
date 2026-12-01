TV UYGULAMASI - WEB SÜRÜMÜ

Dosyalar:
- index.html: Ana ekran
- live.html: M3U kanal listesi ve oynatıcı

Canlı TV M3U kaynağı: https://manos-list.oekici328.workers.dev/playlist.m3u
BluFlix: https://ios.bfv1.cc.cd/ios/

Cloudflare Pages: ZIP içeriğini çıkarıp klasör içeriğini Upload assets ile yükleyin.
GitHub Pages: index.html, live.html ve README.txt dosyalarını deponun kök dizinine yükleyin; Settings > Pages bölümünden main / root seçin.

ÖNEMLİ: Tarayıcıdan M3U okunabilmesi için liste sunucusunun CORS başlığında Access-Control-Allow-Origin izni vermesi gerekir. HTTPS site, HTTP playlist kaynağını engellediği için kaynak HTTPS olarak tanımlanmıştır. Kanal yayınları HLS (.m3u8) ise hls.js ile oynatılır; diğer formatların desteği cihaz/tarayıcıya bağlıdır. Yayın sunucularının da tarayıcı erişimine izin vermesi gerekir.
