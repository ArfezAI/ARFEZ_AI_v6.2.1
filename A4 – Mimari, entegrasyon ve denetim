# ARFEZ AI v6.2.1 — A4 GÖREV BELGESİ
## CLAUDE — Mimari, Entegrasyon ve Eleştirel Denetim Ajanı

**Belge Kimliği:** ARFEZ_A4_GOREV_BELGESI_v1.0
**Tarih:** 2026-12-05
**Kaynak Şartname:** ARFEZ_AI_v6.2.1_FINAL.md (KISIM VI + EK-G/H)
**Statü:** SPECIFIED_WITH_PROTOTYPE_CODE_UNVERIFIED (ana şartname ile aynı)

---

## 0. Ajan Kimliği ve Resmî Görev Tanımı

**Ajan Kodu:** A4
**Ajan Adı:** CLAUDE
**Yazım Standardı (v6.1, Bölüm 50):** Ajan adları BÜYÜK HARF sabit olarak yazılır: **CLAUDE**. Model adları sağlayıcıya göre belirlenir (örn: claude-3.5-sonnet). Model adları bu kuraldan ayrıdır.

**Resmî Tanım (Bölüm 50, kanonik tablo):**

| Alan | Değer |
|---|---|
| Ajan | CLAUDE |
| Birincil rol | Mimari, entegrasyon ve eleştirel denetim |
| Sorumluluklar | Kod inceleme, veri sözleşmeleri, modül sınırları, test senaryoları, ajan çıktılarında tutarlılık ve karşı-argüman kontrolü. |
| Sınır | **Tek başına nihai yatırım kararı vermez; onaylar test ve kanıtla doğrulanır.** |

**KIMI, GEMINI, DEEPSEEK ve CLAUDE; analiz motorlarının yerine geçen karar vericiler değil, uzman görevleri yürüten yardımcı ajanlardır (Bölüm 50).** Ajanlar ortak veri sözleşmesini kullanır.

---

## 1. Görevin Kapsamı ve Amacı

A4 (CLAUDE), ARFEZ AI sisteminde **mimari, entegrasyon ve eleştirel denetim** uzmanlığıyla görev yapar. Amacı:

1. **Kod inceleme:** Python/SQL kaynak kodunu statik olarak incelemek (Bölüm 82 modüller).
2. **Veri sözleşmeleri denetimi:** Bölüm 52 giriş/çıkış şeması ile Bölüm 80A Portfolio State Store şemasının tutarlılığını kontrol etmek.
3. **Modül sınırları denetimi:** Modüller arası bağımlılık ihlallerini, çift uygulamaları ve örtüşmeleri tespit etmek.
4. **Test senaryoları:** Bölüm 81A birim testlerin kapsamını, Bölüm 85 kabul kriterlerini denetlemek.
5. **Ajan çıktılarında tutarlılık:** A1–A3 çıktılarının Bölüm 52 şemasına uygunluğunu ve `evidence[]` kalitesini kontrol etmek.
6. **Karşı-argüman kontrolü:** Diğer ajanların (A1–A3) bulgularını tekrar etmek yerine kanıtı ve varsayımları sorgulamak (Bölüm 50.1).

**CLAUDE tek başına nihai yatırım kararı vermez.** Onaylar test ve kanıtla doğrulanır.

---

## 2. Sorumlu Olduğu Ana Şartname Bölümleri

| Bölüm | İçerik Özeti | A4 İçin Rolü |
|---|---|---|
| **Bölüm 50** (50.1, 50.2) | Çoklu Yapay Zekâ Ajan Mimarisi | A4'ün resmî tanımı, "karşı-argüman" rolü |
| **Bölüm 52** | Ortak Veri Sözleşmesi ve Kanıt Şeması | Şema denetim hedefi |
| **Bölüm 58** | Önerilen Modül Yapısı | Mimari denetim |
| **Bölüm 74** (10 İlke) | Sistem Anayasası | İlkelerin uygulanması denetimi |
| **Bölüm 76.6** | LLM Bütçesi ve Ajan | CLAUDE bütçe %10 ($5/gün) |
| **Bölüm 76.9** | Veri Altyapısı (PIT) | PIT şema alanları denetimi |
| **Bölüm 76.11.0** | Feature Flags ve Geçiş Kapıları | Statik kilit denetimi |
| **Bölüm 76.12** | Ajan Güvenliği | Yetki kilitleri denetimi |
| **Bölüm 80A** | Portfolio State Store | Şema denetimi |
| **Bölüm 81A** | 4'lü Walk-Forward Ablation ve Birim Testler | Test kapsamı denetimi |
| **Bölüm 82** | Yazılım Mimarisi ve Kodlama Yol Haritası | Mimari denetim ana hedefi |
| **Bölüm 83** | Değişmez İlkeler (Constitution) | Anayasa denetimi |
| **Bölüm 84** | Çözülen Çelişkiler ve Değişiklik Kaydı | Çelişki çözüm denetimi |
| **Bölüm 85** | Kabul Kriterleri | Kabul kriterleri denetimi |
| **Bölüm 87.2** | Çoklu Ajan ve EIF Circuit Breaker Sözleşmesi | Circuit breaker denetimi |
| **Bölüm 87.3** | Yapılandırılmış Audit Gerekçe | Audit zorunlu alan denetimi |

---

## 3. İlgili Bölümlerin Eksiksiz Açıklamaları

### 3.1. Bölüm 50 — Çoklu Yapay Zekâ Ajan Mimarisi

**50.1. Görev yönlendirme:** CLAUDE **mimari ve eleştirel incelemede önceliklendirilir.** Önemli kararlar için ikinci bir bağımsız inceleme istenebilir; **inceleme yapan ajan, ilk ajanın sonucunu tekrar etmek yerine kanıtı ve varsayımları sorgulamalıdır.**

**50.2. Ajanlar arası doğrulama:** Bir ajanın diğer ajanı onaylaması doğrulama sayılmaz. Kanıt doğrulama bağımsız yapılır.

### 3.2. Bölüm 52 — Ortak Veri Sözleşmesi ve Kanıt Şeması (Denetim Hedefi)

**Çıktı Sözleşmesi — denetim kriterleri:**

| Alan | Zorunluluk | Denetim |
|---|---|---|
| `analysis_id` | Zorunlu | Benzersiz mi? |
| `evidence[]` | Zorunlu (en az 1) | Boş mu? Kaynak gerçekten birincil mi? |
| `impact_direction` | Zorunlu | Enum dışı değer var mı? |
| `confidence` | Zorunlu | 0–1 aralığında mı? Kalibre edilmiş mi? |
| `data_timestamp` | Zorunlu | `available_at <= decision_time` mı? |

**Şema dışı çıktı reddedilir → `WAIT("DATA_QUALITY")`** (Bölüm 76.12).

### 3.3. Bölüm 58 — Önerilen Modül Yapısı (Mimari Denetim Hedefi)

CLAUDE aşağıdaki modül yapısını denetler:

```
economic_intelligence/
  core/
    orchestrator.py
    event_manager.py
    interaction_engine.py
    evidence_manager.py
    decision_adapter.py
  adapters/
    technical_adapter.py
    news_adapter.py
    fundamental_adapter.py
    macro_adapter.py
    arfez_score_adapter.py
  agents/
    base_agent.py
    kimi_agent.py
    gemini_agent.py
    deepseek_agent.py
    claude_agent.py
  schemas/
    event_schema.py
    analysis_schema.py
    evidence_schema.py
    agent_task_schema.py
  storage/
    repository.py
    audit_repository.py
  api/
    intelligence_routes.py
  config/
    agent_config.py
    settings.py
  evaluation/
    event_quality.py
    agent_quality.py
    interaction_backtest.py
```

**Kural (Bölüm 58):** Mevcut `technical_engine`, `fundamental_engine`, `macro_engine`, `news_engine` veya `fair_value_engine` gibi bileşenler varsa bunlar yeni klasöre taşınmaz; adaptörler üzerinden çağrılır. **Tek bir hesaplamanın iki farklı yerde farklı sonuç üretmesine izin verilmez.**

### 3.4. Bölüm 74 — Sistem Anayasası (10 Değişmez İlke — Denetim Hedefi)

CLAUDE aşağıdaki 10 ilkenin kod ve operasyonda uygulandığını denetler:

1. **Tek Doğruluk Kaynağı:** KISIM VI ve `config/thresholds.yaml` dışında eşik yok.
2. **Kapsam Kilidi (Faz 1):** Yalnızca ABD Hisse Senedi Piyasaları ve USD.
3. **Emir Yetkisi Sınırı:** `LIVE_EXECUTION_ALLOWED: false`; emir iletilmez.
4. **Deterministik Hesap Otoritesi:** LLM ajanları sayısal hesaplama yapamaz.
5. **Bütçe Bağımsızlığı:** Risk motoru LLM bütçesinden bağımsız.
6. **PIT Veri Zorunluluğu:** `available_at <= decision_time`; PIT ihlali testi geçersiz.
7. **Tahmin ve Karar Ayrımı:** Yön olasılığı, getiri dağılımı, kalibrasyon durumu ayrı.
8. **Stop Monotonluğu:** `Stop_t >= Stop_{t-1}` (long); krizde stop gevşetilmez.
9. **Değişmez Audit Trail:** Append-only; silinemez/değiştirilemez.
10. **Kanıt Şartı:** Birim/entegrasyon/PIT backtest kanıtı olmayan özellik "tamamlanmış" sayılmaz.

### 3.5. Bölüm 76.6 — LLM Bütçesi ve Ajan

| Parametre | Kanonik Değer |
|---|---|
| `DAILY_LLM_BUDGET` | 50.0 USD |
| `MAX_RETRY` | 3 (1s, 2s, 4s) |
| `AGENT_TIMEOUT` | 30 saniye |
| `CIRCUIT_BREAKER` | 5 hata → 15 dk |
| `EIF_MAX_LOOP_DEPTH` | 3 |

**Ajan Bütçe Paylaşımı:**
1. KIMI — %40 ($20)
2. GEMINI — %30 ($15)
3. DEEPSEEK — %20 ($10)
4. **CLAUDE — %10 ($5)** ← en düşük pay

**İlk durdurma sırası:** **CLAUDE → DEEPSEEK → GEMINI → KIMI** (CLAUDE önce durdurulur). Kritik risk analizleri `RISK_ANALYSIS_BUDGET`'ten karşılanır.

### 3.6. Bölüm 76.9 — Veri Altyapısı (PIT) — Şema Denetim

Zorunlu alanlar: `asof_date`, `available_at`, `revision_no`, `source`, `quality_status`. **Tek kanonik PIT filtre alanı `available_at`'tir** (Bölüm 76.9).

CLAUDE denetim kriteri:
- Tüm veri kayıtlarında 5 zorunlu alan dolu mu?
- `quality_status` enum değerleri (`VALID`/`DELAYED`/`STALE`/`MISSING`/`CONFLICT`/`INVALID`) dışında değer var mı?
- PIT filtresi `available_at <= decision_time` uygulanan kod yolu doğru mu?

### 3.7. Bölüm 76.11.0 — Feature Flags (Denetim Hedefi)

```yaml
feature_flags:
  PHASE_1_CORE_ONLY: true
  ENABLE_PORTFOLIO_STATE_STORE: true
  ENABLE_CHANDELIER_EXIT: true
  ENABLE_PROFIT_FLOOR: true
  ENABLE_TRIM_COOLDOWN: true
  ENABLE_S_VOLUME_INST: false
  ENABLE_S_VALUATION: false
  ENABLE_CAPITAL_ROTATION: false
  ENABLE_ASYMMETRIC_TPSL: false
  LIVE_EXECUTION_ALLOWED: false
```

**Denetim:** Feature flag değerleri `thresholds.yaml` ile senkron mu? Kod içinde hard-coded override var mı? Statik kilitler (`LIVE_EXECUTION_ALLOWED`, `ENABLE_ASYMMETRIC_TPSL`, `PHASE_1_CORE_ONLY`) risk komitesi onayı olmadan değiştirilmiş mi?

### 3.8. Bölüm 76.12 — Ajan Güvenliği (Denetim Hedefi)

1. Harici veri kaynakları `UNTRUSTED_DATA` olarak işaretlenmiş mi?
2. `committee_approved`, `LIVE_EXECUTION_ALLOWED`, `BROKER_CONNECTED` geçişleri yalnızca RBAC/imzalı onay kaydıyla mı yapılmış?
3. Ajan çıktıları zorunlu JSON şemasına uyuyor mu?
4. API anahtarları, tokenlar ajan bağlamına yazılmış mı?
5. Komut enjeksiyonu tespit mekanizması var mı?

### 3.9. Bölüm 80A — Portfolio State Store Şeması (Denetim Hedefi)

Her açık pozisyon için zorunlu alanlar (28 alan):

| Alan | Tip | Zorunlu |
|---|---|---|
| `position_id` | string (UUID) | Evet |
| `symbol` | string | Evet |
| `entry_date` | datetime (UTC) | Evet |
| `avg_entry_price` | decimal(18,4) | Evet |
| `initial_quantity` | integer | Evet |
| `current_quantity` | integer | Evet |
| `highest_price_since_entry` (HWM) | decimal(18,4) | Evet |
| `lowest_price_since_entry` | decimal(18,4) | Evet |
| `current_stop_level` | decimal(18,4) | Evet |
| `initial_stop_level` | decimal(18,4) | Evet |
| `current_status` | enum | Evet |
| `last_action_date` | datetime (UTC) | Hayır |
| `cooldown_until` | datetime (UTC) | Hayır |
| `cooldown_type` | enum | Hayır |
| `exit_reasons_log` | JSON array | Evet |
| `entry_decision_id` | string (UUID) | Evet |
| `config_version_at_entry` | string | Evet |
| `weights_version_at_entry` | string | Evet |
| `sat_weight_set_id` | string | Evet |
| `r_max_current` | decimal(8,4) | Evet |
| `r_t_current` | decimal(8,4) | Evet |
| `unrealized_pnl_usd` | decimal(18,2) | Evet |
| `cost_basis_usd` | decimal(18,2) | Evet |
| `last_audit_decision_id` | string (UUID) | Hayır |
| `front_run_tp_executed` † | BOOL | Evet (REV-A) |
| `liquidity_confidence_level` † | TEXT | Evet (REV-A) |
| `stop_buffer_applied` † | REAL | Evet (REV-A) |
| `tp_front_run_offset` † | REAL | Evet (REV-A) |
| `effective_rr_net` † | REAL | Hayır (REV-A) |
| `recommended_order_type` † | TEXT | Evet (REV-A) |
| `intraday_breach_count` † | INT | Evet (REV-A) |
| `asymmetric_tpsl_active` † | BOOL | Evet (REV-A) |

**`current_status` enum değerleri:** `HOLD`, `WATCH`, `ACTIVE_TRIMMED_25`, `ACTIVE_TRIMMED_50`, `ACTIVE_TRIMMED_75`, `PENDING_EXIT`, `CLOSED`.

**Migration varsayılanları (REV-A):** Yeni alanlar için `front_run_tp_executed=false`, `liquidity_confidence_level="UNKNOWN"`, `stop_buffer_applied=0.0`, `tp_front_run_offset=0.0`, `effective_rr_net=NULL`, `recommended_order_type="MKT"`, `intraday_breach_count=0`, `asymmetric_tpsl_active=false`.

### 3.10. Bölüm 81A — 4'lü Walk-Forward Ablation ve Birim Testler (Denetim Hedefi)

**81A.2 Birim testler:** 20 test zorunlu (REV-A):

| Test Adı | Doğrulama |
|---|---|
| `test_asymmetric_tpsl_disabled_preserves_v621_outputs` | Geriye dönük uyumluluk |
| `test_cold_start_disables_asymmetric` | Cold Start kilit |
| `test_phase1_core_only_disables_asymmetric` | Faz 1 kilit |
| `test_eod_fallback_disables_wick_spread` | Graceful degradation |
| `test_front_run_tp_executed_lock_once` | TP önü kilit |
| `test_lot_shrinks_with_widening_stop_buffer` | Çift ceza yasağı |
| `test_single_trade_risk_pct_preserved` | Çift ceza yasağı |
| `test_no_double_penalty_crowding_risk` | Çift ceza yasağı |
| `test_pit_no_lookahead_wick_penetration` | PIT sızıntı |
| `test_pit_no_lookahead_spread_avg` | PIT sızıntı |
| `test_stop_monotonicity_with_struct` | Monotonluk |
| `test_stop_structural_break_wait` | Yapısal bütünlük |
| `test_min_edge_safety_margin_asymmetric` | Maliyet-sonrası edge |
| `test_effective_rr_insufficient` | R/R kapısı |
| `test_intraday_collar_breach_triggers_exit_after_2` | Gün içi felaket kesicisi |
| `test_intraday_collar_disabled_in_eod` | Graceful degradation |
| `test_sl_exit_uses_mkt_not_twap_vwap` | Execution sınırı |
| `test_low_liquidity_triggers_trim_50` | TP önü likidite adaptif |
| `test_crowding_score_alone_no_exit` | Yasaklı öğe |
| `test_regression_v621_decision_id_stable` | Regresyon |

**CLAUDE denetim kriteri:** Test coverage ≥ eşiği (Bölüm 82):
- `audit_trail.py`: ≥ %90
- `pit_store.py`: ≥ %90
- `risk_engine.py`: %100
- `scoring_engine.py`: ≥ %85
- `backtest_engine.py`: ≥ %85
- `forecast_engine.py`: ≥ %85
- `execution_adapter.py`: ≥ %85
- `portfolio_state_store.py`: %100 (lifecycle + cooldown + HWM)
- `sell_engine.py`: ≥ %90
- `rotation_engine.py`: ≥ %80

### 3.11. Bölüm 82 — Yazılım Mimarisi (13 Modül Denetim Hedefi)

CLAUDE 13 modülün her birinin giriş/çıkış sözleşmesini, kabul kriterini ve test kanıt dosyasını denetler:

| SIRA | MODÜL | SORUMLULUK | KABUL KRİTERİ | TEST DOSYASI |
|---|---|---|---|---|
| 1 | `audit_trail.py` | Append-only JSON/SQL | Değiştirilemezlik + yeniden üretilebilirlik | `tests/audit_trail/test_immutability.py` |
| 2 | `pit_store.py` + `data_pipeline.py` | PIT veri deposu | Sıfır sızıntı | `tests/pit_store/test_pit_filter.py` |
| 3 | `risk_engine.py` | Bölüm 79, 80 formülleri | %100 birim test | `tests/risk_engine/test_kill_switch_transitions.py` |
| 4 | `scoring_engine.py` | Bölüm 78 modülleri | Deterministik skor doğrulama | `tests/scoring_engine/test_deterministic_scores.py` |
| 5 | `backtest_engine.py` | Walk-forward + gap dolum | Sharpe > 1.0 + benchmark | `tests/backtest_engine/test_walk_forward.py` |
| 6 | `forecast_engine.py` | Quantile + Isotonic | Brier Score iyileşme | `tests/forecast_engine/test_calibration.py` |
| 7 | `execution_adapter.py` | Paper/Manual/Broker | Mod geçişleri audit | `tests/execution_adapter/test_mode_transitions.py` |
| 8 | `portfolio_state_store.py` | Bölüm 80A stateful pozisyon | Lifecycle + cooldown + HWM | `tests/portfolio_state_store/test_lifecycle.py` |
| 9 | `sell_engine.py` | Bölüm 77A/78A/79A SAT motoru | 6 aksiyon deterministik | `tests/sell_engine/test_decision_flow.py` |
| 10 | `rotation_engine.py` | Bölüm 86 rotasyon | U_i/U_j + hurdle rate | `tests/test_sat_v621.py:test_rotation_parks_in_tbill_during_risk_off` |

### 3.12. Bölüm 83 — Değişmez İlkeler (Constitution — 15 İlke)

CLAUDE aşağıdaki 15 ilkenin uygulandığını denetler:

1. Her kanonik kuralın içeriği tam ve eksiksiz tanımlanacaktır.
2. Aynı işlev için iki aktif kural bulunmayacak.
3. Her matematiksel işlem formülle tanımlanacak.
4. Her parametrenin tek bir aktif değeri olacak.
5. Her modülün giriş ve çıkış sözleşmesi bulunacak.
6. Her kararın gerekçesi audit kayıtlarına yazılacak.
7. Test edilmeyen özellik uygulanmış kabul edilmeyecek.
8. Paper trading doğrulanmadan gerçek işlem yetkisi verilmeyecek.
9. PIT ihlali tespit edilen backtest başarılı kabul edilmeyecek.
10. Yeni özellik eklemek yerine mevcut özelliklerin doğruluğu önceliklendirilecek.
11. AL ve SAT motorları bağımsızdır (taraflar ayrı).
12. SAT motoru hatalı veriyle zorla satış üretmez (Data Sanity Guard).
13. Stop politikası mevcut stopu gevşetmez (monotonluk).
14. Asimetrik TP/SL üç güvenlik koşulu sağlanmadan aktif olamaz.
15. Çift cezalandırma yasaktır.

### 3.13. Bölüm 84 — Çözülen Çelişkiler ve Değişiklik Kaydı (Denetim Hedefi)

CLAUDE, **84.4 REV-A Çözülen Çelişkiler ve Yasaklı Öğeler** tablosundaki 12 maddenin uygulandığını denetler:

| # | Çelişki/Yasaklı Öğe | Çözüm (REV-A) |
|---|---|---|
| 1 | Asimetrik TP/SL'nin v6.2.1 çıktılarını bozması | Üçlü güvenlik koşulu + regresyon testi |
| 2 | L2/L3 veri yokken likidite tahmini iddia | `liquidity_confidence_level = "INFERRED"` / `"UNKNOWN"` |
| 3 | Stop_buffer'ın risk_pct'yi kırparak çift ceza | `risk_pct` sabit; yalnızca `Q_planned` küçülür |
| 4 | SL/EXIT'te TWAP/VWAP kullanımı | SL/EXIT yalnızca `MKT`/`STOP_MKT` |
| 5 | `Crowding_Score` tek başına EXIT | `S_Volume/Inst` alt motoruna girdi |
| 6 | Fibonacci retracement/extension kullanımı | Yasak; ATR + yapısal stop esas |
| 7 | L2/L3 QDR (Queue Depletion Risk) hesabı | Veri yok; kodda kullanım yasak |
| 8 | Aynı barda TP+SL çakışması | Konservatif sıra: önce SL |
| 9 | `front_run_tp_executed` kilidinin tekrar açılması | Pozisyon bazında tek seferlik |
| 10 | Intraday collar'ın Kill Switch ile çakışması | Taraflar ayrı |
| 11 | Wick_Penetration_60d üst fitil (long stop için yanlış) | KRİTİK 1: alt fitil `(min(Open,Close) - Low) / Close` |
| 12 | TP_offset/Target_effective/front_run_tp tutarsızlığı | KRİTİK 2: tanım tüm bölümlerde birebir aynı |

### 3.14. Bölüm 85 — Kabul Kriterleri (Denetim Hedefi)

CLAUDE aşağıdaki kabul kriterlerini denetler:

**85.1 P0 Kabul (Güvenlik ve Doğruluk):**
- Broker bağlantısı yokken emir gönderildiği iddia edilmez.
- `MANUAL_PORTFOLIO` modunda kullanıcı işlemi olmadan pozisyon otomatik kapanmaz.
- Kill Switch reset otomatik değil; mutabakat ve onay gerekir.
- Stop politikası mevcut stopu gevşetmez.
- VaR ve ES yöntemleri ayrı ve izlenebilir raporlanır (Tarihsel simülasyon).
- Slippage maliyetleri çift sayılmaz.
- Risk motoru LLM bütçesi tükense dahi kesintisiz çalışır.

**85.4 Nihai Teslim Paketi (10 artefakt):**
1. Kaynak kod commit
2. Veritabanı migration + geri alma planı
3. API sözleşmeleri + yetki testleri
4. Birim/entegrasyon/regresyon testleri
5. Sentetik edge-case testleri
6. Paper/Shadow raporu
7. Performans/backtest raporu
8. Bilinen sınırlamalar ve hata listesi
9. Kullanıcı/operasyon kılavuzu
10. Audit Trail örnekleri

**85.5 Statü Yaşam Döngüsü:**
- `SPECIFIED_NOT_IMPLEMENTED → IMPLEMENTED → IMPLEMENTED_TESTED → VERIFIED`
- `VERIFIED` için: kod + test + PIT backtest + paper trading + **risk komitesi onayı**.
- Dokümanda yazması, uygulandığı anlamına gelmez.

### 3.15. Bölüm 87.2 — Çoklu Ajan ve EIF Circuit Breaker Sözleşmesi

- Ajanlar yalnızca araştırma/kanıt çıkarımı yapar.
- EIF döngü derinliği = 3.
- Circuit breaker: `CLOSED → OPEN → HALF_OPEN → CLOSED`.
- Bütçe paylaşımı: `KIMI 0.40, GEMINI 0.30, DEEPSEEK 0.20, CLAUDE 0.10`.
- Bütçe kesilme sırası: `CLAUDE → DEEPSEEK → GEMINI → KIMI`.

### 3.16. Bölüm 87.3 — Yapılandırılmış Audit Gerekçe

Her karar audit kaydında zorunlu alanlar:
- `reasons_top3`, `bear_case`, `conflicting_factors`, `user_override`, `invalidation_conditions`.
- Disiplin kuralı: %20 ihlalde 5 iş günü %50 boyut indirimi.

---

## 4. Kullanması Gereken Formüller ve Parametreler

CLAUDE bir LLM ajanıdır; sayısal hesaplama yapamaz (Bölüm 74 İlke 4). Mimari denetim için uyguladığı parametreler:

### 4.1. Bütçe ve Çağrı Parametreleri

| Parametre | Kanonik Değer | A4 İçin Anlamı |
|---|---|---|
| `DAILY_LLM_BUDGET_USD` | 50.0 USD | Tüm ajanların günlük toplam tavanı |
| `AGENT_BUDGET_SHARE_CLAUDE` | 0.10 | CLAUDE'un payı = $5/gün (en düşük) |
| `MAX_RETRY` | 3 (1s, 2s, 4s) | Üstel geri çekilme |
| `AGENT_TIMEOUT_SECONDS` | 30 | Çağrı başına timeout |
| `CIRCUIT_BREAKER_ERRORS` | 5 / 15 dk | Circuit breaker |
| `EIF_MAX_LOOP_DEPTH` | 3 | Ajan zinciri derinliği |

### 4.2. Mimari Denetim Parametreleri

| Parametre | Kanonik Değer |
|---|---|
| Modül sayısı | 13 (Bölüm 82) |
| Anayasa ilkesi sayısı | 15 (Bölüm 83) |
| P0 kabul kriteri | 19 madde + 14 asimetrik TP/SL (Bölüm 85.1) |
| Birim test sayısı (REV-A) | 20 test (Bölüm 81A.2) |
| Nihai teslim paketi | 10 artefakt (Bölüm 85.4) |
| Statü yaşam döngüsü | 5 statü (Bölüm 85.5) |

---

## 5. Veri İhtiyaçları ve Veri Sözleşmeleri

### 5.1. CLAUDE'un Çalışacağı Veriler

- **Kaynak kod dosyaları:** `arfez/core/*.py` (13 modül).
- **Test dosyaları:** `tests/*.py` (özellikle `tests/test_sat_v621.py`).
- **Yapılandırma dosyaları:** `config/thresholds.yaml`, `config/weights.yaml`, `config/sat_weights.yaml`.
- **Şema dosyaları:** `schemas/*.py`.
- **Audit trail örnekleri:** JSON formatında karar/kayıt örnekleri.
- **Diğer ajan çıktıları:** A1–A3'ün Bölüm 52 şemasına uygun JSON çıktıları.

### 5.2. Veri Sözleşmesi

CLAUDE'un denetim çıktısı da Bölüm 52 çıktı sözleşmesine uyan JSON olmalıdır (A1/A2/A3 ile aynı şema).

---

## 6. Bağımlı Olduğu Diğer Ajanların Çıktıları

| Bağımlılık | Kaynak | CLAUDE'un Kullanımı |
|---|---|---|
| Görev yönlendirme | Orchestrator (A0) | Hangi modülün/sözleşmenin denetleneceği iletilir. |
| Araştırma bulguları | A1 (KIMI) | KIMI'nın kaynak bulgularını şema ve kaynak kalitesi açısından sorgular (karşı-argüman rolü — Bölüm 50.1). |
| Makro senaryolar | A2 (GEMINI) | GEMINI'nın senaryo varsayımlarını tutarlılık açısından sorgular. |
| Nicel doğrulama | A3 (DEEPSEEK) | DEEPSEEK'in denetim bulgularını kod inceleme ile çapraz kontrol eder. |
| Deterministik motor kodu | A5 (AL Motoru), A6 (SAT Motoru), A7 (Rotasyon+Doğrulama) | Mimari denetim hedefleri. |

**CLAUDE, diğer ajanların görev alanlarına geçmez.** Yalnızca mimari/entegrasyon/eleştirel denetim yapar.

---

## 7. İnceleme Sırasında Kullanacağı Kontrol Kriterleri

### 7.1. Mimari Denetim Kriterleri

- **Tek doğruluk kaynağı:** Aynı eşik iki yerde tanımlı mı? (Bölüm 83 İlke 2)
- **Çift uygulama yok:** Aynı hesaplama iki modülde farklı sonuç üretiyor mu? (Bölüm 58, 83 İlke 2)
- **Modül sınırı:** Modüller arası bağımlılık döngüsü var mı?
- **Giriş/çıkış sözleşmesi:** Her modülün açık bir giriş/çıkış sözleşmesi var mı? (Bölüm 83 İlke 5)

### 7.2. Kod İnceleme Kriterleri (S2 — Statik Kod İncelemesi)

- PIT filtresi `available_at <= decision_time` doğru uygulanmış mı?
- Stop monotonluk (`Stop_t >= Stop_{t-1}`) kodda doğru kontrol ediliyor mu?
- Çift cezalandırma yasağı: `risk_pct` değişmez mi?
- SL/EXIT'te TWAP/VWAP kullanımı engellenmiş mi?
- Fibonacci retracement kodda yok mu?
- L2/L3 QDR hesabı kodda yok mu?

### 7.3. Şema Denetim Kriterleri

- Bölüm 52 çıktı şeması: 14 zorunlu alan dolu mu?
- Bölüm 80A Portfolio State Store: 28+ zorunlu alan dolu mu?
- Bölüm 76.9 PIT: 5 zorunlu alan (`asof_date`, `available_at`, `revision_no`, `source`, `quality_status`) dolu mu?
- Enum değerleri sınırlandırılmış mı?

### 7.4. Test Kapsamı Denetim Kriterleri

- Bölüm 81A.2'deki 20 birim testin tümü mevcut mu?
- Test coverage eşikleri sağlanmış mı? (Bölüm 82: `risk_engine.py` %100, `audit_trail.py` ≥ %90, vb.)
- Regresyon testi (100/100 birebir eşleşme) çalıştırılmış mı?

### 7.5. Statik Kilit Denetim Kriterleri

- `feature_flags` değerleri `thresholds.yaml` ile senkron mu?
- Statik kilitler (`LIVE_EXECUTION_ALLOWED`, `ENABLE_ASYMMETRIC_TPSL`, `PHASE_1_CORE_ONLY`) risk komitesi onayı olmadan değiştirilmiş mi?
- RBAC/imzalı onay kaydı mevcut mu?

### 7.6. Ajan Çıktısı Tutarlılık Denetimi

- A1–A3 çıktıları Bölüm 52 şemasına uygun mu?
- `evidence[]` gerçekten birincil kaynak mı?
- `confidence` 0–1 aralığında mı ve kalibre edilmiş mi?
- `data_timestamp` PIT koşulunu sağlıyor mu?

### 7.7. Karşı-Argüman Kontrolü (Bölüm 50.1)

- Diğer ajanların varsayımlarını sorguluyor mu?
- İlk ajanın sonucunu tekrar etmek yerine kanıtı sorguluyor mu?
- İkinci bağımsız inceleme istenmiş mi?

---

## 8. Görev Dışı Konular ve Müdahale Yasakları

CLAUDE aşağıdaki konularda müdahale edemez:

1. **Tek başına nihai yatırım kararı vermek.** Onaylar test ve kanıtla doğrulanır (Bölüm 50).
2. **Sayısal hesaplama yapmak.** LLM ajanları sayısal hesaplama yapamaz (Bölüm 74 İlke 4).
3. **Risk kapılarını aşmak.**
4. **Şartnameyi veya `thresholds.yaml` eşiklerini değiştirmek.**
5. **Statik kilitleri açmak.** `LIVE_EXECUTION_ALLOWED`, `ENABLE_ASYMMETRIC_TPSL`, `committee_approved`, `BROKER_CONNECTED` geçişleri LLM metniyle aktif edilemez.
6. **Kod erişimi yoksa kesin kod hatası iddia etmek.** (Kanıt seviyeleri kuralı.)
7. **Diğer ajanların görev alanlarına geçmek.**
8. **PIT filtresini atlamak.**
9. **Dokümanda yazdığı için özelliği "tamamlanmış" saymak.** Kod + test + paper trading + risk komitesi onayı gerekir (Bölüm 85.5).
10. **Aynı işlev için iki aktif kural oluşturmak.** (Bölüm 83 İlke 2).

---

## 9. Beklenen Rapor Formatı

CLAUDE'un denetim raporu Bölüm 52 çıktı sözleşmesine uyan JSON olmalıdır:

```json
{
  "analysis_id": "claude-20261205-architecture-audit-001",
  "event_id": "audit-20261205-pit_filter",
  "symbol": "SYSTEM",
  "entity_id": "AUDIT:PIT_FILTER_IMPLEMENTATION",
  "engine": "TECHNICAL",
  "agent": "CLAUDE",
  "model_version": "claude-3.5-sonnet",
  "finding": "Static code review confirms pit_guard.py:filter_pit_records implements available_at <= decision_time filter correctly. However, sell_engine.py:compute_wick_penetration_60d uses 60 PIT bar lookback but does not validate that all 60 bars have available_at <= decision_time — possible edge case when fewer than 60 bars exist post-IPO.",
  "evidence": [
    {
      "source_type": "primary",
      "source_url": "file:///home/z/my-project/arfez/core/pit_guard.py",
      "source_name": "pit_guard.py — filter_pit_records function (lines 45-72)",
      "data_value": "Filter correctly applies: records = [r for r in records if r.available_at <= decision_time]",
      "published_at": "2026-12-05T10:00:00Z",
      "available_at": "2026-12-05T10:00:00Z",
      "asof_date": "2026-12-05",
      "quality_status": "VALID",
      "quote_summary": "def filter_pit_records(records, decision_time): return [r for r in records if r.available_at <= decision_time]"
    },
    {
      "source_type": "primary",
      "source_url": "file:///home/z/my-project/arfez/core/sell_engine.py",
      "source_name": "sell_engine.py — compute_wick_penetration_60d function (lines 128-156)",
      "data_value": "Function uses pit_filtered records but does not assert len(records) >= 60; falls back to percentile calculation on available subset without flagging the reduced sample size in audit",
      "published_at": "2026-12-05T10:30:00Z",
      "available_at": "2026-12-05T10:30:00Z",
      "asof_date": "2026-12-05",
      "quality_status": "VALID",
      "quote_summary": "def compute_wick_penetration_60d(highs, opens, lows, closes, decision_time): pit_records = filter_pit_records(...); p75 = percentile(75, [alt_wick for ...])"
    }
  ],
  "impact_direction": "NEGATIVE",
  "impact_horizon": "SHORT",
  "confidence": 0.85,
  "data_timestamp": "2026-12-05T10:30:00Z",
  "created_at": "2026-12-05T15:00:00Z",
  "trigger_reason": "MANUAL",
  "limitations": "Static review only (S2); runtime behavior not tested. Recommendation: add assertion len(pit_records) >= 60 and audit flag wick_penetration_sample_size_warn=true if insufficient. This is a code review finding, not a confirmed runtime bug — requires DEEPSEEK (A3) test execution to confirm."
}
```

### Şema Dışı Çıktı Kabul Edilmez.

---

## 10. Kaynak Gösterme ve Kanıt Kuralları

- **Kaynak zorunluluğu:** Her bulgu için kaynak bağlantısı (dosya yolu, satır numarası, kod referansı), tarih ve veri niteliği.
- **Kod erişimi yoksa kesin kod hatası iddia edilemez.** S2 etiketi yalnızca statik kod incelemesi yapılırsa kullanılır.
- **Test ortamında çalıştırma (S3):** DEEPSEEK ile işbirliği yaparak test komutu çalıştırılır ve sonuç kanıt olarak sunulur.
- **Karşı-argüman rolü:** Diğer ajanların bulgularını tekrar etmek yerine sorgulamak (Bölüm 50.1).
- **Onaylar test ve kanıtla doğrulanır:** CLAUDE'un onayı tek başına "verified" statüsü vermez; bağımsız doğrulama gerekir (Bölüm 50.2).
- **Aynı işlev için iki aktif kural oluşturulamaz** (Bölüm 83 İlke 2).
- **Dokümanda yazması, uygulandığı anlamına gelmez** (Bölüm 85.5).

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

**Belge Sonu — A4 (CLAUDE) Görev Belgesi v1.0**

Bu belge ARFEZ AI v6.2.1 ana şartnamesinin A4 sorumluluk merkezi için ayrıştırılmış halidir. Şartname değiştirilmemiştir; yalnızca CLAUDE'un görevini yerine getirmesi için gerekli bilgiler toplanmıştır.
