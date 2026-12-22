BACKTEST_AND_OPTIMIZATION.md

ATLAS TRADING BOT — Backtest ve Strateji Optimizasyonu

1. AMAÇ

Backtest sisteminin amacı, ATLAS Trading Bot stratejilerini geçmiş piyasa verileri üzerinde test etmek ve gerçek zamanlı demo işlemlerinden önce performanslarını değerlendirmektir.

Sistem aşağıdaki sorulara cevap verebilmelidir:

* Strateji geçmişte nasıl performans gösterdi?
* Hangi piyasa koşullarında başarılı oldu?
* Hangi piyasa koşullarında zarar etti?
* İşlem başına ortalama kazanç ve kayıp nedir?
* İşlem maliyetleri düşüldüğünde strateji hâlâ kârlı mı?
* Maksimum düşüş (drawdown) ne kadar?
* Strateji farklı coinlerde çalışıyor mu?
* Sonuçlar farklı zaman dilimlerinde tutarlı mı?

Backtest sonuçları gelecekte kâr garantisi olarak değerlendirilmemelidir.

2. BACKTEST ALTYAPISI

Önerilen teknolojiler:

* Python
* Pandas
* NumPy
* VectorBT veya özel event-driven backtest altyapısı
* PostgreSQL
* Matplotlib

İlk sürümde basit ve denetlenebilir bir backtest motoru oluşturulmalıdır.

Strateji kuralları canlı sistemde kullanılan teknik analiz motoruyla aynı olmalıdır.

Backtest ve canlı sistem arasında farklı sinyal hesaplama mantıkları bulunmamalıdır.

3. GEÇMİŞ VERİLER

Aşağıdaki veriler kullanılmalıdır:

* OHLCV mum verileri
* 15M mumları
* 1H mumları
* 4H mumları
* İşlem hacmi
* Funding rate geçmişi
* İşlem ücretleri
* Spread ve mümkünse order book verileri

Veriler OKX üzerinden alınabilir.

Veri kalitesi kontrol edilmelidir:

* Eksik mumlar tespit edilmeli.
* Tekrarlanan kayıtlar temizlenmeli.
* Zaman damgaları UTC olmalı.
* Bozuk fiyat ve hacim kayıtları filtrelenmeli.
* Farklı zaman dilimleri doğru eşleştirilmelidir.

Veri eksikliği bulunan dönemler ayrıca raporlanmalıdır.

4. LOOK-AHEAD BIAS ÖNLEME

Backtest gelecekteki verileri kullanarak geçmişte karar vermemelidir.

Kurallar:

* Sinyal yalnızca kapanmış mumlardan üretilmelidir.
* Emir, sinyalin üretildiği kapanıştan sonra gerçekleşebilir kabul edilmelidir.
* Gelecekte açıklanan ekonomik veriler geçmişte biliniyormuş gibi kullanılmamalıdır.
* Haber yayınlanma zamanı ile sistemin haberi algılama zamanı ayrılmalıdır.
* İndikatör hesaplamaları yalnızca ilgili anda mevcut verileri kullanmalıdır.

Look-ahead bias tespit edilirse backtest geçersiz sayılmalıdır.

5. BACKTEST İŞLEM SİMÜLASYONU

Her işlem aşağıdaki aşamalardan geçmelidir:

1. Piyasa verileri alınır.
2. Teknik analiz hesaplanır.
3. Sinyal üretilir.
4. AI karar kuralları simüle edilir.
5. Risk motoru kontrol edilir.
6. İşlem miktarı hesaplanır.
7. Emir gerçekleşmesi simüle edilir.
8. Stop-loss ve take-profit takip edilir.
9. İşlem kapatılır.
10. Net PnL hesaplanır.

Aynı anda açık olabilecek pozisyon sayısı Risk Management Engine kurallarına uymalıdır.

6. İŞLEM MALİYETLERİ

Backtest sonuçları maliyetler hesaba katılmadan değerlendirilmemelidir.

Aşağıdakiler modele dahil edilmelidir:

* Maker komisyonu
* Taker komisyonu
* Spread
* Slippage
* Futures funding maliyeti
* Emir gerçekleşme gecikmesi

Komisyon oranları sabit varsayılmamalı; OKX hesap seviyesine ve güncel ücret tarifesine göre yapılandırılmalıdır.

İyimser, normal ve olumsuz slippage senaryoları test edilmelidir.

7. SPOT VE FUTURES BACKTEST

Spot ve Futures ayrı test edilmelidir.

Spot

* LONG işlemleri.
* Bakiye kontrolü.
* Alım ve satım ücretleri.
* Minimum emir miktarı.
* Kısmi gerçekleşmeler.

Futures

* LONG ve SHORT işlemleri.
* Isolated margin.
* Başlangıçta 1x kaldıraç.
* Funding maliyetleri.
* İşlem ücretleri.
* Marjin kullanımı.
* Likidasyon riski.

Futures simülasyonu yalnızca fiyat değişimine göre yapılmamalı; marjin ve likidasyon koşulları da dikkate alınmalıdır.

8. TEST EDİLECEK STRATEJİLER

Aşağıdaki stratejiler ayrı ayrı test edilmelidir:

Strateji A — Trend Following

* EMA 50 ve EMA 200 trend doğrulaması.
* 1H momentum kontrolü.
* 15M giriş sinyali.
* ATR tabanlı stop-loss.

Strateji B — Momentum

* RSI.
* MACD.
* Hacim artışı.
* VWAP doğrulaması.

Strateji C — Breakout

* Destek ve direnç kırılımı.
* Mum kapanışı doğrulaması.
* Hacim kontrolü.
* ATR tabanlı stop-loss.

Strateji D — Combined Strategy

* 4H trend.
* 1H momentum.
* 15M giriş.
* Hacim doğrulaması.
* Haber filtresi.
* Risk/ödül kontrolü.

Stratejiler birbirinden bağımsız test edilmeli, ardından birleşik sistem değerlendirilmelidir.

9. PERFORMANS METRİKLERİ

Her backtest aşağıdaki metrikleri üretmelidir:

* Total Trades
* Winning Trades
* Losing Trades
* Win Rate
* Net Profit
* Gross Profit
* Gross Loss
* Profit Factor
* Average Win
* Average Loss
* Expected Value
* Maximum Drawdown
* Sharpe Ratio
* Sortino Ratio
* Recovery Factor
* Average Holding Time
* Total Fees
* Total Funding Cost

Metrikler hem USDT hem yüzde olarak raporlanmalıdır.

Sharpe ve Sortino hesaplamalarında kullanılan getiri frekansı açıkça belirtilmelidir.

10. VERİ SETİ BÖLÜMLEME

Veriler üç bölüme ayrılmalıdır:

* Training: %60
* Validation: %20
* Test: %20

Bölümleme kronolojik yapılmalıdır.

Gelecekteki veriler geçmiş strateji optimizasyonunda kullanılmamalıdır.

Test veri seti, optimizasyon tamamlandıktan sonra nihai değerlendirme için kullanılmalıdır.

Mümkünse walk-forward validation uygulanmalıdır.

11. OVERFITTING ÖNLEME

Strateji yalnızca geçmişte en iyi sonucu veren parametrelere göre ayarlanmamalıdır.

Kurallar:

* Aşırı parametre optimizasyonundan kaçınılmalı.
* Farklı piyasa dönemleri test edilmeli.
* Trend ve yatay piyasa koşulları ayrı incelenmeli.
* Farklı coinlerde performans kontrol edilmeli.
* Parametre değişiklikleri kayıt altına alınmalı.
* Out-of-sample sonuçları değerlendirilmelidir.

Tek bir coin veya kısa bir dönem üzerinde başarılı olmak yeterli kabul edilmemelidir.

12. MONTE CARLO TESTİ

İşlem sonuçları farklı sıralamalarla simüle edilmelidir.

Amaç:

* Olası maksimum drawdown değerini incelemek.
* Kayıp serilerinin etkisini ölçmek.
* Sermaye düşüşü riskini değerlendirmek.
* Stratejinin farklı işlem sıralamalarında dayanıklılığını test etmek.

Monte Carlo sonuçları olasılık senaryoları olarak raporlanmalıdır.

13. OPTİMİZASYON

Optimizasyon yapılabilecek parametreler:

* EMA periyotları.
* RSI periyodu.
* ADX eşikleri.
* ATR stop katsayısı.
* Risk/ödül oranı.
* Teknik sinyal puanı.
* Hacim doğrulama eşiği.

Optimizasyon işlemi yalnızca training ve validation verileri üzerinde yapılmalıdır.

Test verileri parametre seçimi için kullanılmamalıdır.

En yüksek net kârı sağlayan parametre otomatik olarak en iyi strateji kabul edilmemelidir.

Drawdown, işlem sayısı, maliyetler ve tutarlılık birlikte değerlendirilmelidir.

14. DEMO İŞLEM KARŞILAŞTIRMASI

Backtest tamamlandıktan sonra strateji OKX Demo Trading üzerinde test edilmelidir.

Karşılaştırılacak değerler:

* Backtest işlem sayısı.
* Demo işlem sayısı.
* Backtest net PnL.
* Demo net PnL.
* Backtest win rate.
* Demo win rate.
* Ortalama slippage.
* Gerçekleşen işlem ücretleri.
* Emir gerçekleşme başarısı.

Backtest ve demo sonuçları arasındaki farklar analiz edilmelidir.

15. STRATEJİ DEVREYE ALMA KRİTERLERİ

Bir strateji aşağıdaki koşullar sağlanmadan canlı işlem için uygun kabul edilmemelidir:

* Look-ahead bias bulunmamalı.
* Maliyetler hesaba katılmalı.
* Out-of-sample test tamamlanmalı.
* Farklı piyasa koşulları incelenmeli.
* Maksimum drawdown kabul edilebilir olmalı.
* Demo işlemleri yeterli süre boyunca gözlemlenmeli.
* Risk motoru bütün testleri geçmeli.
* Stop-loss koruması doğrulanmalı.

Canlı işlem özelliği bu dokümanın kapsamı dışındadır ve ayrı bir güvenlik onayı gerektirir.

16. MODÜL YAPISI

backtesting/
├── historical_data.py
├── data_validator.py
├── backtest_engine.py
├── execution_simulator.py
├── fee_calculator.py
├── slippage_model.py
├── strategy_runner.py
├── performance_metrics.py
├── monte_carlo.py
├── walk_forward.py
├── optimizer.py
└── backtest_report.py

17. TEST SENARYOLARI

* Trend piyasası.
* Yatay piyasa.
* Yüksek volatilite.
* Düşük likidite.
* Ani fiyat hareketi.
* Eksik veri.
* API veri kesintisi.
* Kısmi emir gerçekleşmesi.
* Stop-loss ve take-profit aynı mum içinde tetiklenme ihtimali.
* Yüksek funding maliyeti.
* Slippage artışı.
* Uzun kayıp serisi.

Aynı mum içerisinde stop ve hedef seviyelerinin ikisi de görülüyorsa gerçek sıralama bilinmiyorsa iyimser varsayım yapılmamalı; daha düşük zaman dilimi verisi kullanılmalı veya ihtiyatlı senaryo uygulanmalıdır.

18. TAMAMLANMA KRİTERLERİ

* Geçmiş veriler alınabilmeli.
* Veri kalitesi kontrol edilmeli.
* Stratejiler geçmişte test edilebilmeli.
* Spot ve Futures ayrı değerlendirilmeli.
* İşlem maliyetleri hesaba katılmalı.
* Performans raporu oluşturulmalı.
* Overfitting kontrolleri yapılmalı.
* Walk-forward testleri desteklenmeli.
* Monte Carlo analizi yapılabilmeli.
* Demo sonuçlarıyla karşılaştırma yapılabilmeli.
* Sonuçlar PostgreSQL üzerinde saklanmalıdır.