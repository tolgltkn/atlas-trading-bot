DATABASE_AND_REPORTING.md

ATLAS TRADING BOT — Veritabanı ve Performans Raporlama

1. Amaç

Bu modülün amacı ATLAS’ın bütün önemli faaliyetlerini kayıt altına almak, geçmiş işlemleri analiz etmek ve performans raporları oluşturmaktır.

Sistem aşağıdaki bilgileri saklamalıdır:

* Piyasa verileri ve teknik sinyaller.
* AI kararları.
* Emir geçmişi.
* Açık ve kapanmış pozisyonlar.
* Kâr ve zarar kayıtları.
* İşlem ücretleri.
* Funding maliyetleri.
* Sistem hataları.
* API kullanım ve maliyet kayıtları.
* Risk yönetimi kararları.

2. Veritabanı Teknolojisi

Ana veritabanı: PostgreSQL.

Önbellekleme: Redis.

Veritabanı işlemleri için SQLAlchemy kullanılmalıdır.

Veritabanı şeması migration sistemiyle yönetilmelidir. Alembic tercih edilmelidir.

Bütün zaman damgaları UTC olarak saklanmalıdır.

3. Veri Tabloları

users

Telegram kullanıcı ve yetkilendirme bilgileri.

Alanlar:

* id
* telegram_user_id
* username
* role
* is_active
* created_at

Telegram kullanıcı kimlikleri allowlist üzerinden kontrol edilmelidir.

market_snapshots

Piyasa verileri.

Alanlar:

* id
* symbol
* timeframe
* timestamp
* open
* high
* low
* close
* volume
* spread
* funding_rate
* open_interest

technical_signals

Teknik analiz sonuçları.

Alanlar:

* id
* symbol
* direction
* timeframe
* technical_score
* trend_4h
* momentum_1h
* entry_15m
* indicators_json
* created_at

ai_decisions

Claude karar kayıtları.

Alanlar:

* id
* symbol
* decision
* confidence
* entry_price
* stop_loss
* take_profit
* risk_reward
* explanation
* model_name
* input_tokens
* output_tokens
* estimated_cost
* created_at

orders

Borsaya gönderilen emirler.

Alanlar:

* id
* exchange_order_id
* client_order_id
* symbol
* market_type
* side
* order_type
* requested_quantity
* filled_quantity
* average_fill_price
* status
* fee
* created_at
* updated_at

positions

Pozisyon bilgileri.

Alanlar:

* id
* symbol
* market_type
* direction
* entry_price
* current_price
* quantity
* stop_loss
* take_profit
* unrealized_pnl
* realized_pnl
* status
* opened_at
* closed_at

trades

Tamamlanmış işlemler.

Alanlar:

* id
* position_id
* symbol
* direction
* entry_price
* exit_price
* quantity
* gross_pnl
* total_fees
* funding_cost
* net_pnl
* holding_duration
* exit_reason
* created_at

news_events

Haber kayıtları.

Alanlar:

* id
* headline
* source
* published_at
* detected_at
* sentiment
* severity
* affected_assets
* verified
* summary

system_logs

Sistem olayları.

Alanlar:

* id
* component
* severity
* event_type
* message
* created_at

api_usage

AI API maliyet takibi.

Alanlar:

* id
* provider
* model
* input_tokens
* output_tokens
* estimated_cost
* request_type
* created_at

4. Kâr ve Zarar Hesaplama

Net PnL hesaplamasında aşağıdakiler dikkate alınmalıdır:

* Giriş fiyatı.
* Çıkış fiyatı.
* Gerçekleşen miktar.
* Giriş ve çıkış işlem ücretleri.
* Futures funding maliyetleri.
* Varsa diğer işlem maliyetleri.

Spot ve Futures hesaplamaları ayrı yapılmalıdır.

Futures işlemlerinde long ve short yönleri doğru şekilde ele alınmalıdır.

Gerçekleşmemiş PnL ile gerçekleşmiş PnL birbirinden ayrı tutulmalıdır.

Bütün hesaplamalar borsanın gerçekleşen emir verileriyle karşılaştırılmalıdır.

5. Performans Metrikleri

Sistem aşağıdaki metrikleri hesaplamalıdır:

* Total Trades
* Winning Trades
* Losing Trades
* Win Rate
* Gross Profit
* Gross Loss
* Net PnL
* Average Win
* Average Loss
* Profit Factor
* Maximum Drawdown
* Average Holding Time
* Fees Paid
* Funding Paid
* Return on Equity

Win Rate tek başına başarı göstergesi kabul edilmemelidir.

Profit Factor, drawdown, net getiri ve işlem maliyetleri birlikte değerlendirilmelidir.

6. Günlük Rapor

Her gün Türkiye saatiyle 00:00’da günlük rapor oluşturulmalıdır.

Rapor içeriği:

* Günlük başlangıç bakiyesi.
* Günlük bitiş bakiyesi.
* Günlük net PnL.
* Günlük getiri yüzdesi.
* Açılan işlem sayısı.
* Kapanan işlem sayısı.
* Kazanan işlemler.
* Kaybeden işlemler.
* İşlem ücretleri.
* Funding maliyetleri.
* En başarılı işlem.
* En başarısız işlem.
* Günlük maksimum drawdown.
* API maliyeti.
* Sistem hataları.

7. Haftalık Rapor

Haftalık raporda:

* Toplam net PnL.
* Haftalık getiri.
* Win Rate.
* Profit Factor.
* Maximum Drawdown.
* Spot performansı.
* Futures performansı.
* En başarılı coinler.
* En başarısız coinler.
* En başarılı zaman dilimi.
* Strateji performansı.
* Toplam API maliyeti.

yer almalıdır.

8. Strateji Performans Analizi

Sistem aşağıdaki karşılaştırmaları yapabilmelidir:

* LONG ve SHORT performansı.
* 15M, 1H ve 4H sinyal performansı.
* Coin bazında performans.
* Trend piyasası ve yatay piyasa performansı.
* Haberli ve habersiz dönemlerdeki performans.
* Farklı teknik analiz puanlarının performansı.
* Claude modeline göre performans.

Yetersiz örnek sayısında istatistiksel sonuçlar kesin kabul edilmemelidir.

9. AI Karar Kalitesi

AI Decision Engine’in verdiği kararlar sonradan gerçekleşen sonuçlarla karşılaştırılmalıdır.

Ölçülecek alanlar:

* LONG kararlarının performansı.
* SHORT kararlarının performansı.
* WAIT kararlarının kaçırdığı fırsatlar.
* Tahmini ve gerçekleşen risk/ödül oranı.
* Tahmini ve gerçekleşen fiyat hareketi.
* Modelin güven puanı ile sonuçlar arasındaki ilişki.

AI güven puanı otomatik olarak başarı olasılığı kabul edilmemelidir.

10. API Maliyet Takibi

Her Claude API isteği kayıt altına alınmalıdır.

Takip edilecek bilgiler:

* Kullanılan model.
* Input token.
* Output token.
* Tahmini maliyet.
* İstek türü.
* Günlük toplam maliyet.
* Aylık toplam maliyet.

Günlük ve aylık maliyet limitleri tanımlanmalıdır.

Limit aşılırsa gereksiz AI istekleri durdurulmalı ve Telegram üzerinden bildirim gönderilmelidir.

11. Veri Güvenliği

* API Secret ve Passphrase veritabanına yazılmamalıdır.
* Hassas kullanıcı bilgileri korunmalıdır.
* Veritabanı bağlantı bilgileri environment variable üzerinden alınmalıdır.
* Düzenli yedekleme yapılmalıdır.
* Veritabanı erişimleri yetkilendirilmelidir.
* Log kayıtlarında gizli bilgiler maskelenmelidir.
* Veritabanı migration işlemleri kontrollü yapılmalıdır.

12. Telegram Raporlama Komutları

Aşağıdaki komutlar desteklenmelidir:

/balance
/profit
/trades
/positions
/status
/cost
/daily
/weekly
/performance

Raporlar Türkiye saatiyle gösterilmelidir.

13. Teknik Modül Yapısı

database/
├── connection.py
├── models.py
├── repositories.py
├── migrations/
├── backup_manager.py
└── database_health.py
reporting/
├── pnl_calculator.py
├── performance_analyzer.py
├── daily_report.py
├── weekly_report.py
├── strategy_analyzer.py
└── ai_quality_analyzer.py

14. Test Senaryoları

* Spot PnL hesaplama.
* Futures LONG PnL hesaplama.
* Futures SHORT PnL hesaplama.
* İşlem ücretlerinin hesaba katılması.
* Funding maliyetinin hesaplanması.
* Kısmi gerçekleşen emirlerin kaydı.
* Aynı işlemin iki kez kaydedilmesinin engellenmesi.
* Veritabanı bağlantısının kesilmesi.
* Yedekten geri yükleme.
* Günlük rapor oluşturma.
* Haftalık rapor oluşturma.
* API maliyetlerinin doğru hesaplanması.

15. Tamamlanma Kriterleri

* Bütün işlemler kaydedilebilmeli.
* Emir ve pozisyon verileri OKX ile senkronize olmalı.
* Net PnL doğru hesaplanmalı.
* Günlük ve haftalık raporlar üretilebilmeli.
* Strateji performansı ölçülebilmeli.
* AI API maliyeti takip edilebilmeli.
* Telegram raporlama komutları çalışmalı.
* Veritabanı yedekleme ve kurtarma testleri tamamlanmalı.