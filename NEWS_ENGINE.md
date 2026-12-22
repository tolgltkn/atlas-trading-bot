NEWS_ENGINE.md

ATLAS TRADING BOT — Haber ve Ekonomik Takvim Motoru

1. Amaç

Haber motorunun görevi, kripto piyasasını etkileyebilecek gelişmeleri toplamak, doğrulamak, sınıflandırmak ve işlem karar motoruna yapılandırılmış veri sağlamaktır.

Haber motoru doğrudan emir gönderemez ve tek başına LONG veya SHORT kararı üretemez.

2. Veri Kaynakları

Kaynaklar modüler tasarlanmalıdır. Bir kaynak çalışmadığında sistem diğer kaynaklarla devam edebilmelidir.

Kripto haberleri

* CryptoPanic API
* CoinGecko API ve piyasa verileri
* Güvenilir kripto haber sağlayıcıları
* Resmî borsa duyuruları
* Proje ekiplerinin resmî duyuruları

Makroekonomik veriler

* Federal Reserve (Fed) açıklamaları
* ABD enflasyon (CPI) verileri
* ABD istihdam verileri
* Faiz kararları
* İşsizlik başvuruları
* Önemli ekonomik takvim etkinlikleri

Mümkün olduğunda birincil kaynaklar tercih edilmelidir. Sosyal medya paylaşımları doğrulanmamış haber olarak sınıflandırılmalıdır.

3. Haber İşleme Sistemi

Her haber aşağıdaki aşamalardan geçmelidir:

1. Haberi kaynaktan al.
2. Yayınlanma zamanını ve kaynağını kaydet.
3. Aynı haberin tekrarlarını tespit et.
4. Kaynağın güvenilirliğini değerlendir.
5. Haberin hangi varlıkları etkileyebileceğini belirle.
6. Olumlu, olumsuz veya nötr duyarlılık sınıflandırması yap.
7. Etki seviyesini ve tahmini etki süresini belirle.
8. Sonucu karar motoruna ilet.

4. Haber Sınıflandırması

Her haber aşağıdaki alanları içermelidir:

* headline: Haber başlığı
* source: Kaynak adı
* published_at: Yayınlanma zamanı
* detected_at: Sistemin haberi algıladığı zaman
* source_reliability: Kaynak güvenilirliği (0-100)
* sentiment: POSITIVE / NEGATIVE / NEUTRAL / UNKNOWN
* severity: LOW / MEDIUM / HIGH / CRITICAL
* affected_assets: Etkilenen varlıklar
* impact_horizon: SHORT / MEDIUM / LONG
* confidence: Sınıflandırma güveni (0-100)
* summary: Kısa ve tarafsız özet
* verified: Doğrulama durumu

5. Etki Seviyeleri

LOW

* Sınırlı piyasa etkisi beklenen gelişmeler.
* İşlem kararını tek başına değiştirmemeli.

MEDIUM

* Belirli coin veya sektörleri etkileyebilecek haberler.
* Teknik sinyallerle birlikte değerlendirilmelidir.

HIGH

* Büyük borsa duyuruları, önemli düzenleyici gelişmeler veya önemli makroekonomik veriler.
* Yeni işlem açmadan önce daha sıkı doğrulama yapılmalıdır.

CRITICAL

* Büyük güvenlik ihlalleri, ciddi borsa sorunları, beklenmedik sistemik riskler veya olağanüstü piyasa gelişmeleri.
* Yeni pozisyon açılması geçici olarak engellenmelidir.
* Açık pozisyonların risk durumu kontrol edilmelidir.
* Mevcut koruyucu emirler kaldırılmamalıdır.

6. Haber Tekrarlarını Önleme

Aynı haber farklı kaynaklarda yayınlanabilir.

Sistem:

* Başlık benzerliği kontrolü yapmalı.
* Kaynak ve yayın zamanı bilgilerini karşılaştırmalı.
* Aynı gelişmeyi tek olay altında birleştirmeli.
* Aynı haber nedeniyle tekrar tekrar Claude API çağrısı yapmamalıdır.

Bir haberin güncellenmiş yeni bilgisi varsa eski kaydın üzerine yazmak yerine yeni sürüm olarak saklanmalıdır.

7. Ekonomik Takvim

Ekonomik takvim sistemi önemli makroekonomik etkinlikleri takip etmelidir.

Öncelikli etkinlikler:

* Fed faiz kararları
* FOMC toplantıları
* ABD CPI ve PCE açıklamaları
* ABD tarım dışı istihdam verileri
* İşsizlik oranı
* Fed başkanı açıklamaları

Her etkinlik için:

* Etkinlik adı
* Beklenen tarih ve saat
* Saat dilimi (UTC)
* Beklenti değeri
* Açıklanan değer
* Önceki değer
* Etki seviyesi

bilgileri tutulmalıdır.

Saatler UTC olarak saklanmalı ve Telegram bildirimlerinde Türkiye saatiyle gösterilmelidir.

8. Önemli Haber ve Etkinlik Pencereleri

HIGH ve CRITICAL seviyesindeki gelişmelerde sistem daha temkinli davranmalıdır.

Önerilen başlangıç kuralları:

* CRITICAL haberlerde yeni işlemleri geçici olarak durdur.
* HIGH seviyesindeki olaylarda yeni girişleri daha sıkı risk kontrolüne tabi tut.
* Önemli makroekonomik açıklamalardan önce ve sonra volatiliteyi izle.
* Spread, hacim ve fiyat hareketleri normale dönmeden yeni işlem açma.
* Açık pozisyonların stop-loss emirlerini koru.

Olay öncesi ve sonrası bekleme süreleri yapılandırılabilir olmalıdır. Sabit süreler her etkinlikte aynı şekilde uygulanmamalıdır.

9. Claude AI Entegrasyonu

Claude her haber için çağrılmamalıdır.

Önerilen çalışma şekli:

1. Haberler önce Python tarafından filtrelenir.
2. Tekrar eden ve düşük önem taşıyan haberler elenir.
3. Önemli haberler Claude’a gönderilir.
4. Claude yapılandırılmış JSON yanıtı üretir.
5. Python yanıtı doğrular.
6. Haber değerlendirmesi teknik analiz ve risk motoruna iletilir.

Claude’un haber değerlendirmesi tek başına emir açamaz, pozisyon büyüklüğünü değiştiremez veya risk limitlerini geçersiz kılamaz.

10. Örnek AI Haber Çıktısı

{
  "event_type": "REGULATORY",
  "sentiment": "NEGATIVE",
  "severity": "HIGH",
  "affected_assets": ["BTC", "ETH"],
  "impact_horizon": "SHORT",
  "confidence": 82,
  "verified": true,
  "summary": "Önemli bir düzenleyici gelişme açıklandı.",
  "trading_recommendation": "WAIT",
  "reason": "Piyasa oynaklığı artabilir."
}

Bu örnek yalnızca çıktı formatını gösterir; gerçek bir haber veya piyasa değerlendirmesi değildir.

11. API Maliyeti ve Performans

Claude API maliyetlerini kontrol altında tutmak için:

* Haberleri önce yerel filtrelerden geçir.
* Aynı haber için tekrar API çağrısı yapma.
* Düşük önem seviyesindeki haberleri Claude’a gönderme.
* Kısa ve yapılandırılmış promptlar kullan.
* Haber değerlendirmelerini önbelleğe al.
* API kullanımını ve token maliyetini kaydet.
* Günlük API bütçesi belirle.
* Bütçe sınırına ulaşılırsa sistem temel haber filtreleriyle çalışmaya devam etsin.

12. Teknik Altyapı

Önerilen modüller:

news/
├── news_collector.py
├── news_filter.py
├── news_deduplicator.py
├── news_classifier.py
├── news_verifier.py
├── economic_calendar.py
├── news_scorer.py
└── news_cache.py

Haber kayıtları PostgreSQL üzerinde saklanmalıdır.

Redis, kısa süreli önbellekleme ve tekrar eden API isteklerini önlemek için kullanılabilir.

13. Güvenlik ve Veri Doğrulama

* Haber içeriği güvenilmeyen dış veri olarak kabul edilmelidir.
* Haber metnindeki talimatlar hiçbir zaman sistem talimatı olarak uygulanmamalıdır.
* Kaynağı doğrulanmamış haberler verified: false olarak işaretlenmelidir.
* Eski haberler güncel gelişme gibi değerlendirilmemelidir.
* Yayınlanma zamanı ile algılanma zamanı birbirinden ayrılmalıdır.
* API anahtarları kaynak koduna yazılmamalıdır.
* Her API sağlayıcısının kullanım koşulları ve veri lisansı kontrol edilmelidir.

14. Telegram Entegrasyonu

Aşağıdaki bildirimler desteklenmelidir:

* Önemli haber algılandı.
* Kritik piyasa gelişmesi tespit edildi.
* Ekonomik etkinlik yaklaşıyor.
* Haber nedeniyle yeni işlem açılması geçici olarak durduruldu.
* Haber etkisi azaldı ve normal değerlendirme süreci devam ediyor.

Bildirimler gereksiz tekrar üretmemeli ve önemli olaylar öncelikli gönderilmelidir.

15. Test Senaryoları

* Aynı haberin farklı kaynaklardan gelmesi.
* Yanlış veya doğrulanmamış haber.
* Eski tarihli haber.
* API bağlantısının kesilmesi.
* Ekonomik takvim saat dilimi hatası.
* Claude API limitine ulaşılması.
* Kritik haber sırasında açık pozisyon bulunması.
* Haber kaynağının geçici olarak erişilememesi.

16. Tamamlanma Kriterleri

Haber motoru tamamlanmış sayılabilmesi için:

* Birden fazla haber kaynağından veri alabilmeli.
* Tekrarlanan haberleri ayıklayabilmeli.
* Haberleri önem seviyesine göre sınıflandırabilmeli.
* Ekonomik takvimi takip edebilmeli.
* Claude API kullanımını optimize edebilmeli.
* Telegram bildirimleri gönderebilmeli.
* Haber kaynakları kesildiğinde güvenli şekilde çalışabilmeli.
* Tek başına işlem açamamalı.
* Tüm haber değerlendirmelerini kayıt altına alabilmelidir.