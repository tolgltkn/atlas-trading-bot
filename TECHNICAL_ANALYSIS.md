TECHNICAL_ANALYSIS.md

ATLAS TRADING BOT — Teknik Analiz ve Sinyal Motoru

1. Amaç

Teknik analiz motorunun görevi OKX piyasalarından alınan fiyat ve hacim verilerini analiz ederek işlem fırsatlarını belirlemektir.

Motor doğrudan emir gönderemez. Ürettiği sinyaller AI Decision Engine ve Risk Management Engine tarafından değerlendirilmelidir.

2. Zaman Dilimleri

4H — Ana Trend

* Genel piyasa yönünü belirler.
* EMA 50 ve EMA 200 ilişkisini inceler.
* Trend gücünü ADX ile ölçer.
* Ana destek ve direnç bölgelerini belirler.

1H — Trend Doğrulama

* 4H yönünün devam edip etmediğini kontrol eder.
* RSI ve MACD momentumunu değerlendirir.
* Hacim artışını inceler.
* Trend dönüşü ihtimalini araştırır.

15M — İşlem Girişi

* Giriş fırsatını belirler.
* EMA 9 ve EMA 21 ilişkisini inceler.
* VWAP konumunu kontrol eder.
* RSI ve hacim doğrulaması yapar.
* ATR üzerinden stop mesafesi hesaplar.

3. Kullanılacak İndikatörler

EMA

* EMA 9
* EMA 21
* EMA 50
* EMA 200

Trend yönü ve hareketli ortalama ilişkileri için kullanılır.

RSI

* Periyot: 14
* 70 üzeri aşırı alım bölgesi olarak değerlendirilir.
* 30 altı aşırı satım bölgesi olarak değerlendirilir.
* Tek başına alım veya satım sinyali oluşturmaz.

MACD

* Fast: 12
* Slow: 26
* Signal: 9

Momentum ve olası yön değişimlerini değerlendirmek için kullanılır.

ADX

* Periyot: 14
* 20 altı: Zayıf trend.
* 20-25: Trend oluşumu.
* 25 üzeri: Daha güçlü trend.

Bollinger Bands

* Periyot: 20
* Standart sapma: 2

Volatilite ve fiyatın bantlara göre konumunu değerlendirmek için kullanılır.

ATR

* Periyot: 14

Volatiliteyi ve stop-loss mesafesini belirlemeye yardımcı olur.

VWAP

Günlük VWAP kullanılmalı ve fiyatın VWAP üzerindeki veya altındaki konumu değerlendirilmelidir.

OBV

Hacim akışının fiyat hareketini destekleyip desteklemediğini kontrol eder.

4. Piyasa Verileri

Aşağıdaki veriler toplanmalıdır:

* OHLCV mum verileri
* İşlem hacmi
* Bid/Ask spread
* Order book derinliği
* Funding rate
* Open interest
* Son fiyat
* ATR ve volatilite
* Likidite koşulları

Veriler eksik veya güncel değilse yeni sinyal üretilmemelidir.

5. LONG Sinyali

LONG adayı oluşturmak için aşağıdaki koşullar değerlendirilir:

1. 4H grafikte yükseliş yönü veya kabul edilebilir trend yapısı bulunmalı.
2. 1H grafikte momentum yükselişi desteklemeli.
3. 15M grafikte giriş için teknik doğrulama oluşmalı.
4. Hacim hareketi desteklemeli.
5. Spread ve likidite uygun olmalı.
6. Yakın direnç bölgesine göre yeterli potansiyel bulunmalı.
7. Haber ve ekonomik takvim kaynaklı ciddi risk olmamalı.

Tüm koşulların aynı anda gerçekleşmesi zorunlu değildir; ancak kritik filtreler geçilmeden işlem adayı oluşturulmamalıdır.

6. SHORT Sinyali

SHORT adayı için:

1. 4H grafikte düşüş yönü veya uygun trend yapısı bulunmalı.
2. 1H momentum düşüşü desteklemeli.
3. 15M grafikte giriş doğrulaması oluşmalı.
4. Satış hacmi ve fiyat hareketi uyumlu olmalı.
5. Spread ve likidite uygun olmalı.
6. Yakın destek bölgesine göre yeterli potansiyel bulunmalı.
7. Haber ve ekonomik takvim kaynaklı ciddi risk olmamalı.

SHORT işlemleri yalnızca OKX Futures tarafında değerlendirilmelidir.

7. Sinyal Puanlama Sistemi

Her aday için 100 puan üzerinden değerlendirme yapılmalıdır.

Önerilen ağırlıklar:

* 4H trend: 25 puan
* 1H momentum: 20 puan
* 15M giriş koşulları: 20 puan
* Hacim doğrulaması: 10 puan
* Destek/direnç yapısı: 10 puan
* Likidite ve spread: 10 puan
* Haber durumu: 5 puan

Başlangıç değerlendirmesi:

* 80-100: Güçlü aday
* 65-79: İzlemeye değer
* 50-64: Zayıf aday
* 0-49: İşlem adayı değil

Puanlama tek başına emir açtırmaz. Kritik risk filtreleri puandan bağımsız çalışmalıdır.

8. Destek ve Direnç

Sistem:

* Önceki swing high ve swing low seviyelerini tespit etmeli.
* Yakın destek ve direnç bölgelerini hesaplamalı.
* Sahte kırılımları kontrol etmeli.
* Kırılım sonrası mum kapanışını beklemeli.
* Hacim doğrulaması aramalı.

Destek ve direnç tek bir fiyat noktası yerine fiyat bölgesi olarak değerlendirilebilir.

9. Stop-Loss ve Take-Profit

Stop ve hedef seviyeleri ATR, piyasa yapısı ve risk/ödül oranıyla hesaplanmalıdır.

Başlangıç kuralları:

* Stop seviyesi teknik geçersizlik noktasının ötesinde olmalı.
* Minimum hedef risk/ödül oranı 1:2 olmalı.
* Stop mesafesi aşırı genişse işlem reddedilmeli.
* İşlem açıldıktan sonra borsadaki koruyucu stop emrinin gerçekten aktif olduğu doğrulanmalı.
* Stop-loss hiçbir zaman yalnızca uygulama belleğinde tutulmamalı.

10. Piyasa Koşulu Filtreleri

Aşağıdaki durumlarda işlem açılması engellenmeli veya değerlendirme sıkılaştırılmalıdır:

* Aşırı düşük likidite.
* Olağan dışı spread.
* Ani volatilite artışı.
* Veri sağlayıcı bağlantı problemi.
* Önemli ekonomik açıklama öncesi belirsizlik.
* Birbirini doğrulamayan zaman dilimleri.
* Yetersiz mum verisi.
* Günlük risk limitinin aşılması.

11. AI Decision Engine Entegrasyonu

Teknik analiz motoru AI Decision Engine’e yapılandırılmış veri göndermelidir.

Örnek alanlar:

* Symbol
* Timeframe
* Trend direction
* RSI
* MACD
* EMA values
* ADX
* ATR
* VWAP
* Volume ratio
* Support/resistance
* Spread
* Funding rate
* Open interest
* Technical score

Claude bu verileri yorumlayabilir ancak teknik veri hesaplamalarını mümkün olduğunca Python tarafında yapmak gerekir.

12. Sinyal Çıktısı

Örnek:

{
  "symbol": "BTC-USDT-SWAP",
  "direction": "LONG",
  "technical_score": 84,
  "trend_4h": "BULLISH",
  "momentum_1h": "BULLISH",
  "entry_15m": "CONFIRMED",
  "rsi_15m": 56,
  "adx_1h": 28,
  "volume_confirmation": true,
  "risk_reward": 2.1,
  "signal_status": "CANDIDATE"
}

Bu yalnızca örnek veri yapısıdır, gerçek piyasa sinyali değildir.

13. Teknik Modül Yapısı

technical/
├── market_data.py
├── candle_manager.py
├── indicators.py
├── trend_analyzer.py
├── momentum_analyzer.py
├── volume_analyzer.py
├── support_resistance.py
├── signal_scorer.py
└── technical_engine.py

14. Test ve Doğrulama

* İndikatör hesaplamaları bilinen örneklerle karşılaştırılmalı.
* Eksik mum verisi test edilmeli.
* Kapanmamış mumların sinyal üretmesi engellenmeli.
* Farklı piyasa koşullarında backtest yapılmalı.
* İşlem ücretleri ve slippage hesaba katılmalı.
* Overfitting kontrolü yapılmalı.
* Backtest sonuçları out-of-sample verilerle doğrulanmalı.

15. Tamamlanma Kriterleri

* 15M, 1H ve 4H verileri alınabilmeli.
* İndikatörler doğru hesaplanmalı.
* Trend ve momentum analizi yapılabilmeli.
* LONG ve SHORT adayları üretilebilmeli.
* Sinyal puanı hesaplanabilmeli.
* Kritik veri ve risk filtreleri uygulanmalı.
* AI Decision Engine ile veri alışverişi yapılabilmeli.
* Tüm sinyaller kayıt altına alınmalı.