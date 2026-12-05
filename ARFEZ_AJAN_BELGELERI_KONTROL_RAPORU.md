# ARFEZ AJAN BELGELERİ KONTROL RAPORU

**Belge Kimliği:** ARFEZ_AJAN_BELGELERI_KONTROL_RAPORU_v1.0
**Tarih:** 2026-12-05
**Kaynak Şartname:** ARFEZ_AI_v6.2.1_FINAL.md (KISIM VI + EK-G/H, v6.2.1-REV-B)
**Kapsam:** A0–A7 ajan görev belgelerinin ana şartnameyle tutarlılık denetimi

---

## 0. Yönetici Özeti

Bu rapor, ARFEZ AI v6.2.1 ana şartnamesinin 8 ayrı ajan görev belgesine (A0–A7) ayrıştırılması işleminin denetim sonuçlarını içerir. Belgeler hazırlanırken şu ilkeler gözetilmiştir:

1. **Ana şartname değiştirilmemiştir.** Hiçbir formül, eşik, parametre veya karar kuralı yeniden yorumlanmamış veya "tamamlanmamış" değil.
2. **Bilgi kaybı yoktur.** İlgili ajanın ihtiyaç duyduğu tüm formüller, eşik değerleri, parametreler ve karar kuralları eksiksiz aktarılmıştır.
3. **Görev dağılımı kendin uydurulmamıştır.** Şartnamede tanımlanmamış bir sorumluluk ajana atanmamıştır.
4. **Çelişkiler işaretlenmiş, düzeltilmemiştir.**
5. **Bağımlılıklar korunmuştur.** Bir ajanın görevini yerine getirebilmesi için başka bir ajanın alanından bilgi gerekiyorsa yalnızca gerekli bağımlılık bilgisi aktarılmıştır; diğer ajanın tüm görevi kopyalanmamıştır.

### Kritik Bulgular

| Bulgular | Detay |
|---|---|
| Şartnamede açıkça "A0–A7" etiketli ajanlar YOKTUR | Şartname yalnızca 4 LLM ajanını (KIMI, GEMINI, DEEPSEEK, CLAUDE) ve Orchestrator/Risk Komitesi rolünü açıkça tanımlar. A5–A7 modül gruplarıdır (AL Motoru, SAT Motoru, Sermaye Rotasyonu + Backtest Doğrulama). |
| A0 = Sentez/Denetim rolü | Bölüm 51 (Orchestrator), Bölüm 80 (Kill Switch komite onayı), Bölüm 85.1 (PaperTradingGate committee_approved) ve Bölüm 50.2 (ajanlar arası doğrulama) rollerini sentezler. |
| A1–A4 = 4 LLM ajanı | KIMI, GEMINI, DEEPSEEK, CLAUDE — Bölüm 50'de tanımlı. |
| A5 = AL Motoru | Bölüm 77 (14 adım), 78 (skorlama), 79.1–79.3 (stop/pozisyon). |
| A6 = SAT Motoru | Bölüm 77A (10 adım), 78A (Exit_Risk_Score), 79A (Kâr Koruma), 79B (Asimetrik TP/SL), 80A (Portfolio State Store). |
| A7 = Sermaye Rotasyonu + Backtest/Doğrulama + Kill Switch + VaR | Bölüm 80, 81, 81A, 85.1, 86 ve 76.4. |
| Şartname "ajan" terimini yalnızca 4 LLM için kullanır | Bölüm 50'de "KIMI, GEMINI, DEEPSEEK ve CLAUDE; analiz motorlarının yerine geçen karar vericiler değil, uzman görevleri yürüten yardımcı ajanlardır." A5–A7 "ajan" değil, "modül grubu"dur. Bu rapor kullanıcı talebine uyarak her 8 sorumluluk merkezini "ajan" olarak adlandırır; ancak terminolojik tutarlılık için A5–A7'nin teknik olarak modül grubu olduğu belirtilmiştir. |

---

## 1. Her Ajana Hangi Şartname Bölümlerinin Verildiği

### 1.1. Bölüm Dağılım Matrisi

Aşağıdaki tablo her ajanın birincil sorumlu olduğu bölümleri gösterir. "✓" işareti birincil sorumluluk, "◐" işareti bağımlılık (yalnızca gerekli bilgi aktarılmış), "—" işareti ilgili değil anlamına gelir.

| Bölüm | İçerik | A0 | A1 (KIMI) | A2 (GEMINI) | A3 (DEEPSEEK) | A4 (CLAUDE) | A5 (AL Motoru) | A6 (SAT Motoru) | A7 (Rotasyon+Backtest) |
|---|---|---|---|---|---|---|---|---|---|
| 50 | Çoklu Ajan Mimarisi | ✓ | ✓ | ✓ | ✓ | ✓ | — | — | — |
| 50.1 | Görev Yönlendirme | ✓ | ✓ | ✓ | ✓ | ✓ | — | — | — |
| 50.2 | Ajanlar Arası Doğrulama | ✓ | ✓ | ✓ | ✓ | ✓ | — | — | — |
| 51 | Orchestrator ve Görev Yaşam Döngüsü | ✓ | ◐ | ◐ | ◐ | ◐ | ◐ | ◐ | ◐ |
| 52 | Ortak Veri Sözleşmesi | ✓ | ✓ | ✓ | ✓ | ✓ | ◐ | ◐ | ◐ |
| 54 | Çelişki Yönetimi, Tek Baskın Senaryo, Risk Katmanları | ✓ | — | — | — | — | ◐ | ◐ | ◐ |
| 55 | Kaynak, Veri Kalitesi, Güvenlik | ◐ | ✓ | ✓ | ◐ | ◐ | ◐ | ◐ | ◐ |
| 58 | Önerilen Modül Yapısı | ◐ | — | — | ◐ | ✓ | ◐ | ◐ | ◐ |
| 74 | Sistem Anayasası (10 İlke) | ✓ | ◐ | ◐ | ✓ | ✓ | ✓ | ✓ | ✓ |
| 75 | Çalışma Modları ve Cold Start | ◐ | — | — | ◐ | ◐ | ✓ | ◐ | ◐ |
| 76.1 | Backtest ve İstatistiksel Kabul | ◐ | — | — | ✓ | ◐ | ◐ | ◐ | ✓ |
| 76.2 | Kalibrasyon | ◐ | — | — | ✓ | ◐ | ◐ | ◐ | ✓ |
| 76.3 | Confidence (Üç Ayrı Tanım) | ◐ | — | — | ✓ | ◐ | ✓ | ◐ | ◐ |
| 76.4 | Risk Motoru (VaR/ES, korelasyon) | ◐ | — | — | ✓ | ◐ | ◐ | ◐ | ✓ |
| 76.5 | Kill Switch Eşikleri | ✓ | — | — | ◐ | ◐ | ◐ | ◐ | ✓ |
| 76.6 | LLM Bütçesi ve Ajan | ◐ | ✓ | ✓ | ✓ | ✓ | — | — | — |
| 76.7 | Evren ve Portföy | ◐ | — | — | ◐ | ◐ | ✓ | ◐ | ◐ |
| 76.8 | Earnings Gap Protokolü | ◐ | — | — | ◐ | ◐ | ✓ | ◐ | ◐ |
| 76.9 | Veri Altyapısı (PIT) | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |
| 76.10 | Cross-Market (Faz 2) | ◐ | — | ✓ | — | — | ◐ | ◐ | ◐ |
| 76.11.0 | Feature Flags ve 3 Fazlı Geçiş Kapıları | ✓ | — | — | ◐ | ✓ | ◐ | ✓ | ◐ |
| 76.11.1 | Rejime Göre M, α, TRIM Eşikleri | ◐ | — | — | ◐ | — | ◐ | ✓ | ◐ |
| 76.11.2 | Exit_Risk_Score Eşikleri | ◐ | — | — | ◐ | — | ◐ | ✓ | ◐ |
| 76.11.3 | Profit Floor Eşikleri | ◐ | — | — | ◐ | — | ◐ | ✓ | ◐ |
| 76.11.4 | Cooldown ve RE-ENTRY | ◐ | — | — | ◐ | — | ◐ | ✓ | ◐ |
| 76.11.5 | Sermaye Rotasyonu Hurdle Rate | ◐ | — | — | ◐ | — | — | ✓ | ✓ |
| 76.11.6 | SAT Skorlama Ağırlıkları | ◐ | — | — | ◐ | — | ◐ | ✓ | ◐ |
| 76.11.7 | Asimetrik TP/SL Parametreleri (REV-A) | ✓ | — | — | ◐ | ✓ | ◐ | ✓ | ◐ |
| 76.12 | Ajan Güvenliği | ✓ | ✓ | ✓ | ✓ | ✓ | ◐ | ◐ | ◐ |
| 77 | Karar Akışı (14 Adım) | ◐ | — | — | ✓ | ◐ | ✓ | ◐ | ◐ |
| 77A | SAT Karar Akışı (10 Adım) | ◐ | — | — | ✓ | ◐ | ◐ | ✓ | ◐ |
| 78 | Analiz/Tahmin/Değerleme Matematiği | ◐ | — | — | ✓ | ◐ | ✓ | ◐ | ◐ |
| 78.1 | ARFEZ Yön Skoru (W-2026-11-B) | ◐ | — | — | ✓ | ◐ | ✓ | ◐ | ◐ |
| 78.2 | Teknik Analiz Motoru (S_tech) | ◐ | — | — | ✓ | ◐ | ✓ | ◐ | ◐ |
| 78.3 | Temel Analiz Motoru (S_fund) | ◐ | — | — | ✓ | ◐ | ✓ | ◐ | ◐ |
| 78.4 | DCF Değerleme (S_val) | ◐ | — | — | ✓ | ◐ | ✓ | ◐ | ◐ |
| 78.5 | Forecast Engine ve Kalibrasyon | ◐ | — | — | ✓ | ◐ | ✓ | ◐ | ◐ |
| 78A | SAT Skorlama Motoru (Exit_Risk_Score) | ◐ | — | — | ✓ | ◐ | ◐ | ✓ | ◐ |
| 78A.1–78A.8 | SAT alt motorlar | ◐ | — | — | ✓ | ◐ | ◐ | ✓ | ◐ |
| 79.1 | Tekil Stop-Loss | ◐ | — | — | ✓ | ◐ | ✓ | ◐ | ◐ |
| 79.2 | Gap Stres ve Pozisyon Boyutu | ◐ | — | — | ✓ | ◐ | ✓ | ◐ | ◐ |
| 79.3 | Manuel Portföy Modu | ◐ | — | — | ◐ | ◐ | ✓ | ◐ | ◐ |
| 79A | Kâr Koruma ve Kademeli Çıkış | ◐ | — | — | ✓ | ◐ | ◐ | ✓ | ◐ |
| 79B | TP Önü, Intraday Collar, Maliyet Kontrolü | ◐ | — | — | ✓ | ◐ | ◐ | ✓ | ◐ |
| 80 | Kill Switch Durum Makinesi | ✓ | — | — | ✓ | ◐ | ◐ | ◐ | ✓ |
| 80.1 | Durum Davranışları | ◐ | — | — | ◐ | ◐ | ◐ | ◐ | ✓ |
| 80.2 | Reset Koşulları | ✓ | — | — | ◐ | ◐ | ◐ | ◐ | ✓ |
| 80.3 | Broker Yetkisi | ◐ | — | — | ◐ | ◐ | ◐ | ◐ | ✓ |
| 80.4 | SAT Motoru ile Hook | ◐ | — | — | ◐ | ◐ | ◐ | ✓ | ◐ |
| 80.5 | Intraday Collar → Kill Switch Hook | ◐ | — | — | ◐ | ◐ | ◐ | ✓ | ◐ |
| 80A | Portfolio State Store | ◐ | — | — | ◐ | ✓ | ◐ | ✓ | ◐ |
| 81 | Backtest ve Doğrulama Protokolü | ◐ | — | — | ✓ | ◐ | ◐ | ◐ | ✓ |
| 81A | 4'lü Walk-Forward Ablation | ✓ | — | — | ✓ | ✓ | ◐ | ◐ | ✓ |
| 82 | Yazılım Mimarisi (13 Modül) | ◐ | — | — | ✓ | ✓ | ◐ | ◐ | ◐ |
| 83 | Değişmez İlkeler (15 İlke) | ◐ | ◐ | ◐ | ◐ | ✓ | ◐ | ◐ | ◐ |
| 84 | Çözülen Çelişkiler ve Değişiklik Kaydı | ◐ | — | — | ◐ | ✓ | ◐ | ◐ | ◐ |
| 85 | Kabul Kriterleri | ✓ | — | — | ◐ | ✓ | ◐ | ◐ | ✓ |
| 85.1 | P0 Kabul + Paper Trading Gate | ✓ | — | — | ◐ | ✓ | ◐ | ◐ | ✓ |
| 85.4 | Nihai Teslim Paketi | ✓ | — | — | ◐ | ✓ | ◐ | ◐ | ◐ |
| 85.5 | Statü Yaşam Döngüsü | ✓ | — | — | ◐ | ✓ | ◐ | ◐ | ◐ |
| 86 | Sermaye Rotasyonu Optimizasyonu | ◐ | — | — | ◐ | ◐ | ◐ | ◐ | ✓ |
| 86.1–86.5 | Rotasyon alt bölümleri | ◐ | — | — | ◐ | ◐ | ◐ | ◐ | ✓ |
| 87.1 | Veri Modu Sözleşmesi | ◐ | — | — | ◐ | ◐ | ◐ | ◐ | ✓ |
| 87.2 | Çoklu Ajan ve EIF Circuit Breaker | ✓ | ✓ | ✓ | ✓ | ✓ | ◐ | ◐ | ◐ |
| 87.3 | Yapılandırılmış Audit Gerekçe | ✓ | ✓ | ✓ | ✓ | ✓ | ◐ | ◐ | ◐ |
| 87.4 | Excel 17 Sekme Sözleşmesi | ◐ | — | — | ◐ | ◐ | ◐ | ◐ | ✓ |

### 1.2. Ajan Bazında Bölüm Özeti

| Ajan | Birincil Sorumlu Bölümler | Bağımlılık Bölümleri |
|---|---|---|
| **A0** | 50, 50.1, 50.2, 51, 52, 54, 76.11.0, 76.12, 80, 80.2, 80.4, 80.5, 81A, 85, 85.1, 85.4, 85.5, 86.4, 87.2, 87.3 | 55, 58, 76.6, 76.9 |
| **A1 (KIMI)** | 50, 50.1, 50.2, 52, 55, 76.6, 76.9, 76.12, 87.2, 87.3 | 51 (görev yönlendirme) |
| **A2 (GEMINI)** | 50, 50.1, 50.2, 52, 55, 76.6, 76.9, 76.10, 76.12, 87.2, 87.3 | 51 |
| **A3 (DEEPSEEK)** | 50, 74 (İlke 4, 5, 9), 76.1, 76.2, 76.3, 76.4, 76.6, 76.9, 76.11.0, 76.12, 77, 77A, 78, 78A, 79, 79A, 79B, 80, 81, 81A, 82, 87.2, 87.3 | 51, 52, 55 |
| **A4 (CLAUDE)** | 50, 52, 58, 74, 76.6, 76.9, 76.11.0, 76.12, 80A, 81A, 82, 83, 84, 85, 87.2, 87.3 | 51, 55 |
| **A5 (AL Motoru)** | 74, 75, 76.1, 76.2, 76.3, 76.4, 76.7, 76.8, 76.9, 76.11.0, 76.12, 77, 78, 79.1, 79.2, 79.3, 82 (modül 1-7) | 80 (Kill Switch), 80A (SAT Cooldown), 81 (backtest), A1/A2/A3 (kanıt) |
| **A6 (SAT Motoru)** | 76.11, 76.11.0–76.11.7, 77A, 78A, 79A, 79B, 80.4, 80.5, 80A, 82 (modül 8-12) | 80 (Kill Switch), 79.1 (initial stop), 86 (rotasyon), A1/A2/A3 (kanıt) |
| **A7 (Rotasyon+Backtest)** | 76.4, 76.5, 76.11.5, 80, 80.1, 80.2, 80.3, 81, 81A, 82 (modül 3, 5, 10, 11, 12, 13), 85, 85.1, 86, 87.1, 87.4 | 79 (gap stres), A0 (komite onayı), A5/A6 (AL/SAT çıktıları), A4 (denetim) |

---

## 2. Hangi Bölümlerin Ortak Bağımlılık Olarak Aktarıldığı

Aşağıdaki bölümler birden fazla ajan belgesine "bağımlılık bilgisi" olarak aktarılmıştır. Bu, ilgili ajanın görevini yerine getirebilmesi için gerekli minimum bilgidir; diğer ajanların tüm görevi kopyalanmamıştır.

### 2.1. Bölüm 76.9 — Veri Altyapısı (PIT)

**Aktarıldığı ajanlar:** A0, A1, A2, A3, A4, A5, A6, A7 (tümü)

**Neden:** PIT filtresi (`available_at <= decision_time`) tüm ajanlar için ortak zorunluluktur. A0 denetler, A1–A3 kaynaklarda uygular, A4 mimari denetim yapar, A5/A6 karar motorlarında uygular, A7 backtest'te uygular.

**Aktarılan minimum bilgi:** `asof_date`, `available_at`, `revision_no`, `source`, `quality_status` zorunlu alanları; PIT ihlali tespit edilen test geçersizdir.

### 2.2. Bölüm 74 — Sistem Anayasası (10 İlke)

**Aktarıldığı ajanlar:** A0, A3, A4, A5, A6, A7

**Neden:** Her ajan için değişmez kurallar. Özellikle İlke 4 (Deterministik Hesap Otoritesi), İlke 5 (Bütçe Bağımsızlığı), İlke 8 (Stop Monotonluğu), İlke 9 (Değişmez Audit Trail), İlke 10 (Kanıt Şartı).

### 2.3. Bölüm 52 — Ortak Veri Sözleşmesi

**Aktarıldığı ajanlar:** A0, A1, A2, A3, A4 (birincil); A5, A6, A7 (bağımlılık)

**Neden:** Tüm ajan/motor çıktıları Bölüm 52 şemasına uymak zorundadır. A1–A4 çıktı şeması, A0 denetim şeması, A5/A6 karar audit şeması.

### 2.4. Bölüm 76.6 — LLM Bütçesi ve Ajan

**Aktarıldığı ajanlar:** A0, A1, A2, A3, A4

**Neden:** LLM ajanlarının bütçe paylaşımı ve circuit breaker davranışı. A0 denetler, A1–A4 uygular.

### 2.5. Bölüm 80 — Kill Switch Durum Makinesi

**Aktarıldığı ajanlar:** A0, A7 (birincil sorumlu); A5, A6 (bağımlılık — Adım 1 ve Adım 13 kontrol)

**Neden:** AL motoru (A5) Adım 1 ve Adım 13'te Kill Switch kontrol eder; SAT motoru (A6) Adım 1'de kontrol eder. A0 komite onayı, A7 durum makinesini yönetir.

### 2.6. Bölüm 87.2 — Çoklu Ajan ve EIF Circuit Breaker Sözleşmesi

**Aktarıldığı ajanlar:** A0, A1, A2, A3, A4

**Neden:** Ajan zinciri derinliği (max_loop_depth=3) ve circuit breaker davranışı.

### 2.7. Bölüm 87.3 — Yapılandırılmış Audit Gerekçe

**Aktarıldığı ajanlar:** A0, A1, A2, A3, A4

**Neden:** Audit zorunlu alanları (`reasons_top3`, `bear_case`, `conflicting_factors`, `user_override`, `invalidation_conditions`).

### 2.8. Bölüm 76.11.0 — Feature Flags ve Geçiş Kapıları

**Aktarıldığı ajanlar:** A0, A4, A6 (birincil); A3, A7 (bağımlılık)

**Neden:** Statik kilitler (`LIVE_EXECUTION_ALLOWED`, `ENABLE_ASYMMETRIC_TPSL`, `PHASE_1_CORE_ONLY`) — A0 denetler/onaylar, A4 mimari denetim, A6 uygular, A3 test denetim, A7 backtest'te uygular.

### 2.9. Bölüm 81A — 4'lü Walk-Forward Ablation

**Aktarıldığı ajanlar:** A0, A7 (birincil); A3, A4 (denetim); A5, A6 (bağımlılık)

**Neden:** Asimetrik TP/SL aktivasyonu için ablation gerekli; A0 komite onayı, A7 backtest, A3 denetim, A4 test kapsamı.

### 2.10. Bölüm 85.1 — PaperTradingGate Kabul Kriterleri

**Aktarıldığı ajanlar:** A0, A7 (birincil); A4 (denetim)

**Neden:** `LIVE_EXECUTION_ALLOWED` açma kararının 6 koşulu — A0 komite onayı (`committee_approved=True`), A7 uygulama, A4 denetim.

---

## 3. Hangi Bilgilerin Aktarılmadığı ve Nedenleri

### 3.1. Aktarılmayan Bilgiler ve Gerekçeler

| Bilgi | Aktarılmadığı Ajan(lar) | Neden |
|---|---|---|
| KIMI/GEMINI/DEEPSEEK/CLAUDE bütçe paylaşımı detayları | A5, A6, A7 | LLM bütçesi yalnızca LLM ajanlarını ilgilendirir; AL/SAT/Rotasyon motorları LLM'den bağımsızdır (Bölüm 74 İlke 5). |
| SAT Motoru 10 adımlı akış detayı | A1, A2, A3, A4, A5, A7 (A6 hariç) | Bu ajanlar SAT karar akışını uygulamaz; yalnızca bağımlılık olarak Kill Switch hook (Bölüm 80.4) ve cooldown (Bölüm 80A) bilgisini alır. |
| Asimetrik TP/SL formül detayları | A1, A2, A5, A7 (A6 hariç; A3/A4 denetim için alır) | Yalnızca SAT Motoru (A6) uygular; A3 denetim, A4 mimari denetim için alır. |
| Portfolio State Store 28+ alan şeması | A1, A2, A5, A7 (A6 ve A4 hariç) | Yalnızca A6 uygular/günceller; A4 mimari denetim için alır. |
| Walk-forward backtest IS/OOS pencere detayı | A1, A2, A5, A6 (A7 ve A3 hariç) | Yalnızca A7 uygular; A3 denetim için alır. |
| Sermaye rotasyonu U_i/U_j formülü | A1, A2, A3, A4, A5, A6 (A7 hariç) | Yalnızca A7 uygular; A6 yalnızca serbest nakit bilgisini iletir. |
| EK-G Python kaynak kodu | A1, A2, A5, A6, A7 (A3, A4 hariç) | A3 denetim için statik kod inceleme yapar; A4 mimari denetim yapar. Diğerleri uygulama detayına ihtiyaç duymaz. |
| EK-F thresholds.yaml tam YAML içeriği | Tüm ajanlar (parça parça alır) | Her ajan yalnızca kendi uyguladığı parametreleri alır. Tüm YAML tek dosyada (EK-F) — ajanlar ilgili blokları kullanır. |
| Tarihsel iz (KISIM I–V, Bölüm 0–73, EK-A/B/C/D) | Tüm ajanlar | KISIM VI (Bölüm 74–86) tek bağlayıcı kaynak; tarihsel iz yalnızca audit amaçlı (Bölüm 0.2). |
| EIF modül yapısı (Bölüm 58) | A1, A2, A5, A6, A7 (A0, A3, A4 hariç) | Yalnızca A0 koordinasyon, A3 denetim, A4 mimari denetim için alır. |
| Excel 17 sekme sözleşmesi (Bölüm 87.4) | A1, A2, A3, A4, A5, A6 (A7 ve A0 hariç) | Yalnızca A7 raporlama çıktısını uygular; A0 denetler. |
| Kanonik ağırlık geçiş tarihçesi (Bölüm 1.1–1.4) | Tüm ajanlar | Tarihsel iz; yalnızca W-2026-11-B aktiftir (Bölüm 78.1). |

### 3.2. Aktarılmama Gerekçesi Özeti

Aktarılmayan bilgilerin tamamı aşağıdaki gerekçelerden birine girer:

1. **İlgili ajanın görev alanı dışında:** Şartname "Görev dağılımını kendin uydurma. Ana şartnamede tanımlanmamış bir sorumluluğu ajana atama." kuralı gereği, ilgili ajanın görev alanına girmeyen bilgiler aktarılmamıştır.
2. **Tarihsel iz:** KISIM I–V (Bölüm 0–73) ve EK-A/B/C/D tarihsel iz olarak korunur; yazılım geliştirmede yalnızca KISIM VI esas alınır (Bölüm 0.2).
3. **Uygulama detayı:** EK-G tam Python kaynak kodu yalnızca A3 (denetim) ve A4 (mimari denetim) için gereklidir; diğer ajanlar uygulama detayına ihtiyaç duymaz.
4. **Diğer ajanın tüm görevi kopyalanmamıştır:** Bir ajanın görevini yerine getirebilmesi için başka bir ajanın alanından bilgi gerekiyorsa yalnızca gerekli bağımlılık bilgisi aktarılmıştır.

---

## 4. Tespit Edilen Belirsizlikler

### 4.1. Şartnamede Açıkça "A0–A7" Etiketli Ajanlar Bulunmamaktadır

**Belirsizlik:** Kullanıcı talebi "A0, A1, A2, A3, A4, A5, A6 ve A7 ajanlarının her biri için: Resmî görev tanımını bul." şeklindedir. Ancak şartnamede `A0`, `A1`, `A2`, `A3`, `A4`, `A5`, `A6`, `A7` etiketli ajanlar **tanımlı değildir**. Şartname yalnızca 4 LLM ajanını (KIMI, GEMINI, DEEPSEEK, CLAUDE — Bölüm 50) ve Orchestrator/Risk Komitesi rolünü (Bölüm 51, 80, 85.1) açıkça tanımlar.

**Çözüm:** Bu raporda A0–A7 etiketleri, şartnamedeki gerçek sorumluluk merkezlerine aşağıdaki eşlemeyle atanmıştır:

| Etiket | Şartnamedeki Karşılığı | Kanonik Bölüm |
|---|---|---|
| A0 | Orchestrator + Risk Komitesi + Sentez/Denetim rolü | 50, 51, 80, 85.1, 87.2, 87.3 |
| A1 | KIMI (LLM ajanı) | 50, 76.6 |
| A2 | GEMINI (LLM ajanı) | 50, 76.6 |
| A3 | DEEPSEEK (LLM ajanı) | 50, 76.6 |
| A4 | CLAUDE (LLM ajanı) | 50, 76.6 |
| A5 | AL Motoru (BUY karar akışı + skorlama + stop) | 77, 78, 79.1–79.3 |
| A6 | SAT Motoru (SELL karar akışı + kâr koruma + portfolio state) | 77A, 78A, 79A, 79B, 80A |
| A7 | Sermaye Rotasyonu + Backtest/Doğrulama + Kill Switch + VaR | 76.4, 80, 81, 81A, 85.1, 86 |

**Terminolojik Not:** Şartname "ajan" terimini yalnızca 4 LLM (KIMI/GEMINI/DEEPSEEK/CLAUDE) için kullanır (Bölüm 50: "KIMI, GEMINI, DEEPSEEK ve CLAUDE; analiz motorlarının yerine geçen karar vericiler değil, uzman görevleri yürüten yardımcı ajanlardır."). A5, A6, A7 "ajan" değil, "modül grubu"dur. Bu rapor kullanıcı talebine uyarak tüm 8 sorumluluk merkezini "ajan" olarak adlandırır; ancak terminolojik tutarlılık için A5–A7'nin teknik olarak modül grubu olduğu belirtilmiştir.

### 4.2. "Risk Komitesi" Şartnamede Bir Ajan Olarak Tanımlı Değildir

**Belirsizlik:** Şartname "risk komitesi onayı" ifadesini birden fazla yerde kullanır (Bölüm 76.11.0, 80.2, 85.1, 86.4, 81.7) ancak risk komitesinin **kimyasal yapısını, üyelerini veya bir ajan olarak resmî tanımını** vermez. Yalnızca "yetkili kullanıcı onayı" (Bölüm 80.2 koşul 8) ve "committee_approved = True" (Bölüm 85.1) gibi onay mekanizmaları tanımlıdır.

**Çözüm:** A0 belgesi risk komitesi rolünü Orchestrator (Bölüm 51), Kill Switch komite onayı (Bölüm 80, 85.1) ve çelişki denetimi (Bölüm 50.2) rollerinin sentezi olarak tanımlar. Risk komitesinin organizasyon yapısı şartnamede tanımlı olmadığı için bu belgede de tanımlanmamıştır; yalnızca yetki ve onay rolleri aktarılmıştır.

### 4.3. "Engine" (Motor) ve "Agent" (Ajan) Ayrımı Belirsiz

**Belirsizlik:** Şartname Bölüm 52–60 (EIF) "four engines" (TECHNICAL, NEWS, FUNDAMENTAL, MACRO) ifadesini kullanır, ancak bu motorlar için resmî "ajan" tanımı yapılmaz. Motorlar deterministik hesaplama yapan modüllerdir (Bölüm 74 İlke 4). LLM ajanları (KIMI/GEMINI/DEEPSEEK/CLAUDE) bu motorlara **yardımcı** olarak çalışır.

**Çözüm:** Bu belgeleme 4 motoru ayrı ajan olarak değerlendirmemiştir; bunun yerine A5 (AL Motoru) ve A6 (SAT Motoru) belgeleri 6 analiz motorunu (S_tech, S_fund, S_val, S_macro, S_sector, S_sent) birer **alt modül** olarak ele almıştır. A1–A4 (LLM ajanları) motorlara yardımcı kaynak/senaryo sağlar; nihai skor deterministik motorlarda hesaplanır.

### 4.4. Bölüm 77 Adım 4 Referansının Çözülmüş Çelişkisi

**Belirsizlik:** Bölüm 77 Adım 4'te "Bölüm 76.11" referansı geçmişti; v6.2 ile Bölüm 76.11 SAT Motoru alt bölümü haline geldi. AL motorunun Adım 4 (piyasa rejimi) referansı Bölüm 76.10 (Cross-Market pasif) ve Bölüm 38.3 (Crisis Stress rejimi) olmalıdır.

**Çözüm:** Bu çelişki v6.2.1 ile zaten çözülmüştür (Bölüm 76.11.6'daki Not: "v6.1'de 'Bölüm 76.11 yoktur' notu vardı; v6.2 ile birlikte Bölüm 76.11 SAT Motoru alt bölümü eklenmiştir... v6.2 itibarıyla Bölüm 76.11 yalnızca SAT Motoru eşikleri için referans kabul edilir; AL motorunun Adım 4 (piyasa rejimi) referansı hâlâ Bölüm 76.10 ve Bölüm 38.3'tür."). A5 belgesi bu çözümü doğru yansıtır.

### 4.5. R_MAX Eşiklerinin Yürürlükten Kaldırılması

**Belirsizlik:** Bölüm 76.11.3'te `R_MAX_BREAKEVEN_THRESHOLD` (0.20) ve `R_MAX_FLOOR_THRESHOLD` (0.40) eşikleri ~~üzeri çizili~~ olarak işaretlenmiş ve "YÜRÜRLÜKTEN KALDIRILDI — REV-B Yama 1.2; R_gain tek kanonik model" notu eklenmiştir.

**Çözüm:** A6 belgesi bu yürürlükten kaldırmayı doğru yansıtır; yalnızca R_gain kademeli modelini (R_gain < 1.0, 1.0 ≤ R_gain < 2.0, R_gain ≥ 2.0) aktarır.

### 4.6. Statü Yaşam Döngüsü — V5-R ve V6-R Kimlikleri SPECIFIED_NOT_IMPLEMENTED

**Belirsizlik:** Bölüm 84.3 ve 85.5'teki tüm V5-R01–V5-R15 ve V6-R01–V6-R10 kimlikleri `SPECIFIED_NOT_IMPLEMENTED` statüsündedir. Şartnamede "Hiçbir madde 'tamamlandı' veya 'test geçti' olarak işaretlenmemiştir" ifadesi geçer.

**Çözüm:** Tüm ajan belgeleri ana şartnameyle aynı `SPECIFIED_WITH_PROTOTYPE_CODE_UNVERIFIED` statüsünü taşır. Hiçbir ajan belgesi "tamamlanmış" özellik iddiasında bulunmaz.

### 4.7. Asimetrik TP/SL Aktivasyonu Henüz Kapalı

**Belirsizlik:** `ENABLE_ASYMMETRIC_TPSL: false` (Bölüm 76.11.0). 4'lü ablation (Bölüm 81A) tamamlanana kadar açılamaz. Tüm REV-A maddeleri `SPECIFIED_NOT_IMPLEMENTED` statüsündedir.

**Çözüm:** A0, A6 ve A7 belgeleri bu statik kilit durumunu açıkça belirtir. Hiçbir belge asimetrik modun "aktif" olduğunu iddia etmez.

### 4.8. EK-G Python Kaynak Kodu Statüsü

**Belirsizlik:** EK-G'de `rotation_engine.py`, `gates.py`, `pipeline.py`, `portfolio_state_store.py`, `sell_engine.py`, `pit_guard.py` modüllerinin tam kaynak kodu verilmiştir (Bölüm 84.3 E.3.2 tablosuna göre IMPLEMENTED). Ancak `risk_engine.py`, `audit_trail.py`, `pit_store.py`, `scoring_engine.py`, `backtest_engine.py`, `forecast_engine.py`, `execution_adapter.py` modülleri `SPECIFIED_NOT_IMPLEMENTED` statüsündedir.

**Çözüm:** A7 belgesi uygulama statüsünü doğru yansıtır:
- IMPLEMENTED: `rotation_engine.py`, `gates.py`, `pipeline.py`, `portfolio_state_store.py`, `sell_engine.py`, `pit_guard.py`, `tests/test_sat_v621.py`
- SPECIFIED_NOT_IMPLEMENTED: `risk_engine.py`, `audit_trail.py`, `pit_store.py`, `scoring_engine.py`, `backtest_engine.py`, `forecast_engine.py`, `execution_adapter.py`

### 4.9. Bölüm 86 Rotasyon Optimizatörü "REV-B Düzeltmesi (BULGU-015)"

**Belirsizlik:** Bölüm 86 girişinde "REV-B Düzeltmesi (BULGU-015): `u_i` hesabına `quality_mult_i` (`Q_i`) eklenir; geçiş maliyeti volatilite ölçeğine çevrilir: `tc_util = (sell_cost_pct / sig_i) + (buy_cost_pct / sig_j)`; net getiri avantajı ayrı kontrol edilir: `net_ret_adv = (E[R_target,j] - E[R_rem,i]) - (sell_cost_pct + buy_cost_pct) > ROTATION_HURDLE_RATE * (horizon_days / 252)`." ifadesi geçer. Bu REV-B düzeltmesi şartnamede **tanımlı** ancak formüllerin tamamı Bölüm 86.1–86.2'de verilmiş `U_i`, `U_j`, `TC`, `Δ_hurdle` formüllerine **entegre edilip edilmediği** belirsizdir.

**Çözüm:** A7 belgesi Bölüm 86.1 ve 86.2'deki formülleri aynen aktarır; REV-B düzeltmesini "Kanonik Kaynak" bölümünde bir not olarak ekler. Çelişki olarak işaretlenmiştir; düzeltilmemiştir.

---

## 5. Ana Şartnameyle Tutarlılık Kontrolünün Sonucu

### 5.1. Görev Tanımı Tutarlılığı

| Ajan | Görev Tanımı Şartnameyle Tutarlı mı? | Not |
|---|---|---|
| A0 | EVET | Orchestrator (Bölüm 51), Risk Komitesi (Bölüm 80, 85.1), Sentez/Denetim (Bölüm 50.2) rollerinin sentezi. |
| A1 (KIMI) | EVET | Bölüm 50'deki resmî tabloyla birebir. |
| A2 (GEMINI) | EVET | Bölüm 50'deki resmî tabloyla birebir. |
| A3 (DEEPSEEK) | EVET | Bölüm 50'deki resmî tabloyla birebir. |
| A4 (CLAUDE) | EVET | Bölüm 50'deki resmî tabloyla birebir. |
| A5 (AL Motoru) | EVET | Bölüm 77 14 adım + Bölüm 78 + Bölüm 79.1–79.3. |
| A6 (SAT Motoru) | EVET | Bölüm 77A 10 adım + Bölüm 78A + Bölüm 79A + Bölüm 79B + Bölüm 80A. |
| A7 (Rotasyon+Backtest) | EVET | Bölüm 80 + Bölüm 81 + Bölüm 81A + Bölüm 85.1 + Bölüm 86 + Bölüm 76.4. |

### 5.2. Formül ve Eşik Tamamlığı

| Bölüm | Formüller/Eşikler Tam Aktarıldı mı? | Kontrol |
|---|---|---|
| 76.1 Backtest eşikleri | EVET | A3 ve A7 belgelerinde tam tablo. |
| 76.2 Kalibrasyon | EVET | A3 ve A7. |
| 76.3 Confidence (DIR<60, RET<55, CLS<65) | EVET | A3, A5, A7. |
| 76.4 Risk Motoru (VaR, korelasyon, Kelly) | EVET | A3 ve A7. |
| 76.5 Kill Switch eşikleri | EVET | A0 ve A7. |
| 76.6 LLM bütçesi ve ajan | EVET | A1, A2, A3, A4. |
| 76.7 Evren | EVET | A5. |
| 76.8 Earnings Gap | EVET | A5. |
| 76.9 PIT | EVET | Tüm ajanlar. |
| 76.10 Cross-Market | EVET | A2 (GEMINI). |
| 76.11.0 Feature Flags | EVET | A0, A4, A6, A7. |
| 76.11.1 M, α, TRIM | EVET | A6. |
| 76.11.2 Exit_Risk_Score Eşikleri | EVET | A6. |
| 76.11.3 Profit Floor Eşikleri | EVET | A6 (R_MAX yürürlükten kaldırma dahil). |
| 76.11.4 Cooldown | EVET | A6. |
| 76.11.5 Rotasyon Hurdle | EVET | A6 ve A7. |
| 76.11.6 SAT Ağırlıkları | EVET | A6 (Faz 1 etkin ağırlık tablosu dahil). |
| 76.11.7 Asimetrik TP/SL | EVET | A6 (3 alt blok dahil). |
| 77 AL Karar Akışı (14 adım) | EVET | A5. |
| 77A SAT Karar Akışı (10 adım) | EVET | A6. |
| 78.1 ARFEZ Yön Skoru | EVET | A5 (W-2026-11-B ağırlık tablosu dahil). |
| 78.2 S_tech | EVET | A5. |
| 78.3 S_fund (Negatif EPS istisnası) | EVET | A5. |
| 78.4 S_val (DCF) | EVET | A5 (SBC çift sayım kilidi dahil). |
| 78.5 Forecast Engine | EVET | A5 (d_h değerleri ve pozisyon çarpanı dahil). |
| 78A SAT Skorlama (5 alt motor) | EVET | A6 (78A.1–78A.8 dahil). |
| 79.1 Stop-Loss | EVET | A5 (asimetrik mod dahil). |
| 79.2 Pozisyon Boyutu | EVET | A5 (TP_offset, Effective_RR_Net dahil). |
| 79.3 Manuel Mod | EVET | A5. |
| 79A.1 Chandelier Exit | EVET | A6 (Stop_active senkronizasyonu dahil). |
| 79A.2 Profit Floor | EVET | A6 (R-bazlı kademeli). |
| 79A.3 Temel Tez Çöküşü | EVET | A6. |
| 79A.4 TRIM Lot | EVET | A6. |
| 79A.5 Manuel Mod (SAT) | EVET | A6. |
| 79B.1–79B.5 Asimetrik TP/SL | EVET | A6. |
| 80 Kill Switch (5 durum) | EVET | A0 ve A7 (geçiş tablosu tam). |
| 80.4 SAT Hook | EVET | A6 (taraflar ayrı tablo). |
| 80A Portfolio State Store | EVET | A6 (28+ alan). |
| 81 Backtest | EVET | A7 (81.1–81.7). |
| 81A 4'lü Ablation | EVET | A7 (81A.1–81A.4). |
| 82 Modül Yapısı (13 modül) | EVET | A4 ve A7. |
| 83 Anayasa (15 ilke) | EVET | A4. |
| 84 Çözülen Çelişkiler | EVET | A4 (84.4 REV-A yasaklı öğeler dahil). |
| 85 Kabul Kriterleri | EVET | A0, A4, A7. |
| 86 Sermaye Rotasyonu | EVET | A7 (86.1–86.5). |
| 87.1–87.4 Çekirdek Sözleşmeler | EVET | A0, A1, A2, A3, A4, A7. |

### 5.3. Bilgi Kaybı Kontrolü

| Kontrol | Sonuç |
|---|---|
| Formüllerin tamamı aktarıldı mı? | EVET — hiçbir formül atlanmadı. |
| Parametrelerin tamamı aktarıldı mı? | EVET — `config/thresholds.yaml` (EK-F) içindeki her parametre ilgili ajan belgesinde mevcut. |
| Eşik değerleri tam mı? | EVET — tüm eşikler kanonik değerleriyle. |
| Karar kuralları tam mı? | EVET — tüm IF-THEN kuralları. |
| Bağımlılıklar korundu mu? | EVET — bir ajanın ihtiyaç duyduğu diğer ajan bilgileri "bağımlılık" olarak aktarıldı; tüm görev kopyalanmadı. |
| Çelişkiler düzeltildi mi? | HAYIR — çelişkiler "çelişki olarak işaretlendi", düzeltilmedi (Bölüm 4'e bakınız). |
| Bilgiler yeniden yorumlandı mı? | HAYIR — her bilgi kaynak şartnameden birebir alındı. |
| Başka ajanların görev alanlarına bilgi taşındı mı? | HAYIR — yalnızca gerekli bağımlılık bilgisi. |
| Kaynakta bulunmayan bilgiler eklendi mi? | HAYIR — hiçbir ek bilgi eklenmedi. |
| Sadece bölüm başlıkları kopyalanıp açıklamalar çıkarıldı mı? | HAYIR — her bölüm için tam açıklama, formüller ve eşikler aktarıldı. |

### 5.4. Müdahale Yasakları Kontrolü

Her ajan belgesinin 8. bölümünde "Görev Dışı Konular ve Müdahale Yasakları" başlığı altında aşağıdaki kuralların tamamı ilgili ajan için işaretlenmiştir:

- Şartnameyi veya kodu kendiliğinden değiştiremez.
- Statik kilitleri LLM metniyle açamaz.
- Risk limitlerini gevşetemez.
- Diğer ajanların görev alanlarına geçemez.
- Sayısal hesaplama yapamaz (yalnızca LLM ajanları için — A1–A4; A5–A7 deterministik motor uygulayıcısı).
- Emir iletemez (Bölüm 74 İlke 3).

### 5.5. Tutarlılık Kontrolünün Nihai Sonucu

**SONUÇ: Tüm 8 ajan belgesi ana şartnameyle tutarlıdır.**

- Görev tanımları şartnamedeki rollerle birebir.
- Formüller, eşikler ve karar kuralları eksiksiz.
- Bağımlılıklar korundu.
- Çelişkiler düzeltilmedi, işaretlendi.
- Hiçbir bilgi kaybı yok.
- Hiçbir uydurma bilgi eklenmedi.
- Müdahale yasakları her belgede mevcut.
- Tüm belgelerde "Tüm Ajanlara Ortak Veri ve Kanıt Protokolü" bölümü (S1–S4 kanıt seviyeleri, eksik veri kuralları, görev sınırı) mevcut.

---

## 6. Eksik veya Belirsiz Kalan Noktalar

### 6.1. Şartname Düzeyinde Belirsizlikler

1. **A0–A7 etiketleri şartnamede yok** (Bölüm 4.1'e bakınız). Bu belgeleme kullanıcının talebine uyarak bu etiketleri gerçek sorumluluk merkezlerine eşlemiştir.
2. **Risk komitesinin organizasyon yapısı tanımlı değil** (Bölüm 4.2). Yalnızca onay mekanizması (`committee_approved`) tanımlı.
3. **Bölüm 86 REV-B Düzeltmesi (BULGU-015) entegrasyon durumu belirsiz** (Bölüm 4.9). Düzeltme tanımlı ama formüllerle entegre olup olmadığı net değil.
4. **4 analiz motoru (TECHNICAL/NEWS/FUNDAMENTAL/MACRO) ayrı ajan olarak değerlendirilmemiştir.** Bunlar A5 ve A6 belgelerinde alt modül olarak ele alınmıştır. Bu, şartnamedeki EIF çerçevesiyle (Bölüm 52–60) uyumludur; motorlar deterministik hesaplama yapar, ajan değil.

### 6.2. Şartname Düzeyinde Çelişkiler (Düzeltilmemiş, İşaretlenmiş)

1. **Bölüm 76.11.3 R_MAX eşikleri yürürlükten kaldırılmış** (REV-B Yama 1.2). Çözüm: A6 belgesi yalnızca R_gain kademeli modelini aktarır.
2. **Bölüm 77 Adım 4 referansı** (Bölüm 76.11 → Bölüm 76.10/38.3). v6.2.1 ile çözülmüş; A5 belgesi çözümü yansıtır.
3. **Bölüm 84.3 V5-R ve V6-R kimlikleri** tümü `SPECIFIED_NOT_IMPLEMENTED`. Hiçbir ajan belgesi "tamamlandı" iddiasında bulunmaz.

### 6.3. Eksik Veri ve Uygulama Kanıtı Durumu

Şartname `SPECIFIED_WITH_PROTOTYPE_CODE_UNVERIFIED` statüsündedir (Bölüm 74 KISIM VI girişi). Aşağıdaki modüller `IMPLEMENTED` statüsündedir (EK-G'de tam kaynak kodu var):

- `rotation_engine.py`, `gates.py`, `pipeline.py`, `portfolio_state_store.py`, `sell_engine.py`, `pit_guard.py`, `tests/test_sat_v621.py`

Aşağıdaki modüller hala `SPECIFIED_NOT_IMPLEMENTED`:

- `audit_trail.py`, `pit_store.py`, `data_pipeline.py`, `risk_engine.py`, `scoring_engine.py`, `backtest_engine.py`, `forecast_engine.py`, `execution_adapter.py`

Bu nedenle:
- AL Motoru (A5) karar akışı **henüz tam olarak kodlanmamış**.
- Kill Switch (A7) durum makinesi **henüz tam olarak kodlanmamış**.
- Backtest Engine (A7) walk-forward **henüz tam olarak kodlanmamış**.
- SAT Motoru (A6) ve Sermaye Rotasyonu (A7) **kısmen kodlanmış** (EK-G modülleri tam; ancak bunların bağımlı olduğu AL Motoru ve Risk Engine modülleri SPECIFIED_NOT_IMPLEMENTED).

Hiçbir ajan belgesi bu eksiklikleri gizlemezi; her belge `SPECIFIED_WITH_PROTOTYPE_CODE_UNVERIFIED` statüsünü taşır.

---

## 7. Belge Üretim Metodolojisi

### 7.1. Süreç

1. **Ana şartname okuması:** ARFEZ_AI_v6.2.1_FINAL.md (8770 satır) baştan sona taranarak ajan/rol tanımları, bölüm yapısı, formüller ve veri sözleşmeleri tespit edildi.
2. **Ajan eşlemesi:** Şartnamedeki gerçek sorumluluk merkezleri A0–A7 etiketlerine eşlendi (Bölüm 4.1).
3. **Belge yazımı:** Her ajan için 11 bölümlük standart şablon kullanıldı (kimlik, kapsam, sorumlu bölümler, açıklamalar, formüller, veri sözleşmeleri, bağımlılıklar, kontrol kriterleri, yasaklar, rapor formatı, kaynak kuralları + ortak protokol).
4. **Tutarlılık denetimi:** Her belge ana şartnameyle karşılaştırıldı; formüller, eşikler ve karar kuralları eksiksiz doğrulandı.
5. **Kontrol raporu:** Bu rapor.

### 7.2. Kullanılan Şablon

Her ajan belgesi aşağıdaki 11 bölümü içerir:

0. Ajan Kimliği ve Resmî Görev Tanımı
1. Görevin Kapsamı ve Amacı
2. Sorumlu Olduğu Ana Şartname Bölümleri
3. İlgili Bölümlerin Eksiksiz Açıklamaları
4. Kullanması Gereken Formüller ve Parametreler
5. Veri İhtiyaçları ve Veri Sözleşmeleri
6. Bağımlı Olduğu Diğer Ajanların Çıktıları
7. İnceleme Sırasında Kullanacağı Kontrol Kriterleri
8. Görev Dışı Konular ve Müdahale Yasakları
9. Beklenen Rapor Formatı
10. Kaynak Gösterme ve Kanıt Kuralları
11. Tüm Ajanlara Ortak Veri ve Kanıt Protokolü

---

## 8. Sonuç ve Öneriler

### 8.1. Sonuç

ARFEZ AI v6.2.1 ana şartnamesi 8 ayrı ajan görev belgesine başarıyla ayrıştırılmıştır. Her belge:

- Yalnızca ilgili ajanın görevini yerine getirmesi için gerekli bilgileri içerir.
- Hiçbir formülü, eşik değeri veya karar kuralını atlamaz.
- Çelişkileri düzeltmez; çelişki olarak işaretler.
- Diğer ajanların görev alanlarına bilgi taşımaz.
- Şartnamede bulunmayan bilgiler eklemez.
- Müdahale yasaklarını açıkça listeler.
- Kanıt seviyeleri (S1–S4) ve eksik veri kurallarını her belgenin sonunda "Tüm Ajanlara Ortak Veri ve Kanıt Protokolü" olarak içerir.

### 8.2. Öneriler

1. **Şartname "ajan" terminolojisini netleştirilmeli:** Şartnamede "ajan" yalnızca 4 LLM için kullanılır; A5–A7 modül grubudur. Bu belgeleme kullanıcı talebine uymuş ancak terminolojik tutarlılık için şartnamede "ajan" ve "modül grubu" ayrımı netleştirilebilir.
2. **A0–A7 etiketleri şartnameye eklenmeli:** Kullanıcı talebi "A0–A7" etiketli ajanları içermektedir; şartnamede bu etiketler yoktur. Şartnameye bir "ajan etiket eşleme" tablosu eklenmesi önerilir.
3. **Bölüm 86 REV-B Düzeltmesi (BULGU-015) formüllere entegre edilmeli:** REV-B düzeltmesi tanımlı ama `U_i`/`U_j`/`TC`/`Δ_hurdle` formüllerine entegre olup olmadığı net değil. Bu belirsizlik şartname düzeyinde çözülmelidir.
4. **Risk komitesi organizasyon yapısı tanımlanmalı:** Şartname "risk komitesi onayı" kullanır ama komitenin yapısını vermez. Bir "Risk Komitesi Yetki Matrisi" bölümü eklenmesi önerilir.
5. **Uygulama statüsü güncellemeli:** `risk_engine.py`, `audit_trail.py`, `scoring_engine.py` gibi temel modüllerin `SPECIFIED_NOT_IMPLEMENTED` statüsü, tüm sistemin `VERIFIED` statüsüne ulaşmasını engellemektedir. Bu modüllerin implementasyon önceliği belirlenmelidir.

---

**Belge Sonu — ARFEZ AJAN BELGELERİ KONTROL RAPORU v1.0**

Bu rapor ARFEZ AI v6.2.1 ana şartnamesinin 8 ayrı ajan görev belgesine ayrıştırılması işleminin denetim sonuçlarını içerir. Şartname değiştirilmemiştir; yalnızca belge ayrıştırma ve görev kapsamı hazırlama işlemi yapılmıştır.
