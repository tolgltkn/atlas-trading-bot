EXECUTION_ENGINE.md

ATLAS TRADING BOT — OKX Emir Yürütme Motoru

1. Amaç

Execution Engine, AI Decision Engine tarafından onaylanan işlem kararlarını OKX Demo Trading üzerinde güvenli şekilde gerçekleştirmekten sorumludur.

Sorumlulukları:

* Spot emirleri göndermek.
* Futures emirleri göndermek.
* Açık emirleri takip etmek.
* Emirleri iptal etmek.
* Pozisyonları takip etmek.
* Stop-loss ve take-profit emirlerini yönetmek.
* Emir gerçekleşmelerini veritabanına kaydetmek.
* API ve bağlantı sorunlarında güvenli moda geçmek.

Execution Engine kendi başına işlem kararı veremez.

2. Spot ve Futures Ayrımı

Spot ve Futures sistemleri ayrı modüller olarak geliştirilmelidir.

Spot

* LONG yönlü alım işlemleri desteklenir.
* Kullanılabilir USDT bakiyesi kontrol edilir.
* Alınabilecek maksimum miktar hesaplanır.
* İşlem ücreti ve minimum emir miktarı hesaba katılır.
* Satış işlemi mevcut varlık miktarını aşamaz.

Futures

* LONG ve SHORT işlemleri desteklenir.
* Başlangıçta 1x kaldıraç kullanılmalıdır.
* Isolated margin tercih edilmelidir.
* Pozisyon yönü ve büyüklüğü doğrulanmalıdır.
* Funding rate kontrol edilmelidir.
* Likidasyon fiyatı ve marjin seviyesi izlenmelidir.
* Hedge ve net position mode uyumluluğu kontrol edilmelidir.

Başlangıçta Futures tarafında tek pozisyon modu kullanılmalı ve uygulama bu modu OKX hesabından doğrulamalıdır.

3. Emir Türleri

İlk sürümde desteklenecek emirler:

* Market
* Limit
* Stop-loss
* Take-profit

Market emirleri yalnızca spread ve slippage kontrolleri geçildiğinde kullanılmalıdır.

Limit emirleri belirlenen süre içinde gerçekleşmezse sistem yeniden değerlendirme yapmalı, eski emri kontrolsüz şekilde tekrar göndermemelidir.

4. Emir Açma Akışı

Bir işlem aşağıdaki sırayla yürütülmelidir:

1. AI Decision Engine işlem adayı üretir.
2. Risk Management Engine işlemi onaylar.
3. Execution Engine hesap ve bakiye kontrolü yapar.
4. Sembolün minimum miktar ve fiyat adımlarını OKX’ten alır.
5. Emir miktarını hesaplar.
6. Emir parametrelerini doğrular.
7. OKX Demo Trading’e emri gönderir.
8. Borsadan emir kimliğini alır.
9. Emir durumunu WebSocket veya REST üzerinden takip eder.
10. Gerçekleşen miktarı ve ortalama fiyatı kaydeder.
11. Pozisyon koruma emirlerini oluşturur.
12. Stop-loss emrinin borsada aktif olduğunu doğrular.
13. Telegram üzerinden işlem durumunu bildirir.

Koruyucu stop doğrulanmadan işlem tamamlanmış kabul edilmemelidir.

5. Stop-Loss ve Take-Profit Güvenliği

* Stop-loss mümkün olduğunda borsa tarafında tutulmalıdır.
* Stop emrinin gerçekten kabul edildiği doğrulanmalıdır.
* Kısmi gerçekleşmeler hesaba katılmalıdır.
* Pozisyon miktarı ile koruma emri miktarı uyumlu olmalıdır.
* Emir reddedilirse yeniden deneme ve acil durum prosedürü uygulanmalıdır.
* Bağlantı kopsa bile mevcut koruyucu emirler borsada kalmalıdır.

Stop-loss emri başarısız olursa:

1. Telegram’a kritik bildirim gönder.
2. Yeni işlemleri durdur.
3. Pozisyonu korumak için güvenli kurtarma prosedürünü başlat.
4. Gerekirse pozisyonu azalt veya kapat.
5. Sonucu veritabanına kaydet.

Koruma emrinin kabul edilmesi ile aktif olması aynı şey kabul edilmemelidir. Emir durumu ayrıca doğrulanmalıdır.

6. Emir Tekrarı ve Duplicate Protection

Ağ hatalarında aynı emrin iki kez gönderilmesini önlemek zorunludur.

Her emir için benzersiz clOrdId oluşturulmalıdır.

Sistem:

* Emir göndermeden önce benzersiz kimlik üretmeli.
* Aynı kimlikle ikinci kez yeni emir oluşturmamalı.
* Zaman aşımında önce OKX’ten mevcut emir durumunu sorgulamalı.
* Emir durumu kesinleşmeden yeni emir göndermemeli.

7. Emir Durumları

Aşağıdaki durumlar takip edilmelidir:

* CREATED
* SUBMITTED
* LIVE
* PARTIALLY_FILLED
* FILLED
* CANCELED
* REJECTED
* EXPIRED
* UNKNOWN

UNKNOWN durumunda otomatik olarak yeni emir gönderilmemelidir. Önce borsa ile durum senkronizasyonu yapılmalıdır.

8. Pozisyon Yönetimi

Sistem aşağıdaki verileri sürekli takip etmelidir:

* Pozisyon yönü
* Pozisyon miktarı
* Ortalama giriş fiyatı
* Anlık fiyat
* Gerçekleşmemiş kâr/zarar
* Kullanılan marjin
* Likidasyon fiyatı
* Stop-loss seviyesi
* Take-profit seviyesi
* Funding maliyeti
* İşlem ücretleri

Pozisyon verileri belirli aralıklarla OKX hesabındaki gerçek verilerle karşılaştırılmalıdır.

9. OKX API Güvenliği

* Başlangıçta yalnızca Demo Trading kullanılmalıdır.
* API key, secret ve passphrase kaynak koduna yazılmamalıdır.
* Gizli bilgiler .env üzerinden okunmalıdır.
* Withdraw izni kesinlikle kapalı olmalıdır.
* API key yalnızca gerekli okuma ve işlem izinlerine sahip olmalıdır.
* VPS kurulduğunda IP allowlist uygulanmalıdır.
* API erişimi başarısız olursa yeni emir gönderimi durdurulmalıdır.

Demo API bağlantısı ile canlı API bağlantısı kesin olarak ayrılmalıdır.

Demo isteklerinde OKX’in gerektirdiği simülasyon header’ı x-simulated-trading: 1 kullanılmalıdır. Canlı hesapta bu header kullanılmamalıdır.

Uygulama açılışında hesap ortamı doğrulanmalı; Demo yerine canlı hesap algılanırsa sistem emir gönderimini reddetmelidir.

10. Rate Limit ve Bağlantı Yönetimi

* OKX API rate limit kurallarına uyulmalıdır.
* Gereksiz REST istekleri azaltılmalıdır.
* Piyasa verileri için WebSocket tercih edilmelidir.
* Bağlantı koparsa otomatik yeniden bağlantı denenmelidir.
* Yeniden bağlantı sonrası açık emir ve pozisyonlar yeniden senkronize edilmelidir.
* API hataları loglanmalıdır.
* Tekrarlanan başarısızlıkta sistem SAFE MODE’a geçmelidir.

11. SAFE MODE

Aşağıdaki durumlarda SAFE MODE aktif olmalıdır:

* API bağlantısının kesilmesi.
* Hesap verilerinin senkronize edilememesi.
* Emir durumunun belirsiz kalması.
* Stop-loss doğrulamasının başarısız olması.
* Beklenmeyen pozisyon büyüklüğü.
* Bakiye veya marjin uyuşmazlığı.
* Sistem saatinin ciddi şekilde sapması.
* API kimlik doğrulama hatası.

SAFE MODE:

* Yeni işlem açılmasını engeller.
* Mevcut koruyucu emirleri korur.
* Açık pozisyonları izlemeye devam eder.
* Telegram’a uyarı gönderir.
* Sorun çözülmeden otomatik normal moda dönmez.

12. Telegram Entegrasyonu

İşlem bildirimleri:

* Emir gönderildi.
* Emir gerçekleşti.
* Emir kısmen gerçekleşti.
* Emir iptal edildi.
* Stop-loss aktif.
* Take-profit gerçekleşti.
* Pozisyon kapandı.
* Emir reddedildi.
* API bağlantısı kesildi.
* SAFE MODE aktif oldu.

Her bildirimde sembol, yön, miktar ve emir durumu bulunmalıdır. Hassas API bilgileri hiçbir zaman bildirilmemelidir.

13. Modül Yapısı

execution/
├── okx_client.py
├── spot_executor.py
├── futures_executor.py
├── order_manager.py
├── position_manager.py
├── protection_manager.py
├── account_sync.py
├── execution_validator.py
└── safe_mode.py

14. Test Senaryoları

* Başarılı market emri.
* Başarılı limit emri.
* Kısmi gerçekleşme.
* Emir iptali.
* Aynı emrin tekrar gönderilmesinin engellenmesi.
* API zaman aşımı.
* API bağlantı kesintisi.
* Stop-loss reddedilmesi.
* Pozisyon miktarı uyuşmazlığı.
* Yetersiz bakiye.
* Minimum emir miktarı hatası.
* Yanlış hesap ortamı.
* WebSocket bağlantı kesintisi.
* SAFE MODE geçişi.

Bütün testler OKX Demo Trading ortamında yapılmalıdır.

15. Tamamlanma Kriterleri

* Spot emirleri güvenli şekilde gönderilebilmeli.
* Futures LONG ve SHORT emirleri desteklenmeli.
* Emir durumları takip edilebilmeli.
* Tekrarlanan emirler engellenmeli.
* Pozisyonlar OKX ile senkronize edilebilmeli.
* Stop-loss ve take-profit doğrulanabilmeli.
* Bağlantı hatalarında SAFE MODE devreye girmeli.
* Telegram bildirimleri çalışmalı.
* Bütün işlemler veritabanına kaydedilmeli.
* Canlı hesapta işlem gönderimi teknik olarak engellenmiş olmalı.