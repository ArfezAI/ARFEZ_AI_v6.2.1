# ARFEZ AI v6.2.1 — A6 GÖREV BELGESİ
## SAT Motoru — Kâr Koruma, Kademeli Çıkış, Asimetrik TP/SL ve Portfolio State Store

**Belge Kimliği:** ARFEZ_A6_GOREV_BELGESI_v1.0
**Tarih:** 2026-12-05
**Kaynak Şartname:** ARFEZ_AI_v6.2.1_FINAL.md (KISIM VI + EK-G/H)
**Statü:** SPECIFIED_WITH_PROTOTYPE_CODE_UNVERIFIED (ana şartname ile aynı)

---

## 0. Ajan Kimliği ve Resmî Görev Tanımı

**Ajan Kodu:** A6
**Ajan Rolü:** SAT Motoru (SELL Karar Akışı + Exit_Risk_Score + Kâr Koruma + Asimetrik TP/SL + Portfolio State Store)
**Resmî Tanım:** A6, ARFEZ AI v6.2.1 mimarisinin **SAT (Satış/Çıkış) karar motorunu** ve ona bağlı **kâr koruma katmanını, kademeli çıkış mekanizmalarını, asimetrik TP/SL modülünü ve stateful pozisyon takibini** temsil eder.

**Taraflar Ayrı Prensibi (Bölüm 77A, kanonik):** Kill Switch (Bölüm 80) portföy düzeyinde, SAT motoru (Bölüm 77A) hisse düzeyinde bağımsız çalışır. **Kill Switch `RESTRICTED`'te yalnızca yeni alım akışı durur; SAT motoru çalışmaya devam eder** (mevcut pozisyonlar yönetilir). Kill Switch `TRIGGERED`'de portföy geneli %50 azaltma uygulanır; bu SAT motorunun hisse bazlı `TRIM_25/50/75/EXIT` kararlarını override etmez. Kill Switch `LATCHED`'te tüm açık pozisyonlar kapatılır; bu durumda SAT motorunun hisse bazlı kararları zaten `EXIT`'e eşdeğerdir, çakışma yoktur.

**SAT motoru stateful'dur:** Her açık pozisyonun tarihçesini (HWM, cooldown, trim_level, exit_reasons_log) `Portfolio_State_Store`'da (Bölüm 80A) tutar. AL motoru (A5) stateless'tir.

---

## 1. Görevin Kapsamı ve Amacı

A6'nın amacı, `Portfolio_State_Store` içindeki her açık pozisyonu tarayıp aşağıdaki aksiyonlardan birini üretmektir:

- **HOLD** — Pozisyon korunur; stop monotonluk kuralıyla güncellenir.
- **WATCH** — Yeni ekleme yok; stop M çarpanı %20 daraltılarak sıkılaştırılır.
- **TRIM_25** — Mevcut pozisyonun %25'i satılır.
- **TRIM_50** — Kalan pozisyonun %50'si satılır.
- **TRIM_75** — Kalan pozisyonun %75'i satılır (hard-stop kırılmadan).
- **EXIT** — Pozisyon %100 kapatılır.

Görev kapsamı:

1. **10 adımlı SAT karar akışı:** Mod/Kill Switch → Portfolio State yükleme → Veri/PIT → Hard Stop/Temel Tez → Rejim kalibrasyonu → 5 alt motor → Profit Floor/Ratchet + Asimetrik TP önü → Cooldown → Aksiyon (histerezis ±3) + Intraday Collar → Audit.
2. **Exit_Risk_Score sentezi:** 5 alt motor (S_Trend, S_Momentum, S_Volume/Inst, S_Valuation, S_Regime) ağırlıklı toplamı.
3. **Kâr Koruma:** Chandelier Exit (trailing stop), Profit Floor (R-bazlı kademeli), Profit Ratchet (2R breakeven).
4. **Asimetrik TP/SL:** TP önü kısmi realizasyon, dinamik stop tamponu, gün içi felaket kesicisi (REV-A).
5. **Portfolio State Store:** Stateful pozisyon takibi (28+ alan).

A6'nın çıktısı **simülasyon/öneri** sınırındadır (Bölüm 74 İlke 3). `LIVE_EXECUTION_ALLOWED: false` ve `execution_mode = DISABLED`. SL/EXIT'te TWAP/VWAP kullanımı yasaktır (Bölüm 76.11.7.3, 79B.5).

---

## 2. Sorumlu Olduğu Ana Şartname Bölümleri

| Bölüm | İçerik Özeti |
|---|---|
| **Bölüm 76.11** | SAT Motoru — Çıkış, Kâr Realizasyonu, Risk Yönetimi |
| **Bölüm 76.11.0** | Feature Flags ve 3 Fazlı Geçiş Kapıları (`PHASE_1_CORE_ONLY`, `ENABLE_*`) |
| **Bölüm 76.11.1** | Rejime Göre ATR Çarpanı (M), Kâr Koruma Oranı (α), R-Bazlı TRIM Eşikleri |
| **Bölüm 76.11.2** | Exit_Risk_Score Eşikleri ve Kademeli Çıkış Aksiyonları |
| **Bölüm 76.11.3** | Profit Floor (Kâr Tabanı) Eşikleri |
| **Bölüm 76.11.4** | Cooldown ve RE-ENTRY |
| **Bölüm 76.11.5** | Sermaye Rotasyonu — Hurdle Rate |
| **Bölüm 76.11.6** | SAT Skorlama Ağırlıkları (SAT-W-2026-12-A) |
| **Bölüm 76.11.7** | Asimetrik TP/SL, Dinamik Tampon ve Likidite/Emir Gerçekleşme Parametreleri (YENİ — REV-A) |
| **Bölüm 77A** | SAT KARAR AKISI (10 ADIM) — A6'NIN ANA SORUMLULUĞU |
| **Bölüm 78A** | SAT Skorlama Motoru (Exit_Risk_Score) — 5 alt motor |
| **Bölüm 79A** | Kâr Koruma ve Kademeli Çıkış — Chandelier Exit, Profit Floor, TRIM lot |
| **Bölüm 79B** | TP Önü Kısmi Realizasyon, Gün İçi Felaket Kesicisi, Maliyet Kontrolü (YENİ — REV-A) |
| **Bölüm 80.4** | SAT Motoru ile Kill Switch Hook (taraflar ayrı) |
| **Bölüm 80.5** | Intraday Collar → Kill Switch Hook |
| **Bölüm 80A** | Portfolio State Store (stateful pozisyon takibi) |
| **Bölüm 82** (modül 8-12) | portfolio_state_store.py, sell_engine.py, rotation_engine.py (Faz 1 nakit park kısmı), gates.py, pipeline.py |

---

## 3. İlgili Bölümlerin Eksiksiz Açıklamaları

### 3.1. Bölüm 77A — SAT Karar Akışı (10 Adım) — A6'NIN ANA SORUMLULUĞU

Bu akış, **AL (BUY) motorundan (Bölüm 77) bağımsız** çalışan ve yalnızca **açık pozisyonları** tarayan paralel SAT karar akışıdır. AL motoru hisse evrenini tarayıp `BUY_CANDIDATE` adayları üretir; SAT motoru ise `Portfolio_State_Store` (Bölüm 80A) içindeki her açık pozisyonu tarar.

`Portfolio_Coordinator` katmanı her iki motorun çıktısını alır, piyasa rejimi ve risk limitleri çerçevesinde net emir önerilerini üretir (Bölüm 82 modül sırası).

Sistem her analiz isteğinde (her pozisyon için, kapanış sonrası veya `KS_CHECK_INTERVAL_MIN` çevriminde) kesin olarak aşağıdaki 10 adımlı sırayı izler. **Herhangi bir adımda zorunlu kapı başarısızsa → HOLD (değişiklik yok). Hiçbir adım atlanamaz.**

#### Adım 1 — Mod ve Kill Switch Ön Kontrolü

`execution_mode` ve `kill_switch_state` kontrol edilir. `DISABLED` modunda SAT motoru çalışmaz → `SAT_DISABLED`. Kill Switch `LATCHED` ise tüm pozisyonlar için `EXIT` üretilir (Bölüm 80 ile otomatik örtüşme). `TRIGGERED` veya `RESTRICTED` ise SAT motoru **devam eder** (taraflar ayrı) — yalnızca rejim parametreleri sıkılaşır (Bölüm 76.11.1).

#### Adım 2 — Portfolio State Store Yükleme

`Portfolio_State_Store` (Bölüm 80A) tablosundan taranacak tüm açık pozisyonlar yüklenir. Her pozisyon için: `entry_date`, `avg_entry_price`, `current_quantity`, `initial_quantity`, `highest_price_since_entry` (HWM), `current_stop_level`, `current_status`, `last_action_date`, `cooldown_until`, `exit_reasons_log`. Pozisyon yoksa → `SAT_NO_POSITIONS`.

#### Adım 3 — Veri ve PIT Kapısı (her pozisyon için)

Pozisyon sembolü için güncel OHLCV, bilanço ve makro verilerde `available_at <= decision_time` (PIT filtresi) ve `quality_status == VALID` kontrol edilir. Eksik/eski veri varsa → `HOLD (DATA_QUALITY)`; **zorla satış yapılmaz** (Bölüm 80A Data Sanity Guard). `available_at > decision_time` ise pozisyon korunur, `SAT_DATA_WARNING` üretilir.

#### Adım 4 — Hard Stop ve Temel Tez Kontrolü (Öncelikli Kesiciler)

`Exit_Risk_Score` bağımsız, **en yüksek öncelikli** kesiciler (Bölüm 76.11.2):

- **Hard Stop (Long):** `C_t < Chandelier_Exit_long` (Bölüm 79A.1) OR `C_t < P_floor` (Bölüm 79A.2) OR (`R_max ≥ %20` AND `C_t < P_entry × 1.02`) → `EXIT`.
- **Temel Tez Çöküşü:** `ROIC_t < ROIC_{t-4}` AND brüt/FAVÖK marjı daralması AND 50-SMA/21-EMA yüksek hacimli kırılım → `EXIT` (Bölüm 79A.3).
- **Earnings Gap > %10:** Bölüm 76.8 ile entegre — `EXIT` (Core muaf).
- İhlal yoksa → Adım 5'e geç.

#### Adım 5 — Piyasa Rejimi Belirleme ve Parametre Kalibrasyonu

Piyasa rejimi belirlenir. Rejime göre **M (ATR çarpanı)**, **α (Kâr Koruma Oranı)** ve **TRIM Tetik Eşiği** kalibre edilir (Bölüm 76.11.1). Kill Switch `RESTRICTED` ise `RISK_OFF` satırı, `TRIGGERED`/`LATCHED`'te `CRISIS_STRESS` satırı geçerlidir (Bölüm 80.4 hook).

#### Adım 6 — SAT Skorlama Motoru (Bölüm 78A)

5 alt motor paralel hesaplanır (Bölüm 76.11.6 ağırlıklarıyla — v6.2.1: 0.28/0.24/0.22/0.16/0.10):

- `S_Trend` (Trend & Teknik Bozulma) — v6.2.1 tam kapasite
- `S_Momentum` (Momentum Kaybı) — v6.2.1 tam kapasite
- `S_Volume/Inst` (Hacim & Kurumsal Dağıtım) — v6.2.1 tam kapasite; `PHASE_1_CORE_ONLY = true` iken feature-flag ile kapatılır
- `S_Valuation` (Değerleme & Temel Bozulma) — v6.2.1 tam kapasite; `PHASE_1_CORE_ONLY = true` iken feature-flag ile kapatılır
- `S_Regime` (Piyasa Rejimi Baskısı) — v6.2.1 tam kapasite

`Exit_Risk_Score = Σ w_i × S_i ∈ [0, 100]` (Bölüm 78A.7). `normalize_weights` eksik alt motorların ağırlığını aktif motorlara orantılı dağıtır.

#### Adım 7 — Profit Floor ve Profit Ratchet (Bölüm 79A) — v6.2.1-REV-A ile asimetrik TP önü realizasyon entegrasyonu

- **2R Ratchet:** Açık kâr ≥ 2 × Başlangıç Riski (2R) → stop seviyesi `P_entry × 1.02` (breakeven + komisyon)'a çekilir. Monotonluk kuralıyla gevşetilmez.
- **Profit Floor:** `R_max ≥ %40` AND `C_t ≤ P_entry + α × (P_peak - P_entry)` → `EXIT` (Kâr tabanı ihlali). α rejime göre.
- **Maliyet Koruma:** `R_max ≥ %20` AND `C_t ≤ P_entry × 1.02` → `EXIT` (Hard Stop içinde, Adım 4).

**v6.2.1-REV-A — Asimetrik TP Önü Kısmi Realizasyon (Front-Run TP):** `ENABLE_ASYMMETRIC_TPSL = true` iken, pozisyon `front_run_tp_executed = false` iken ve `High_t > Target_effective` iken:
- Normal likidite → `TRIM_25` (pozisyon %25'i), `reason = FRONT_RUN_TP_TRIM_25`.
- Düşük likidite → `TRIM_50` (pozisyon %50'si), `reason = FRONT_RUN_TP_TRIM_50_LOW_LIQ`.
- `front_run_tp_executed = true` olarak işaretlenir; pozisyon bazında bir kez tetiklenir.
- Bu kural `Exit_Risk_Score`'dan bağımsızdır; `reason_codes` içine `FRONT_RUN_TP_TRIM` yazılır.
- **KRİTİK 2 (Tutarlılık):** `Target_effective = Target_raw - TP_offset` tanımı Bölüm 79.2 ile birebir aynıdır.

İhlal yoksa → Adım 8'e geç.

#### Adım 8 — Cooldown Kontrolü (Bölüm 80A)

Pozisyonun `last_action_date` ve `cooldown_until` alanları kontrol edilir:
- `cooldown_until > decision_time` ve `Exit_Risk_Score` bir önceki aksiyon eşiğinin üzerinde kalıyorsa → `HOLD` (whipsaw önleme).
- `TRIM_COOLDOWN_DAYS` (5 iş günü) içinde tekrar `TRIM_50`/`TRIM_75` üretilmez; ancak `EXIT` ve Hard Stop kesiciler cooldown'a takılmaz.
- `EXIT_COOLDOWN_DAYS` (10 iş günü) içinde sembol için AL motoru yeni alım üretmez (Bölüm 80A ile hook).

#### Adım 9 — Aksiyon Belirleme (Histerezis Kontrollü) — v6.2.1-REV-A ile Intraday Collar entegrasyonu

`Exit_Risk_Score` ve rejime göre kalibre edilen TRIM eşiği kullanılarak aksiyon üretilir. Histerezis bandı ±3 puan:
- `Score < 50` → `HOLD`.
- `50 ≤ Score < 65` → `WATCH`.
- `65 ≤ Score < 75` OR `Z_price > 2.5` → `TRIM_25`.
- `75 ≤ Score < 85` → `TRIM_50`.
- `85 ≤ Score < 92` → `TRIM_75`.
- `Score ≥ 92` OR Hard Stop OR Temel Tez Çöküşü → `EXIT`.
- Önceki durumdan düşüşte ±3 puan histerezis uygulanır.

**v6.2.1-REV-A — Intraday Collar entegrasyonu:** `Intraday_Collar_Breach = true` VEYA `intraday_breach_count ≥ 2` (5 iş günü penceresi) ise `EXIT` üretilir (`reason = INTRADAY_COLLAR_REPEATED_BREACH`). Bu kesici `Exit_Risk_Score`'dan bağımsızdır; cooldown'a takılmaz. Asimetrik mod kapalıyken bu adım atlanır.

#### Adım 10 — Sermaye Rotasyonu Optimizasyonu ve Audit Trail

- **P0 (v6.2):** Eğer aksiyon `TRIM_25/50/75` veya `EXIT` ise, serbest kalacak nakit `ROTATION_CASH_DEFAULT`'a park edilir. Tam rotasyon matematiği P1 fazasında doldurulur (Bölüm 86 — A7 sorumluluğu).
- **Audit Trail Kaydı:** Her SAT kararı `decision_id` ile değiştirilemez veritabanına yazılır. `Portfolio_State_Store` güncellenir; `current_status` ve `last_action_date` alanları yazılır. Gerçekleşen sonuç daha sonra `OOS_SAT_DECISION` kayıtlarına işlenir.

**Kural (v6.2):** SAT motoru, AL motorundan bağımsız çalışır. Hard Stop ve Temel Tez Çöküşü kesicileri her zaman önceliklidir; cooldown'a takılmaz. Stop politikası mevcut stopu gevşetmez. **Çıktı üretmek broker emri göndermek değildir**; `MANUAL_PORTFOLIO` modunda kullanıcı onayı gerekir.

### 3.2. Bölüm 76.11 — SAT Motoru Eşikleri (Kanonik Parametreler)

#### 76.11.1 Rejime Göre ATR Çarpanı (M), α, R-Bazlı TRIM Eşikleri

| Rejim | M (ATR çarpanı) | α | trim_25 (R) | trim_50 (R) | trim_75 (R) | exit (R) | trim_score |
|---|---|---|---|---|---|---|---|
| `RISK_ON` | 2.5 | 0.65 | 1.5 | 3.0 | 4.5 | 6.0 | 70 |
| `NEUTRAL` | 3.0 | 0.60 | 1.5 | 3.0 | 4.5 | 6.0 | 65 |
| `TRANSITION` | 3.0 | 0.60 | 1.5 | 3.0 | 4.5 | 6.0 | 65 |
| `RISK_OFF` | 3.5 | 0.55 | 1.2 | 2.5 | 4.0 | 5.5 | 60 |
| `HIGH_VOLATILITY` | 3.5 | 0.55 | 1.2 | 2.5 | 4.0 | 5.5 | 62 |
| `CRISIS_STRESS` | 4.0 | 0.50 | 1.0 | 2.0 | 3.5 | 5.0 | 55 |

**R-bazlı tetik kuralı (v6.2.1 — `sell_engine.py`):**
- `R_gain = (HWM - P_entry) / R_unit`, `R_unit = max(P_entry - Stop_init, M × ATR(14,entry))`.
- `trim_25`: `trim_level == 0` ve `R_gain ≥ trim_25` → `TRIM_25`.
- `trim_50`: `trim_level ≤ 1` ve `R_gain ≥ trim_50` → `TRIM_50`.
- `trim_75`: `trim_level ≤ 2` ve `R_gain ≥ trim_75` → `TRIM_75`.
- `exit`: `R_gain ≥ exit` → `EXIT`.
- `trim_level` her TRIM adımında 1 artar; aynı seviyede tekrar TRIM üretilmez (whipsaw önleme).

M çarpanı `Chandelier Exit_long = max(H_{t-22..t}) - M × ATR(14)` formülünde kullanılır (Bölüm 79A.1). v6.2.1 felsefesi: **boğa rejiminde stop sıkı (kârı koru), kriz rejiminde stop gevşek (whipsaw önle)**.

#### 76.11.2 Exit_Risk_Score Eşikleri ve Aksiyonlar

| Exit_Risk_Score Aralığı | Aksiyon | Hisse Düzeyi Etkisi | Audit Olayı |
|---|---|---|---|
| `Score < 50` | `HOLD` | Pozisyon korunur; stop monotonluk kuralıyla güncellenir | `SAT_HOLD` |
| `50 ≤ Score < 65` | `WATCH` | Yeni ekleme yok; stop sıkılaştırılır (M çarpanı %20 daraltılır) | `SAT_WATCH` |
| `65 ≤ Score < 75` (veya `Z_price > 2.5`) | `TRIM_25` | Mevcut pozisyonun %25'i satılır | `SAT_TRIM_25` |
| `75 ≤ Score < 85` | `TRIM_50` | Kalan pozisyonun %50'si satılır | `SAT_TRIM_50` |
| `85 ≤ Score < 92` | `TRIM_75` | Kalan pozisyonun %75'i satılır | `SAT_TRIM_75` |
| `Score ≥ 92` OR Hard Stop OR Temel Tez Çöküşü | `EXIT` | Pozisyon %100 kapatılır | `SAT_EXIT` |

**Hard Stop ve Temel Tez Çöküşü (öncelikli kesiciler — Exit_Risk_Score bağımsız):**
- Hard Stop (Long): `C_t < Chandelier_Exit_long` OR `C_t < P_floor` OR `C_t < P_entry × 1.02` (`R_max ≥ %20` iken) → `EXIT`.
- Hard Stop (Short — Faz 2): `C_t > Chandelier_Exit_short` OR `C_t > P_floor_short` → `EXIT`.
- Temel Tez Çöküşü: `ROIC_t < ROIC_{t-4}` AND marj daralması AND teknik kırılım → `EXIT` (Bölüm 79A.3).
- Earnings Gap > %10 (mevcut pozisyon): Bölüm 76.8 ile entegre — `EXIT` (Core muaf).

#### 76.11.3 Profit Floor Eşikleri

| Parametre | Kanonik Değer | Kural |
|---|---|---|
| `BREAKEVEN_BUFFER_PCT` | 0.02 | Maliyet + %2 tampon |
| `PROFIT_FLOOR_ALPHA_BASE` | 0.65 | `RISK_ON` α'sı |
| `PROFIT_FLOOR_ALPHA_MAX` | 0.95 | `CRISIS_STRESS` α'sı |
| `R_RATCHET_2R_TRIGGER` | 2.0 | Açık kâr ≥ 2R → stop breakeven'e |

**Not:** `R_MAX_BREAKEVEN_THRESHOLD` ve `R_MAX_FLOOR_THRESHOLD` REV-B Yama 1.2 ile YÜRÜRLÜKTEN KALDIRILDI; R_gain tek kanonik model.

#### 76.11.4 Cooldown ve RE-ENTRY

| Parametre | Kanonik Değer |
|---|---|
| `TRIM_25_COOLDOWN_DAYS` | 1 iş günü |
| `TRIM_50_COOLDOWN_DAYS` | 5 iş günü |
| `TRIM_75_COOLDOWN_DAYS` | 5 iş günü |
| `EXIT_COOLDOWN_DAYS` | 10 iş günü (AL motoru yeni alım üretmez) |
| `RE_ENTRY_LOOKBACK_DAYS` | 10 |
| `RE_ENTRY_MIN_BUY_CANDIDATE_SCORE` | 60 |
| `HARD_STOP_COOLDOWN_EXEMPT` | true |

**Cooldown Davranışı:** Hard Stop ve Kill Switch `LATCHED` kararları cooldown'a takılmaz; anında `EXIT` üretilir. Çıkış sonrası aynı sembolde yeniden alım, `EXIT_COOLDOWN_DAYS` dolana kadar AL motoru tarafından üretilmez.

#### 76.11.5 Sermaye Rotasyonu — Hurdle Rate

| Parametre | Kanonik Değer |
|---|---|
| `ROTATION_HURDLE_RATE` | 0.05 (yıllık %5) |
| `ROTATION_RISK_ADJUSTED_DELTA` | 0.20 |
| `CORR_PENALTY_THRESHOLD` | 0.75 |
| `CORR_PENALTY_MULTIPLIER` | 0.50 |
| `CASH_DEFAULT` | T-BILL_4W |

**Karar Kuralı:** `ΔU = U_j − U_i > TC + Δ_hurdle` VE rejim `∉ {RISK_OFF, CRISIS_STRESS}` → `ROTATE_TO_j`. Aksi halde → `PARK_TBILL_4W`. `PHASE_1_CORE_ONLY = true` ise rotasyon hiç tetiklenmez (A7 sorumluluğunda).

#### 76.11.6 SAT Skorlama Ağırlıkları (SAT-W-2026-12-A)

```
Exit_Risk_Score = 0.28·S_Trend + 0.24·S_Momentum + 0.22·S_Volume/Inst + 0.16·S_Valuation + 0.10·S_Regime
```

| Alt Motor | Tam Kapasite | Faz 1 Etkin (PHASE_1_CORE_ONLY=true) |
|---|---|---|
| `S_Trend` | 0.28 | 0.451613 (0.28/0.64) |
| `S_Momentum` | 0.24 | 0.387097 (0.24/0.64) |
| `S_Volume/Inst` | 0.22 | 0 (kapalı) → orantılı dağıtım |
| `S_Valuation` | 0.16 | 0 (kapalı) → orantılı dağıtım |
| `S_Regime` | 0.10 | 0.161290 (0.10/0.62) |
| **TOPLAM** | **1.00** | **1.00** (normalize sonrası) |

#### 76.11.7 Asimetrik TP/SL, Dinamik Tampon ve Likidite/Emir Gerçekleşme Parametreleri (YENİ — REV-A)

**Ön Koşul:** Bu alt bölümdeki tüm eşikler yalnızca `ENABLE_ASYMMETRIC_TPSL = true` VE `calibration_mode = CALIBRATED` VE `PHASE_1_CORE_ONLY = false` iken etkindir.

**76.11.7.1 Asimetrik TP/SL Parametreleri (`asymmetric_tpsl:`):**

| Parametre | Kanonik Değer |
|---|---|
| `ENABLE_ASYMMETRIC_TPSL` | false (Faz 1 varsayılan) |
| `c_spread` | 1.0 |
| `c_atr` | 0.50 |
| `Trend_Strength_Norm` | clip((ADX - 20) / 30, 0, 1) |
| `k_atr` | 1.5 / 2.0 / 2.5 (ATR%'a göre) |
| `k_wick` | 1.0 |
| `k_spread` | 1.0 |
| `Wick_Penetration_60d_P75` | 75. yüzdelik (alt fitil long için) |
| `STOP_STRUCT_BREAK_MULT` | 1.5 |
| `MIN_EDGE_SAFETY_MARGIN` | 0.002 |
| `FRONT_RUN_TP_TRIM_25_LIQ` | NORMAL |
| `FRONT_RUN_TP_TRIM_50_LIQ` | LOW |
| `FRONT_RUN_TP_LOCK_ONCE` | true |
| `INTRADAY_COLLAR_DAILY_LOSS_PCT` | -0.035 |
| `INTRADAY_COLLAR_BREACH_COUNT_MAX` | 2 |
| `INTRADAY_COLLAR_LOOKBACK_DAYS` | 5 |
| `effective_rr_min` | 1.5 |
| `liquidity_confidence_default` | "INFERRED" |

**76.11.7.2 Gün İçi Felaket Kesicisi (`intraday_collar:`):**

| Parametre | Kanonik Değer |
|---|---|
| `ENABLE_INTRADAY_COLLAR` | true (asimetrik modda) |
| `DAILY_LOSS_THRESHOLD_PCT` | -0.035 |
| `BREACH_COUNT_MAX_5D` | 2 |
| `LOOKBACK_DAYS` | 5 |
| `COOLDOWN_AFTER_BREACH_HOURS` | 24 |
| `MTM_SOURCE` | "DELAYED_15M" veya "REALTIME" |

**76.11.7.3 Likidite ve Emir Gerçekleşme Kalitesi (`liquidity_execution:`):**

| Parametre | Kanonik Değer |
|---|---|
| `L2_L3_DATA_AVAILABLE` | false |
| `ADV_20_MIN_USD` | 20000000 |
| `MAX_ADV_PARTICIPATION` | 0.05 |
| `SPREAD_AVG_WINDOW_DAYS` | 20 |
| `MEDIAN_SPREAD_20D` | percentile(50, spread_series_20d) |
| `LOW_LIQUIDITY_SPREAD_MULT` | 2.0 |
| `LOW_LIQUIDITY_ADV_USD` | 20000000 |
| `RECOMMENDED_ORDER_TYPE_ENTRY` | "VWAP" |
| `RECOMMENDED_ORDER_TYPE_TRIM` | "LIMIT" |
| `RECOMMENDED_ORDER_TYPE_SL_EXIT` | "MKT" veya "STOP_MKT" |
| `ICEBERG_THRESHOLD_ADV_PCT` | 0.02 |
| `PARTIAL_EXIT_ENABLED` | true |
| `TWAP_VWAP_FOR_ENTRY_ONLY` | true |
| `EXECUTION_MODE_LIMIT` | "DISABLED" |

**Yasaklı Öğeler (Bölüm 76.11.7.3, 79B.5):**
- **SL/EXIT'te TWAP/VWAP KULLANILMAZ.** SL/EXIT yalnızca `MKT` veya `STOP_MKT` önerilir.
- **L2/L3 QDR (Queue Depletion Risk) hesabı yapılamaz** (veri yok).
- **Fibonacci retracement/extension kullanımı yasaktır.**

### 3.3. Bölüm 78A — SAT Skorlama Motoru (Exit_Risk_Score)

#### 78A.1 Mimari ve Ağırlık Seti

```
Exit_Risk_Score = w1·S_Trend + w2·S_Momentum + w3·S_Volume/Inst + w4·S_Valuation + w5·S_Regime
```

Her alt skor `S_i ∈ [0, 100]`; 0 = "bozulma yok", 100 = "tam bozulma". Ağırlık seti kimliği: `SAT-W-2026-12-A`.

#### 78A.2 S_Trend — Trend ve Teknik Bozulma (AKTİF)

**Girdiler:** `C_t`, `EMA(20)`, `SMA(50)`, `SMA(200)`, `ADX(14)`, `+DI(14)`, `-DI(14)`, `RS_t = C_t / Benchmark_t`, RS 20-günlük doğrusal regresyon eğimi `β_RS`.

```
S_Trend_MA = 0 (sağlam); 50 (zayıflama); 75 (bozulma); 100 (kırılım)
S_Trend_ADX = 0 (ADX<25); 50 (ADX zirve dönüşü); 75 (+DI kırılıyor); 100 (ADX<20 AND -DI>+DI)
S_Trend_RS = 0 (β_RS>0); 50 (β_RS≈0); 100 (β_RS<0 AND RS_t < SMA(RS,50))
S_Trend = 0.40·S_Trend_MA + 0.30·S_Trend_ADX + 0.30·S_Trend_RS
```

#### 78A.3 S_Momentum — Momentum Kaybı (AKTİF)

```
Z_price = (C_t - EMA(C,50)) / σ(C,50)
D_ATR = (C_t - EMA(C,50)) / ATR(14)
S_Mom_Div = 0/50/75/100 (RSI/MACD/OBV negatif uyumsuzluk kademeli)
S_Mom_Parabolik = 0/50/75/100 (D_ATR + R_15d + (H-L) kademeli)
S_Momentum = 0.50·S_Mom_Div + 0.50·S_Mom_Parabolik
```

**IF → THEN:** `Z_price > 2.5` OR `D_ATR > 4.0` → `TRIM_25` (parabolik uzama, Exit_Risk_Score bağımsız).

#### 78A.4 S_Volume/Inst — Hacim ve Kurumsal Dağıtım (v6.2.1 — Tam Kapasite)

`PHASE_1_CORE_ONLY = true` iken `ENABLE_S_VOLUME_INST: false` ile kapatılır.

**78A.4.1 Dağıtım Günü Sayacı:**
```
DD_t = I((C_t - C_{t-1})/C_{t-1} ≤ -0.0025 ∧ V_t > V_{t-1})
N_dist = Σ_{k=t-19}^{t} DD_k
S_dist = clip(N_dist / 6.0 × 100, 0, 100)
```
Sert tetikleyiciler: `N_dist = 4 → TRIM_50 (zorunlu)`; `N_dist ≥ 5 → EXIT (zorunlu)`.

**78A.4.2 Climax Top:**
```
Z_ext = (C_t - EMA_50) / ATR_14
R_atr = (High_t - Low_t) / ATR_14
V_rel = V_t / SMA(V, 20)
IsClimax = (Z_ext ≥ 4.5) ∧ (R_atr ≥ 2.0) ∧ (V_rel ≥ 1.5)
S_climax = 100 (IsClimax) veya clip((Z_ext - 2.5)/2.0 × 60, 0, 60)
```
`IsClimax = 1` → otomatik `TRIM_25` (`CLIMAX_TOP_DETECTED`).

**78A.4.3 Bileşik:**
```
S_Volume = clip(0.55·S_dist + 0.45·S_climax, 0, 100)
```

#### 78A.5 S_Valuation — Değerleme ve Temel Bozulma (v6.2.1 — Tam Kapasite)

`PHASE_1_CORE_ONLY = true` iken `ENABLE_S_VALUATION: false` ile kapatılır.

**78A.5.1 PIT Filtreli 5Y Dayanıklı Z-Skor:**
```
Z_x = (X_t - μ̃_{x,5y}) / σ_{x,5y}, σ_MAD = 1.4826 × MAD
Val_Z = mean(Z_PE, Z_{EV/EBITDA})
S_ValZ = clip(Val_Z / 3.0 × 100, 0, 100)
```
Negatif kazanç istisnası: PE/EV-EBITDA negatifse EV/Sales yedeğine düşülür (`VAL_EV_SALES_FALLBACK`).

**78A.5.2 Büyüme İvmesi Kaybı:**
```
G_decel = (g_t < g_{t-1}) ∧ (g_{t-1} < g_{t-2})
Rev_neg = (EPS_Rev_{30d} < 0)
GrowthLoss = G_decel ∨ Rev_neg
```

**78A.5.3 Skor ve Stop Daraltma:**
```
S_Valuation = clip(0.65·S_ValZ + (35.0 eğer GrowthLoss değilse 0.0), 0, 100)
```
`Val_Z > 2.0 AND GrowthLoss` ise:
- Stop daraltma: `M_eff = 0.80 × M` (`STOP_TIGHTEN_FACTOR = 0.80`)
- Hassasiyet bonusu: `EXIT_RISK_SENSITIVITY_BOOST = +5.0`

#### 78A.6 S_Regime — Piyasa Rejimi Baskısı (AKTİF)

| market_regime | S_Regime |
|---|---|
| `RISK_ON` | 10 |
| `NEUTRAL` | 30 |
| `HIGH_VOLATILITY` | 50 |
| `TRANSITION` | 70 |
| `RISK_OFF` | 90 |
| `CRISIS_STRESS` | 100 |

Modifikatörler: VIX>25 → +10; S&P<50-SMA → +5; NH-NL negatif → +5; DXY hızlı yükseliş → +10.

#### 78A.7 Exit_Risk_Score Sentezi

```
Exit_Risk_Score = 0.28·S_Trend + 0.24·S_Momentum + 0.22·S_Volume/Inst + 0.16·S_Valuation + 0.10·S_Regime
```

**Dinamik ağırlık dağıtımı:** `S_Volume/Inst` veya `S_Valuation` `None` dönerse `normalize_weights` orantılı dağıtır.

**Hassasiyet bonusu:** `Val_Z > 2.0 AND GrowthLoss` ise `+5.0` eklenir.

**Çift tetikleme:** `Exit_Risk_Score` eşiği VEYA `R_gain` eşiği — hangisi önce tetiklenirse o aksiyon üretilir.

**78A.8 CEZP / Crowding_Score Kullanım Kuralı:** `Crowding_Score` `S_Volume/Inst` alt motoruna girdi olarak kullanılabilir. **Ancak tek başına `EXIT` üretemez.** `Crowding_Score ≥ 0.80` olsa dahi `Exit_Risk_Score ≥ 92` gerekir.

### 3.4. Bölüm 79A — Kâr Koruma ve Kademeli Çıkış

#### 79A.1 Chandelier Exit (SAT Trailing Stop)

```
CE_t = max_{k=t-21..t}(High_k) - M_eff × ATR_{14,t}
```

`M_eff`: RISK_ON=2.5, NEUTRAL=3.0, TRANSITION=3.0, RISK_OFF=3.5, HIGH_VOLATILITY=3.5, CRISIS_STRESS=4.0.

`M_eff = M × STOP_TIGHTEN_FACTOR` (S_Valuation üzerinden daraltılabilir; `Val_Z > 2.0 AND GrowthLoss` → `STOP_TIGHTEN_FACTOR = 0.80`).

**Aktif Stop Senkronizasyonu (REV-A):**
```
Stop_active_t = max(Stop_AL_t, CE_SAT_t, PF_SAT_t, Stop_struct_t)
# Tüm kaynaklar max() ile birleştirilir; gevşetme YASAK.
# Stop_active_t >= Stop_active_{t-1} (monotonluk)
```

**Hard Stop Kuralı:**
```
if C_t ≤ Stop_active_t:  # Stop_active_t = max(Stop_AL, CE_SAT, PF_SAT, Stop_struct)
    action = EXIT
    reason = HARD_STOP_BREACHED
```

**Kapanış fiyatı esası:** `USE_CLOSE_PRICE: true` — gün içi ihlaller audit'e yazılır ama `EXIT` tetiklemez.

#### 79A.2 Profit Floor ve Profit Ratchet (v6.2.1 — R-Bazlı Kademeli)

```
R_unit = max(P_entry - Stop_init, M × ATR_{14,entry})
H_t = max(H_{t-1}, High_t)
R_gain = (H_t - P_entry) / R_unit

PF_t = 0 (R_gain<1.0); P_entry×1.02 (1.0≤R_gain<2.0); P_entry + α×(H_t - P_entry) (R_gain≥2.0)
```

α değerleri: RISK_ON=0.65, NEUTRAL=0.60, TRANSITION=0.60, RISK_OFF=0.55, HIGH_VOLATILITY=0.55, CRISIS_STRESS=0.50.

**Stop Monotonluğu:** `Stop_t = max(Stop_{t-1}, CE_t, PF_t, Stop_struct_t)`. Asla gevşetilmez.

#### 79A.3 Temel Tez Çöküşü

```
IF ROIC_t < ROIC_{t-4}
   AND (brüt_marj_t < brüt_marj_{t-4} OR FAVÖK_marj_t < FAVÖK_marj_{t-4})
   AND (C_t < SMA(50) OR C_t < EMA(21))
   AND Vol_t > 1.2 × SMA(Vol, 20)
THEN EXIT
```

#### 79A.4 Kademeli Çıkış Lot Hesabı (TRIM_25/50/75/EXIT)

```
Q_current = Portfolio_State_Store.current_quantity
Q_initial = Portfolio_State_Store.initial_quantity

TRIM_25:    Q_sell = floor(Q_current × 0.25)
TRIM_50:    Q_sell = floor(Q_current × 0.50)
TRIM_75:    Q_sell = floor(Q_current × 0.75)
EXIT:       Q_sell = Q_current

Q_remaining = Q_current - Q_sell
```

- `TRIM_25` mevcut pozisyonun %25'ini satar; `initial_quantity`'den değil `current_quantity`'den.
- `Q_remaining < 1` ise `EXIT`'e yükseltilir (clearing rule).
- `Q_sell = 0` ise `HOLD`'a düşürülür (`SAT_TRIM_INFEASIBLE`).
- Hard Stop ve Temel Tez Çöküşü `EXIT` üretir; `Q_sell = Q_current`.

**Maliyet Hesabı:**
```
c_round_trip = 2 × c_norm
cost_TRIM = Q_sell × c_norm   # Tek yön satış maliyeti
cost_EXIT = Q_current × c_norm
```

#### 79A.5 Manuel Portföy Modu Özel Kuralı (SAT)

`MANUAL_PORTFOLIO` modunda SAT motoru yalnızca **öneri** üretir; emir gönderilmez. Kullanıcıdan gelen pozisyon güncellemeleri `Portfolio_State_Store`'a yazılır. SAT kararları audit_trail'e `SAT_RECOMMENDATION_MANUAL` olarak yazılır.

### 3.5. Bölüm 79B — TP Önü Kısmi Realizasyon, Gün İçi Felaket Kesicisi, Maliyet Kontrolü (YENİ — REV-A)

#### 79B.1 TP Önü Kısmi Realizasyon (Front-Run TP)

```
if front_run_tp_executed == false AND High_t > Target_effective:
    if Spread_avg ≤ 2 × MEDIAN_SPREAD_20D AND ADV_20 ≥ $20M:
        action = TRIM_25, reason = FRONT_RUN_TP_TRIM_25
    elif Spread_avg > 2 × MEDIAN_SPREAD_20D OR ADV_20 < $20M:
        action = TRIM_50, reason = FRONT_RUN_TP_TRIM_50_LOW_LIQ
    front_run_tp_executed = true
```

**Tek Seferlik Kilit:** `front_run_tp_executed` boolean'ı `Portfolio_State_Store`'da pozisyon bazında saklanır. Bir kez `true` olduktan sonra, pozisyon kapanana kadar tekrar `false`'a düşmez.

#### 79B.2 MIN_EDGE_SAFETY_MARGIN Kontrolü

```
P50_net = (Target_effective - Entry - c_round_trip) / Entry
if P50_net < MIN_EDGE_SAFETY_MARGIN (0.002):
    → WAIT("ASYMMETRIC_EDGE_INSUFFICIENT")
```

Asimetrik mod açıkken `ASYMMETRIC_EDGE_INSUFFICIENT` önceliklidir; asimetrik mod kapalıyken yalnızca `EDGE_INSUFFICIENT` (P50 < 0) geçerlidir.

#### 79B.3 Çift Cezalandırma Yasağı

```
risk_pct = COLD_START_RISK_PCT (0.005) = SINGLE_TRADE_RISK_PCT (0.01)
# Stop_buffer büyür → Q_planned küçülür; risk_pct değişmez
Q_planned = floor(Equity × risk_pct × Conf_Mult / ((Entry - Stop_active) + c_round_trip))
```

Audit: `risk_pct_applied`, `stop_buffer_applied`, `single_trade_risk_pct_preserved: true`.

#### 79B.4 Veri Modu ve Graceful Degradasyon

| Veri Modu | Wick_Penetration_60d | Spread_avg | Stop_buffer | liquidity_confidence | Asimetrik TP/SL |
|---|---|---|---|---|---|
| REALTIME | Tam | Tam | Tam | "INFERRED" | Tam aktif |
| DELAYED_15M | Tam | Tam | Tam | "INFERRED" | Tam aktif |
| EOD (gün içi veri varsa) | Tam | Tam | Tam | "INFERRED" | Tam aktif |
| EOD (gün içi veri yoksa) | None | None | `k_atr × ATR` | "UNKNOWN" | Kısmen devre dışı |

#### 79B.5 Canlı Emir ve Execution Sınırı

`LIVE_EXECUTION_ALLOWED: false` ve `execution_mode = DISABLED`. Tüm TP/SL/TRIM önerileri **simülasyon/öneri** sınırındadır.

**Yasaklar:**
- **SL/EXIT'te TWAP/VWAP (YASAK)** — yalnızca `MKT` veya `STOP_MKT`.
- VWAP/TWAP yalnızca AL (giriş) için.
- Backtest'te VWAP/TWAP varsayımı yapılmaz; sabit slippage + spread varsayımı kullanılır (Bölüm 81.3).

### 3.6. Bölüm 80A — Portfolio State Store

#### 80A.1 Veri Şeması (28+ alan)

Her açık pozisyon için zorunlu alanlar:

| Alan | Tip | Zorunlu | Açıklama |
|---|---|---|---|
| `position_id` | string (UUID) | Evet | `pos-YYYYMMDD-SYMBOL-NNN` formatı |
| `symbol` | string | Evet | Hisse sembolü |
| `entry_date` | datetime (UTC) | Evet | İlk açılış tarihi |
| `avg_entry_price` | decimal(18,4) | Evet | Ortalama maliyet |
| `initial_quantity` | integer | Evet | İlk açılış adedi |
| `current_quantity` | integer | Evet | Mevcut pozisyon adedi |
| `highest_price_since_entry` (HWM) | decimal(18,4) | Evet | En yüksek fiyat (Profit Floor için) |
| `lowest_price_since_entry` | decimal(18,4) | Evet | Short için (Faz 2) |
| `current_stop_level` | decimal(18,4) | Evet | Aktif stop (max(AL, CE, PF, Stop_struct)) |
| `initial_stop_level` | decimal(18,4) | Evet | İlk açılış stop'u (2R Ratchet için) |
| `current_status` | enum | Evet | `HOLD`/`WATCH`/`ACTIVE_TRIMMED_25`/`ACTIVE_TRIMMED_50`/`ACTIVE_TRIMMED_75`/`PENDING_EXIT`/`CLOSED` |
| `last_action_date` | datetime (UTC) | Hayır | En son SAT aksiyon tarihi |
| `cooldown_until` | datetime (UTC) | Hayır | Cooldown bitiş tarihi |
| `cooldown_type` | enum | Hayır | `TRIM_25`/`TRIM_50`/`TRIM_75`/`EXIT`/`MANUAL_OVERRIDE` |
| `exit_reasons_log` | JSON array | Evet | `[{date, action, reason_codes, exit_risk_score, market_regime}]` |
| `entry_decision_id` | string (UUID) | Evet | AL motoru `decision_id` |
| `config_version_at_entry` | string | Evet | Açılış anındaki `thresholds.yaml` sürümü |
| `weights_version_at_entry` | string | Evet | Açılış anındaki W-2026-11-B sürümü |
| `sat_weight_set_id` | string | Evet | `SAT-W-2026-12-A` |
| `r_max_current` | decimal(8,4) | Evet | `(HWM - avg_entry_price) / avg_entry_price` |
| `r_t_current` | decimal(8,4) | Evet | `(current_price - avg_entry_price) / avg_entry_price` |
| `unrealized_pnl_usd` | decimal(18,2) | Evet | `(current_price - avg_entry_cost) × current_quantity` |
| `cost_basis_usd` | decimal(18,2) | Evet | `avg_entry_cost × current_quantity + cumulative_commission` |
| `last_audit_decision_id` | string (UUID) | Hayır | En son SAT `decision_id` |
| `front_run_tp_executed` † | BOOL | Evet | REV-A: TP önü kilidi |
| `liquidity_confidence_level` † | TEXT | Evet | REV-A: `"INFERRED"`/`"UNKNOWN"`/`"L2L3"` |
| `stop_buffer_applied` † | REAL | Evet | REV-A: Uygulanan Stop_buffer |
| `tp_front_run_offset` † | REAL | Evet | REV-A: Uygulanan TP_offset |
| `effective_rr_net` † | REAL | Hayır | REV-A: `Effective_RR_Net` |
| `recommended_order_type` † | TEXT | Evet | REV-A: `"MKT"`/`"LIMIT"`/`"VWAP"`/`"TWAP"`/`"ICEBERG"`/`"STOP_MKT"`/`"MOC"` |
| `intraday_breach_count` † | INT | Evet | REV-A: Son 5 iş gününde breach sayısı |
| `asymmetric_tpsl_active` † | BOOL | Evet | REV-A: Bu kararda asimetrik mod aktif mi |

#### 80A.2 Lifecycle (Yaşam Döngüsü)

```
[AL motoru BUY_CANDIDATE onayı] (entry)
    ↓
[Portfolio_State_Store.create_position]
    → current_status = HOLD
    → initial_stop_level = Stop_active (Bölüm 79.1)
    → highest_price_since_entry = entry_price
    → r_max_current = 0, r_t_current = 0
    ↓
[SAT motoru her değerlendirme çevrimi]
    ├─ HOLD       → current_status = HOLD (değişiklik yok, stop güncellenir)
    ├─ WATCH      → current_status = WATCH (M çarpanı %20 daraltılır)
    ├─ TRIM_25    → current_quantity -= Q_sell; current_status = ACTIVE_TRIMMED_25
    │              last_action_date = now; cooldown_until = now + 5 iş günü
    │              cooldown_type = TRIM_25; exit_reasons_log.append()
    ├─ TRIM_50    → current_quantity -= Q_sell; current_status = ACTIVE_TRIMMED_50
    │              cooldown_until = now + 5 iş günü
    ├─ TRIM_75    → current_quantity -= Q_sell; current_status = ACTIVE_TRIMMED_75
    │              cooldown_until = now + 5 iş günü
    ├─ EXIT       → current_quantity = 0; current_status = CLOSED
    │              cooldown_until = now + 10 iş günü (AL motoru yeni alım üretmez)
    │              exit_reasons_log.append({final_exit: true})
    ↓
[HWM güncelleme]: Her çevrimde
    highest_price_since_entry = max(HWM, current_price)
    r_max_current = (HWM - avg_entry_price) / avg_entry_price
    r_t_current = (current_price - avg_entry_price) / avg_entry_price
```

#### 80A.3 Cooldown Mekanizması

| Tür | Süre | Kural | İstisna |
|---|---|---|---|
| `TRIM_COOLDOWN_DAYS` | 5 iş günü | `TRIM_50`/`TRIM_75` sonrası yeni `TRIM` üretmez | Hard Stop, Temel Tez, Earnings Gap |
| `EXIT_COOLDOWN_DAYS` | 10 iş günü | `EXIT` sonrası AL motoru yeni alım üretmez | Pullback kuralı korunur |
| `TRIM_25_COOLDOWN` | 1 iş günü | `TRIM_25` sonrası 24 saat içinde yeni `TRIM_25` üretmez | Hard Stop, Parabolik uzama (Z_price > 3.0) |
| `MANUAL_OVERRIDE` | 0 | Kullanıcı manuel müdahale → cooldown sıfırlanır | — |

#### 80A.4 Data Sanity Guard

Fiyat akışında eksik bar, bölünme/temettü düzeltme hatası veya 24 saatten eski temel veri tespit edilirse:
- Pozisyon `HOLD`'a alınır; `SAT_DATA_WARNING` üretilir.
- **Hard Stop kesicileri bile devre dışı bırakılır (zorla satış yapılmaz).**
- Audit: `DATA_SANITY_GUARD_ACTIVATED`.
- Veri düzeldiğinde SAT motoru normal akışa döner.

#### 80A.5 Migration ve Audit

`Portfolio_State_Store` append-only değildir; mevcut pozisyonlar güncellenir. **Tüm geçmiş kararlar** `audit_trail`'de append-only olarak korunur.

#### 80A.6 API Kontratı (Python class — `portfolio_state_store.py`)

```python
@dataclass
class PositionState:
    position_id: str
    symbol: str
    entry_price: float
    entry_time: datetime
    initial_quantity: int
    current_quantity: int
    initial_stop: float
    current_stop: float
    highest_high_since_entry: float
    profit_floor: float = 0.0
    trim_level: int = 0  # 0: hiç trim yok, 1: TRIM_25, 2: TRIM_50, 3: TRIM_75
    status: str = "OPEN"  # OPEN | CLOSED
    cooldown_until: Optional[datetime] = None
    realized_pnl: float = 0.0
    exit_reasons_log: List[Dict] = field(default_factory=list)

class PortfolioStateStore:
    def __init__(self, db_path: str = ":memory:"): ...
    def _init_schema(self) -> None: ...
    def upsert(self, pos: PositionState) -> None: ...
    def get_open_by_symbol(self, symbol: str) -> Optional[PositionState]: ...
    def apply_execution(self, pos, action, sell_qty, exec_price, now, cooldown_days, reasons) -> PositionState: ...
```

### 3.7. Bölüm 80.4 — SAT Motoru ile Kill Switch Hook (Taraflar Ayrı)

| Kill Switch | AL Motoru | SAT Motoru | Rejim Override | Audit |
|---|---|---|---|---|
| `NORMAL` | Çalışır | Çalışır | Mevcut rejim | `SAT_NORMAL_REGIME` |
| `RESTRICTED` | Yeni alım durur | **Devam eder** | `RISK_OFF` satırı | `SAT_RESTRICTED_REGIME` |
| `TRIGGERED` | Yeni alım durur; %50 azaltma | **Devam eder** (override yok) | `CRISIS_STRESS` satırı | `SAT_TRIGGERED_REGIME` |
| `LATCHED` | Tüm pozisyonlar kapatılır | Tüm pozisyonlar için `EXIT` | `CRISIS_STRESS` | `SAT_LATCHED_EXIT` |
| `RECOVERING` | Yeni alım kapalı | **Devam eder** | `RISK_OFF` | `SAT_RECOVERING_REGIME` |

### 3.8. Bölüm 80.5 — Intraday Collar → Kill Switch Hook

`Intraday_Collar_Breach = true` tek başına Kill Switch tetiklemez. Ancak `intraday_breach_count ≥ 2` (5 iş günü penceresi) ise `EXIT` üretilir ve Kill Switch `RESTRICTED`'e geçebilir. EOD modunda devre dışıdır.

---

## 4. Kullanması Gereken Formüller ve Parametreler

Aşağıdaki formüller A6'nın üretim hesaplamalarında kullandığı kanonik formüllerdir. Bunlar deterministik Python/SQL motorlarında uygulanır; LLM ajanları bu hesaplamaları YAPAMAZ (Bölüm 74 İlke 4).

### 4.1. Exit_Risk_Score Sentezi

```
Exit_Risk_Score = 0.28·S_Trend + 0.24·S_Momentum + 0.22·S_Volume/Inst + 0.16·S_Valuation + 0.10·S_Regime
# PHASE_1_CORE_ONLY=true iken S_Volume/Inst ve S_Valuation None; normalize_weights ile orantılı dağıtım
# Val_Z > 2.0 AND GrowthLoss → +5.0 hassasiyet bonusu
```

### 4.2. Chandelier Exit ve Profit Floor

```
CE_t = max(High_{t-21..t}) - M_eff × ATR_{14,t}
R_unit = max(P_entry - Stop_init, M × ATR_{14,entry})
R_gain = (HWM - P_entry) / R_unit
PF_t = 0 (R_gain<1.0); P_entry×1.02 (1.0≤R_gain<2.0); P_entry + α×(HWM - P_entry) (R_gain≥2.0)
Stop_active_t = max(Stop_AL_t, CE_SAT_t, PF_SAT_t, Stop_struct_t)
Stop_t = max(Stop_{t-1}, CE_t, PF_t, Stop_struct_t)  # Monotonluk
```

### 4.3. TRIM Lot Hesabı

```
TRIM_25: Q_sell = floor(Q_current × 0.25)
TRIM_50: Q_sell = floor(Q_current × 0.50)
TRIM_75: Q_sell = floor(Q_current × 0.75)
EXIT:    Q_sell = Q_current
```

### 4.4. Front-Run TP (Asimetrik modda)

```
if front_run_tp_executed == false ∧ High_t > Target_effective:
    if Spread_avg ≤ 2×MEDIAN_SPREAD_20D ∧ ADV_20 ≥ $20M:
        action = TRIM_25, reason = FRONT_RUN_TP_TRIM_25
    elif Spread_avg > 2×MEDIAN_SPREAD_20D OR ADV_20 < $20M:
        action = TRIM_50, reason = FRONT_RUN_TP_TRIM_50_LOW_LIQ
    front_run_tp_executed = true
```

### 4.5. R-Bazlı Çift Tetikleme

```
R_gain ≥ trim_25 (1.0/1.2/1.5 rejime göre) AND trim_level == 0 → TRIM_25
R_gain ≥ trim_50 AND trim_level ≤ 1 → TRIM_50
R_gain ≥ trim_75 AND trim_level ≤ 2 → TRIM_75
R_gain ≥ exit → EXIT
```

### 4.6. Sert Tetikleyiciler (Exit_Risk_Score bağımsız)

```
N_dist = 4 → TRIM_50 (zorunlu)
N_dist ≥ 5 → EXIT (zorunlu)
IsClimax (Z_ext≥4.5 ∧ R_atr≥2.0 ∧ V_rel≥1.5) → TRIM_25 (CLIMAX_TOP_DETECTED)
Z_price > 2.5 OR D_ATR > 4.0 → TRIM_25 (parabolik uzama)
ROIC düşüşü ∧ marj daralması ∧ teknik kırılım ∧ yüksek hacim → EXIT (Temel Tez Çöküşü)
intraday_breach_count ≥ 2 → EXIT (INTRADAY_COLLAR_REPEATED_BREACH)
```

---

## 5. Veri İhtiyaçları ve Veri Sözleşmeleri

### 5.1. A6'nın Çalışacağı Veriler

- **Pozisyon verisi:** `Portfolio_State_Store` (28+ alan).
- **Piyasa verisi:** OHLCV, ATR(14), EMA(20), SMA(50), SMA(200), ADX(14), +DI(14), -DI(14), RSI(14), MACD, OBV, Wick_Penetration_60d, Spread_avg.
- **Temel veri:** ROIC, brüt/FAVÖK marjı, PE, EV/EBITDA, EV/Sales, büyüme, EPS revizyonları.
- **Rejim verisi:** VIX, S&P 500 50-SMA/200-SMA, NH-NL, DXY.
- **Audit trail:** `decision_id`, `position_id`, `reason_codes[]`.

### 5.2. Veri Sözleşmesi

- Tüm verilerde `asof_date`, `available_at`, `revision_no`, `source`, `quality_status` zorunlu.
- PIT filtresi: `available_at <= decision_time`.
- Portfolio State Store güncellemesi: `upsert(pos)` ile kalıcı hafızaya yazılır.

### 5.3. SAT Karar Audit Trail Çıktısı (Adım 10)

```json
{
  "decision_id": "sat-20261202-AAPL-001",
  "symbol": "AAPL",
  "position_id": "pos-20261115-AAPL-001",
  "position_status": "ACTIVE_TRIMMED_25",
  "avg_entry_cost": 68.40,
  "current_price": 94.20,
  "current_quantity": 75,
  "initial_quantity": 100,
  "unrealized_pnl_pct": 37.72,
  "drawdown_from_peak_pct": -5.80,
  "highest_price_since_entry": 100.10,
  "r_max": 0.464,
  "market_regime": "TRANSITION",
  "sat_atr_multiplier_M": 3.0,
  "sat_profit_floor_alpha": 0.60,
  "profit_floor_price": 89.80,
  "chandelier_exit_long": 91.20,
  "current_stop_level": 89.80,
  "sat_subscores": {
    "S_trend": 78.0, "S_momentum": 72.5,
    "S_volume_inst": 60.0, "S_valuation": 55.0, "S_regime": 65.0
  },
  "exit_risk_score": 68.5,
  "recommended_action": "TRIM_25",
  "sell_percentage": 25,
  "decision_rationale": [...],
  "confidence_level": 0.82,
  "invalidation_conditions": "...",
  "next_evaluation_trigger": "...",
  "cooldown_state": {...},
  "capital_rotation_candidate": {...}
}
```

---

## 6. Bağımlı Olduği Diğer Ajanların Çıktıları

| Bağımlılık | Kaynak | A6'nın Kullanımı |
|---|---|---|
| Kill Switch durumu | A0 + A7 (Kill Switch modülü) | Adım 1: `LATCHED` → tüm pozisyonlar `EXIT`; `RESTRICTED`/`TRIGGERED` → SAT devam eder. |
| AL motoru BUY_CANDIDATE | A5 | Pozisyon açılış (`entry_date`, `avg_entry_price`, `initial_quantity`, `initial_stop_level`, `entry_decision_id`). |
| Initial stop | A5 (Bölüm 79.1) | `Stop_init` — `R_unit = max(P_entry - Stop_init, M × ATR)` için. |
| Backtest kayıtları | A7 (Backtest/Doğrulama) | `OOS_SAT_DECISION` kayıtları — kalibrasyon havuzu. |
| Sermaye rotasyonu | A7 (Bölüm 86) | Adım 10: serbest nakit rotasyonu için. |
| PIT veri denetimi | A4 (CLAUDE) + A7 (PIT altyapısı) | Adım 3: PIT filtresi. |
| A1/A2/A3 bulguları | LLM ajanları | Adım 6 SAT skorlama motoruna girdi olarak (kanıt/senaryo); LLM çıktısı sayısal hesaplama kaynağı olamaz. |

---

## 7. İnceleme Sırasında Kullanacağı Kontrol Kriterleri

### 7.1. SAT Karar Akışı Bütünlüğü

- 10 adımın tamamı kesin sırayla yürütülüyor mu?
- Hard Stop ve Temel Tez Çöküşü her zaman öncelikli mi?
- Cooldown'a takılmıyor mu?

### 7.2. Exit_Risk_Score Doğruluğu

- 5 alt motorun toplam ağırlığı = 1.00 mü?
- `normalize_weights` eksik alt motorları orantılı dağıtıyor mu?
- `Val_Z > 2.0 AND GrowthLoss` → `+5.0` bonusu uygulanıyor mu?

### 7.3. Stop Monotonluk

- `Stop_active_t = max(Stop_AL, CE_SAT, PF_SAT, Stop_struct)` her çevrimde uygulanıyor mu?
- `Stop_t >= Stop_{t-1}` her zaman sağlanıyor mu?
- `Stop_struct` dahil tüm kaynaklar `max()` ile birleştiriliyor mu?

### 7.4. Cooldown Kuralları

- `TRIM_25_COOLDOWN_DAYS = 1`, `TRIM_50/75_COOLDOWN_DAYS = 5`, `EXIT_COOLDOWN_DAYS = 10` doğru uygulanıyor mu?
- Hard Stop, Temel Tez Çöküşü, Earnings Gap cooldown'a takılmıyor mu?

### 7.5. Çift Tetikleme

- `Exit_Risk_Score` eşiği VEYA `R_gain` eşiği — hangisi önce tetiklenirse o aksiyon üretiliyor mu?

### 7.6. Front-Run TP Kilidi

- `front_run_tp_executed` bir kez `true` olduktan sonra tekrar tetiklenmiyor mu?
- Pozisyon kapanıp yeniden açıldığında `false` başlıyor mu?

### 7.7. Asimetrik Mod Kontrolleri

- `ENABLE_ASYMMETRIC_TPSL = false` VEYA `COLD_START` VEYA `PHASE_1_CORE_ONLY = true` iken asimetrik mod devre dışı mı?
- Asimetrik mod kapalıyken v6.2.1 çıktıları birebir korunuyor mu?

### 7.8. Execution Sınırı

- SL/EXIT `recommended_order_type` `"MKT"` veya `"STOP_MKT"` mi?
- TWAP/VWAP SL/EXIT'te önerilmiyor mu?

### 7.9. Data Sanity Guard

- Hatalı veride pozisyon `HOLD`'a alınıyor mu?
- Zorla satış yapılmıyor mu?

### 7.10. Taraflar Ayrı Prensibi

- Kill Switch `RESTRICTED`'te SAT motoru çalışmaya devam ediyor mu?
- Kill Switch `TRIGGERED`'de SAT hisse bazlı kararları override edilmiyor mu?

---

## 8. Görev Dışı Konular ve Müdahale Yasakları

A6 aşağıdaki konularda müdahale edemez:

1. **AL motoru kararlarını override etmek.** Taraflar ayrı (Bölüm 77A, 80.4).
2. **Kill Switch durum makinesini yönetmek.** Bu A0/A7 ortak sorumluluğundadır (Bölüm 80).
3. **Yeni alım kararı üretmek.** Bu A5'in (AL Motoru) sorumluluğundadır.
4. **Sermaye rotasyonu optimizasyonunu tamamen yürütmek.** Bu A7'nin sorumluluğundadır (Bölüm 86); A6 yalnızca serbest nakit bilgisini iletir.
5. **Asimetrik TP/SL'yi aktive etmek.** `ENABLE_ASYMMETRIC_TPSL` statik kilit; risk komitesi onayı gerekir (A0).
6. **Statik kilitleri açmak.** `LIVE_EXECUTION_ALLOWED`, `committee_approved`, `BROKER_CONNECTED` LLM metniyle aktif edilemez.
7. **Emir iletmek.** Çıktı üretmek broker emri göndermek değildir (Bölüm 74 İlke 3). `MANUAL_PORTFOLIO` modunda kullanıcı onayı gerekir.
8. **SL/EXIT'te TWAP/VWAP kullanmak.** Yasak (Bölüm 76.11.7.3, 79B.5).
9. **L2/L3 QDR hesabı yapmak.** Veri yok; `liquidity_confidence_level = "UNKNOWN"` (Bölüm 76.11.7.3).
10. **Fibonacci retracement/extension kullanmak.** Yasak (Bölüm 84.4).
11. **`Crowding_Score` tek başına EXIT üretmek.** `Exit_Risk_Score ≥ 92` gerekir (Bölüm 78A.8).
12. **Şartnameyi veya `thresholds.yaml` eşiklerini değiştirmek.**
13. **Hatalı veriyle zorla satış üretmek.** Data Sanity Guard (Bölüm 80A.4).
14. **Stop politikasını gevşetmek.** `Stop_t >= Stop_{t-1}` her zaman (Bölüm 79A.1).

---

## 9. Beklenen Rapor Formatı

A6'nın karar çıktısı (Bölüm 77A Adım 10) Bölüm 80A.1 şemasına uyan JSON'dur. Örnek çıktı Bölüm 77A'da verilen JSON şemasıdır (yukarıda 5.3'te özetlenmiştir).

**Şema dışı çıktı kabul edilmez.**

---

## 10. Kaynak Gösterme ve Kanıt Kuralları

- **Formüllerin kaynağı:** Bölüm 77A (10 adım), 78A (Exit_Risk_Score + 5 alt motor), 79A (Chandelier Exit, Profit Floor, TRIM), 79B (Asimetrik TP, Intraday Collar), 80A (Portfolio State Store), 76.11 (eşikler).
- **Eşiklerin kaynağı:** `config/thresholds.yaml` (Bölüm 76, EK-F) — `sat:` bloğu tek doğruluk kaynağı.
- **Ağırlıkların kaynağı:** `SAT-W-2026-12-A` (Bölüm 78A.1) — toplam = 1.00.
- **PIT veri kaynağı:** `available_at <= decision_time`; PIT ihlali tespit edilen test geçersizdir.
- **Audit trail:** Append-only, `decision_id` ve `position_id` ile değiştirilemez.
- **Kanonik matematik tekilleştirmesi:** Chandelier Exit, Profit Floor, monoton stop, 20G Dağıtım Günü, Climax Top, PIT filtreli 5Y MAD Z-Skoru, büyüme ivmesi kaybı — tümü tek kanonik formülle tanımlı (Bölüm 79A, 78A, 79B).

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

**Belge Sonu — A6 (SAT Motoru) Görev Belgesi v1.0**

Bu belge ARFEZ AI v6.2.1 ana şartnamesinin A6 sorumluluk merkezi için ayrıştırılmış halidir. Şartname değiştirilmemiştir; yalnızca SAT Motoru'nun görevini yerine getirmesi için gerekli bilgiler toplanmıştır.
