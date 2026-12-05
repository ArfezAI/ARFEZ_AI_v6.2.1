# ARFEZ AI v6.2.1 — A5 GÖREV BELGESİ
## AL Motoru — Karar Akışı (14 Adım), Skorlama ve Stop-Loss

**Belge Kimliği:** ARFEZ_A5_GOREV_BELGESI_v1.0
**Tarih:** 2026-12-05
**Kaynak Şartname:** ARFEZ_AI_v6.2.1_FINAL.md (KISIM VI + EK-G/H)
**Statü:** SPECIFIED_WITH_PROTOTYPE_CODE_UNVERIFIED (ana şartname ile aynı)

---

## 0. Ajan Kimliği ve Resmî Görev Tanımı

**Ajan Kodu:** A5
**Ajan Rolü:** AL Motoru (BUY Karar Akışı + Analiz/Skorlama + Stop-Loss/Pozisyon Boyutu)
**Resmî Tanım:** A5, ARFEZ AI v6.2.1 mimarisinin **AL (BUY) karar motorunu** ve ona bağlı **analiz/skorlama formüllerini** temsil eder. Bölüm 77'deki 14 adımlı karar akışını, Bölüm 78'deki analiz/tahmin/değerleme matematiklerini ve Bölüm 79.1–79.3'teki stop-loss/pozisyon boyutu kurallarını uygular.

**Taraflar Ayrı Prensibi (Bölüm 77A):** AL motoru (Bölüm 77) ve SAT motoru (Bölüm 77A) birbirinden bağımsız çalışır. AL motoru hisse evrenini tarayıp `BUY_CANDIDATE` adayları üretir; SAT motoru ise açık pozisyonları tarar. İki motor birbirini beklemez, biri diğerini override etmez.

**AL motoru stateless'tir:** Anlık sembol analizi yapar. Pozisyon tarihçesi (HWM, cooldown, vb.) SAT motorunun `Portfolio_State_Store`'unda (Bölüm 80A, A6 sorumluluğunda) tutulur.

---

## 1. Görevin Kapsamı ve Amacı

A5'in amacı, sembol bazında **AL (BUY) adaylarını** tespit etmek ve `BUY_CANDIDATE` / `HOLD` / `REDUCE_REVIEW` / `WAIT` karar etiketlerini üretmektir. Görev kapsamı:

1. **14 adımlı karar akışı:** Mod/Kill Switch kontrolü → evren/takvim → PIT → rejim/olay → 6 analiz motoru paralel → ARFEZ Yön Skoru → Forecast → Confidence kalibrasyonu → Stop-Loss → Maliyet/Likidite/Gap → Pozisyon boyutu → VaR → Nihai karar → Audit.
2. **Skorlama:** W-2026-11-B ağırlık setiyle `ARFEZ_Score = 50 + 50 × SignedScore`.
3. **Stop-Loss:** ATR bazlı + yapısal stop (asimetrik modda dinamik tampon dahil).
4. **Pozisyon Boyutu:** `Q_final = min(Q_planned, Q_gap, Q_liq, Q_port_limits)`.
5. **Audit Trail:** `decision_id` ile append-only kayıt.

A5'in çıktısı **simülasyon/öneri** sınırındadır (Bölüm 74 İlke 3). `LIVE_EXECUTION_ALLOWED: false` statik kilitlidir; emir iletilmez.

---

## 2. Sorumlu Olduğu Ana Şartname Bölümleri

| Bölüm | İçerik Özeti |
|---|---|
| **Bölüm 74** | Sistem Anayasası (10 İlke) — değişmez kurallar |
| **Bölüm 75** | Çalışma Modları ve Cold Start Çözümü |
| **Bölüm 76.1** | Backtest ve İstatistiksel Kabul |
| **Bölüm 76.2** | Kalibrasyon (Havuz Bazlı) |
| **Bölüm 76.3** | Confidence (Üç Ayrı Tanım) |
| **Bölüm 76.4** | Risk Motoru (VaR, korelasyon, Kelly) |
| **Bölüm 76.6** | LLM Bütçesi (A5 motoru LLM'den bağımsız — İlke 5) |
| **Bölüm 76.7** | Evren ve Portföy |
| **Bölüm 76.8** | Earnings Gap Protokolü |
| **Bölüm 76.9** | Veri Altyapısı (PIT) |
| **Bölüm 76.10** | Cross-Market (Faz 2 — pasif) |
| **Bölüm 76.11.0** | Feature Flags (AL motoru etkilenmez — `PHASE_1_CORE_ONLY` yalnızca SAT'ı etkiler) |
| **Bölüm 76.12** | Ajan Güvenliği |
| **Bölüm 77** | KARAR AKISI (14 ADIM) — A5'İN ANA SORUMLULUĞU |
| **Bölüm 78** | Analiz, Tahmin ve Değerleme Matematiği — A5'İN SKORLAMA FORMÜLLERİ |
| **Bölüm 79.1** | Tekil Stop-Loss — A5'İN STOP FORMÜLLERİ |
| **Bölüm 79.2** | Tekleştirilmiş Gap Stres ve Pozisyon Boyutu — A5'İN POZİSYON FORMÜLLERİ |
| **Bölüm 79.3** | Manuel Portföy Modu Özel Kuralı |
| **Bölüm 80** | Kill Switch (Adım 1 ve Adım 13'te kontrol) — A6 ile ortak bağımlılık |
| **Bölüm 82** (modül 1-7) | audit_trail, pit_store, risk_engine, scoring_engine, backtest_engine, forecast_engine, execution_adapter |

**Not:** Bölüm 76.11 (SAT Motoru eşikleri), 77A (SAT Karar Akışı), 78A (SAT Skorlama), 79A (Kâr Koruma), 79B (Asimetrik TP), 80A (Portfolio State Store), 86 (Sermaye Rotasyonu) A6'nın sorumluluğundadır; A5 yalnızca bağımlılık bilgisi olarak bunları kullanır (Bölüm 6'ya bakınız).

---

## 3. İlgili Bölümlerin Eksiksiz Açıklamaları

### 3.1. Bölüm 77 — Karar Akışı (14 Adım) — A5'İN ANA SORUMLULUĞU

Bu akış, tüm eski akışları (Bölüm 30, 47.1, 61.16, 61.20, 71.1) geçersiz kılar. Sistem her analiz isteğinde kesin olarak aşağıdaki sırayı izler. **Herhangi bir adımda zorunlu kapı başarısızsa → WAIT. Hiçbir adım atlanamaz.**

#### Adım 1 — Mod ve Kill Switch Ön Kontrolü

`execution_mode` ve `kill_switch_state` kontrol edilir (Bölüm 75, 80). Kill Switch `RESTRICTED`, `TRIGGERED`, `LATCHED` veya `RECOVERING` ise yeni alım akışı durdurulur → `WAIT(KILL_SWITCH_LOCK)`.

**SAT Cooldown Hook (REV-B Yama 1.4):** `PortfolioStateStore` içinde aynı sembol için `now < cooldown_until` (aktif `EXIT` veya `TRIM` cooldown'u) varsa AL akışı durdurulur → `WAIT(SAT_COOLDOWN_LOCK)`.

#### Adım 2 — Evren ve Takvim Doğrulaması

Sembolün aktif 40–60 hisselik evrende olduğu, USD bazlı olduğu ve ABD borsa seans takvimi doğrulanır (Bölüm 76.7). Kapsam dışı sembol → `WAIT(UNIVERSE_OUT_OF_SCOPE)`.

#### Adım 3 — Veri ve PIT Kapısı

Tüm fiyat, bilanço ve makro verilerde `available_at <= decision_time` (PIT filtresi) ve `quality_status == VALID` kontrol edilir (Bölüm 76.9). Eksik/eski veri varsa → `WAIT(DATA_QUALITY)`.

**PIT filtresi için tek kanonik alan `available_at`'tir; `asof_date` veri içeriğini tanımlar (ayrı zorunlu alan).**

#### Adım 4 — Piyasa Rejimi ve Olay/Earnings Kapısı

Piyasa rejimi belirlenir: `CRISIS_STRESS` / `HIGH_VOLATILITY` / `RISK_OFF` / `NEUTRAL` / `RISK_ON` / `TRANSITION`. Rejim sınıflandırması Bölüm 61.16 ve Bölüm 38.3'te tanımlıdır (Bölüm 76.10 Faz-2 satırları değildir).

Rejim `CRISIS_STRESS` ise veya sembol `EARNINGS_BLACKOUT_DAYS` (5 gün) / `EARNINGS_POST_COOLDOWN_MIN` (30 dk) içindeyse yeni alım → `WAIT(EVENT_OR_REGIME_LOCK)`.

#### Adım 5 — Deterministik Analiz Motorları (paralel)

Teknik (S_tech), Temel (S_fund), DCF Değerleme (S_val), Makro (S_macro), Sektör (S_sector) ve Sentiment (S_sent) skorları [-1, +1] aralığında hesaplanır (Bölüm 78). Veri olmayan modüller `NOT_AVAILABLE` işaretlenir.

**Motor-Faktör Eşleme Tablosu (Bölüm 78.1):**

| Motor | Sorumlu Olduğu Faktörler (W-2026-11-B) |
| --- | --- |
| S_tech | Teknik Trend + Teknik Momentum |
| S_fund | Temel Büyüme + Finansal Sağlık |
| S_val | Değerleme ve Adil Değer |
| S_macro | Makro Rejim ve Ekonomik Koşullar + Cross-Asset |
| S_sector | Sektör ve Rekabet Konumu |
| S_sent | Haber ve Katalizör + Analist Revizyonları + Options |

*Likidite faktörü yön skoru (S_dir) içinde DEĞİLDİR; Bölüm 79'da hard execution gate olarak uygulanır.*

**Zorunlu ve Opsiyonel Faktörler (v6.1):**
- **Zorunlu faktörler:** Teknik Trend, Teknik Momentum, Temel Büyüme, Finansal Sağlık, Değerleme, Makro Rejim, Cross-Asset, Sektör, Haber/Katalizör. Bu faktörlerden biri `NOT_AVAILABLE` ise → `WAIT(DATA_QUALITY)`.
- **Opsiyonel faktörler:** Analist Revizyonları (%3), Options/Positioning (%2). Bu faktörler `NOT_AVAILABLE` ise ağırlıkları kalan aktif faktörlere oransal yeniden normalize edilir.

**%80 Kuralı (v6.1):** Toplam geçerli faktör ağırlığı (yeniden normalizasyon sonrası) %80'in altına düşerse → `WAIT(DATA_QUALITY)`.

#### Adım 6 — ARFEZ Yön Skoru

Kanonik ağırlık seti (W-2026-11-B, Bölüm 78.1) ile 0–100 arası yön skoru hesaplanır:

```
SignedScore = Σ w_i × S_i   ∈ [-1, +1]
ARFEZ_Score = 50 + 50 × SignedScore   ∈ [0, 100]
```

#### Adım 7 — Tahmin ve Dağılım Motoru (Forecast Engine)

Ufuk bazlı (1D, 5D, 20D) P10, P50, P90 getiri dağılımı ve 3 ayrı olasılık üretilir:
- `direction_probability`: P((Price_{t+h} - Price_t)/Price_t > +d_h)
- `return_event_probability`: Maliyet sonrası net getiri > d_h olasılığı
- `class_probability`: BULLISH / BEARISH / NEUTRAL sınıf olasılıkları (toplam = 1)

`P10 <= P50 <= P90` doğrulanır. Ufuk tutarlılığı: Günlük BEARISH + 1Y BULLISH → `BUY_CANDIDATE (PULLBACK)` (boyut %50 kısıtlı).

**d_h değerleri:** 1D=%0.5, 5D=%1.5, 20D=%3.0.

#### Adım 8 — İstatistiksel Kalibrasyon (Confidence)

Havuz bazlı Isotonic Regression modeliyle olasılıklar kalibre edilir (Bölüm 76.2). `CALIBRATED` modda eşik altı kalırsa → `WAIT(LOW_CONFIDENCE)`. `COLD_START` modda ham olasılıklar kaydedilir, WAIT üretilmez (Bölüm 75.2).

**WAIT kuralı:** `DIR < 60 OR RET < 55 OR CLS < 65` (Bölüm 76.3).

#### Adım 9 — Stop-Loss Hesabı

ATR ve yapısal destek üzerinden kesin `stop_price` belirlenir (Bölüm 79.1).

**v6.2.1-REV-A güncellemesi:** `ENABLE_ASYMMETRIC_TPSL = true` iken `Stop_buffer` ve `Stop_struct_long/short` hesaplanır (alt fitil `(min(Open,Close) - Low)/Close` formülü ile — Bölüm 79.1); aksi halde v6.2.1 ATR-only formülü korunur. Yapısal stop, ATR mesafesinin 1.5 katından uzaksa işlem reddedilir → `WAIT(STOP_STRUCTURAL_BREAK)`.

**Monotonluk:** `Stop_t >= Stop_{t-1}`. Long ve short pozisyonlar için ayrı formüller.

#### Adım 10 — Maliyet, Likidite ve Gap Stres Kontrolü

Spread, slippage ve komisyon (USD/pay cinsinden) düşüldükten sonra beklenen medyan getiri (P50) maliyeti ve güvenlik marjını (`MIN_EDGE_SAFETY_MARGIN = 0.002`) aşmıyorsa → `WAIT(EDGE_INSUFFICIENT)`.

ADV kontrolü: 20D ADV ≥ $20M (Bölüm 76.7 `MIN_ADV_USD`). Stres çıkış fiyatı hesaplanır (Bölüm 79.2). Round-trip maliyet (giriş + çıkış) tüm formüllerde aynı şekilde uygulanır.

**v6.2.1-REV-A:** `ENABLE_ASYMMETRIC_TPSL = true` iken maliyet sonrası `P50_net < MIN_EDGE_SAFETY_MARGIN (0.002)` ise `WAIT(ASYMMETRIC_EDGE_INSUFFICIENT)` üretilir (Bölüm 79B.2). `Effective_RR_Net < effective_rr_min (1.5)` ise `WAIT(EFFECTIVE_RR_INSUFFICIENT)`.

#### Adım 11 — Pozisyon Boyutlandırma

`Q_planned`, `Q_gap`, `Q_liq` ve portföy ağırlık limitlerinin minimumu (`min`) alınır (Bölüm 79.2).

```
risk_pct = COLD_START_RISK_PCT (0.005) # COLD_START
        = SINGLE_TRADE_RISK_PCT (0.01) # CALIBRATED
```

Sonuç 0 ise → `WAIT(POSITION_NOT_FEASIBLE)`.

#### Adım 12 — Portföy Risk ve Tarihsel VaR Kapısı

İşlem sonrası portföy Tarihsel VaR (%95 < %2.5, %99 < %4.0), sektör (<%25), faktör (<%30) ve korelasyon (>0.75) kontrol edilir (Bölüm 76.4).

**VaR tetikleyicisi yalnız tarihsel simülasyon üzerinden hesaplanır:**
```
VaR_breach = (historical_VaR_95 > VAR_95_DAILY_LIMIT) OR (historical_VaR_99 > VAR_99_DAILY_LIMIT)
```

İhlal varsa boyut düşürülür veya `WAIT(PORTFOLIO_LIMIT)` üretilir.

#### Adım 13 — Nihai Karar ve Kill Switch Son Kontrolü

Yarış koşulunu önlemek için Kill Switch tekrar kontrol edilir (Adım 1 ile aynı mantık) ve nihai etiket üretilir.

**Karar Etiket Matrisi (v6.1 — Pullback dahil):**
- Tüm kapılar geçti + `ARFEZ_Score ≥ 55` + açık pozisyon yok → `BUY_CANDIDATE`
- Açık pozisyon var + `45 ≤ Score < 75` ve stop sağlam → `HOLD`
- Açık pozisyon var + `Score < 45` veya `TRIGGERED`/`REDUCE` sinyali → `REDUCE_REVIEW`
- Günlük Yön = BEARISH/NEGATIVE VE Uzun Vade (1Y/3M) Yön = BULLISH/POSITIVE → `BUY_CANDIDATE (PULLBACK)` — Boyut limitleri %50 kısıtlı uygulanır (Ufuk Çelişkisi Yönetimi)
- Diğer tüm haller → `WAIT`

**Ufuk Çelişkisi Yönetimi (Pullback Kuralı):**
Eğer Günlük Yön = BEARISH/NEGATIVE VE Uzun Vade (1Y/3M) Yön = BULLISH/POSITIVE ise:
1. Sistem bu durumu "Trend İçi Düzeltme (Pullback)" olarak etiketler.
2. Otomatik ALIM emri üretilmez.
3. Karar etiketi: `BUY_CANDIDATE (PULLBACK)` — Boyut limitleri %50 kısıtlı uygulanır.
4. Eğer uzun vade yönü de zayıfsa veya yapısal destek kırılmışsa → `WAIT`.

#### Adım 14 — Audit Trail Kaydı

Tüm girdiler, ara skorlar ve sürüm kimlikleri `decision_id` ile değiştirilemez veritabanına yazılır. Kayıt alanları:
- `decision_id`, `timestamp_utc`, `input_snapshot_hash`, `config_version`, `weights_version`, `model_version`, `execution_mode`, `calibration_mode`, `kill_switch_state`, `reason_codes[]`, `final_action`.

Gerçekleşen sonuç daha sonra PIT ve maliyet bilgisiyle `OOS_FORECAST`/`OOS_TRADE` kayıtlarına işlenir.

**Kural:** Kill Switch kontrolü pozisyon boyutlandırmadan önce (Adım 1) ve sonra (Adım 13) yapılır; bu yarış koşullarını önler. Stop ve hedef fiyat üretilmeden risk/getiri hesaplanmaz. **Çıktı üretmek broker emri göndermek değildir** (Bölüm 74 İlke 3).

### 3.2. Bölüm 78 — Analiz, Tahmin ve Değerleme Matematiği

#### 78.1 ARFEZ Yön Skoru (W-2026-11-B)

```
SignedScore = Σ w_i × S_i   ∈ [-1, +1]
ARFEZ_Score = 50 + 50 × SignedScore   ∈ [0, 100]
```

**Ağırlıklar (w_i, Toplam = 1.00):**

| Faktör | Ağırlık |
|---|---:|
| Teknik Trend ve Yapı | 0.15 |
| Teknik Momentum ve Volatilite | 0.10 |
| Makro Rejim ve Ekonomik Koşullar | 0.13 |
| Temel Büyüme ve Operasyonel Performans | 0.13 |
| Değerleme ve Adil Değer | 0.11 |
| Sektör ve Rekabet Konumu | 0.09 |
| Cross-Asset ve Piyasa Genişliği | 0.08 |
| Finansal Sağlık ve Bilanço Riski | 0.08 |
| Haber ve Katalizör Etkisi | 0.08 |
| Analist Revizyonları | 0.03 |
| Options / Positioning | 0.02 |
| **TOPLAM** | **1.00** |

**Sınıflandırma:**

| ARFEZ Score | Etiket |
|---|---|
| ≤ 25 | STRONG_BEARISH |
| 26–44 | WEAK_BEARISH |
| 45–55 | NEUTRAL |
| 56–74 | WEAK_BULLISH |
| ≥ 75 | STRONG_BULLISH |

**Likidite, spread, hacim ve slippage yön tahmininin faktörü değildir.** Bunlar ayrı `execution_quality_score` (0–100) ve hard execution gates altında tutulur. Yön skoru yüksek olsa bile likidite filtresi başarısızsa işlem açılmaz.

#### 78.2 Teknik Analiz Motoru (S_tech)

**Trend (w = 0.60):**
- Fiyat > EMA(20) > SMA(50) > SMA(200) → +1.0
- Fiyat > SMA(50) > SMA(200) → +0.5
- Tam ters dizilim → -1.0 / -0.5
- Diğer → 0.0

**Momentum (w = 0.40):**
- `S_RSI = clip((RSI(14) - 50) / 30, -1, +1)` (Güçlü yükseliş trendinde RSI > 70 cezalandırılmaz, +0.7 tavanlanır)
- `S_MACD`: histogram > 0 ve artıyor → +1.0; histogram > 0 ve azalıyor → +0.5; histogram < 0 ve artıyor → -0.5; histogram < 0 ve azalıyor → -1.0

**Formül:**
```
S_tech = 0.60 × S_Trend + 0.40 × (0.5 × S_RSI + 0.5 × S_MACD)
```

#### 78.3 Temel Analiz Motoru (S_fund) — Negatif EPS/FCF Çözümü

Tüm oranlar şirketin kendi GICS sektör medyanına göre Normalize edilir.

**Normal Şirketler:**
- Büyüme (w = 0.50): YoY Revenue Growth ve YoY EPS Growth, sektör medyanına göre [-1, +1] ölçeklenir.
- Kârlılık/Sağlık (w = 0.50): ROIC - WACC > 0 → +0.5; Net Debt/EBITDA < 2.0 → +0.5.
  - **EBITDA ≤ 0 İstisnası (REV-B Yama 1.5 — BULGU-017):** `EBITDA ≤ 0` ise `Net Debt / EBITDA < 2.0` kuralından `+0.5` sağlık puanı **verilmez** (`Net Debt < 0` ise `+0.25`, aksi halde `-0.5`).
- Büyüme ölçekleme: `clip((growth - sector_median) / max(sector_MAD, 0.05), -1.0, +1.0)`.

**Negatif EPS / Negatif FCF İstisnası (KRİTİK):**
- EPS veya FCF negatifse F/K kullanılmaz (N/A), ceza verilmez.
- Bunun yerine EV/Sales sektör medyanıyla kıyaslanır.
- VE Brüt Kâr Marjı ≥ %40 + Gelir Büyümesi ≥ %20 → "Yüksek Büyüme Fazı", büyüme ağırlığı %75'e çıkar.
- Aksi halde sağlık puanı -1.0 atanır.

#### 78.4 DCF Değerleme ve Çift Sayım Önlemi (S_val)

**Yöntem:** FCFF, şirket bazlı WACC ile iskonto.

**Çift Sayım Kilidi:**
- **SBC (Stock-Based Compensation):** FCFF hesaplanırken geri eklenmez (gerçek maliyet sayılır). Terminal yılda ekstra hisse seyrelmesi (dilution) uygulanmaz.
- **EV → Equity Köprüsü:** `Equity Value = EV - Total Debt + Cash & Short-Term Investments`. Nakit kalemi yalnızca burada kullanılır.

**Skor Dönüşümü:**
```
Margin_of_Safety = (FairValue - Price) / Price
S_val = clip(Margin_of_Safety / 0.30, -1.0, +1.0)
```

#### 78.5 Forecast Engine ve Kalibrasyon

**Çıktılar:** Quantile Gradient Boosting ile üretilen `P10 ≤ P50 ≤ P90` (medyan hedef P50) + üç ayrı olasılık.

**Pozisyon Çarpanı (Kalibre edilmiş `return_event_probability`'ye göre — v6.1):**

> Bu çarpan tablosu yalnızca `return_event_probability` içindir.
> `direction_probability` ve `class_probability` için Bölüm 76.3'teki ayrı WAIT eşikleri geçerlidir; çarpan uygulanmaz.

`return_event_probability` çarpanı:
- ≥ 80 → 1.00
- 65–79 → 0.75
- 60–64 → 0.50
- 55–59 → 0.50 (ana eşik 60'ın altında olduğu için çarpan düşük)
- < 55 → 0 (WAIT)

**`class_probability` kullanımı:** WAIT eşikleri **en yüksek sınıf olasılığına** uygulanır: `max(P_BULLISH, P_BEARISH, P_NEUTRAL) < 65 → WAIT`.

### 3.3. Bölüm 79 — Risk Yönetimi, Gap Stres, Stop-Loss

#### 79.1 Tekil Stop-Loss (v6.2.1-REV-A ile asimetrik dinamik tampon entegrasyonu)

**Long Pozisyon için (Asimetrik mod kapalı — v6.2.1 korunur):**
```
Stop_ATR_long = Entry - k × ATR(14)
                k = 1.5 (ATR% < 2), 2.0 (2 ≤ ATR% ≤ 5), 2.5 (ATR% > 5)
Stop_struct_long_v621 = son_higher_low - 0.005 × Entry    # %0.5 tampon (eski)
Stop_active = min(Stop_ATR_long, Stop_struct_long_v621)
# Stop_struct_long_v621 > 1.5 × Stop_ATR_long → WAIT("STOP_STRUCTURAL_BREAK")
```

**Long Pozisyon için (Asimetrik mod açık — REV-B):**
```
D_ATR_long               = Entry - Stop_ATR_long
Wick_Penetration_60d_usd = Wick_Penetration_60d_pct × son_higher_low
Spread_avg_usd           = Spread_pct × Entry
Stop_buffer_usd          = max(k_atr × ATR(14), k_wick × Wick_Penetration_60d_usd, k_spread × Spread_avg_usd)
Stop_struct_long         = son_higher_low - Stop_buffer_usd

if Stop_struct_long >= Entry:
    → WAIT("INVALID_STRUCTURAL_STOP_ABOVE_ENTRY")
D_struct_long = Entry - Stop_struct_long
if D_struct_long > STOP_STRUCT_BREAK_MULT × D_ATR_long:     # 1.5 × D_ATR_long
    → WAIT("STOP_STRUCTURAL_BREAK")

if asymmetric_tpsl_active:
    Stop_active_long = min(Stop_ATR_long, Stop_struct_long)         # Likidite tamponlu koruma
else:
    Stop_active_long = max(Stop_ATR_long, Stop_struct_long)         # Klasik mod
```

**Wick_Penetration_60d (long):** Son 60 PIT kapalı barda **alt fitil** `(min(Open_i, Close_i) - Low_i) / Close_i` dağılımının 75. yüzdeliği. Pivot süpürme (stop hunt) riskini tahmin eder — long pozisyonlarda destek altında gerçekleşir. Düşük değer = temiz fiyat hareketi; yüksek değer = sık alt fitil/süpürme.

**Short Pozisyon için (simetrik — v6.1 ek):**
```
Stop_ATR_short = Entry + k × ATR(14)
# Asimetrik modda üst fitil: (High - max(Open, Close)) / Close
Wick_Penetration_60d_short = percentile(75, [(High_i - max(Open_i, Close_i)) / Close_i for i in t-60..t-1])
Stop_struct_short = son_lower_high + Stop_buffer
Stop_active_short = max(Stop_ATR_short, Stop_struct_short)
Stop_active_short_t = min(Stop_active_short_{t-1}, Stop_active_short_t)
```

**Veri Modu Davranışı:**
- **REALTIME / DELAYED_15M:** `Wick_Penetration_60d` ve `Spread_avg` tam hesaplanır.
- **EOD:** Gün içi veri yoksa `Wick_Penetration_60d` ve `Spread_avg` hesaplanamaz. `Stop_buffer = k_atr × ATR(14)`; `liquidity_confidence_level = "UNKNOWN"`.

**Monotonluk Kilidi (REV-A vurgulu):**
- Long pozisyonda: `Stop_t >= Stop_{t-1}` (stop asla aşağı çekilemez).
- Short pozisyonda: `Stop_t <= Stop_{t-1}`.
- **Kriz rejiminde stop genişletmek YASAK**; risk azaltılacaksa pozisyon miktarı azaltılır.

#### 79.2 Tekleştirilmiş Gap Stres ve Pozisyon Boyutu

`stress_risk_budget` döngüsel değil — portföyün sabit oranıdır (`STRESS_RISK_BUDGET_PCT = 0.015`, %1.5).

**Stres Çıkış Fiyatı:**
```
Exit_stress = min(Stop_active, Entry × (1 - |Gap_99|))
```
`Gap_99`: Son 252 iş günündeki en kötü %1'lik overnight gap.

**Maliyet Tanımları (USD/pay):**
```
Spread: bid-ask spread'i (USD/pay). Spread/2 = yarı spread.
0.0005: sabit slippage varsayımı (USD/pay)
komisyon: USD/pay cinsinden komisyon
c_norm = Spread/2 + 0.0005 + komisyon     # USD/pay — tek yön
c_round_trip = 2 × c_norm                  # USD/pay — giriş + çıkış
```

**Pozisyon Boyutu:**
```
Q_planned = floor(Equity × risk_pct × Conf_Mult / ((Entry - Stop_active) + c_round_trip))
Q_gap     = floor(Equity × STRESS_RISK_BUDGET_PCT / ((Entry - Exit_stress) + c_round_trip))
Q_liq     = floor(MAX_ADV_PARTICIPATION × ADV_20_USD / Entry)
Q_final   = min(Q_planned, Q_gap, Q_liq, Q_port_limits)
```

**Maliyet İki Kez Düşülmemesi Kontrolü:**
1. `Q_planned` ve `Q_gap` hesaplarında `c_round_trip` yalnızca birer kez kullanılır.
2. Nihai `Q_final` hesabında maliyet tekrar düşülmez.

**TP_offset ve Target_effective (REV-A):**
```
TP_offset = max(c_spread × Spread_avg, c_atr × ATR(14) × (1 - Trend_Strength_Norm))
# c_spread = 1.0, c_atr = 0.50
# Trend_Strength_Norm = clip((ADX - 20) / 30, 0, 1)

Target_effective = Target_raw - TP_offset
# Asimetrik mod kapalıyken: TP_offset = 0, Target_effective = Target_raw

Effective_RR_Net = (Target_effective - Entry + TP_offset) / (Entry - Stop_active)
# Effective_RR_Net < effective_rr_min (1.5) → WAIT("EFFECTIVE_RR_INSUFFICIENT")
```

**Çift Cezalandırma Yasağı (Kanonik Kural):**
Kalabalık bölge/likidite riski **yalnızca** `Stop_buffer`'ı açar. **Risk bütçesi (`risk_pct`) kısmaz.**
- DOĞRU: `Stop_buffer` büyür → `Stop_active` uzaklaşır → `(Entry - Stop_active)` paydayı büyür → `Q_planned` küçülür.
- YANLIŞ (yasak): `Stop_buffer` büyür VE `risk_pct` indirilir.

Audit: `risk_pct_applied`, `stop_buffer_applied`, `single_trade_risk_pct_preserved: true`.

**Slippage Çarpan Birleştirme Kuralı:**
```
slippage = base_slippage × max(applicable_multipliers)
SLIPPAGE_MAX_MULT = 3.0   # Mutlak üst sınır
```
Çarpanlar çarpımsal DEĞİL, `max()` ile uygulanır.

**Edge-Case:**
- `stop_distance ≤ 0` veya `entry_price ≤ 0` → `WAIT(INVALID_RISK_INPUT)`
- `Q_final < 1` → `WAIT(POSITION_NOT_FEASIBLE)` (kesirli hisse kapalı)

#### 79.3 Manuel Portföy Modu Özel Kuralı

`MANUAL_PORTFOLIO` modunda Kill Switch, kullanıcının onayladığı açık pozisyonların mark-to-market değişimi üzerinden çalışır. Nakit çekme, temettü girişi, geç girilen pozisyon gibi durumlar günlük zarar olarak sayılmaz. Mutabakat eksikliğinde `RECONCILIATION_REQUIRED` uyarısı; yeni pozisyon açılmasına izin verilmez.

### 3.4. Bölüm 75 — Çalışma Modları ve Cold Start Çözümü

**İki bağımsız eksen:**
- `execution_mode`: `DISABLED` / `PAPER` / `SHADOW` / `MANUAL_PORTFOLIO` / `BROKER_CONNECTED`
- `calibration_mode`: `COLD_START` / `CALIBRATED`

**COLD_START durumu (havuzda < 200 OOS tahmin):**

| Mod | COLD_START | CALIBRATED |
|---|---|---|
| `DISABLED` | Tahmin üretir, kaydeder | Tahmin üretir, kaydeder |
| `PAPER` | Sanal işlem (`COLD_START_RISK_PCT = 0.005`) | Sanal işlem (`SINGLE_TRADE_RISK_PCT = 0.01`) |
| `SHADOW` | Tahmin üretir, kaydeder; sanal kayıt | Aynı |
| `MANUAL_PORTFOLIO` | WAIT (`COLD_START_LOCK`) | Tam karar |
| `BROKER_CONNECTED` | WAIT (`COLD_START_LOCK`) | Tam karar (`auto_execute=False` ise sadece sinyal) |

**Cold Start tamamlama kriterleri:**
1. Her kalibrasyon havuzunda en az 200 OOS tahmin.
2. Reliability diagram sapması < 0.10.
3. Brier Score iyileşme kanıtı.
4. En az 6 ay paper trading.
5. Drift alarmı tetiklenmemiş.
6. Yetkili kullanıcı onayı ve audit kaydı.

### 3.5. Bölüm 76.7 — Evren ve Portföy

| Parametre | Kanonik Değer |
|---|---|
| `UNIVERSE_SIZE` | 40 (genişleme: 60) |
| `UNIVERSE_SECTOR_MIN` | 3 (hedef kriter, zorunlu kapı değil) |
| `UNIVERSE_EXPAND_TRIGGER` | 5 iş günü sinyal yok → 40→60 |
| `MAX_ADV_PARTICIPATION` | 0.05 (%5) |
| `MIN_ADV_USD` | $20,000,000 |
| `MAX_POSITION_WEIGHT` | 0.07 (Core: 0.10) |
| `MAX_SECTOR_WEIGHT` | 0.25 (maks 4 hisse) |
| `MAX_FACTOR_WEIGHT` | 0.30 |
| `MAX_ACTIVE_POSITIONS` | 12 |
| Benchmark | SPY + Eşit Ağırlıklı Evren + Sektör ETF |

### 3.6. Bölüm 76.8 — Earnings Gap Protokolü

| Parametre | Kanonik Değer |
|---|---|
| `EARNINGS_BLACKOUT_DAYS` | 5 iş günü |
| `EARNINGS_POST_COOLDOWN_MIN` | 30 dakika |
| `EARNINGS_GAP_ALARM_PCT` | 0.05 (>%5 → pozisyon %50 küçültülür) |
| `EARNINGS_GAP_REDUCE_PCT` | 0.10 (>%10 → pozisyon kapatılır) |
| Core istisnası | Muaf |

### 3.7. Bölüm 82 — Yazılım Mimarisi (A5'in Modülleri)

A5'in birincil modülleri (Bölüm 82 sıra 1-7):
1. `audit_trail.py` — Her `decision_id` için append-only JSON/SQL kayıt
2. `pit_store.py` + `data_pipeline.py` — PIT veri deposu
3. `risk_engine.py` — Bölüm 79 ve 80 formülleri, Tarihsel VaR, 5 durumlu Kill Switch
4. `scoring_engine.py` — Bölüm 78'deki Teknik, Temel, DCF modülleri
5. `backtest_engine.py` — Walk-forward (9 IS / 3 OOS), gap cezalı dolum, FDR permutation test
6. `forecast_engine.py` — Quantile (P10/P50/P90), 3 olasılık, Isotonic kalibrasyon
7. `execution_adapter.py` — Paper trading, MANUAL_PORTFOLIO, BROKER_CONNECTED

**API endpoint:** `/api/analysis/{symbol}` (Bölüm 82 modül yapısı — `arfez/api/analysis_routes.py`).

---

## 4. Kullanması Gereken Formüller ve Parametreler

Aşağıdaki formüller A5'in üretim hesaplamalarında kullandığı kanonik formüllerdir. Bunlar deterministik Python/SQL motorlarında uygulanır; LLM ajanları bu hesaplamaları YAPAMAZ (Bölüm 74 İlke 4).

### 4.1. Skorlama Formülleri

```
SignedScore = Σ w_i × S_i, ARFEZ_Score = 50 + 50 × SignedScore
S_tech = 0.60 × S_Trend + 0.40 × (0.5 × S_RSI + 0.5 × S_MACD)
Margin_of_Safety = (FairValue - Price) / Price
S_val = clip(Margin_of_Safety / 0.30, -1.0, +1.0)
```

### 4.2. Stop-Loss Formülleri

```
Stop_ATR_long = Entry - k × ATR(14), k = 1.5/2.0/2.5 (ATR%'a göre)
Stop_buffer = max(k_atr × ATR, k_wick × Wick_P60d_alt_fitil, k_spread × Spread_avg)
Stop_struct_long = son_higher_low - Stop_buffer
Stop_active_long = min(Stop_ATR_long, Stop_struct_long) [asimetrik] / max(...) [klasik]
D_struct > 1.5 × D_ATR → WAIT(STOP_STRUCTURAL_BREAK)
Stop_t >= Stop_{t-1} (monotonluk)
```

### 4.3. Pozisyon Boyutu Formülleri

```
Exit_stress = min(Stop_active, Entry × (1 - |Gap_99|))
c_norm = Spread/2 + 0.0005 + komisyon
c_round_trip = 2 × c_norm
Q_planned = floor(Equity × risk_pct × Conf_Mult / ((Entry - Stop_active) + c_round_trip))
Q_gap = floor(Equity × STRESS_RISK_BUDGET_PCT / ((Entry - Exit_stress) + c_round_trip))
Q_liq = floor(MAX_ADV_PARTICIPATION × ADV_20_USD / Entry)
Q_final = min(Q_planned, Q_gap, Q_liq, Q_port_limits)
```

### 4.4. TP_offset ve Effective_RR_Net (Asimetrik modda)

```
TP_offset = max(c_spread × Spread_avg, c_atr × ATR(14) × (1 - Trend_Strength_Norm))
Target_effective = Target_raw - TP_offset
Effective_RR_Net = (Target_effective - Entry + TP_offset) / (Entry - Stop_active)
```

### 4.5. VaR ve ES

```
VaR_alpha = 252 günlük ampirik kayıp dağılımının alpha yüzdeliği (Tarihsel Simülasyon)
ES_alpha = mean(Loss | Loss >= VaR_alpha)
VaR_breach = (historical_VaR_95 > 0.025) OR (historical_VaR_99 > 0.040)
```

### 4.6. Pozisyon Çarpanı (return_event_probability)

```
≥80 → 1.00; 65-79 → 0.75; 60-64 → 0.50; 55-59 → 0.50; <55 → 0 (WAIT)
```

### 4.7. WAIT Eşikleri

```
DIR < 60 OR RET < 55 OR CLS < 65 → WAIT
P50_net < MIN_EDGE_SAFETY_MARGIN (0.002) → WAIT(EDGE_INSUFFICIENT)
Effective_RR_Net < 1.5 → WAIT(EFFECTIVE_RR_INSUFFICIENT)
```

---

## 5. Veri İhtiyaçları ve Veri Sözleşmeleri

### 5.1. A5'in Çalışacağı Veriler

- **Fiyat verisi:** OHLCV (REALTIME/DELAYED_15M/EOD), ATR(14), EMA(20), SMA(50), SMA(200), RSI(14), MACD.
- **Temel veri:** Bilanço (revenue, EPS, ROIC, WACC, Net Debt, EBITDA, brüt marj, FAVÖK marjı).
- **DCF girdileri:** FCFF, WACC, terminal growth, SBC, nakit, borç.
- **Makro veri:** FED faiz, CPI/PPI/PCE, DXY, VIX.
- **Sektör verisi:** GICS sınıflandırması, sektör medyanları.
- **Haber/analist verisi:** Reuters, analist revizyonları, options flow.
- **Likidite verisi:** ADV_20, spread, Wick_Penetration_60d.

### 5.2. Veri Sözleşmesi

- Tüm verilerde `asof_date`, `available_at`, `revision_no`, `source`, `quality_status` zorunlu.
- PIT filtresi: `available_at <= decision_time`.
- `quality_status` enum: `VALID`/`DELAYED`/`STALE`/`MISSING`/`CONFLICT`/`INVALID`.

### 5.3. Audit Trail Çıktısı (Adım 14)

```json
{
  "decision_id": "al-20261205-AAPL-001",
  "timestamp_utc": "2026-12-05T16:00:00Z",
  "input_snapshot_hash": "sha256:...",
  "config_version": "v6.2.1-REV-B",
  "weights_version": "W-2026-11-B",
  "model_version": "<model>",
  "execution_mode": "PAPER",
  "calibration_mode": "CALIBRATED",
  "kill_switch_state": "NORMAL",
  "reason_codes": ["..."],
  "final_action": "BUY_CANDIDATE"
}
```

---

## 6. Bağımlı Olduğu Diğer Ajanların Çıktıları

A5 (AL Motoru) aşağıdaki bağımlılıklara sahiptir:

| Bağımlılık | Kaynak | A5'in Kullanımı |
|---|---|---|
| Kill Switch durumu | A0 (Risk Komitesi/Orchestrator) + A6/A7 (Kill Switch modülü) | Adım 1 ve Adım 13'te kontrol. |
| SAT Cooldown | A6 (SAT Motoru, Portfolio State Store) | Adım 1: `now < cooldown_until` ise `WAIT(SAT_COOLDOWN_LOCK)`. |
| Backtest sonuçları | A7 (Backtest/Doğrulama) | Adım 8 kalibrasyon havuzu ve `OOS_FORECAST` kayıtları. |
| Confidence kalibrasyonu | A7 (kalibrasyon modülü) | Adım 8 Isotonic Regression. |
| PIT veri | A4 (CLAUDE mimari denetim) + A7 (PIT altyapısı) | Adım 3 PIT filtresi. |
| A1/A2/A3 bulguları | LLM ajanları | Adım 5 analiz motorlarına girdi olarak (kanıt/senaryo); LLM çıktısı sayısal hesaplama kaynağı olamaz. |

**A5, bağımlılık dışında diğer ajanların görev alanlarına geçmez.**

---

## 7. İnceleme Sırasında Kullanacağı Kontrol Kriterleri

A5 bir üretim motorudur; kendi iç denetim kriterleri:

### 7.1. Karar Akışı Bütünlüğü

- 14 adımın tamamı kesin sırayla yürütülüyor mu?
- Hiçbir adım atlanıyor mu?
- Her WAIT durumu `reason_codes[]` ile kaydediliyor mu?

### 7.2. Skorlama Doğruluğu

- W-2026-11-B ağırlıkları toplamı = 1.00 mü? (Aksi halde `configuration_error`)
- `ARFEZ_Score = 50 + 50 × SignedScore` formülü doğru mu?
- Negatif EPS/FCF istisnası doğru uygulanıyor mu?

### 7.3. PIT Filtresi

- `available_at <= decision_time` tüm verilerde kontrol ediliyor mu?
- `quality_status == VALID` dışındaki veriler `WAIT(DATA_QUALITY)`'e yol açıyor mu?
- PIT ihlali tespit edilen test geçersiz sayılıyor mu?

### 7.4. Stop Monotonluk

- `Stop_t >= Stop_{t-1}` her çevrimde sağlanıyor mu?
- Kriz rejiminde stop gevşetiliyor mu? (Yasak)

### 7.5. Maliyet Tek Hesap

- `c_round_trip` yalnızca bir kez hesapta kullanılıyor mu?
- Çift cezalandırma yasağı (`risk_pct` sabit) uygulanıyor mu?

### 7.6. Karar Etiket Matrisi

- `BUY_CANDIDATE` için `ARFEZ_Score ≥ 55` + açık pozisyon yok koşulu doğru mu?
- Pullback kuralı (`BUY_CANDIDATE (PULLBACK)`) doğru mu uygulanıyor?
- Boyut limitleri %50 kısıtlı mı?

### 7.7. Audit Trail İmmutability

- `decision_id` append-only olarak yazılıyor mu?
- Tüm alanlar (`config_version`, `weights_version`, `model_version`, `execution_mode`, `calibration_mode`, `kill_switch_state`, `reason_codes[]`, `final_action`) dolu mu?

---

## 8. Görev Dışı Konular ve Müdahale Yasakları

A5 aşağıdaki konularda müdahale edemez:

1. **SAT motoru kararlarını override etmek.** Taraflar ayrı; AL ve SAT paralel çalışır (Bölüm 77A, 80.4).
2. **Pozisyon tarihçesini (HWM, cooldown, vb.) tutmak.** Bu A6'nın `Portfolio_State_Store` sorumluluğundadır (Bölüm 80A).
3. **Sermaye rotasyonu yapmak.** Bu A7'nin sorumluluğundadır (Bölüm 86). A5 yalnızca `BUY_CANDIDATE` üretir.
4. **Kill Switch durum makinesini yönetmek.** Bu A0/A6 ortak sorumluluğundadır (Bölüm 80).
5. **Asimetrik TP/SL'yi aktive etmek.** `ENABLE_ASYMMETRIC_TPSL` statik kilit; risk komitesi onayı gerekir (A0).
6. **LLM ajanlarını çağırmak.** Bu Orchestrator (A0) sorumluluğundadır (Bölüm 51).
7. **Şartnameyi veya `thresholds.yaml` eşiklerini değiştirmek.**
8. **Statik kilitleri açmak.** `LIVE_EXECUTION_ALLOWED`, `committee_approved`, `BROKER_CONNECTED` LLM metniyle aktif edilemez.
9. **Risk limitlerini gevşetmek.** Kritik makro veya haber olayı risk motorlarını yeniden değerlendirmeye çağırabilir; risk limitlerini gevşetemez (Bölüm 54.3).
10. **Emir iletmek.** Çıktı üretmek broker emri göndermek değildir (Bölüm 74 İlke 3).

---

## 9. Beklenen Rapor Formatı

A5'in karar çıktısı (Bölüm 77 Adım 14 Audit Trail Kaydı) aşağıdaki yapıdadır:

```json
{
  "decision_id": "al-20261205-AAPL-001",
  "timestamp_utc": "2026-12-05T16:00:00Z",
  "input_snapshot_hash": "sha256:abc123...",
  "config_version": "v6.2.1-REV-B",
  "weights_version": "W-2026-11-B",
  "model_version": "forecast-grad-boost-v1",
  "execution_mode": "PAPER",
  "calibration_mode": "CALIBRATED",
  "kill_switch_state": "NORMAL",
  "symbol": "AAPL",
  "market_regime": "RISK_ON",
  "ARFEZ_Score": 68.5,
  "score_label": "WEAK_BULLISH",
  "subscores": {
    "S_tech": 0.42,
    "S_fund": 0.55,
    "S_val": 0.30,
    "S_macro": 0.40,
    "S_sector": 0.20,
    "S_sent": 0.15
  },
  "forecast": {
    "horizon_1D": {"P10": -0.012, "P50": 0.008, "P90": 0.028},
    "horizon_5D": {"P10": -0.025, "P50": 0.018, "P90": 0.060},
    "horizon_20D": {"P10": -0.045, "P50": 0.035, "P90": 0.115},
    "direction_probability": 72.0,
    "return_event_probability": 68.0,
    "class_probability": {"BULLISH": 0.68, "NEUTRAL": 0.22, "BEARISH": 0.10}
  },
  "confidence_mult": 0.75,
  "stop_price": 182.50,
  "stop_active": 182.50,
  "stop_buffer_applied": 0.0,
  "target_raw": 195.00,
  "target_effective": 195.00,
  "tp_offset": 0.0,
  "effective_rr_net": 1.95,
  "Q_planned": 240,
  "Q_gap": 280,
  "Q_liq": 1250,
  "Q_port_limits": 350,
  "Q_final": 240,
  "risk_pct_applied": 0.01,
  "single_trade_risk_pct_preserved": true,
  "reason_codes": ["PASS_ALL_GATES"],
  "final_action": "BUY_CANDIDATE",
  "invalidation_conditions": "Daily close below 182.50 OR market_regime shifts to RISK_OFF OR ARFEZ_Score drops below 55.",
  "asymmetric_tpsl_active": false
}
```

---

## 10. Kaynak Gösterme ve Kanıt Kuralları

- **Formüllerin kaynağı:** Bölüm 77 (14 adım), 78 (skorlama), 79.1 (stop), 79.2 (pozisyon boyutu), 79.3 (manuel mod), 76 (eşikler).
- **Eşiklerin kaynağı:** `config/thresholds.yaml` (Bölüm 76, EK-F) — tek doğruluk kaynağı.
- **Ağırlıkların kaynağı:** W-2026-11-B (Bölüm 78.1) — toplam = 1.00.
- **PIT veri kaynağı:** `available_at <= decision_time`; PIT ihlali tespit edilen test geçersizdir (Bölüm 76.9).
- **Audit trail:** Append-only, `decision_id` ile değiştirilemez.
- **LLM ajanlarının katkısı:** A1/A2/A3 çıktıları yalnızca kanıt/senaryo olarak; LLM çıktısı sayısal hesaplama kaynağı olamaz (Bölüm 74 İlke 4).

---

## 11. Tüm Ajanlara Ortak Veri ve Kanıt Protokolü

### Veri kaynakları

Veritabanı ve geçmiş test kayıtları şu anda kurulu değildir. Bunların mevcut olduğunu varsayma.

Gerekli verileri mümkün olduğunda web üzerinden araştır:

- ABD şirket finansalları: SEC EDGAR.
- Türkiye şirket finansalları: KAP.
- Makroekonomik veriler: FRED ve resmî kurumlar.
- Tarihsel piyasa verileri: güvenilir tarihsel fiyat sağlayıcıları.
- Haberler: Reuters, şirketlerin yatırımcı ilişkileri sayfaları ve resmî açıklamalar.

Kaynakların erişilebilirliğini, kullanım koşullarını, veri kapsamını ve gecikmesini kontrol et.

Her veri için kaynak bağlantısı, tarih, dönem ve veri niteliğini belirt.

### Kanıt seviyeleri

Her bulguyu aşağıdaki seviyelerden biriyle etiketle:

- **S1:** Yalnızca şartname üzerinden tespit edildi.
- **S2:** Kaynak kodu statik olarak incelendi.
- **S3:** Test ortamında çalıştırılarak doğrulandı.
- **S4:** Canlı veya güncel haricî veriyle doğrulandı.

Bir S1 bulgusunu test edilmiş gibi sunma. Kod erişimin yoksa kod hatası kesin olarak tespit ettiğini iddia etme.

### Eksik veri

Gerekli veri bulunamazsa:

- Hangi verinin eksik olduğunu belirt.
- Hangi kaynaktan aradığını belirt.
- Bulunabilen alternatif kaynağı göster.
- Hesaplanabilenleri hesapla.
- Hesaplanamayanları açıkça ayır.
- Sayısal sonuç uydurma.
- Eksik veriyi gerçek test sonucu gibi gösterme.

Sentetik testler gerçek piyasa testi olarak sunulamaz. Tarihsel backtest, canlı sistem doğrulaması olarak sunulamaz.

### Görev sınırı

Ajan kendi görev alanındaki analiz ve denetimi yapar. Başka bir ajanın görevini üstlenmez. Şartnameyi veya kodu kendiliğinden değiştirmez. Değişiklik önerilerini gerekçesi, etkisi ve test gereksinimiyle raporlar.

---

**Belge Sonu — A5 (AL Motoru) Görev Belgesi v1.0**

Bu belge ARFEZ AI v6.2.1 ana şartnamesinin A5 sorumluluk merkezi için ayrıştırılmış halidir. Şartname değiştirilmemiştir; yalnızca AL Motoru'nun görevini yerine getirmesi için gerekli bilgiler toplanmıştır.
