TELEGRAM_CONTROL_CENTER.md

ATLAS TRADING BOT — Telegram Kontrol Merkezi

1. Amaç

Telegram kontrol merkezinin görevi ATLAS Trading Bot sistemini uzaktan izlemek ve yetkilendirilmiş komutlarla yönetmektir.

Telegram üzerinden:

* Sistem durumu görüntülenmeli.
* Bakiye takip edilmeli.
* Açık pozisyonlar görüntülenmeli.
* İşlem geçmişi incelenebilmeli.
* Günlük ve haftalık raporlar alınabilmeli.
* Bot duraklatılabilmeli.
* Yeni işlemler tekrar etkinleştirilebilmeli.
* Acil durumlarda pozisyonlar yönetilebilmelidir.

2. Kullanıcı Yetkilendirme

Telegram botuna yalnızca önceden tanımlanmış kullanıcılar erişebilmelidir.

Güvenlik kuralları:

* Telegram User ID allowlist kullanılmalı.
* Username tek başına kimlik doğrulama olarak kullanılmamalı.
* Yetkisiz kullanıcıların bütün komutları reddedilmeli.
* Yönetici ve standart kullanıcı rolleri ayrılmalı.
* Kritik işlemlerde ikinci onay istenmeli.
* Bütün yönetim işlemleri loglanmalı.

Telegram Bot Token environment variable üzerinden okunmalıdır.

3. Komutlar

Genel komutlar

/start
Botun başlangıç mesajını gösterir.

/help
Kullanılabilir komutları listeler.

/status
Sistemin genel durumunu gösterir.

/balance
Demo hesap bakiyesini gösterir.

/positions
Açık pozisyonları gösterir.

/trades
Son işlemleri gösterir.

/profit
Toplam ve günlük kâr/zararı gösterir.

/daily
Günlük performans raporu.

/weekly
Haftalık performans raporu.

/cost
Claude API kullanım ve maliyet raporu.

/market
Takip edilen piyasaların durumunu gösterir.

/news
Önemli haberleri gösterir.

/analysis
Son teknik analiz sonuçlarını gösterir.

Kontrol komutları

/pause
Yeni işlem açılmasını durdurur.

/resume
Yeni işlem açılmasına tekrar izin verir. Ancak bütün risk kontrolleri geçerli kalır.

/risk
Aktif risk parametrelerini gösterir.

/kill
Yeni emirleri durdurur ve acil durum prosedürünü başlatır. Koruyucu stop-loss emirlerini otomatik silmez.

/close
Yetkilendirilmiş pozisyon kapatma işlemini başlatır. Kullanıcıdan açık onay alınmalıdır.

4. Komut Güvenlik Seviyeleri

Seviye 1 — Bilgi

* /status
* /balance
* /positions
* /trades
* /profit
* /daily
* /weekly
* /cost
* /market
* /news
* /analysis
* /risk

Seviye 2 — Sistem kontrolü

* /pause
* /resume

Bu komutlarda kullanıcı yetkisi kontrol edilmeli ve işlem kayıt altına alınmalıdır.

Seviye 3 — Kritik işlemler

* /close
* /kill

Bu komutlarda:

* Yönetici yetkisi aranmalı.
* İkinci onay istenmeli.
* Onay için süre sınırı uygulanmalı.
* İşlem sonucu Telegram’a bildirilmelidir.

5. /status Çıktısı

Örnek:

ATLAS TRADING BOT

System: RUNNING
Environment: OKX DEMO
Mode: FULL AUTO
Spot: ENABLED
Futures: ENABLED
AI Engine: ACTIVE
News Engine: ACTIVE
Risk Engine: ACTIVE
Execution Engine: ACTIVE

Open Positions: 2
Daily PnL: +12.40 USDT
Daily Loss Limit: NOT REACHED
API Cost Today: 0.18 USD

6. /positions Çıktısı

Her pozisyon için:

* Coin
* Piyasa türü
* LONG veya SHORT
* Giriş fiyatı
* Güncel fiyat
* Miktar
* Stop-loss
* Take-profit
* Gerçekleşmemiş PnL
* Açılış zamanı

Pozisyon verileri mümkün olduğunca OKX hesabından doğrulanmalıdır.

7. /pause ve /resume Davranışı

/pause:

* Yeni işlem açılmasını durdurur.
* Mevcut pozisyonları kapatmaz.
* Mevcut stop-loss emirlerini korur.
* Açık emirleri otomatik iptal etmez; ayrı bir politika ile yönetir.
* Telegram üzerinden durum bildirir.

/resume:

* Yeni işlemlere tekrar izin verir.
* Önce sistem sağlık kontrolü yapar.
* Hesap, API, pozisyon ve risk senkronizasyonunu kontrol eder.
* Hata varsa resume reddedilir.

8. /kill Davranışı

/kill kritik acil durum komutudur.

* Yeni emir gönderimini derhal durdurur.
* Yeni pozisyon açılmasını engeller.
* Koruyucu stop-loss emirlerini korur.
* Açık emirler ve pozisyonlar kontrol edilir.
* Acil durum bildirimi gönderilir.
* Yönetici onayı olmadan normal moda dönülmez.

Kill komutu otomatik olarak bütün pozisyonları kapatmamalıdır. Pozisyon kapatma ayrı bir onaylı prosedür olmalıdır.

9. Telegram Bildirimleri

Aşağıdaki olaylarda bildirim gönderilmelidir:

* Bot başlatıldı.
* Bot durduruldu.
* Yeni işlem açıldı.
* İşlem kapandı.
* Stop-loss tetiklendi.
* Take-profit gerçekleşti.
* Kritik haber algılandı.
* API bağlantısı kesildi.
* SAFE MODE aktif oldu.
* Günlük zarar limiti doldu.
* Günlük rapor hazırlandı.
* Claude API maliyet limiti aşıldı.

Bildirim tekrarları engellenmelidir.

10. Bildirim Yoğunluğu

Bildirimler üç seviyede sınıflandırılmalıdır:

LOW:

* Normal sistem bilgileri.

MEDIUM:

* İşlem açılışı ve kapanışı.
* Günlük raporlar.

HIGH:

* Stop-loss sorunu.
* API bağlantı problemi.
* Risk limiti ihlali.
* SAFE MODE.
* Kritik piyasa gelişmeleri.

HIGH seviyesindeki bildirimler öncelikli gönderilmelidir.

11. Teknik Altyapı

Python tarafında Telegram Bot API kullanılmalıdır.

Önerilen kütüphane:

* python-telegram-bot

Modül yapısı:

telegram_bot/
├── bot.py
├── command_handlers.py
├── auth.py
├── notifications.py
├── confirmation_manager.py
├── message_formatter.py
└── telegram_config.py

Telegram botu ile trading engine arasında doğrudan kontrolsüz erişim olmamalıdır.

Komutlar güvenli bir servis katmanından geçmelidir.

12. Güvenlik

* Bot Token kaynak koduna yazılmamalıdır.
* Telegram User ID doğrulanmalıdır.
* Hassas bilgiler Telegram mesajlarında gösterilmemelidir.
* Kritik komutlar için onay mekanizması kullanılmalıdır.
* Onaylar kısa süreli ve tek kullanımlık olmalıdır.
* Komutlar rate limit kontrolünden geçmelidir.
* Tüm komutlar loglanmalıdır.
* Yetkisiz erişim denemeleri kaydedilmelidir.

13. Test Senaryoları

* Yetkili kullanıcı komutu.
* Yetkisiz kullanıcı komutu.
* Geçersiz komut.
* Tekrarlanan komut.
* /pause işlemi.
* /resume sağlık kontrolü.
* /kill işlemi.
* /close onay mekanizması.
* Telegram bağlantı kesintisi.
* Bildirim gönderilememesi.
* Bot yeniden başlatıldığında durumun korunması.

14. Tamamlanma Kriterleri

* Telegram komutları çalışmalı.
* Yetkisiz erişim engellenmeli.
* Kritik işlemler onaylanmalı.
* Pozisyonlar görüntülenebilmeli.
* Raporlar alınabilmeli.
* Sistem durumu takip edilebilmeli.
* Pause ve kill mekanizmaları güvenli çalışmalı.
* Telegram bağlantı hataları sistemin işlem güvenliğini bozmamalıdır.