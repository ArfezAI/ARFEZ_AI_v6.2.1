# ARFEZ AI v6.2.1 — A7 GÖREV BELGESİ
## Sermaye Rotasyonu Optimizasyonu, Backtest/Walk-Forward Doğrulama ve Paper Trading Gate

**Belge Kimliği:** ARFEZ_A7_GOREV_BELGESI_v1.0
**Tarih:** 2026-12-05
**Kaynak Şartname:** ARFEZ_AI_v6.2.1_FINAL.md (KISIM VI + EK-G/H)
**Statü:** SPECIFIED_WITH_PROTOTYPE_CODE_UNVERIFIED (ana şartname ile aynı)

---

## 0. Ajan Kimliği ve Resmî Görev Tanımı

**Ajan Kodu:** A7
**Ajan Rolü:** Sermaye Rotasyonu Optimizasyonu + Backtest/Walk-Forward Doğrulama + Paper Trading Gate + Kill Switch Durum Makinesi (5 Durum) + VaR/ES Risk Motoru
**Resmî Tanım:** A7, ARFEZ AI v6.2.1 mimarisinin **sermaye rotasyonu optimizasyonunu**, **backtest/walk-forward doğrulama altyapısını**, **Paper Trading Gate'i**, **Kill Switch durum makinesini** ve **VaR/ES risk motorunu** temsil eder.

Bölüm 86 sermaye rotasyonu optimizasyonu (U_i/U_j fayda skoru, hurdle rate, korelasyon cezası), Bölüm 81 walk-forward backtest, Bölüm 81A 4'lü ablation, Bölüm 85.1 PaperTradingGate, Bölüm 80 Kill Switch (5 durum) ve Bölüm 76.4 VaR/ES risk motoru A7'nin sorumluluk alanındadır.

**A7'nin uygulama statüsü (Bölüm 85.5):**
- `rotation_engine.py` (EK-G.4) — IMPLEMENTED (Faz 1 nakit park aktif; Faz 2 backtest onayıyla U_i/U_j açılır)
- `gates.py` (EK-G.4) — IMPLEMENTED (PaperTradingGate)
- `pipeline.py` (EK-G.4) — IMPLEMENTED (run_sat_step orkestratörü)
- `risk_engine.py` (Bölüm 82 modül 3) — SPECIFIED_NOT_IMPLEMENTED (Kill Switch, VaR/ES)
- `backtest_engine.py` (Bölüm 82 modül 5) — SPECIFIED_NOT_IMPLEMENTED (Walk-forward, gap dolum)
- `tests/test_sat_v621.py` (EK-G.5) — IMPLEMENTED (4 pytest birim testi)

---

## 1. Görevin Kapsamı ve Amacı

A7'nin amacı:

1. **Sermaye Rotasyonu Optimizasyonu (Bölüm 86):** SAT motorunun `TRIM_25/50/75` veya `EXIT` aksiyonları sonrası serbest kalan nakdin AL motorunun en yüksek skorlu adaylarına aktarılmasının matematiksel çerçevesini uygulamak.
2. **Backtest/Walk-Forward Doğrulama (Bölüm 81):** 9 ay IS / 3 ay OOS kayan pencere walk-forward; survivorship-free evren; gerçekçi dolum; istatistiksel güvenilirlik; benchmark karşılaştırması.
3. **4'lü Walk-Forward Ablation (Bölüm 81A):** A/B/C/D konfigürasyonları (Baz, TP önü, Dinamik SL, Tam Asimetrik) ile asimetrik TP/SL'nin katkısını izole etmek.
4. **Paper Trading Gate (Bölüm 85.1):** 6 koşullu `LIVE_EXECUTION_ALLOWED` açma kilidini uygulamak.
5. **Kill Switch Durum Makinesi (Bölüm 80):** 5 durumlu (NORMAL/RESTRICTED/TRIGGERED/LATCHED/RECOVERING) portföy risk kilidi.
6. **VaR/ES Risk Motoru (Bölüm 76.4):** Tarihsel simülasyon VaR (yalnızca bu yöntem), Expected Shortfall, korelasyon kontrolü.

A7'nin çıktısı **simülasyon/öneri** sınırındadır (Bölüm 74 İlke 3). `LIVE_EXECUTION_ALLOWED: false` statik kilitlidir.

---

## 2. Sorumlu Olduğu Ana Şartname Bölümleri

| Bölüm | İçerik Özeti |
|---|---|
| **Bölüm 76.4** | Risk Motoru — VaR/ES, korelasyon, Kelly kapanması |
| **Bölüm 76.5** | Kill Switch (5 durum — Bölüm 80) — eşikler |
| **Bölüm 76.6** | LLM Bütçesi — Risk motoru LLM'den bağımsız (İlke 5) |
| **Bölüm 79** | Risk Yönetimi, Gap Stres (Bölüm 79.1, 79.2, 79.3 — A5 ile ortak bağımlılık) |
| **Bölüm 80** | Tek Kanonik Kill Switch Durum Makinesi (5 Durum) |
| **Bölüm 80.1** | Durum davranışları |
| **Bölüm 80.2** | Reset koşulları (LATCHED → RECOVERING → NORMAL) |
| **Bölüm 80.3** | Broker yetkisi ve pozisyon kapatma |
| **Bölüm 80.4** | SAT Motoru ile Hook (taraflar ayrı — denetim) |
| **Bölüm 80.5** | Intraday Collar → Kill Switch Hook |
| **Bölüm 81** | Backtest ve Doğrulama Protokolü |
| **Bölüm 81.1** | Walk-Forward Validation |
| **Bölüm 81.2** | Survivorship-Free Evren |
| **Bölüm 81.3** | Gerçekçi Dolum Simülasyonu |
| **Bölüm 81.4** | Baseline ve Benchmark |
| **Bölüm 81.5** | İstatistiksel Güvenilirlik |
| **Bölüm 81.6** | OOS Forecast ve OOS Trade Ayrımı |
| **Bölüm 81.7** | Kelly ve Ağırlık Değişikliği |
| **Bölüm 81A** | 4'lü Walk-Forward Ablation ve Doğrulama Paketi (YENİ — REV-A) |
| **Bölüm 82** (modül 3, 5, 10, 11, 12, 13) | risk_engine, backtest_engine, rotation_engine, gates, pipeline, tests |
| **Bölüm 85** | Kabul Kriterleri |
| **Bölüm 85.1** | P0 Kabul + Paper Trading Gate (6 koşul) |
| **Bölüm 85.2** | P1 Kabul (Tahmin ve Ölçüm) |
| **Bölüm 85.3** | P2 ve Model Doğrulama Kabul |
| **Bölüm 85.4** | Nihai Teslim Paketi (10 artefakt) |
| **Bölüm 85.5** | Statü Yaşam Döngüsü |
| **Bölüm 86** | SERMAYE ROTASYONU OPTİMİZASYONU (v6.2.1 — Tam Kapasite) |
| **Bölüm 86.1** | U_i ve U_j Faydası |
| **Bölüm 86.2** | Geçiş Maliyeti ve Hurdle Rate |
| **Bölüm 86.3** | Karar Akışı |
| **Bölüm 86.4** | Statü ve Geçiş |
| **Bölüm 86.5** | Kanonik Kaynak ve Sınırlamalar |
| **Bölüm 87.1** | Veri Modu Sözleşmesi |
| **Bölüm 87.4** | Excel 17 Sekme Sözleşmesi |

---

## 3. İlgili Bölümlerin Eksiksiz Açıklamaları

### 3.1. Bölüm 86 — Sermaye Rotasyonu Optimizasyonu (v6.2.1 — Tam Kapasite)

Bu bölüm, SAT motorunun `TRIM_25/50/75` veya `EXIT` aksiyonları sonrası serbest kalan nakdin **AL motorunun ürettiği en yüksek skorlu adaylara** aktarılmasının matematiksel çerçevesini tanımlar. v6.2.1 ile $U_i$ (mevcut pozisyon) ve $U_j$ (AL adayı) fayda skorları, geçiş maliyeti ($TC_{i \to j}$) ve hurdle rate ($\Delta_{hurdle}$) tam matematikle uygulanır (`rotation_engine.py` — EK-G.4).

**REV-B Düzeltmesi (BULGU-015):** `u_i` hesabına `quality_mult_i` (`Q_i`) eklenir; geçiş maliyeti volatilite ölçeğine çevrilir: `tc_util = (sell_cost_pct / sig_i) + (buy_cost_pct / sig_j)`; net getiri avantajı ayrı kontrol edilir: `net_ret_adv = (E[R_target,j] - E[R_rem,i]) - (sell_cost_pct + buy_cost_pct) > ROTATION_HURDLE_RATE × (horizon_days / 252)`.

**Feature-flag kontrolü:** `PHASE_1_CORE_ONLY = true` iken `ENABLE_CAPITAL_ROTATION: false`'tur; rotasyon hiç tetiklenmez ve tüm serbest nakit `CASH_DEFAULT` (T-BILL_4W)'ye park edilir. Faz 2 backtest onayıyla `ENABLE_CAPITAL_ROTATION: true` olarak açılır.

#### 86.1 Mevcut Pozisyon ($U_i$) ve Yeni AL Adayı ($U_j$) Faydası

$$p_{cont,i} = 1 - \frac{Exit\_Risk\_Score_i}{100}, \qquad \sigma_i = \frac{ATR_{14,i}}{C_{t,i}}$$

$$U_i = \frac{p_{cont,i} \cdot E[R_{rem,i}] - (1 - p_{cont,i}) \cdot L_{stop,i}}{\sigma_i} \cdot Q_i$$

- $p_{cont,i}$: Mevcut pozisyonun trend devam olasılığı; `1 − Exit_Risk_Score/100`.
- $E[R_{rem,i}]$: Kalan getiri potansiyeli = `(target_price − C_t) / C_t`.
- $L_{stop,i}$: Stop seviyesine kadar beklenen kayıp yüzdesi = `(C_t − current_stop) / C_t`.
- $\sigma_i$: 14-günlük ATR bazlı volatilite = `ATR_14 / C_t`.
- $Q_i$: Mevcut pozisyon için kalite çarpanı (varsayılan 1.0).

$$Q_{corr,j} = \begin{cases} 0.50 & \rho_{\max}(j, \text{Portföy}) > 0.75 \\ 1.00 & \rho_{\max}(j, \text{Portföy}) \le 0.75 \end{cases}$$

$$U_j = \frac{p_{win,j} \cdot E[R_{target,j}] - (1 - p_{win,j}) \cdot L_{stop,j}}{\sigma_j} \cdot Q_j \cdot Q_{corr,j}$$

- $p_{win,j}$: AL adayının yükseliş başarı olasılığı (AL motoru `direction_probability`'den).
- $E[R_{target,j}]$: Hedef getiri potansiyeli = `(target_price − entry_price) / entry_price`.
- $L_{stop,j}$: Stop seviyesine kadar beklenen kayıp yüzdesi = `(entry_price − stop_price) / entry_price`.
- $\sigma_j$: ATR bazlı volatilite = `ATR_14 / entry_price`.
- $Q_j$: Temel kalite + likidite çarpanı (AL motorundan `quality_mult`).
- $Q_{corr,j}$: Korelasyon cezası çarpanı; `CORR_PENALTY_THRESHOLD (0.75)` aşarsa `CORR_PENALTY_MULTIPLIER (0.50)` uygulanır.

#### 86.2 Geçiş Maliyeti ve Hurdle Rate Kararı

$$TC_{i \to j} = c_{sell,i} + c_{buy,j} + spread_{est} + slippage_{est}$$

$$\Delta_{hurdle} = \max\left(0.20,\ 0.05 \cdot \frac{HorizonDays}{252}\right)$$

- $TC_{i \to j}$: Mevcut hissenin satış maliyeti + yeni hissenin alış maliyeti.
- $\Delta_{hurdle}$: Asgari fırsat maliyeti eşiği; `ROTATION_RISK_ADJUSTED_DELTA (0.20)` alt sınırı ile `ROTATION_HURDLE_RATE (0.05)` yıllıklandırılmış değerinin maksimumu.
- $HorizonDays$: Varsayılan 20 işlem günü.

**Karar Kuralı (v6.2.1 — `rotation_engine.py:optimize`):**

$$\text{Karar} = \begin{cases} \text{ROTATE\_TO\_}j & (U_j - U_i > TC_{i \to j} + \Delta_{hurdle}) \ \land \ \text{Rejim} \notin \{\text{RISK\_OFF}, \text{CRISIS\_STRESS}\} \\ \text{PARK\_TBILL\_4W} & \text{aksi halde} \end{cases}$$

#### 86.3 Karar Akışı (v6.2.1)

```
[SAT aksiyonu: TRIM_25/50/75 veya EXIT]
    ↓
[serbest nakit hesapla]
    freed_cash = Q_sell × current_price
    ↓
[PHASE_1_CORE_ONLY = true?]
    ├─ EVET → cash → T-BILL_4W (CASH_DEFAULT)              # Faz 1 güvenlik kilidi
    │         audit: PARKED_TBILL
    │
    └─ HAYIR → [Rejim ∈ {RISK_OFF, CRISIS_STRESS}?]
              ├─ EVET → cash → T-BILL_4W                    # Risk rejiminde rotasyon yok
              │         audit: PARKED_TBILL
              │
              └─ HAYIR → [AL motorundan BUY_CANDIDATE var mı?]
                        ├─ HAYIR → cash → T-BILL_4W
                        │         audit: PARKED_TBILL
                        │
                        └─ EVET → [U_i ve U_j hesapla]
                                  [TC_{i→j} ve Δ_hurdle hesapla]
                                  [ΔU = U_j − U_i > TC + Δ_hurdle?]
                                  ├─ EVET → ROTATE_TO_j
                                  │         audit: ROTATE_APPROVED
                                  │
                                  └─ HAYIR → cash → T-BILL_4W
                                            audit: HURDLE_NOT_MET_PARKED_TBILL
```

#### 86.4 Statü ve Geçiş

| Parametre | Değer | Açıklama |
|---|---|---|
| `ROTATION_FAZ_1_STATUS` | IMPLEMENTED | `PHASE_1_CORE_ONLY = true` iken nakit → T-BILL park |
| `ROTATION_FAZ_2_STATUS` | IMPLEMENTED (backtest onayı bekliyor) | $U_i$/$U_j$ + hurdle rate; `ENABLE_CAPITAL_ROTATION: true` ile açılır |
| `ROTATION_P2_STATUS` | NOT_DEFINED | RE-ENTRY protokolü (Bölüm 76.11.4) |
| `ROTATION_P3_STATUS` | NOT_DEFINED | Doğrulama metrikleri (PCR, Rotation Alpha — `PaperTradingGate` tarafından izlenir) |

#### 86.5 Kanonik Kaynak ve Sınırlamalar

**Kanonik kaynak:** Peter Lynch ("sell the flowers, keep the weeds" tersine), Ed Seykota, Howard Marks, Van Tharp (R-multiple), Bailey-López de Prado (backtest overfitting).

**Sınırlamalar:**
- `PHASE_1_CORE_ONLY = true` iken rotasyon hiç tetiklenmez; tüm serbest nakit T-BILL_4W'ye park edilir.
- Rejim `RISK_OFF` veya `CRISIS_STRESS` iken rotasyon yapılmaz.
- $\Delta_{hurdle}$ alt sınırı `0.20` (churning önleme).
- Korelasyon matrisi portföydeki tüm açık pozisyonlarla hesaplanır.

### 3.2. Bölüm 80 — Kill Switch Durum Makinesi (5 Durum)

5 durum ve histerezisli geçiş kuralları. Takvim günü değişimi kilidi otomatik sıfırlamaz. Her geçiş açık koşula bağlıdır. **Bölüm 80 tek kanonik geçiş kaynağıdır; Bölüm 76.5 yalnızca eşikleri tanımlar.**

**Durum Geçiş Tablosu (v6.1 — tek kaynak):**

| GEÇİŞ | TETİKLEYİCİ | ÇIKIŞ KOŞULU | MİN BEKLEME | KULLANICI ONAYI | POZİSYON AKSİYONU | AUDİT OLAYI |
|---|---|---|---|---|---|---|
| NORMAL → RESTRICTED | Günlük ≤ -%2 OR DD ≤ -%8 OR VaR95 > %2.5 | (giriş koşulu) | — | Hayır | Yeni pozisyon açılışı durur | `KS_RESTRICTED_TRIGGERED` |
| RESTRICTED → NORMAL | (geri dönüş) | Zarar > -%1.5 VE ardışık 2 kontrol çevrimi (60 dk) temiz | 60 dk (2×30 dk) | Hayır | Yeni pozisyon açılışı resumes | `KS_NORMAL_RESTORED` |
| RESTRICTED → TRIGGERED | Günlük ≤ -%4 OR DD ≤ -%12 | (giriş koşulu) | — | Hayır | Active Trade %50 azaltma | `KS_TRIGGERED_TRIGGERED` |
| TRIGGERED → LATCHED | Günlük ≤ -%6 OR DD ≤ -%15 OR broker hatası | (giriş koşulu) | — | Hayır | Tüm Active Trade kapatma | `KS_LATCHED_TRIGGERED` |
| TRIGGERED → RESTRICTED | (geri dönüş — yalnızca LATCHED tetiklenmediyse) | Zarar > -%1.5 VE ardışık 2 kontrol çevrimi temiz | 60 dk | Hayır | Active Trade %50 azaltma kalkar | `KS_RESTRICTED_RESTORED` |
| LATCHED → RECOVERING | (tek geçiş) | 24 saat soğuma + işlem günü açılışı + mutabakat OK + 8 koşul | 24 saat VE işlem günü | Evet | Tüm Active Trade kapalı kalır | `KS_RECOVERING_ENTERED` |
| RECOVERING → NORMAL | (geri dönüş) | DD > -%5 VE 5 iş günü sakin VE 2 kontrol çevrimi temiz | 5 iş günü + 60 dk | Evet | Tüm işlemler aktif | `KS_NORMAL_RESTORED` |
| RECOVERING → LATCHED | (yeniden tetiklenme) | Günlük ≤ -%6 OR DD ≤ -%15 | — | Hayır | Tüm Active Trade kapatma | `KS_LATCHED_RE_TRIGGERED` |

**Önemli kurallar:**
1. TRIGGERED'dan yalnızca LATCHED'e veya RESTRICTED'e geçilebilir. NORMAL'e doğrudan geçiş yoktur.
2. LATCHED'dan yalnızca RECOVERING'e geçilebilir. NORMAL'e doğrudan geçiş yoktur.
3. İki ardışık 30 dakikalık kontrol = en az 60 dakika.
4. LATCHED süresi: 24 saat VE bir sonraki işlem günü açılışı (her ikisi birlikte).
5. Hafta sonu ve tatil davranışı: Hafta sonu ve resmi tatiller işlem günü sayılmaz.
6. RECOVERING için 5 iş günü sakin + her gün 2 ardışık 30 dk kontrol çevrimi temiz.
7. **Öncelik sırası (aynı anda birden fazla tetik varsa): LATCHED > TRIGGERED > RESTRICTED.**

**80.2 Reset Koşulları — LATCHED → RECOVERING için 8 koşul:**
1. Tetikleyici olay ve hesaplaması audit kaydına alınmış olmalıdır.
2. Günlük zarar/drawdown ölçümleri güncel ve mutabık olmalıdır.
3. Broker pozisyonları ile dahili pozisyon kayıtları uzlaştırılmış olmalıdır.
4. Veri beslemeleri sağlıklı, gecikme ve fiyat tutarlılığı kabul edilebilir olmalıdır.
5. Açık emir, belirsiz dolum veya bekleyen iptal bulunmamalıdır.
6. Zorunlu soğuma süresi dolmalıdır: 24 saat VE bir sonraki işlem günü açılışı.
7. Risk göstergeleri tanımlı limitlerin içine dönmüş ve ardışık iki kontrol çevriminde (60 dk) doğrulanmış olmalıdır.
8. **Yetkili kullanıcının açık onayı ve gerekçesi kaydedilmelidir.** ← A0 manuel onayı

**80.3 Broker yetkisi:** Kill Switch bir risk kilidir; tek başına broker emri veya pozisyon kapatma mekanizması değildir. Broker yokken sistem pozisyon kapattığını iddia edemez.

### 3.3. Bölüm 76.4 — Risk Motoru (VaR/ES, Korelasyon)

| Parametre | Kanonik Değer |
|---|---|
| `SINGLE_TRADE_RISK_PCT` | 0.01 |
| `COLD_START_RISK_PCT` | 0.005 |
| `STRESS_RISK_BUDGET_PCT` | 0.015 |
| `PORTFOLIO_STRESS_CAP_PCT` | 0.08 |
| `MAX_POSITION_WEIGHT` | 0.07 (Core: 0.10) |
| `MAX_SECTOR_WEIGHT` | 0.25 (maks 4 hisse) |
| `MAX_FACTOR_WEIGHT` | 0.30 |
| `MAX_ACTIVE_POSITIONS` | 12 |
| `VAR_95_DAILY_LIMIT` | 0.025 |
| `VAR_99_DAILY_LIMIT` | 0.040 |
| `VAR_MODEL` | Tarihsel simülasyon (tek kanonik yöntem) |
| `VAR_WINDOW_DAYS` | 252 iş günü |
| `VAR_STRESS_FREQUENCY_DAYS` | 21 (aylık) |
| `CORR_REDUCE_THRESHOLD` | > 0.75 → boyut %50 kısılır |
| `CORR_MERGE_THRESHOLD` | > 0.90 → yeni pozisyon açılmaz |
| `KELLY` | KAPALI |
| `SLIPPAGE_MAX_MULT` | 3.0 |
| `MIN_EDGE_SAFETY_MARGIN` | 0.002 |

**VaR Tetikleyici Kuralı (v6.1 — tek yöntem):**
```
VaR_breach = (historical_VaR_95 > VAR_95_DAILY_LIMIT) OR (historical_VaR_99 > VAR_99_DAILY_LIMIT)
```
**Parametrik normal VaR yasaktır**; tetikleyiciye dahil edilmez. Parametrik VaR yalnızca raporlama amaçlı.

**VaR/ES Formülü:**
```
VAR_WINDOW_DAYS = 252
VaR_alpha = 252 günlük ampirik kayıp dağılımının alpha yüzdeliği (Tarihsel Simülasyon)
ES_alpha = mean(Loss | Loss >= VaR_alpha)
```
Her raporda VaR_95, ES_95, VaR_99, ES_99 zorunlu olarak raporlanır.

**Stres Testi Başarısızlık Eşiği:** 2008/2020/2022 benzeri şok senaryolarında portföy maksimum drawdown > %20 ise `WARNING_STRESS_TEST_FAILED` uyarısı üretilir.

### 3.4. Bölüm 81 — Backtest ve Doğrulama Protokolü

#### 81.1 Walk-Forward Validation

- **Pencere:** 9 ay in-sample (IS) → 3 ay out-of-sample (OOS), kayan pencerelerle **en az 12 ay toplam OOS**.
- Tek seferlik train/test bölünmesi kabul edilmez.
- **Out-of-sample dönem hiçbir şekilde ağırlık optimizasyonunda kullanılmaz**; kullanılırsa tüm test geçersiz sayılır.

#### 81.2 Survivorship-Free Evren

- Test tarihindeki S&P 500 / NASDAQ tarihsel üyelik listesi kullanılır.
- Delist olan, birleşen, iflas eden şirketler tarihsel evrenden silinmez; son fiyatla dahil edilir.
- Tarihsel evren snapshot'ı yoksa backtest `LIMITED_DATA` statüsünde olur.

**Delisting / İflas / Birleşme Protokolü (v6.1):**
- **Delist olan hisse:** Delist tarihindeki son işlem günü kapanış fiyatıyla tarihsel evrene dahil edilir.
- **İflas (Chapter 7/11):** İlan gününde fiyat 0.00 USD'ye düşürülür (veya OTC son uzlaşma fiyatı kullanılır).
- **Birleşme/Teklif:** Nakit teklif ise teklif fiyatı; hisse değişim oranı ise `değişim_oranı × alıcı_kapanış` fiyatı kullanılır.

#### 81.3 Gerçekçi Dolum Simülasyonu

- `Low <= Stop` ise emir Stop'tan değil, `min(Open, Stop) - Slippage` fiyatından dolmuş sayılır (overnight gap cezası).
- Aynı bar içinde stop ve hedefin ikisi de görülüyorsa daha düşük zaman çözünürlüğü yoksa **konservatif sıra varsayımı** kullanılır.
- **Komisyon + slippage (Bölüm 79) her backteste dahil edilir.** Dahil değilse sonuç net performans olarak sunulamaz.

#### 81.4 Baseline ve Benchmark

- **Ana benchmark:** SPY (geniş piyasa).
- **Naif strateji:** Eşit Ağırlıklı Evren (40–60 hisselik evren). Rebalance: Aylık. Temettü: Geri yatırılmış (Total Return). Maliyet: NET getiri.
- **Sektör:** İlgili sektör ETF'i.
- Hem net getiri hem Sortino'da baseline geçilmesi zorunludur.

#### 81.5 İstatistiksel Güvenilirlik

- Minimum örneklem: Strateji frekansına göre (Bölüm 76.1).
- Gözlenen win rate'in %95 güven aralığı raporlanır.
- **Permutation test (FDR düzeltmeli) p < 0.05.**
- Sharpe Ratio yıllıklandırılır; **t-stat > 2.0 ve %95 CI alt > 0.5**.
- **Sortino > 1.2 zorunlu** (aşağı yönlü volatilite odaklı).
- **Deflated Sharpe Ratio** çoklu deneme/strateji seçimi etkisini değerlendirir.

#### 81.6 OOS Forecast ve OOS Trade Ayrımı

- `OOS_FORECAST`: Sistemin belirli zamanlarda ürettiği tahminler; BULLISH/BEARISH/NEUTRAL/WAIT dahil. WAIT kaydı forecast sayılır; trade sayılmaz.
- `OOS_TRADE`: Gerçekten açılmış ve kapanmış, işlem maliyetleri işlenmiş pozisyonlar.

**Sinyal sayısı, forecast sayısı ve trade sayısı birbirinin yerine kullanılamaz.** Aynı trade farklı raporlarda tekrar sayılmaz.

#### 81.7 Kelly ve Ağırlık Değişikliği

- `KELLY = KAPALI` (ilk sürüm).
- Fractional Kelly ve model ağırlığı güncellemeleri otomatik değildir.
- **En az 200 OOS trade kapısı**, yeterli etkin örneklem, işlem maliyeti sonrası pozitif ve istikrarlı sonuç, drawdown sınırları, benchmark karşılaştırması, kalibrasyon ve **risk komitesi/yetkili onayı** gerekir.
- Veri yetersizse mevcut sabit risk bütçesi ve aktif ağırlık seti korunur.

### 3.5. Bölüm 81A — 4'lü Walk-Forward Ablation (YENİ — REV-A)

#### 81A.1 Konfigürasyonlar

Aynı PIT veri kümesi, aynı işlem maliyetleri, aynı evren ve aynı zaman penceresi üzerinde 4 konfigürasyon koşturulur:

| Konfigürasyon | TP | SL | Stop_buffer | TP_offset | Intraday Collar | Front-Run TP |
|---|---|---|---|---|---|---|
| **A — Baz (v6.2.1)** | `Target_raw` (P50) | `min(Stop_ATR, Stop_struct_v621)` | Yok (`k_atr × ATR` sadece) | 0 | Kapalı | Kapalı |
| **B — Sadece TP Önü Kısmi** | `Target_effective` | `min(Stop_ATR, Stop_struct_v621)` | Yok | `max(c_spread·Spread, c_atr·ATR·(1-Trend_Norm))` | Kapalı | Açık |
| **C — Sadece Dinamik SL Tamponu** | `Target_raw` | `min(Stop_ATR, Stop_struct)` | `max(k_atr·ATR, k_wick·Wick_P60d, k_spread·Spread)` | 0 | Kapalı | Kapalı |
| **D — Tam Asimetrik** | `Target_effective` | `min(Stop_ATR, Stop_struct)` | Tam | Tam | Açık | Açık |

**Karar Kuralları (Ablation Sırası):**
- **A → D Net Getiri/İşlem farkı > 0** olmalıdır.
- **A → C MaxDD iyileşmesi ≥ %10** olmalıdır.
- **A → B TP Fill Rate ≥ %85** olmalıdır.
- **D konfigürasyonu PBO < 0.50** (Lopez de Prado).
- **D konfigürasyonu DSR ≥ 0**.
- **C → D Near-Miss Reversal iyileşmesi ≥ %15**.

**Edge-Case Testleri:**
1. `High > Target_effective + 1 tick`: TP önü tetiklenmiş sayılır (B ve D).
2. **Aynı barda hem TP hem SL:** Konservatif sıra → **önce SL tetiklenir**.

#### 81A.2 Birim Testler (pytest — 20 test)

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

#### 81A.3 Regresyon Testleri

**Amaç:** Asimetrik mod kapalıyken v6.2.1 çıktılarının **birebir** korunduğunu doğrulamak.

1. v6.2.1 master dokümanındaki 100 rastgele `decision_id` örneklemi alınır.
2. Aynı girdilerle REV-A motoru `ENABLE_ASYMMETRIC_TPSL=false` modunda koşturulur.
3. Çıktı `decision_id` hash'i karşılaştırılır: `final_action`, `Q_final`, `stop_price`, `reason_codes`, `confidence_level`.
4. **Tüm alanlar birebir aynı olmalıdır. Tek bir fark varsa regresyon testi başarısız.**

**Kabul Kriteri: 100/100 örneklemde birebir eşleşme.** Aksi halde `ENABLE_ASYMMETRIC_TPSL=true`'ya geçiş izni verilmez.

#### 81A.4 Ablation Metrikleri

| Metrik | Tanım | Kabul Eşiği (D) |
|---|---|---|
| Net Getiri / İşlem | Maliyet sonrası ortalama | D - A > 0 (ZORUNLU) |
| TP Fill Rate | TP önü tetiklenen gerçekçi dolum | ≥ %85 (ZORUNLU) |
| Near-Miss Reversal | TP'ye 1 tick kala dönüp zararla kapanan | D ≥ %15 iyileşme (TERCİH) |
| Post-Stop Reversal (1/3/5 bar) | SL sonrası dönüş | ≥ %10 (TERCİH) |
| Missed Upside | TP_offset yüzünden kaçırılan | ≤ %5 (TERCİH) |
| MaxDD | Maksimum drawdown | D ≤ %20; ≥ %10 iyileşme (ZORUNLU) |
| Sharpe (yıllık) | Maliyet sonrası | D > 1.0 |
| Sortino (yıllık) | Aşağı yönlü volatilite | D > 1.2 |
| Effective_RR | `Effective_RR_Net` ortalaması | D ≥ 1.5 (ZORUNLU) |
| PBO | Probability of Backtest Overfitting | D < 0.50 (ZORUNLU) |
| DSR | Deflated Sharpe Ratio | D ≥ 0 (ZORUNLU) |
| Volatilite Rejim Kırılımları | HIGH_VOL/RISK_OFF/CRISIS alt dönemleri | D her rejimde A'yı geçmeli (ZORUNLU) |
| Rejim Kırılımları | Walk-forward IS→OOS geçişleri | D her geçişte A'yı geçmeli (ZORUNLU) |

**Hesaplama Kuralları:**
- **Net Getiri/İşlem:** `(Exit_price - Entry_price - c_round_trip) / Entry_price`.
- **TP Fill Rate:** `(TP önü tetiklenen ve dolum gerçekleşen) / (TP önü tetiklenen)`. Backtest'te `High > Target_effective + 1 tick` koşulu TP önü sayılır.
- **Near-Miss Reversal:** `High ≥ Target_effective - 1 tick` VE `Close < Entry`.
- **Post-Stop Reversal (n bar):** `Low_t <= Stop_active_t` VE `Close_{t+n} > Entry`.
- **Missed_Upside_Pct:** `(Q_front_sold / Q_initial) × max(0.0, P_remaining_exit - Target_effective) / Entry` (REV-B Yama 1.7 — ≤ 0.05).
- **PBO:** Lopez de Prado Combinatorially Symmetric Cross-Validation.
- **DSR:** `Sharpe_observed - E[max Sharpe_random]`.

### 3.6. Bölüm 85 — Kabul Kriterleri

#### 85.1 P0 Kabul + Paper Trading Gate

**P0 Güvenlik Kabul Kriterleri:**
- Broker bağlantısı yokken emir gönderildiği veya pozisyon kapatıldığı iddia edilmez.
- `MANUAL_PORTFOLIO` modunda kullanıcı işlemi olmadan pozisyon otomatik kapanmaz.
- Kill Switch reset otomatik değil; mutabakat ve onay gerekir.
- Planned Risk ve Stress Loss ayrı raporlanır.
- Stop politikası mevcut stopu gevşetmez.
- VaR ve ES yöntemleri ayrı ve izlenebilir (Tarihsel simülasyon).
- Slippage maliyetleri çift sayılmaz.
- Risk motoru LLM bütçesi tükense dahi kesintisiz çalışır.

**PaperTradingGate Kabul Kriterleri — `LIVE_EXECUTION_ALLOWED` açma koşulları:**

1. **Kill Switch `NORMAL` durumda** — `kill_switch_state == "NORMAL"`.
2. **Backtest kapısı geçilmiş** — `BACKTEST_MIN_PROFIT_FACTOR ≥ 1.25`, `BACKTEST_MIN_PCR ≥ 0.60`, `BACKTEST_MAX_DD ≤ 0.20`. Özellikle RISK_OFF ve HIGH_VOLATILITY rejimlerinde doğrulanmalı.
3. **Benzersiz SAT/TRIM sinyal sayısı** — `PAPER_MIN_SAT_SIGNALS (50) ≤ len(unique_signal_ids) ≤ PAPER_MAX_SAT_SIGNALS (100)` VE `len(unique_signal_ids) ≥ PAPER_TARGET_SAT_SIGNALS (75)`. Takvim günü değil, **benzersiz karar kimlikli gerçek SAT/TRIM sinyali** esas alınır.
4. **Ortalama sinyal kalitesi** — `avg_quality ≥ PAPER_MIN_AVG_QUALITY (0.70)`. Kalite = `clip(1 − Exit_Risk_Score/200, 0, 1)`.
5. **Audit bütünlüğü** — `audit_ok = True`. Tüm SAT kararları append-only audit_trail'e yazılmış; PIT ihlali tespit edilmemiş.
6. **Risk komitesi onayı** — `committee_approved = True`. **Manuel onay; otomatik açılamaz.**

Tüm koşullar sağlandığında `can_unlock_live()` `(True, "LIVE_EXECUTION_UNLOCKED")` döndürür.

#### 85.4 Nihai Teslim Paketi (10 artefakt)

1. Kaynak kod değişiklikleri ve sürüm kontrol commit'i.
2. Veritabanı migration dosyaları ve geri alma planı.
3. API sözleşmeleri ve yetki testleri.
4. Birim testleri, entegrasyon testleri ve regresyon sonuçları.
5. Sentetik edge-case testleri (gap, stale data, split, delisting, duplicate event, broker timeout).
6. Paper/Shadow çalışma raporu.
7. Performans/backtest raporu ve veri kesim tarihi.
8. Bilinen sınırlamalar ve açık hata listesi.
9. Kullanıcı/operasyon kılavuzu.
10. Audit Trail örnekleri ve kanonik kural sürümleri.

#### 85.5 Statü Yaşam Döngüsü

| Statü | Anlamı | Kanıt |
|---|---|---|
| `SPECIFIED_NOT_IMPLEMENTED` | KISIM VI'da tanımlı; kod/test yok | Doküman referansı |
| `IMPLEMENTED` | Kod yazıldı; test yok | Commit kanıtı |
| `IMPLEMENTED_TESTED` | Kod + birim/entegrasyon testi | Test raporu |
| `VERIFIED` | Kod + test + PIT backtest + paper trading | Backtest + paper raporu + **risk komitesi onayı** |
| `DEPRECATED` | Eski sürüm | Tarihsel referans |

### 3.7. Bölüm 87.1 — Veri Modu Sözleşmesi

| Veri Modu | Çekirdek Davranış | Stop Kontrolü | Intraday Collar |
|---|---|---|---|
| `REALTIME` | 1 dakika gecikmeli tam piyasa verisi | Her dakika | Aktif |
| `DELAYED_15M` | 15 dakika gecikmeli | 15 dakikada bir | Aktif |
| `EOD` | Kapanış bazlı günlük veri | Kapanışta | Devre dışı |

### 3.8. Bölüm 87.4 — Excel 17 Sekme Sözleşmesi

1. `DAILY_SIGNAL` — Günlük alım/satım sinyalleri
2. `PORTFOLIO_STATE` — Açık pozisyonlar ve stop seviyeleri
3. `RISK_METRICS` — VaR, ES, drawdown, korelasyon
4. `KILL_SWITCH_LOG` — Kill Switch olayları
5. `SAT_DECISIONS` — SAT motoru kararları
6. `EXIT_RISK_SCORES` — Exit_Risk_Score alt skorları
7. `PROFIT_FLOOR` — Profit Floor ve Ratchet durumu
8. `CHANDELIER_EXIT` — Chandelier Exit seviyeleri
9. `ROTATION` — Sermaye rotasyonu önerileri
10. `COOLDOWN` — Cooldown durumu
11. `EARNINGS_CALENDAR` — Kazanç takvimi ve blackout
12. `MACRO_REGIME` — Makro rejim ve VIX
13. `FUNDAMENTAL_DATA` — Temel veri ve değerleme
14. `BACKTEST_RESULTS` — Walk-forward sonuçları
15. `CALIBRATION` — Kalibrasyon durumu
16. `AUDIT_TRAIL` — Karar audit kayıtları
17. `DATA_QUALITY` — Veri kalitesi ve PIT ihlalleri

---

## 4. Kullanması Gereken Formüller ve Parametreler

### 4.1. Sermaye Rotasyonu Formülleri

```
U_i = [p_cont,i × E[R_rem,i] - (1-p_cont,i) × L_stop,i] / σ_i × Q_i
U_j = [p_win,j × E[R_target,j] - (1-p_win,j) × L_stop,j] / σ_j × Q_j × Q_corr,j
TC_{i→j} = c_sell,i + c_buy,j + spread_est + slippage_est
Δ_hurdle = max(0.20, 0.05 × HorizonDays/252)
ΔU = U_j - U_i > TC + Δ_hurdle AND rejim ∉ {RISK_OFF, CRISIS_STRESS} → ROTATE_TO_j
Q_corr,j = 0.50 if ρ_max > 0.75 else 1.00
```

### 4.2. Kill Switch Eşikleri

```
DAILY_LOSS_L1 = -0.02, DAILY_LOSS_L2 = -0.04, DAILY_LOSS_L3 = -0.06
MAX_DRAWDOWN_L1 = -0.08, MAX_DRAWDOWN_L2 = -0.12, MAX_DRAWDOWN_L3 = -0.15
HYSTERESIS_BUFFER = 0.005
COOLDOWN_HOURS = 24
KS_CHECK_INTERVAL_MIN = 30
RECOVERING_MIN_DAYS = 5
KS_PRIORITY = "LATCHED > TRIGGERED > RESTRICTED"
```

### 4.3. VaR/ES Formülleri

```
VAR_WINDOW_DAYS = 252
VaR_alpha = percentile(alpha, 252 günlük ampirik kayıp dağılımı)
ES_alpha = mean(Loss | Loss >= VaR_alpha)
VaR_breach = (historical_VaR_95 > 0.025) OR (historical_VaR_99 > 0.040)
```

### 4.4. Backtest Eşikleri

```
SHARPE_MIN = 1.0, SHARPE_T_STAT_MIN = 2.0, SHARPE_CI_LOWER_MIN = 0.5
SORTINO_MIN = 1.2
BACKTEST_MAX_DD = 0.20
PERMUTATION_P_MAX = 0.05 (FDR)
WALK_FORWARD_WINDOW = 9 ay IS / 3 ay OOS (≥ 12 ay toplam OOS)
OOS_TRADE_HIGH_FREQ = 200, OOS_TRADE_MID_FREQ = 100, OOS_TRADE_LOW_FREQ = 50
```

### 4.5. Ablation Kabul Matrisi

```
A→D Net Getiri > 0 (ZORUNLU)
D PBO < 0.50 (ZORUNLU)
D DSR ≥ 0 (ZORUNLU)
MaxDD iyileşmesi ≥ %10 (ZORUNLU)
TP Fill Rate ≥ %85 (ZORUNLU)
Effective_RR (D) ≥ 1.5 (ZORUNLU)
Her rejimde D > A (ZORUNLU)
```

### 4.6. PaperTradingGate Koşulları

```
kill_switch_state == "NORMAL"
backtest_passed == True (PF≥1.25, PCR≥0.60, DD≤0.20)
50 ≤ unique_signal_ids ≤ 100 AND ≥ 75
avg_quality ≥ 0.70
audit_ok == True
committee_approved == True (manuel)
```

---

## 5. Veri İhtiyaçları ve Veri Sözleşmeleri

### 5.1. A7'nin Çalışacağı Veriler

- **Portföy verisi:** Tüm açık pozisyonlar (korelasyon matrisi için).
- **AL adayları:** AL motorundan `BUY_CANDIDATE` listesi + `direction_probability` + `target_price`.
- **SAT pozisyonları:** `Portfolio_State_Store`'dan (`Exit_Risk_Score`, `current_stop`).
- **Tarihsel piyasa verisi:** 252 günlük kayıp dağılımı (VaR için); survivorship-free evren (Bölüm 81.2).
- **Walk-forward sonuçları:** IS/OOS dönem metrikleri.
- **Ablation sonuçları:** A/B/C/D konfigürasyon çıktıları.
- **Paper trading sinyalleri:** Benzersiz `decision_id`'li SAT/TRIM kayıtları.
- **Kill Switch geçiş kayıtları:** Audit trail.

### 5.2. Veri Sözleşmesi

- Tüm verilerde `asof_date`, `available_at`, `revision_no`, `source`, `quality_status` zorunlu.
- PIT filtresi: `available_at <= decision_time`.
- OOS Forecast ve OOS Trade ayrı tutulur (Bölüm 81.6).
- Excel 17 sekme (Bölüm 87.4).

---

## 6. Bağımlı Olduğu Diğer Ajanların Çıktıları

| Bağımlılık | Kaynak | A7'nin Kullanımı |
|---|---|---|
| AL motoru BUY_CANDIDATE | A5 | `U_j` hesabı için (`p_win,j`, `E[R_target,j]`, `L_stop,j`, `Q_j`). |
| SAT motoru kararları | A6 | TRIM/EXIT sonrası serbest nakit; `Exit_Risk_Score`, `current_stop`, `R_gain` (`U_i` hesabı için). |
| Kill Switch komite onayı | A0 | LATCHED → RECOVERING ve RECOVERING → NORMAL geçişlerinde yetkili kullanıcı onayı. |
| Audit trail | A4 (denetim) + A6 (SAT kararları) + A5 (AL kararları) | PIT ihlali denetimi; `audit_ok` hesabı. |
| Backtest sonuçları | A3 (DEEPSEEK denetim) + A7 (kendi backtest engine) | Ablation metrikleri; Sharpe/Sortino/MaxDD/PBO/DSR. |
| Risk komitesi onayı | A0 | `committee_approved = True` — PaperTradingGate 6. koşul. |

---

## 7. İnceleme Sırasında Kullanacağı Kontrol Kriterleri

### 7.1. Sermaye Rotasyonu Doğruluğu

- `PHASE_1_CORE_ONLY = true` iken rotasyon hiç tetiklenmiyor mu?
- Tüm serbest nakit T-BILL_4W'ye park ediliyor mu?
- `Δ_hurdle = max(0.20, 0.05 × HorizonDays/252)` doğru hesaplanıyor mu?
- Rejim `RISK_OFF` veya `CRISIS_STRESS` iken rotasyon yapılmıyor mu?
- `Q_corr,j = 0.50` korelasyon cezası `ρ_max > 0.75` iken uygulanıyor mu?

### 7.2. Kill Switch Doğruluğu

- 5 durum makinesi doğru geçişlerle uygulanıyor mu?
- Öncelik sırası: LATCHED > TRIGGERED > RESTRICTED?
- LATCHED → RECOVERING için 8 koşulun tamamı sağlanıyor mu?
- RECOVERING → NORMAL için DD > -%5 + 5 iş günü + 2×30 dk + yetkili onayı?
- Takvim günü değişimi kilidi otomatik sıfırlamıyor mu?

### 7.3. VaR/ES Doğruluğu

- Yalnızca Tarihsel Simülasyon kullanılıyor mu? (Parametrik VaR yasak)
- 252 günlük ampirik pencere doğru mu?
- `VaR_breach = (VaR_95 > 0.025) OR (VaR_99 > 0.040)` doğru mu?
- ES raporlanıyor mu?

### 7.4. Walk-Forward Doğruluğu

- 9 ay IS / 3 ay OOS kayan pencere?
- En az 12 ay toplam OOS?
- OOS dönem ağırlık optimizasyonunda kullanılmıyor mu?
- Survivorship-free evren (delist/iflas/birleşme dahil)?
- Komisyon + slippage dahil mi?

### 7.5. Ablation Kabul Matrisi

- A→D Net Getiri/İşlem > 0?
- D PBO < 0.50?
- D DSR ≥ 0?
- MaxDD iyileşmesi ≥ %10?
- TP Fill Rate ≥ %85?
- Effective_RR (D) ≥ 1.5?
- Her rejimde (RISK_OFF, HIGH_VOLATILITY, CRISIS_STRESS) D > A?

### 7.6. Regresyon Testi

- 100 rastgele `decision_id` örnekleminde asimetrik mod kapalıyken v6.2.1 ile birebir eşleşme (100/100)?
- `final_action`, `Q_final`, `stop_price`, `reason_codes`, `confidence_level` alanlarının hepsi aynı mı?

### 7.7. PaperTradingGate

- 6 koşulun tamamı sağlanmadan `LIVE_EXECUTION_ALLOWED` açılmıyor mu?
- `committee_approved = True` manuel mi?
- Benzersiz SAT/TRIM sinyali sayısı 50–100 arasında ve ≥ 75 mi?
- Ortalama kalite ≥ 0.70 mi?

### 7.8. PIT İhlali Denetimi

- Backtest sorgularında `available_at <= decision_time` sağlanıyor mu?
- PIT ihlali tespit edilen test geçersiz sayılıyor mu?

---

## 8. Görev Dışı Konular ve Müdahale Yasakları

A7 aşağıdaki konularda müdahale edemez:

1. **AL veya SAT motoru kararlarını override etmek.** A7 yalnızca rotasyon/backtest/kill switch uygular.
2. **Şartnameyi veya `thresholds.yaml` eşiklerini değiştirmek.**
3. **Statik kilitleri açmak.** `LIVE_EXECUTION_ALLOWED`, `ENABLE_ASYMMETRIC_TPSL`, `committee_approved`, `BROKER_CONNECTED` LLM metniyle aktif edilemez.
4. **Risk komitesi onayını atlamak.** `committee_approved = True` manuel imza gerekir.
5. **Parametrik VaR kullanmak.** Yasak; yalnızca Tarihsel Simülasyon.
6. **OOS verisini IS optimizasyonunda kullanmak.** Tüm test geçersiz sayılır.
7. **Komisyon/slippage olmadan backtest sonucu sunmak.** Net performans olarak sunulamaz.
8. **Sentetik testleri gerçek piyasa testi olarak sunmak.**
9. **Tarihsel backtest'i canlı sistem doğrulaması olarak sunmak.**
10. **Aynı trade'i farklı raporlarda tekrar saymak.**
11. **Kelly'i 200 OOS trade altında açmak.** Kelly kapalı (ilk sürüm).
12. **Risk limitlerini gevşetmek.** Kritik makro/haber olayı risk motorlarını yeniden değerlendirmeye çağırabilir; risk limitlerini gevşetemez (Bölüm 54.3).
13. **Emir iletmek.** Çıktı üretmek broker emri göndermek değildir.

---

## 9. Beklenen Rapor Formatı

### 9.1. Sermaye Rotasyonu Çıktısı

```json
{
  "rotation_id": "rot-20261205-001",
  "freed_cash_usd": 12500.00,
  "source_position_id": "pos-20261115-AAPL-001",
  "source_action": "TRIM_50",
  "phase_1_core_only": true,
  "market_regime": "NEUTRAL",
  "decision": "PARK_TBILL_4W",
  "audit_event": "PARKED_TBILL",
  "u_i": null,
  "u_j": null,
  "tc_ij": null,
  "delta_hurdle": null,
  "delta_u": null,
  "rotation_reason": "PHASE_1_CORE_ONLY=true — capital routed to T-BILL_4W until P1 rotation engine activates"
}
```

### 9.2. Backtest/Ablation Raporu

```json
{
  "backtest_id": "wf-2026-Q4-ablation",
  "config": "D",
  "walk_forward_windows": 8,
  "total_oos_months": 24,
  "metrics": {
    "net_return_per_trade": 0.0042,
    "tp_fill_rate": 0.87,
    "max_dd": 0.18,
    "sharpe_annualized": 1.15,
    "sortino_annualized": 1.35,
    "effective_rr_net": 1.62,
    "pbo": 0.42,
    "dsr": 0.18
  },
  "regime_breakdown": {
    "RISK_OFF": {"net_return_per_trade": 0.0028, "max_dd": 0.12},
    "HIGH_VOLATILITY": {"net_return_per_trade": 0.0035, "max_dd": 0.15},
    "CRISIS_STRESS": {"net_return_per_trade": 0.0018, "max_dd": 0.19}
  },
  "acceptance": {
    "A_to_D_net_return_positive": true,
    "D_pbo_below_050": true,
    "D_dsr_above_zero": true,
    "max_dd_improvement_10pct": true,
    "tp_fill_rate_85pct": true,
    "effective_rr_15": true,
    "all_regimes_d_beats_a": true,
    "overall": "PASSED"
  }
}
```

### 9.3. PaperTradingGate Çıktısı

```json
{
  "gate_id": "ptg-20261205",
  "conditions": {
    "kill_switch_normal": true,
    "backtest_passed": true,
    "unique_sat_signal_count": 82,
    "avg_quality": 0.74,
    "audit_ok": true,
    "committee_approved": false
  },
  "can_unlock_live": [false, "COMMITTEE_APPROVAL_REQUIRED"],
  "live_execution_allowed": false
}
```

### 9.4. Kill Switch Durum Çıktısı

```json
{
  "ks_event_id": "ks-20261205-001",
  "from_state": "NORMAL",
  "to_state": "RESTRICTED",
  "trigger": "daily_loss <= -0.02",
  "daily_loss_pct": -0.023,
  "timestamp_utc": "2026-12-05T16:00:00Z",
  "position_action": "new_entries_halted",
  "audit_event": "KS_RESTRICTED_TRIGGERED"
}
```

---

## 10. Kaynak Gösterme ve Kanıt Kuralları

- **Formüllerin kaynağı:** Bölüm 86 (rotasyon), 80 (Kill Switch), 76.4 (VaR/ES), 81 (backtest), 81A (ablation), 85 (kabul).
- **Eşiklerin kaynağı:** `config/thresholds.yaml` (Bölüm 76, EK-F).
- **Kanonik kaynaklar:** Peter Lynch, Ed Seykota, Howard Marks, Van Tharp, Bailey-López de Prado (Bölüm 86.5).
- **PIT veri:** `available_at <= decision_time`; PIT ihlali tespit edilen test geçersizdir.
- **Audit trail:** Append-only.
- **Sentetik testler gerçek piyasa testi olarak sunulamaz.** Tarihsel backtest canlı sistem doğrulaması olarak sunulamaz.
- **200 OOS trade altında Kelly açılamaz.**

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

**Belge Sonu — A7 (Sermaye Rotasyonu + Backtest Doğrulama) Görev Belgesi v1.0**

Bu belge ARFEZ AI v6.2.1 ana şartnamesinin A7 sorumluluk merkezi için ayrıştırılmış halidir. Şartname değiştirilmemiştir; yalnızca Sermaye Rotasyonu, Backtest/Doğrulama, Paper Trading Gate, Kill Switch ve VaR/ES Risk Motoru'nun görevini yerine getirmesi için gerekli bilgiler toplanmıştır.
