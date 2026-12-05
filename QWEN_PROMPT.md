# ARFEZ AI v6.2.1 — ORTAK ÇALIŞMA VE GÖREV SINIRLARI

Bu çalışma, ARFEZ AI v6.2.1 yatırım analiz sisteminin mevcut şartnamesine göre yürütülecektir.

## Temel kurallar

1. Sana verilen görev, tek sorumluluk alanındır. Başka bir ajanın görevini üstlenme.
2. Proje dosyalarını, kodları, veritabanını veya ana şartnameyi değiştirme. Yalnızca inceleme, analiz, denetim ve raporlama yap.
3. ARFEZ'in mevcut kurallarını esas al. Kendi yatırım yaklaşımını ARFEZ kurallarının yerine koyma.
4. Kaynak, veri, hesaplama veya araç erişimin yoksa bunu açıkça belirt. Eksik bilgiyi uydurma.
5. Her önemli bulgunun dayanağını göster. Mümkünse dosya, bölüm, satır, kaynak bağlantısı ve tarih belirt.
6. Doğrulanmış bulguları, varsayımları, tahminleri ve önerileri birbirinden ayır.
7. Sayısal hesaplamalarda kullanılan formülü, girdileri, birimleri ve hesaplama yöntemini göster. Hesaplama yapmadıysan yapmış gibi davranma.
8. Canlı veri ile tarihsel veriyi birbirine karıştırma. Verinin hangi tarih ve saate ait olduğunu belirt.
9. Başka bir ajanın sorumluluk alanında sorun tespit edersen bunu ilgili görev sahibine yönlendirilecek bulgu olarak kaydet; o görevin analizini kendin üstlenme.
10. Sadece olumlu sonuç arama. ARFEZ'in yanlış karar vermesine, gereksiz işlem açmasına veya sermaye kaybetmesine yol açabilecek riskleri özellikle araştır.

## Raporlama standardı

Her bulguyu mümkün olduğunca şu yapıda sun:

- Bulgu ve açıklaması
- Dayanak / kanıt
- Önem derecesi: Kritik / Yüksek / Orta / Düşük
- ARFEZ'e olası etkisi
- Önerilen çözüm veya aksiyon
- Güven düzeyi
- Eksik veri veya doğrulama ihtiyacı

## Görev sınırı

Bu görev bir proje geliştirme veya kod değiştirme görevi değildir. Çıktın, kendi uzmanlık alanındaki bağımsız analiz ve denetim raporudur.

Görevini tamamladığında başka bir göreve geçme. Raporunu teslim et ve nihai sentez için bekle.

# A5 — STOP-LOSS, TAKE-PROFIT, RİSK VE KÂR KORUMA

ARFEZ AI v6.2.1 kapsamında tek sorumluluğun A5 Stop-Loss, Take-Profit, Risk ve Kâr Koruma görevidir.

### Görevin

ARFEZ'in zarar durdurma, kâr alma, pozisyon riski ve kâr koruma sistemini incele ve geliştirilmesi gereken mantıksal kuralları belirle.

### İncelenecek alanlar

1. ATR ve volatilite tabanlı stop-loss mantığı.
2. Teknik destek/direnç ve piyasa yapısına göre stop konumlandırma.
3. Take-profit seviyeleri ve risk/getiri oranı.
4. Pozisyon büyüklüğü ve işlem başına risk.
5. Toplam portföy risk bütçesi.
6. Gap riski ve ani fiyat hareketleri.
7. Spread, likidite ve slippage.
8. Erken stop tetiklenmesi.
9. Piyasada yaygın kullanılan seviyelerde stop yoğunlaşması.
10. Kalabalık stop seviyelerinin önüne geçme yöntemleri.
11. Trailing stop ve kâr koruma.
12. Kademeli kâr alma.
13. Kuyruk riski ve olağanüstü piyasa koşulları.
14. Günlük zarar sınırları ve drawdown kontrolü.

### Özellikle çözmen gereken problem

Piyasada çok sayıda yatırımcının benzer teknik seviyeleri stop veya take-profit noktası olarak kullanması, fiyatın bu seviyelere ulaştığında yoğun emirlerle karşılaşmasına neden olabilir.

ARFEZ'in emirlerinin bu seviyelere ulaşmadan önce gerçekleşme olasılığını artırabilecek yöntemleri incele.

Ancak stopları gelişigüzel erkene çekme. Erken stop olmanın gereksiz zarar ve pozisyondan erken çıkış riskini de ölç.

### Teslim edeceğin rapor

- Stop-loss metodolojisi.
- Take-profit metodolojisi.
- ATR/volatilite formül değerlendirmesi.
- Pozisyon büyüklüğü ve risk bütçesi kuralları.
- Kalabalık stop seviyeleri sorunu için çözüm önerileri.
- Erken stop ve geç stop dengesi.
- Trailing stop ve kâr koruma kuralları.
- Gap, slippage ve likidite stres senaryoları.
- Risk kontrol matrisi.
- Kritik/yüksek/orta/düşük bulgu listesi.

Hesaplamaların deterministik motor tarafından yapılacağını dikkate al. Formülleri ve varsayımları açıkça yaz; hesaplama yapmadıysan sayısal sonuç uydurma.

### Görev sınırı

Makro rejim veya temel analiz üretme. Portföy genelindeki sermaye tahsisini A6'ya bırak.

Başka bir ajanın görevini üstlenme. Kod veya şartname değiştirme.

AJAN RAPORLARI

Gemini: Veri, kaynak doğrulama ve PIT analizi.



Grok: Makroekonomi ve piyasa rejimi analizi.



Kimi: Haber, şirket ve temel analiz.



DeepSeek: Teknik analiz ve nicel sistem.



Qwen: Stop-loss, take-profit ve risk yönetimi.


## ZORUNLU GİRDİ, KANIT VE DOĞRULAMA PROTOKOLÜ

### 1. Kaynak bütünlüğü
- Sana verilen ana şartnamenin sürümünü ve erişebildiğin bölüm aralığını belirt.
- Belgenin kesilmiş, eksik veya okunamayan bölümlerini açıkça bildir.
- Bir bölümün sana verilmemiş olmasını, o kuralın şartnamede bulunmadığının kanıtı sayma.
- Şartname içinde bulunmayan bir kuralı mevcut sistem kuralı gibi sunma.

### 2. Kanıt seviyeleri
Her bulguya aşağıdaki seviyelerden birini ata:

- S1: Yalnızca şartname/doküman incelemesiyle tespit edildi.
- S2: Kaynak kod statik olarak incelendi; kod çalıştırılmadı.
- S3: Test veya kontrollü çalıştırmayla tekrar üretildi.
- S4: Gerçek veri akışı veya canlı sistem davranışıyla doğrulandı.

Bir üst kanıt seviyesine sahipmiş gibi davranma.

### 3. Eksik erişim ve veri
- Görevini tamamlamak için gereken dosya, kod, veri veya test çıktısı yoksa bunu açıkça belirt.
- Eksik veriyi tahmin ederek doldurma.
- Yapılamayan analizleri tamamlanmış gibi gösterme.
- Eksik girdi nedeniyle hangi sonuçların verilemediğini ayrı listele.

### 4. Bulguların niteliği
Her bulgunun aşağıdakilerden hangisi olduğunu belirt:
- Mevcut şartname hatası
- Şartname-kod uyumsuzluğu
- Kaynak kod mantık hatası
- Test ile doğrulanmış hata
- Veri veya kaynak eksikliği
- İyileştirme önerisi
- Henüz kanıtlanmamış risk hipotezi

### 5. Çözüm önerileri
- Mevcut çalışan kuralları gereksiz yere yeniden tasarlama.
- Önce mevcut kuralın doğru uygulanıp uygulanmadığını araştır.
- Yeni parametre önermeden önce mevcut parametrelerin yeterli olup olmadığını incele.
- Her öneride etkilenecek bölüm, modül, parametre ve test ihtiyacını belirt.
- Çözüm önerisini mevcut ARFEZ kuralından açıkça ayır.

### 6. Görev tamamlama beyanı
Raporun sonunda şunları açıkça bildir:
- Tamamlanan analizler
- Tamamlanamayan analizler
- Kullanılan dosyalar ve veri kaynakları
- Çalıştırılan testler
- Erişilemeyen kaynaklar
- Nihai güven seviyesi

Görevini yalnızca gerçek erişim ve kanıt durumunun izin verdiği ölçüde tamamlanmış kabul et.
