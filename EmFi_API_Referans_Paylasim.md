# EmFi API Referansı – Paylaşım Sürümü

Güncelleme: 7 Aralık 2026

Garanti BBVA'nın bugün kullanılabilir 10 EmFi (Embedded Finance) API'sinin kapabiliteleri, tüzel müşteri use case'leri, EHÖ ürün kartının içeriği ve çalışmanın yazım kuralları. Bölümler: amaç ve kapsam, kararlar ve yazım kuralları, API kapabilite referansı, EHÖ ürün kartı, açık konular ve ek (use case ve kabiliyet tabloları).

---

## 1. Amaç ve kapsam

- **Amaç:** EmFi (Embedded Finance) API'lerinin tüzel müşterilere (Kurumsal, Ticari, KOBİ) nasıl sunulabileceğini belgelemek: her API ne yapar, use case'leri, hangi müşteriye uygun, diğer API'lerle nasıl birlikte kullanılır.
- **Nihai hedef:** API'leri use case'lerle anlatan bir booklet hazırlamak ve yeni API'ler geldikçe güncellemek. Booklet'in hedef kitlesi sahadaki RM'ler ve şubeler; her API için bir ürün kartı hazırlanıyor. İlk kart EHÖ API için tamamlandı.
- **Modeller:**
  - B2B: Firma API'yi kendi işi için bağlar.
  - B2B2B: Platform, API'yi kendi tüzel kullanıcılarına sunar.
  - B2B2C: Platform, API'yi bireysel kullanıcıya sunar.
  - Bireysel ürünler kapsam dışı.
- **API kapabilite referansı:** Her API'nin girdi, çıktı ve kuralları 3. bölümde.

## 2. Kesin kararlar ve yazım kuralları

**Kapsam**
- Yalnızca tüzel müşteriler. Segment sırası her yerde: Kurumsal, Ticari, KOBİ.
- Kapsam dışı: İhtiyaç Kredisi Fiyatlama (Kredi Hesaplama), Kredi Kartı Başvuru, Taşıt Kredisi Hızlı Limit (bireysel), ATM Locator.
- Fiyat, komisyon ve çağrı sayısı bu çalışmanın konusu değil.

**Adlandırma ve terminoloji**
- QR API'sinin adı "Hesaptan Öde (QR)"; "Pay by Bank" kullanılmaz.
- MCC dokümanlarda "kurum kodu" olarak yazılır.
- Enrollment ve consent Excel'de sade dile çevrilmez. Ürün kartında "hesap tanımlama (enrollment)" ve "erişim izni (consent)" şeklinde, Türkçe karşılık ve terim birlikte yazılır.

**Yazım**
- Excel'de iş dili kullanılır. Teknik alan adı, endpoint ve hata kodu girilmez; yalnızca iş kabiliyeti ve kısıtlar yazılır. Kısa, net, Türkçe.
- Dokümanlarda olmayan bilgi uydurulmaz; çıkarımlar açıkça belirtilir.
- API dokümanlarındaki örnek (sample) değerler dummy'dir; tutarsızlık olarak değerlendirilmez. Yalnızca alan tanımları, kurallar ve kod listeleri arasındaki çelişkiler not edilir.
- Ürün kartlarında başlıklarda her kelimenin ilk harfi büyük yazılır; bağlaçlar (ve, ile, ya da) küçük kalır. ERP, EHÖ ve API her zaman büyük harfle yazılır.
- Ürün kartında madde listeleri isim halinde yazılır ("görüntüleme", "eşleştirme"; "-mek/-mak" değil).

**Çalışma tercihleri**
- Kısa ve doğrudan metin.
- Tam yeniden yazım yerine yerinde değişiklik; her değişiklikten sonra dosyanın tam güncel hali.
- Kelime ya da cümle seçimlerinde önce alternatifler sunulur, seçime göre uygulanır.
- Use case numaraları (T-, Ç-) sıralı tutulur.
- Yeni API bilgisi geldiğinde yalnızca anlamı değiştiren bilgi işlenir; çelişki ya da belirsizlikte önce sorulur.

## 3. API kapabilite referansı

### 3.1 Genel tablo

| API | Durum | Teknik doküman |
|---|---|---|
| EHÖ (Hesap Bilgisi, Hesap Hareketleri) | Kullanılabilir | Var |
| THE (Toplu Havale/EFT) ve IBAN Doğrulama | Kullanılabilir | Var |
| Ödeme İste | Kullanılabilir | Var |
| Hesaptan Öde (QR) | Kullanılabilir | Var |
| Garantili Ödeme | Kullanılabilir | Var |
| TFS (Tedarik Zinciri Finansmanı) | Kullanılabilir | Var |
| Fiyatlama API | Kullanılabilir | Var |
| Limit API (Limit Başvuru ve Durum) | Kullanılabilir | Var |
| Araç Kredi Kullanım Durumu | Kullanılabilir | Var |
| Sanal Hesap | Kullanılabilir | Var |

### 3.2 Ortak noktalar
- **Kimlik doğrulama:** Tüm API'lerde OAuth 2.0 client credentials; her istek için yeni, tek kullanımlık erişim belirteci.
- **Bildirim:** Banka firmaya bildirim göndermez; firma durumu sorgulayarak öğrenir.
- **Kayıt modelleri API'ye göre farklı:**
  - **EHÖ:** API Portal'da Client ID oluşturulur. Kurumsal İnternet Şube > Başvurular > Nakit Yönetimi > Elektronik Hesap Özeti menüsünden Client ID girilir ve hesaplar seçilir; sonunda Consent ID alınır.
  - **THE:** Kurumsal İnternet Şube > Başvurular > Nakit Yönetimi > Toplu Havale EFT Kurum Tanımı'nda Client ID girilir ve "Toplu Havale EFT" seçilir; her firma için enrollment_id ve product_id oluşur.
  - **Sanal Hesap:** İnternet Şube > Başvuru > Nakit Yönetimi > Sanal Hesap API'de Client ID girilir, ücret hesabı ve sanal hesap açılacak hesaplar seçilir; THE'deki gibi enrollment_id ve product_id oluşur.
  - **Ödeme İste:** Kurumsal İnternet Şube > Başvurular > Nakit Yönetimi > Ödeme İste API'de Client ID, public key ve MCC girilir.
  - **Garantili Ödeme:** İnternet kanalından başvuru yapılmadan servisler 403 döner.
  - **TFS:** Kurumsal İnternet Şube > Başvurular > Nakit Yönetimi > Tedarikçi Finansmanı API'de API tanımı eklenir ve Client ID girilir. Dokümana göre Client ID "Dynamic Registration" ile atanır.
  - **Araç Kredi Kullanım Durumu:** Client ID "Dynamic Registration" ile atanır.
  - **QR:** Firma bankada "kurum" olarak tanımlıdır (kurum kodu).
  - **Limit ve Fiyatlama:** Dokümanda kayıt modeli anlatılmamış.

### 3.3 EHÖ – Elektronik Hesap Özeti (2 servis)

**Hesap Bilgisi (Account Information)**
- **Girdi:** Consent ID (zorunlu). İsteğe bağlı olarak şube ve hesap numarası (birlikte) ya da IBAN.
- **Çıktı (her hesap için):**
  - Bakiye bilgileri: bakiye, bloke tutar, kullanılabilir bakiye, kredi limiti (KMH), kredi dahil kullanılabilir bakiye
  - Hesap tanımı: müşteri numarası, ürün adı, hesap tipi, ana tip, alt tip, şube ve hesap numarası, IBAN, para birimi
  - Durum: son hareket tarihi, hesap durumu

**Hesap Hareketleri (Account Transactions)**
- **Girdi:**
  - Zorunlu: Consent ID, başlangıç ve bitiş tarihi. Aralık en fazla 30 gün.
  - İsteğe bağlı: şube ve hesap numarası ya da IBAN, işlem kategori kodu, sayfa numarası, sayfa büyüklüğü (en fazla 500).
- **Çıktı (her hareket için):**
  - Müşteri numarası ve adı, VKN/TCKN, ürün kimliği (productId), şube ve hesap numarası, para birimi, IBAN
  - İşlem tarihi, valör tarihi, borç/alacak göstergesi, tutar, işlem sonrası bakiye
  - Açıklama, işlem kodu, sınıflandırma kodu (örneğin NDTS: DTS tahsilatı, MAAS: maaş, NTHE: toplu havale/EFT, NCOM: masraf ve komisyon)
  - Karşı tarafın VKN/TCKN'si ve müşteri numarası, işlem referansı
- **Zenginleştirme bilgileri (hareketin türüne göre eklenir):**
  - CORRACNT: Karşı hesap numarası, şube ve IBAN
  - MUS: Hesap sahibinin ve karşı tarafın adı
  - HES: Hesabın ana tipi (M mevduat, K kredi, H hazine), alt tipi (V tasarruf, S vadesiz), tipi (TL/döviz, KMH'li/KMH'siz, vadeli vb.) ve ürün kodları
  - DTS: Firmanın kendi açıklama metni ve ilgili fatura metni
  - DEK: Dekont açıklama metni
  - MAAS ve THE: Firmanın açıklama metni ve firmanın kendi referansı (txnId, ustrId)
  - DIM: Yurt dışı havalede firma metni ve gönderen bilgisi (ustrId)
  - DOV: Döviz alım-satımında işlem kuru
  - EFT: Karşı bankanın EFT kodu, şube ve şehir kodu, EFT referansı, valör, mesaj tipi (KRED hesaba ödeme, NORM isme ödeme, KRED-KART kredi kartı ödemesi, IADE iade), gönderen ve alıcı IBAN'ı ve adı, açıklama, gönderenin VKN'si; reddedildiyse ret tarihi, ret kodu ve reddedilen mesajın referansı
- **EFT ret kodları:**
  - 01: Alıcı bilgisi eksik ya da hatalı
  - 02: Hesap no ile ad uyuşmuyor
  - 03: Hesap kapalı
  - 04: Hesap no/IBAN hatalı
  - 05: Hesap EFT'ye uygun değil (örneğin döviz hesabı)
  - 06: İade talebine istinaden iade
  - 07: VKN/TCKN uyuşmuyor
  - 08: Gönderen bilgisi hatalı
  - 09: Alıcı şube hatalı (IBAN'sız ödeme)
  - 10: Hesap yalnızca iade mesajlı ödemelere açık
  - 11: Alıcı bilgisi ve hesap bankada yok
  - 99: Diğer
- **Hata nedenleri (400):** Consent ID zorunlu (2), Client ID–Consent ID hatalı (4), şube ve hesap no birlikte gönderilmeli (5), hesap bilgisi hatalı (6), hesap–IBAN uyumsuz (13), işlem kodu hatalı (15), tarih aralığı 30 günden fazla (18), tarih hatalı (19), tarih formatı hatalı (21), sayfa büyüklüğü 500'den fazla (30).
- **Önceki kaynaktan:** Ödeme İste, Garantili Ödeme ve Hesaptan Öde tahsilatlarının hareketlerde ayırt edildiği ürün ekibince teyit edildi; hangi kodla döndüğü dokümanda yok.

### 3.4 THE – Toplu Havale/EFT (4 servis)
- **Ön koşul:**
  - Kurumsal İnternet Şube > Başvurular > Nakit Yönetimi > Toplu Havale EFT Kurum Tanımı'nda API Portal Client ID'si girilir, ürün tipi "Toplu Havale EFT" seçilir ve firmalar seçilir.
  - Her firma için enrollment_id ve product_id oluşur.
  - İsteklerde enrollment kimliği ve istek kimliği gönderilir. Firma tanımı varsa servis sağlayıcı kodu (x-tpp-code) da eklenir; entegratör modelinin teknik karşılığı olabilir.
- **Ödeme kaydı oluşturma (Payment Transfer):**
  - **Gönderen:** product_id ve gönderen IBAN.
  - **Her kayıt için:**
    - Benzersiz kayıt numarası (6–24 karakter)
    - Ödeme tipi (I anlık, A ileri tarihli)
    - Tutar ve para birimi (EFT yalnızca TL; havale TRY/USD/EUR)
    - Vade tarihi
    - Ödeme amacı kodu: 01 konut kirası, 02 işyeri kirası, 03 diğer kiralar, 04 e-ticaret, 05 çalışan ödemesi, 06 ticari ödeme, 07 bireysel ödeme, 08 ticari finansal yatırım, 09 bireysel finansal yatırım, 10 eğitim, 11 aidat, 12 diğer (FAST'te kullanılmaz), 21 şans oyunu/bahis
    - İşlem açıklaması ve dekont açıklaması (40'ar karakter, isteğe bağlı)
    - Borçlu adı (isteğe bağlı); alıcı adı (zorunlu); alıcı TCKN'si ve e-postası (isteğe bağlı)
  - **Alıcı hesabı:** IBAN, Kolas (telefon, VKN, TCKN, e-posta, YKN) ya da banka-şube-hesap.
- **Durum sorgulama (Transfer Status):**
  - Kayıt numarası ve product_id ile sorgulanır; kayıt numarası boş bırakılırsa partideki tüm kayıtlar döner.
  - Çıktı: durum kodu, sonuç açıklaması, FAST-EFT referansı, ödeme zamanı.
- **Silme (Delete Payment Transfers):** Yalnızca ödeme bekleyen kayıtlar silinebilir.
- **IBAN doğrulama (Verify Iban):**
  - Girdi: product_id, IBAN, hesap sahibinin TCKN'si (11 hane) ya da VKN'si (10 hane).
  - Çıktı: yalnızca geçerli/geçersiz; ad dönmez.
  - Test ortamındaki geçerli örnek IBAN başka bir bankaya ait; diğer bankaların IBAN'larının da doğrulandığına işaret ediyor. Canlıda teyit edilmeli.
- **Durum kodları:**
  - **Sonuç kodları:**
    - 0000: Kayıt alındı
    - 0500: Ödendi
    - 0501: Yetersiz bakiye
    - 0502: İade edildi
    - 0504 / 0505: Alacaklı hesap kapalı / bulunamadı
    - 0507 / 0508: Borçlu hesap kapalı / bulunamadı
    - 0510: Firma aktif değil
    - 0513: İptal edildi
    - 0599: Diğer
  - **Doğrulama hataları (04xx):**
    - 0401: Format hatalı
    - 0402: Zorunlu alan eksik
    - 0404–0408: Borçlu hesap ya da alıcı banka/şube/hesap hataları
    - 0409: Tutar sıfır olamaz
    - 0410: TL tutar kuruşlu olamaz
    - 0412–0413: Para birimi uyumsuzluğu; EFT'de para birimi TL olmalı
    - 0414 / 0415: Vade geçmiş tarih olamaz / EFT vadesi tatile denk gelemez
    - 0416: Firma bulunamadı
    - 0417 / 0418: Borçlu / alacaklı hesap kapalı
    - 0419–0420, 0430–0431: VKN / TCKN hataları
    - 0421: IBAN başka bankaya ait olmalı
    - 0429: IBAN Garanti BBVA'ya ait olmalı
    - 0422–0425: Online döviz transferi kuralları (TL hesaptan döviz ödemesi mümkün)
    - 0426: Anlık ödemede vade tarihi olmamalı
    - 0427: Tarih bugünden küçük olamaz
    - 0428: Kayıt numarası bulunamadı
    - 0432: IBAN hatalı
    - 0433: Ödeme tipi hatalı
    - 0434: Kur hatası
    - 0499: Diğer
- **Önceki kaynaktan:** Havale yalnızca Garanti BBVA hesaplarına yapılır. Kayıtlar onay için İnternet Şube'de dijital onaya düşer; onay yalnızca dijital kanaldan verilir.

### 3.5 Ödeme İste – Kurumsal (3 servis: oluşturma, durum sorgulama, iptal)
- **Akış:**
  1. Firma ödeme isteğini API ile alacaklı bankaya (Garanti BBVA) iletir.
  2. Banka isteği BKM üzerinden borçlunun bankasına gönderir.
  3. Borçlu kabul eder ya da reddeder.
  4. Firma durumu belirli aralıklarla sorgular; bildirim yoktur.
- **Tanım ekranı:**
  - Kurumsal İnternet Şube > Başvurular > Nakit Yönetimi > Ödeme İste API'de Client ID (34–36 karakter), public key ve MCC (sektör kodu) girilir, hesaplar seçilir ve beyan onaylanır.
  - Aynı MCC ikinci kez tanımlanamaz; farklı sektör için ayrı Client ID ve public key tanımı gerekir.
  - Nakit Yönetimi > Ödeme İste API Tanımları ekranında hesap ekleme/çıkarma ve tanım iptali yapılır.
- **İmza:** İstekler JWS ile imzalanır (RS256, gövdenin SHA256 özeti). Firma private/public key üretir ve public key'i bankaya bir kez iletir.
- **Oluşturma girdisi:**
  - **İşyeri:** İşyeri referans no ve işyeri kodu.
  - **Alacaklı:** Müşteri tipi (B bireysel, K kurumsal), tabela adı, kimlik (TCKN/VKN/YKN/pasaport), alacaklı IBAN.
  - **Borçlu:** Adı ve IBAN'ı, ya da Kolas (telefon, e-posta, TCKN, VKN, YKN, pasaport), ya da TR QR kodu.
  - **Tutar:** Tutar ve para birimi (FAST'te yalnızca TL).
  - **Akış türü:** 01 kişiden kişiye, 02 işyeri (fiziki/e-ticaret), 03 fatura, 04 vergi/harç/belediye, 05 BES.
  - **Ödeme amacı:** 01–12 (THE ile benzer).
  - **MCC:** İsteğe bağlı.
  - **Zamanlama:** Son geçerlilik zamanı (3 dakika ile 3 ay arası) ve talep edilen ödeme zamanı (en fazla 6 ay ileri).
  - **Alacaklı açıklaması:** 200 karakter.
  - **İzinler:** Kısmi ödeme, erken ödeme ve erteleme izinleri (E/H).
  - **Erteleme:** Varsa vade planı; talep edilen ödeme zamanından sonra en fazla 3 ay, tek satır.
- **Çıktı:** Girilen bilgilerin yanında durum ve her durumun zamanı, iptal detay kodu; yanıt detayı olarak beklenen ödeme tarihi, borçlu açıklaması ve kabul edilen tutar.
- **Durumlar:** B yanıt bekleniyor, K kabul, G ödeme sistemine (FAST ya da havale) gönderildi, O ödendi, I iptal.
- **İptal kodları:**
  - 01: Borçlu reddetti
  - 02: Süresinde yanıt yok
  - 03–05: Borçlu sistem tarafı (dolandırıcılık, iletilemedi)
  - 11: Alacaklı iptal etti
  - 12–13: Alacaklı sistem tarafı
  - 21–23: FAST hataları
- **İptal kuralı:** Oluşturulan talep değiştirilemez. Yalnızca ödenmemiş talepler iptal edilebilir; borçlunun yanıt vermiş olması iptale engel değil.

### 3.6 Hesaptan Öde (QR) (5 servis)
- **Akış:** Firma sipariş için bir UID oluşturur ve bunu QR koduna çevirir. Müşteri QR'ı mobil bankacılıkta okutup öder.
- **Ödeyen:** Tüzel müşteriler de QR ile ödeme yapabiliyor (teyit edildi).
- **QR oluşturma girdisi:**
  - Sipariş/fatura no (benzersiz), tutar, para birimi, ödeme tarihi
  - Firma açıklaması (dekont; boşsa sabit metin)
  - Ödeme kodu: Zorunlu. Tahsilatı farklı hesaplara yönlendirir; müşteriye sipariş etiketi olarak görünür.
  - Müşterinin kimlik numarası (hata mesajında TCKN/VKN)
  - Bloke göstergesi (isteğe bağlı)
  - Müşteriye gösterilecek not
- **QR oluşturma çıktısı:** UID, sonuç kodu ve mesajı.
- **Bloke çözme:** Stok uygunsa blokeyi kaldırır; tutar firmaya geçer.
- **Bloke kaldırma:** Stok yoksa ödemeyi geri alır; tutar müşteride kalır.
- Bloke çözme ve kaldırma, QR oluşturmada bloke göstergesi "Y" ise kullanılır.
- **İade:** Sipariş no, iade talep no ve iade tutarıyla yapılır; kısmi iade mümkün. Firmanın hesabında bakiye yoksa iade yapılamaz.
- **Durum sorgulama:** Sipariş no ile yapılır.
- **Hata kodları:**
  - H001: Kurum kodu dolu olmalı
  - H002: Ödeme tipi dolu olmalı
  - H003: Kurum tahsilata kapalı
  - H004 / H007: Döviz tipi boş / hatalı
  - H005: Tutar dolu olmalı
  - H006: Vade tarihi dolu olmalı
  - H008: Kurum statüsü uygun değil
  - H009: Bloke zaten iptal edilmiş
  - H010: Bloke iptali için statü uygun değil
  - H011 / H012: Sipariş/fatura no dolu olmalı
  - H013: İade tutarı zorunlu
  - H014: Kurum grup kodu için iade yapılamaz
  - H015: Kayıt iptale uygun değil
  - H016: Zaten iade edilmiş
  - H017: İade tutarı hatalı
  - H018: Kurum hesabında bakiye yok
  - H991–H999: Zorunlu alan ve format hataları
- **Önceki kaynaktan:** Ödeme yalnızca Garanti BBVA hesaplarıyla yapılabilir; TR QR'a geçiş gerekli.

### 3.7 Garantili Ödeme (16 servis)
- **Servisler:**
  - Emir: oluşturma, detay, arama (sayfalı)
  - İptal: borçlu iptal talebi; alacaklının iptal talebini onayı ya da reddi; alacaklı tarafı iptal
  - Limit: kullanılabilir limit hesaplama
  - Devir: alacak devri
  - Alacaklı ödeme talebi: oluşturma, listeleme, detay, borçlu onayı, red (alacaklı ya da borçlu)
  - İskonto: hesaplama, oluşturma
- **Emir oluşturma:**
  - **Alacaklı:** Adı; IBAN, şube-hesap ya da Kolas (telefon, TCKN, pasaport, VKN, e-posta).
  - **Tutar ve vade:** Vade gelecek tarih olmalı, en fazla 1 yıl.
  - **Transfer tipi:** 01 konut kirası, 02 işyeri kirası, 03 diğer kiralar, 05 çalışan, 06 ticari, 07 bireysel, 08 yatırım, 09 finansal, 10 eğitim, 11 aidat, 98 e-ticaret, 99 diğer.
  - **İsteğe bağlı alanlar:** Dekont bilgisi, açıklama, fatura seri/no, sözleşme no.
  - **Çıktı:** Ödeme no ve sıra no.
- **Kurallar:**
  - Başka banka IBAN'ına emir verilemez; iki taraf da Garanti BBVA müşterisi olmalı.
  - Hesap TL olmalı; vadeli hesaba emir verilemez.
  - Alacaklı ve borçlu aynı müşteri olamaz.
- **Durumlar:**
  - Emir: 1 bekliyor, 2 ödendi, 3 ödenmedi, 4 reddedildi, B belge onayı bekleniyor
  - Devir: kısmi / tam
  - İskonto: kısmi / tam / kapalı
  - İşlem: iptal talep edildi / iptal reddedildi
- **Kullanılabilir limit çıktısı:** Kullanılabilir limit, bekleyen ve ödenmiş emir toplamları, müşteri transfer limiti, bakiye, kullanıcı üst limiti, en yüksek transfer tutarı.
- **Alacak devri:** Alacaklı, alacağının bir kısmını ya da tamamını fatura/sözleşme ve belge bilgisiyle başka bir alacaklıya devreder.
- **Alacaklı ödeme talebi:**
  - Alacaklı, borçludan Kolas, IBAN ya da şube-hesap bilgisiyle garantili ödeme talep eder; borçlu onaylarsa emir oluşur.
  - Talep durumları: W onay bekliyor, C alacaklı iptal etti, R borçlu reddetti, A onaylandı, E süresi doldu (10 gün), B belge onayı bekleniyor.
  - Talep detayında komisyon tutarı döner.
  - Yalnızca tüzel ve şahıs firması müşteriler kullanabilir; hesap TL olmalı, ortak hesap olamaz.
  - Borçlu onayı dijital onay akışından geçer.
- **İskonto:**
  - Hesaplama çıktısı: faiz oranı, faiz tutarı, faiz vergisi, net ödeme tutarı, spread ve fixing oranı.
  - İskonto için TCKN zorunlu.
  - Asgari ve azami iskonto tutarı sınırı var.
- **İptal kuralı:** Devredilmiş ya da iskonto edilmiş emir iptal edilemez; borçlunun iptal talebi alacaklının onayına bağlı.
- **Önceki kaynaktan:** Mobil sözleşme onayı gerekiyor.

### 3.8 TFS – Tedarik Zinciri Finansmanı (8 işlem)
- **İşlemler:** Fatura yükleme, güncelleme ve iptal; firma limit bilgisi; tedarikçi limit bilgisi; iskonto hesaplama; iskonto işlemi; fatura durum listesi.
- **Başvuru:** Kurumsal İnternet Şube > Başvurular > Nakit Yönetimi > Tedarikçi Finansmanı API'de API tanımı eklenir ve Client ID girilir.
- **Fatura yükleme/güncelleme girdisi:**
  - Firma no, tedarikçi kodu, fatura seri ve no, noter yevmiye kodu
  - İşlem tipi, masraf göstergesi, vade tarihi
  - Fatura tutarı, iskonto edilebilir tutar (faturanın bir kısmı finansmana açılabilir), toplam tutar, toplam ödeme tutarı, para birimi
  - Doğrulama anahtarı (hash)
  - Fatura tarihi, referans ve açıklama, belge tipi, fatura tipi
  - Yükleyen kodu, satıcı ve alıcı kimlik no, alıcı adı
- **Fatura yükleme/güncelleme çıktısı:** Fatura sıra no, firma ve tedarikçi no/adı, durum, alt durum, işlem durumu, hata kodu ve metni.
- **Limit sorgusu:** Firma ve tedarikçi için limit, kullanılan risk, kullanılabilir limit, ileri vadeli fatura toplamı.
- **İskonto hesaplama:** Faiz oranı, faiz tutarı, vergi tutarı ve ödenecek net tutar döner.
- **İskonto işlemi:** Tutar ayrıca gönderilir; kısmi iskonto mümkün.
- **Fatura durum listesi:**
  - Filtreler: fatura, vade, ödeme ve yükleme tarih aralıkları; tutar aralığı; durum.
  - Sonuçlar sayfa sayfa (cursor) gelir.
  - Her fatura için tutarlar, tarihler, durum ve durum açıklaması döner.
- **İş hata kodları:** K029 fatura bulunamadı, K034 fatura durumu uygun değil, K099 sistem hatası.
- **Önceki kaynaktan:** Tedarikçi şahıs firması olabilir; bireysel çiftçi olamaz.

### 3.9 Limit API – Limit Başvuru ve Durum (3 servis)
- **Başvuru girdisi:** TCKN, VKN, işletme adı, doğum tarihi, telefon, talep edilen kredi tutarı, başvuru referans no (platformun kendi numarası).
- **Kullanıcı:** Tüzel müşteriler için de kullanılıyor; yalnızca şahıs firmaları değil (teyit edildi).
- **Başvuru çıktısı:** Sonuç kodu ve mesaj, durum, ret kodu, toplam ve kullanılabilir limit, limitin tanımlandığı tarih, banka başvuru no, mobil uygulama ve web bağlantısı.
- **Sorgulama:** Referans no ile yapılır.
  - Durum sorgusu: banka başvuru no, durum, ret kodu, toplam ve kullanılabilir limit, limit tanım tarihi.
  - Detay sorgusu: kod, mesaj, mobil ve web bağlantısı, limitler, limit tanım tarihi.
- **Hata yanıtları:** 400, 401, 403, 415, 429, 500. Durum ve ret kodu listeleri ile zorunlu/isteğe bağlı alan ayrımı dokümanda yok.
- **Önceki kaynaktan:**
  - Müşteri olmayana da ön onaylı limit verilebiliyor.
  - API üzerinden KLH kullandırımı mevcut; 3rd party bir müşteri de kullanabilir durumda.

### 3.10 Fiyatlama API – Ticari Kredi Fiyatlama (2 servis)
- **Ürünler:**
  - Müşteri bilgisi istemez.
  - Her ticari kredi ürünü için ad, vadeye (ay) göre faiz oranı, asgari ve azami tutar döner.
- **Hesaplama:**
  - Müşteriye özeldir; bugün yalnızca taşıt kredisi için çalışır.
  - Girdi: TCKN, VKN, doğum tarihi, kredi tutarı, vade, araç markası, modeli, sıfır/ikinci el bilgisi.
  - Çıktı: Faiz oranı, taksit tutarı, taksit sayısı, toplam geri ödeme, kredi tutarı, banka adı ve kodu, aracın sigortalı olup olmadığı.
- **Hata yanıtları:** 400, 401, 405, 500. Marka/model ve sıfır/ikinci el kod listeleri dokümanda yok.
- **Önceki kaynaktan:**
  - Farklı taşıt markaları için tasarlandı.
  - API'den gelen müşteriler ayırt edilip hem sistem hem kanal bazlı özel fiyat verilebiliyor.
  - Diğer ticari krediler küçük bir geliştirmeyle eklenebilir.
  - Kullanım için destek hizmetleri sözleşmesi gerekiyor.

### 3.11 Araç Kredi Kullanım Durumu (1 servis)
- **Kullanıcı:** Firma (bayi/galeri). Doküman "müşteri olmayanlar için" diyor.
- **Kayıt:** Client ID "Dynamic Registration" ile atanıyor.
- **Girdi:** İstek gövdesinde tanımlı alan yok.
- **Çıktı (her kullandırım için):** Fatura no, ödenen tutar, EGM rehin referans kodu, ödemenin gönderildiği bankanın TCMB kodu, şube kodu, taksit sayısı, yanıt kodu ve mesajı.
- **Eşleştirme:** Bayi, kullandırımı kendi satışıyla fatura numarası üzerinden eşleştirir.
- **Hata:** ERR000000001 (Client ID geçersiz ya da sistem hatası); yanıt kodu listesi dokümanda yok.

### 3.12 Sanal Hesap (9 servis: 5 sanal hesap, 4 toplayıcı)
Kaynak: virtual-accounts-api.md ve virtual-account-swagger.json (3 Aralık 2026). İki doküman birbiriyle tutarlı.

- **Tanım:** Firmanın mevcut vadesiz hesabına bağlı, müşteriye ya da bayiye özel IBAN. Sanal hesapta bakiye tutulmaz; gelen para ana hesaba geçer.
- **Kayıt (İnternet Şube):**
  - Başvuru > Nakit Yönetimi > Sanal Hesap API'de Client ID (34–36 karakter) girilir. Sözleşmedeki aylık ücretin tahsil edileceği TL vadesiz hesap seçilir.
  - Sanal hesap açılacak vadesiz hesaplar seçilir; bu hesaplar ücret hesabıyla aynı olamaz. Sözleşme onaylanır.
  - Her tanım için enrollment ID ve product ID oluşur ve tüm çağrılarda gönderilir.
  - Nakit Yönetimi > Garantili Ödemeler > Sanal Hesap Kurum Tanımları ekranında tanım düzenlenir, iptal edilir ya da yeni tanım eklenir. Ekranda enrollment ID, firma kodu ve Client ID görünür. (Menü yolu teyit bekliyor.)
- **Gelen para:** Sanal hesap yalnızca para girişi içindir: havale, EFT, FAST ve yurt dışından SWIFT. Para birimi TL, USD ya da EUR olabilir.
- **Hesap yapısı:**
  - Sanal hesap doğrudan ana hesaba ya da bir toplayıcıya bağlı açılır.
  - Toplayıcının altında en fazla bir kademe alt toplayıcı olabilir.
  - Toplayıcının IBAN'ı yoktur.
- **Sınırlar:** Tek çağrıda 1–20 sanal hesap ya da 1–5 toplayıcı açılır; her toplayıcının altına aynı anda 1–10 sanal hesap açılabilir. Dokümandaki sınırlar tablosunda bu sayılar tanım (enrollment) başına yazılmış; teyide göre 20 ve 5 tanım toplamı değil, tek istekte açılabilecek adettir.
- **Sanal hesap açma:**
  - Girdi: ana hesabın şube ve hesap no, adet, isteğe bağlı ad (100 karakter) ve toplayıcı.
  - Çıktı (her hesap için): sanal şube ve hesap no, ad, IBAN, açılış tarihi, para birimi. Bilgiler anında döner.
  - Para birimi girdide yok; sanal hesabın ana hesabın para birimini aldığı anlaşılıyor (çıkarım).
- **Toplayıcı açma:**
  - Girdi: ana hesabın şube ve hesap no, adet, isteğe bağlı ad, üst toplayıcı ve her toplayıcının altına açılacak sanal hesap sayısı (boşsa sanal hesap açılmaz).
  - Çıktı: toplayıcı kimliği, adı, açılış tarihi, sanal hesap sayısı.
- **Ad güncelleme:** Sanal hesapta ve toplayıcıda yalnızca ad değiştirilebilir.
- **Kapama:** Sanal hesap ve toplayıcı ayrı ayrı kapatılır.
- **Listeleme:** Sanal hesaplar ana hesaba ya da toplayıcıya göre, toplayıcılar ana hesaba göre listelenir; sayfa başına 20–100 kayıt döner. Toplayıcı listesinde ad, üst toplayıcı, açılış tarihi ve bağlı sanal hesap sayısı yer alır.
- **Hareket sorgulama:**
  - Girdi: sanal şube ve hesap no, başlangıç ve bitiş zamanı, sıralama (eskiden yeniye ya da tersi), tek seferde dönecek kayıt sayısı (en fazla 100), kaldığı yerden devam etmek için son kaydın zamanı. İsteğe bağlı olarak anlık veri göstergesi gönderilir.
  - Çıktı (her hareket için): işlem zamanı, kısa ve uzun açıklama, borç/alacak göstergesi, dekont no, işlem ana ve alt kodu, ilgili ürün kodu, hesap cüzdanı açıklaması, kaynak sistem, işlemi oluşturan şube ve kullanıcı.
  - Tutar, para birimi ve gönderen bilgisi (ad, IBAN, VKN/TCKN) için alan yok. Azami tarih aralığı belirtilmemiş.
- **Hata:** Yalnızca genel kodlar var (400 alan doğrulama, 401, 405, 429 limit aşımı, 500); iş hata kodu listesi yok.
- **Önceki kaynaktan (yeni dokümanda yer almıyor):**
  - Yalnızca tüzel müşteriler kullanabilir; şahıs firmaları kapsam dışı.
  - Ödeme İste, Garantili Ödeme ve QR ödemeleri sanal hesaba akmaz.
  - Toplayıcı kapanınca bağlı sanal hesaplar açık kalır.
  - Hesap bazında yetki şubeden veriliyor.
  - Bildirim yok.
- **Önceki bilgiden farklar:**
  - SWIFT ile yurt dışından gelen para da sanal hesaba gelebiliyor (önceki bilgide yalnızca havale, EFT ve FAST vardı).
  - Sanal hesaplar TL, USD ya da EUR olabiliyor.
  - Toplayıcı altında en fazla bir kademe alt toplayıcı olabiliyor (önceki "kademeli yapı kurulabilir" ifadesi sınırsız gibi okunuyordu).
  - Hareket sorgusunda tutar dönmüyor (önceki bilgide ve Excel'de tutar yazıyor; teyit bekliyor).

### 3.13 Ödeme takibi
- Ayrı bir API yok; ürün bazında sorgulama yapılır (THE, Ödeme İste, Garantili Ödeme, QR, EHÖ).
- Yurt dışı (SWIFT gpi tipi) takip bugün yok.

## 4. EHÖ ürün kartı – son içerik

**Tasarım**
- **Tasarım sistemi:** Kurumun varsayılanı olan CFA ARK Design System.
- **Yazı tipi:** Benton Sans BBVA.
- **Renkler:**
  - BBVA lacivert #004481
  - Koyu lacivert #072146
  - Açık mavi #5BBEFF ve #D4EDFC
  - Garanti yeşili #009242 (koyu ton #007535)
  - Zeminler #F4F5FB ve #E3E8F5
- **Logo:** Garanti BBVA logosu.
- **Detaylı kart:** 3 sayfa, dikey A4.
- **Özet kart:** Tek sayfa, yatay A4; üç sütun (sol lacivert panel, orta ve sağ metin sütunları). Sağdaki iki sütun lacivert kutuya göre dikeyde ortalanır.
- **API Portal bağlantısı:** "Uygulama Oluşturulur" adımının sonunda tıklanabilir "API Portal'a git ↗". Adres: https://developers.garantibbva.com.tr. Yeni portal farklı adreste yayına girerse güncellenecek.

### 4.1 Detaylı kart – Sayfa 1
- **Etiket:** Nakit Yönetimi API
- **Başlık:** EHÖ API – Elektronik Hesap Özeti
- **EHÖ API Nedir?** Müşterilerin Garanti BBVA hesaplarındaki bakiye ve hesap hareketlerini, ekstre indirmeden ve İnternet Şube'ye girmeden kendi ERP ya da muhasebe programlarında görüntülemesini sağlar. Firma, hesap hareketlerindeki işlem açıklaması, gönderenin adı, VKN/TCKN ve IBAN bilgilerini kullanarak tahsilatları kendi müşteri kayıtlarıyla otomatik olarak eşleştirebilir.
- **Akış görseli (iki yönlü oklar):** Garanti BBVA – Müşterinin Garanti BBVA Hesapları ⇄ Bağlantı – EHÖ API Entegrasyonu ⇄ Firma – ERP Programı
- **Ne İçin Kullanılır?**
  - Bakiye ve nakit durumunu ERP'de anlık görüntüleme
  - Gelen ödemeleri gönderenle otomatik eşleştirme
  - Muhasebe kayıtlarını ekstre beklemeden güncel tutma
  - Tahsilatların kimden geldiğini işlem açıklamasıyla birlikte görme
- **Hangi Müşterilere Hitap Eder?**
  - ERP ya da muhasebe programı kullanan Kurumsal, Ticari ve KOBİ segmentindeki firmalar
  - Gün içerisinde çok sayıda tahsilat alan ve birden fazla hesabı olan firmalar
  - Dağıtım, perakende, e-ticaret, dijital platform, lojistik, eğitim, sağlık ve gayrimenkul sektörleri ile holdingler

### 4.2 Detaylı kart – Sayfa 2
**API Aracılığıyla Sağladığımız Bilgiler**

- **Hesap Bilgileri:**
  - Bakiye, bloke tutar ve kullanılabilir bakiye
  - KMH limiti ve KMH dahil kullanılabilir tutar
  - Hesap türü (vadeli/vadesiz, TL/döviz), para birimi ve IBAN
  - Son hareket tarihi ve hesabın durumu
- **Hesap Hareketleri:**
  - İşlem tarihi, valör tarihi, tutar ve işlem sonrası bakiye
  - Paranın giriş mi çıkış mı olduğu ve işlem açıklaması
  - İşlemin türü: havale, EFT, toplu ödeme, maaş, masraf, döviz işlemi
  - Karşı tarafın adı ya da unvanı, VKN/TCKN'si ve IBAN'ı
  - Firmanın kendi gönderdiği ödemelerde verdiği referans numarası
  - Geri dönen EFT'lerde ret nedeni
  - Döviz tipi ve yurt dışından gelen ödemelerde gönderen bilgisi
  - Ödeme İste, Garantili Ödeme ve Hesaptan Öde ile gelen tahsilatların ayrımı
- **Örnek Kullanım: Online Oyun Platformu**
  - Oyuncular, oyun hesaplarına para yüklemek için oyun firmasının hesabına havale ya da EFT yapıyor.
  - **Önce:** Gelen her ödemenin hangi oyuncuya ait olduğu elle kontrol ediliyor, oyun parası oyuncunun hesabına gecikmeli yükleniyordu.
  - **EHÖ API ile:** Firma, gelen ödemeyi gönderen bilgisiyle (ad, TCKN, IBAN, açıklama) kendi sisteminde görüntülüyor ve ilgili oyuncunun oyun hesabıyla otomatik eşleştiriyor. Eşleşmenin ardından yüklenen tutar, oyuncunun ekranında oyun parası olarak görünüyor.
  - **Sonuç:** Oyuncu yüklediği parayı kısa sürede oyunda görüyor; firma elle kontrol yükünden kurtuluyor.

### 4.3 Detaylı kart – Sayfa 3: Müşteriyle Görüşmede
- **Müşteriye Sorulabilecek Sorular**
  - Banka hareketlerini muhasebe programınıza nasıl aktarıyorsunuz?
  - Ekstre indirip muhasebeye işlemek için ekibinizde ayrıca zaman ayrılıyor mu?
  - Hesap bakiyelerinizi ve nakit durumunuzu anlık olarak takip edebiliyor musunuz?
- **Nasıl Başlanır?**
  1. **Uygulama Oluşturulur:** Firma ya da yazılım sağlayıcısı API Portal'a kayıt olduktan sonra uygulamasını oluşturur ve Client ID alır. (API Portal'a git ↗)
  2. **API Bağlanır:** Firma, Kurumsal İnternet Şube'de Başvurular > Nakit Yönetimi > Elektronik Hesap Özeti menüsünden API Portal'da oluşturduğu Client ID'sini girer ve hesaplarını seçer; hesap tanımlama (enrollment) ve erişim izni (consent) adımlarını tamamlar.
  3. **Entegrasyon Yapılır:** Entegrasyonu bir entegratör, yani firmanın ERP ya da muhasebe programını sağlayan yazılım firması yapacaksa, firma oluşan Consent ID'yi bu firmayla paylaşır; bağlantıyı ve testleri entegratör yapar. Firma entegrasyonu kendi yazılım ekibiyle yapacaksa, ekip bu Consent ID ile test ortamında testleri yapar ve başarılı testlerin ardından entegrasyonu tamamlar.
- **Bilinmesi Gerekenler**
  - Firma, kendi hesaplarına ait bilgileri görüntüleyebilir.
  - Hareketler bir sorguda en fazla 30 günlük aralık için alınabilir.
  - Entegrasyon için firmanın ya da ERP sağlayıcısının yazılım desteği gerekir.
- **Sık Sorulan Sorular**
  - **"Yazılım ekibimiz yok."** Entegrasyon, ERP sağlayıcısı (örneğin Logo) üzerinden yapılabilir.
  - **"Zaten ekstre alıyoruz."** EHÖ API ile hareketler ayrıntılı bilgiyle doğrudan ERP'de görüntülenir; ekstre indirmeye gerek kalmaz.
- **Teknik Terimler**
  - **API (Application Programming Interface):** Banka ile firmanın programı arasındaki güvenli bağlantı.
  - **ERP:** Firmanın muhasebe ve ticari işlerini yürüttüğü program (örneğin Logo, SAP).
  - **Ön muhasebe programı:** Küçük işletmelerin fatura ve cari işlerini yürüttüğü basit program.
  - **Program sağlayıcısı:** Firmanın ERP ya da muhasebe programını geliştiren yazılım firması.
  - **API Portal:** API'lerin incelendiği ve uygulama oluşturulduğu site.
  - **Client ID:** Firmanın uygulamasına verilen kimlik numarası.
  - **Enrollment:** Hesapların API kullanımına tanımlanması.
  - **Consent:** Firmanın hesap bilgilerine erişim için verdiği izin.
  - **Consent ID:** Firmanın Client ID girişini yapıp ilgili adımları tamamladıktan sonra aldığı, kendine özel entegrasyon anahtarı.
  - **Entegratör:** Firma adına bankayla bağlantıyı kuran yazılım firması (genellikle ERP ya da muhasebe programı sağlayıcısı).
  - **Test ortamı:** Entegrasyonun gerçek işlem olmadan denendiği ortam.
- **Alt satır:** Birlikte Önerilebilecek API'ler: Sanal Hesap · Toplu Havale/EFT · Ödeme İste

### 4.4 Özet kart (tek sayfa, yatay) – detaylı karttan farkları
- **Ortak içerik:** Tanım, akış, "Ne İçin Kullanılır?", "Hangi Müşterilere Hitap Eder?", sorular ve "Uygulama Oluşturulur" ile "Entegrasyon Yapılır" adımları detaylı kartla aynı.
- **API Aracılığıyla Sağladığımız Bilgiler (etiketler):** Bakiye ve kullanılabilir bakiye · Bloke tutar · KMH limiti · Hesap türü ve IBAN · Tarih, valör ve tutar · İşlem açıklaması · Gönderen adı, VKN/TCKN, IBAN · İşlem türü · Referans numarası · EFT ret nedeni · Döviz tipi
- **Örnek Kullanım (tek cümle):** Oyuncuların havale ya da EFT ile yüklediği para, gönderen bilgisiyle ilgili oyun hesabıyla otomatik eşleşir; yüklenen tutar kısa sürede oyunda oyun parası olarak görünür.
- **API Bağlanır (özet):** Kurumsal İnternet Şube'de Başvurular > Nakit Yönetimi > Elektronik Hesap Özeti menüsünden API Portal'da oluşturulan Client ID girilir ve hesaplar seçilir; hesap tanımlama (enrollment) ve erişim izni (consent) tamamlanır.
- **Teknik Terimler:** Ön muhasebe programı ve Program sağlayıcısı yok (kullanıcı kararı); diğer 9 terim aynı.
- **Özet kartta olmayan bölümler:** Bilinmesi Gerekenler ve Sık Sorulan Sorular.

### 4.5 Kartla ilgili kalıcı kararlar
- Online oyun örneği kalıyor; alternatif sektör örnekleri reddedildi.
- İletişim bölümü ve ön koşul satırı kaldırıldı.
- "Kısaca" ifadesi kullanılmıyor; "carisine kapatmak" yerine "gönderenle eşleştirme" deniyor.
- Booklet'te iç bilgiler ve açık konular yer almaz.

## 5. Açık konular (dokümanlarda yer almayan ya da teyit bekleyen bilgiler)

**Genel**
- Yeni API Portal adresi (kartlardaki bağlantı için)

**Ödeme İste**
- Platform (B2B2B) kullanımında MCC tanımı ve imza anahtarı yönetimi
- Borçlu tüzel olduğunda talebin Kurumsal İnternet Şube'de gösterilip gösterilmediği
- Referans numarası uzunluğu (alan tanımında hem 36 hem 41 karakter yazıyor)
- Hangi durumda havaleye düştüğü
- Tutar ve adet sınırları

**EHÖ**
- Sınıflandırma ve işlem kategori kodlarının tam listesi (Ödeme İste, Garantili Ödeme ve Hesaptan Öde ayrımı hangi kodla?)
- Geriye dönük sorgu süresi
- Hareketlerin yansıma hızı
- Çağrı limitleri
- Hesap durumu kodları
- Bir Consent ID ile grup şirketlerinin hesaplarının görülüp görülemeyeceği

**THE**
- Anlık ödemede vade tarihi kuralı (alan tanımı ile 0426 kodu çelişiyor)
- Silme servisinin durum kodu listesi (DTS kodlarıyla aynı)
- Parti başına kayıt sınırı
- Onay akışı
- Kesim saatleri
- Alıcıya e-posta bilgilendirmesi
- IBAN doğrulamanın diğer bankalarda canlı teyidi

**Garantili Ödeme**
- Onay akışının yeri ve kimin onayladığı
- İnternet Şube başvuru adımları
- İskontoda istenen TCKN'nin kime ait olduğu
- Tutar ve limit değerleri
- "Belge onayı bekleniyor" durumunun anlamı (talep detayı durum listesinde yok)

**TFS**
- Durum, alt durum ve işlem durumu kodları
- Alıcı firma ve tedarikçinin rolleri
- Yetki akışı (başvuru menüsü teyit edildi)
- İşlem, belge ve fatura tipi kod listeleri
- Faiz oranının kaynağı

**Limit API**
- Durum ve ret kodları
- Zorunlu alanlar
- Limitin hangi ürün için olduğu
- Kullandırım
- Müşteri rızası
- Mobil ve web bağlantılarının işlevi

**Fiyatlama API**
- Marka/model ve sıfır/ikinci el kod listeleri
- Ürün oranları genel mi, anlaşmalı mı
- Hesaplamanın bağlayıcılığı ve geçerlilik süresi
- Toplam geri ödemenin içeriği (masraf, BSMV, KKDF)
- "Sigortalı" bilgisinin anlamı
- Müşteri rızası
- Başvuru ve kullandırımla bağlantısı

**Araç Kredi Kullanım Durumu**
- İstek filtreleri ve sayfalama
- Yanıt kodları
- "Müşteri olmayanlar" ifadesinin anlamı

**Hesaptan Öde (QR)**
- Durum sorgulamada dönen durum değerleri
- İade ve bloke çözme alan tanımları
- Kurum tanımı ve başvuru yolu
- Ödeyenin bankası ve TR QR
- Bloke süresi

**Sanal Hesap**
- Hareketlerde tutar, para birimi ve gönderen bilgisi: bu servisten dönmüyor. Ana hesabın EHÖ hareketlerinden mi alınacağı ve EHÖ'de sanal hesabın ayırt edilip edilmediği
- Menü yolu: tanım yönetim ekranının Garantili Ödemeler altında olup olmadığı; başvuru menüsünün adı ("Sanal Hesap API" ya da "Sanal Hesap API Kurum Tanımı")
- Hareket sorgusunda azami tarih aralığı ve iş hata kodları
- Hesap bazında yetki teyidi
- Ekteki use case tablolarına henüz işlenmeyen Sanal Hesap değişiklikleri: SWIFT, döviz (TL, USD, EUR), tek kademe alt toplayıcı ve tek istekte en fazla 20 sanal hesap / 5 toplayıcı. Güncel bilgi 3.12'de.

---

## Ek – Use case ve kabiliyet tabloları (bugün kullanılabilir 10 API)

Hücre içindeki satır sonları `<br>` ile gösterilir. Numaralar: T tekil kullanım, Ç çoğul kullanım.

### E.1 Okuma rehberi

| Başlık | Açıklama |
|---|---|
| Amaç | Garanti BBVA'nın Embedded Finance (EmFi) API'lerini, API'yi hiç bilmeyen birinin anlayacağı dille ve gerçek kullanım örnekleriyle anlatmak. Dosya, RM'lerin portföylerine API'leri anlatıp pazarlarken kullanacağı API booklet'inin kaynağıdır. |
| Kimin için | Sahadaki RM'ler, satış ve ürün ekipleri; API'leri müşteriye anlatacak herkes. |
| Kapsam | Yalnızca tüzel müşteriler: Kurumsal, Ticari ve KOBİ. |
| API Özeti | Her API için tek satırlık özet: ne işe yarar, müşteriye faydası, kime önerilir, müşteriye sorulabilecek sorular, ön koşullar, durum ve ilgili use case'ler. Booklet'teki API sayfalarının kaynağı. |
| Tekil Kullanım | Her API'nin tek başına çözdüğü iş problemleri; her satırda bir use case ve somut bir örnek. |
| Çoğul Kullanım | Birden fazla API'nin birlikte kurduğu uçtan uca çözümler; temalara göre gruplu. |
| API Kabiliyet Rehberi | Her API'nin servisleri, firmanın gönderdiği ve aldığı bilgiler, kurallar ve kavramlar sözlüğü; müşteriden gelen ayrıntılı sorulara cevap vermek için. |
| Model: B2B | Firma API'yi kendi işi için kendi sistemine (ERP, muhasebe programı, e-ticaret sitesi) bağlar. |
| Model: B2B2B | Bir platform (pazaryeri, ön muhasebe programı, ERP sağlayıcısı) API'yi kendi tüzel kullanıcılarına sunar; banka platform üzerinden çok sayıda firmaya ulaşır. |
| Segment | Use case'in uygun olduğu segmentler, büyükten küçüğe: Kurumsal, Ticari, KOBİ. |
| Statü / Durum | Aktif: kullanılabilir. Kısmi: bir kısıtla çalışıyor (örneğin yalnızca Garanti BBVA müşterileri arasında). Portalda var: katalogda yer alıyor, kullanımı sınırlı. Canlıda değil ya da Yeniden geliştirilecek: bugün satılamaz. |

### E.2 API Özeti

| API | Bir cümlede | Müşteriye faydası | Kime önerilir | Müşteriye sorulabilecek sorular | Ön koşullar ve sınırlar | Durum | İlgili use case'ler |
|---|---|---|---|---|---|---|---|
| EHÖ (Hesap Bilgisi + Hesap Hareketleri) | Firmanın Garanti BBVA hesaplarındaki bakiyeyi ve para giriş-çıkışlarını kendi muhasebe ya da ERP programına otomatik getirir. | Ekstre indirip elle işleme işi biter. Tahsilatlar kimden ve ne için geldiği bilgisiyle otomatik kaydedilir; nakit durumu anlık görülür. | Çok sayıda tahsilatı ya da hesabı olan, ERP veya ön muhasebe programı kullanan firmalar; muhasebe ekibi ekstre işlemeye zaman ayıran firmalar; ön muhasebe programı sağlayıcıları. | Hesap hareketlerini muhasebeye nasıl aktarıyorsunuz? Günde kaç tahsilat elle eşleştiriliyor? Hangi ERP ya da muhasebe programını kullanıyorsunuz? | Enrollment ve consent: firma hesaplarını İnternet Şube'den API kullanımına kaydeder ve izin verir; ERP tarafında entegrasyon gerekir. Firma yalnızca kendi hesaplarını görür. | Aktif | Tekil: T-01 – T-04<br>Çoğul: Ç-01, Ç-02, Ç-03, Ç-04, Ç-05, Ç-06, Ç-07, Ç-08, Ç-09, Ç-10, Ç-11, Ç-12, Ç-13, Ç-14, Ç-15, Ç-16, Ç-17, Ç-18, Ç-19, Ç-20, Ç-21, Ç-22, Ç-23, Ç-24, Ç-25, Ç-27, Ç-29 |
| Sanal Hesap | Her müşteriye ya da bayiye ayrı IBAN verir; gelen para firmanın ana hesabında toplanır, kimin ödediği IBAN'dan anlaşılır. | Tahsilatı müşteriyle eşleştirme işi ortadan kalkar; müşteri açıklama yazmasa da ödeme doğru cariye düşer. Yeni müşteriye IBAN anında verilir. | Çok sayıda müşteriden düzenli havale alan firmalar: distribütör, toptancı, site ve AVM yönetimi, enerji ve telekom, kiralama, eğitim kurumları. | Havaleyle gelen tahsilatın hangi müşteriye ait olduğunu nasıl buluyorsunuz? Açıklamasız ya da eksik açıklamalı ödeme geliyor mu? | Yalnızca tüzel firmalar; şahıs firması kullanamaz. Sanal hesaba yalnızca havale, EFT ve FAST gelir; Ödeme İste, Garantili Ödeme ve QR ödemeleri gelmez. | Aktif (Q3.26'dan itibaren) | Tekil: T-05 – T-08<br>Çoğul: Ç-08, Ç-09, Ç-13, Ç-15, Ç-16, Ç-17, Ç-18, Ç-20 |
| THE (Toplu Havale/EFT) + IBAN Doğrulama | Firmanın tedarikçi, taşeron ve diğer ödemelerini ERP'den tek seferde bankaya göndermesini ve alıcının IBAN'ını ödemeden önce doğrulamasını sağlar. | Ödemeler tek tek girilmez. Yanlış hesaba para gitme riski azalır. Hangi ödemenin çıktığı, hangisinin neden çıkmadığı sistemde görülür. | Düzenli ve çok sayıda ödeme yapan firmalar: tedarikçi ve taşeron ödemesi, hak ediş, prim, iade; bordro ve ön muhasebe yazılımları. | Ayda kaç ödeme yapıyorsunuz, ödemeler nasıl giriliyor? Yanlış hesaba ödeme ya da geri dönen ödeme yaşadınız mı? | İnternet Şube'den başvuru; ödemeler firma yetkilisinin dijital onayıyla çıkar. EFT yalnızca TL; döviz havale yalnızca Garanti BBVA hesaplarına. | Aktif; IBAN doğrulama 2026'dan itibaren | Tekil: T-09 – T-11<br>Çoğul: Ç-01, Ç-02, Ç-04, Ç-05, Ç-06, Ç-07, Ç-12, Ç-13, Ç-14, Ç-15, Ç-16, Ç-18, Ç-19, Ç-20, Ç-21, Ç-25, Ç-29 |
| Ödeme İste | Firma müşterisine dijital ödeme talebi gönderir; müşteri kendi bankasının uygulamasında onaylayıp öder. | Her bankadaki müşteriden kartsız ve hızlı tahsilat. Vade, kısmi ödeme ve erteleme seçenekleri sunulabilir; IBAN paylaşma ve ödeme hatırlatma yükü azalır. | Müşterisinden ya da abonesinden düzenli tahsilat yapan firmalar: enerji, telekom, sigorta, eğitim, kira, e-ticaret; bayisinden tahsilat yapan üreticiler. | Müşterileriniz size nasıl ödüyor? Geciken ödemeleri nasıl takip ediyorsunuz? Kartsız bir tahsilat yöntemi arıyor musunuz? | İnternet Şube'den kurum kodu (MCC) bazında tanım ve güvenli mesajlaşma için teknik kurulum gerekir. Sonuç bildirimi gelmez, firma sorgular. Yalnızca TL. | Aktif | Tekil: T-12 – T-17<br>Çoğul: Ç-03, Ç-08, Ç-10, Ç-11, Ç-13, Ç-14, Ç-17, Ç-18, Ç-19, Ç-24, Ç-27, Ç-29 |
| Hesaptan Öde (QR) | Müşteri, siparişine özel QR'ı mobil bankacılıkla okutup kartsız olarak doğrudan hesabından öder. | Kart altyapısı olmadan hesaptan anında tahsilat. Ödeme, stok ya da hizmet teyidine kadar bloke tutulabilir; iade aynı akışla yapılır. | E-ticaret siteleri, restoranlar, teslimatta tahsilat yapan dağıtım ve lojistik firmaları, bayisinden peşin tahsilat yapan üreticiler. | Müşterileriniz online ya da teslimatta nasıl ödüyor? Ürünü teyit etmeden önce ödemeyi güvenceye almak sizin için önemli mi? | Şimdilik yalnızca ödeyen tarafın Garanti BBVA müşterisi olduğu ödemeler; firmanın bankada tahsilat kurumu olarak tanımlanması gerekir. | Kısmi; tüm bankalara açılması ortak QR (TR QR) geçişine bağlı | Tekil: T-18 – T-22<br>Çoğul: Ç-09, Ç-10, Ç-12, Ç-15, Ç-16, Ç-17, Ç-19, Ç-22, Ç-29 |
| Garantili Ödeme | Çek yerine, vadesinde ödemesi banka garantisinde olan dijital vadeli ödeme. | Alıcı vadeli alır, satıcı ödemeyi garanti altında bekler. Satıcı alacağını vadeden önce nakde çevirebilir ya da kendi tedarikçisine devredebilir; çek basma, taşıma ve karşılıksız çek riski ortadan kalkar. | Çekle çalışan ticari zincirler: toptan ticaret, gıda, yapı malzemesi, tekstil, inşaat; tedarikçi-alıcı ilişkisi güçlü KOBİ ve ticari firmalar. | Tedarikçilerinize ya da müşterilerinizden çekle mi çalışıyorsunuz? Karşılıksız çek ya da geciken tahsilat yaşıyor musunuz? | İki tarafın da Garanti BBVA müşterisi olması gerekir; TL ve en fazla 1 yıl vade. İşlem başlatırken mobil sözleşme onayı ve İnternet Şube'den API kaydı gerekir. | Aktif | Tekil: T-23 – T-27<br>Çoğul: Ç-03, Ç-05, Ç-23, Ç-24, Ç-29 |
| TFS (Tedarikçi Finansmanı) | Büyük alıcının onayladığı tedarikçi faturalarını, tedarikçinin vadeden önce nakde çevirebilmesini sağlar. | Tedarikçi nakde erken ulaşır, alıcı vadesini korur ve tedarik zincirini güçlendirir. Süreç ERP'den otomatik yürür; tedarikçi maliyeti önceden görür. | Çok sayıda tedarikçisi olan büyük alıcılar (perakende, hazır giyim, otomotiv, beyaz eşya, gıda) ve onların tedarikçileri. | Tedarikçileriniz erken ödeme ya da vade kısaltma talep ediyor mu? Tedarikçi faturalarını nasıl onaylıyorsunuz? | Bankanın alıcı firma ve tedarikçiler için limit tanımlaması gerekir; tedarikçi tüzel ya da şahıs firması olmalı. | Aktif (2026'dan itibaren) | Tekil: T-28 – T-29<br>Çoğul: Ç-04, Ç-20, Ç-25 |
| Fiyatlama API (Ticari Krediler Fiyatlama) | Platform ya da bayi, Garanti BBVA'nın ticari kredi fiyatını kendi ekranında gösterir. | Müşteri finansman seçeneğini satın alma anında görür. Anlaşmalı kredi faizleri listelenir; araç için kişiye özel taksit anında hesaplanır. | Araç bayileri ve markaları, araç ilan siteleri, bankayla kredi anlaşması olan pazaryerleri ve B2B platformlar. | Müşterilerinize satış anında finansman seçeneği sunuyor musunuz? Kredi teklifini kendi ekranınızda göstermek ister misiniz? | Destek hizmetleri sözleşmesi ve talep gerekir. Kişiye özel fiyat bugün yalnızca taşıt kredisinde. | Aktif | Tekil: T-30 – T-33<br>Çoğul: Ç-26, Ç-28 |
| Limit API (Limit Başvuru ve Durum) | Platform, kullanıcısı olan firmaya Garanti BBVA'dan alabileceği ön onaylı ticari kredi limitini anında gösterir. | Firma bankaya gitmeden kredi limitini öğrenir ve kullandırım ekranına geçer; platform satışını finansmanla destekler. | Pazaryerleri, ön muhasebe ve ERP programları, üreticilerin bayi portalları, B2B sipariş platformları. | Kullanıcılarınız ya da bayileriniz finansmana ihtiyaç duyuyor mu? Platformunuzda kredi teklifi sunmak ister misiniz? | Kullanıcının Garanti BBVA müşterisi olması gerekmez; bireysel kullanıcılar için değil. Kredi kullandırımı Garanti BBVA kanallarında tamamlanır. | Aktif | Tekil: T-34 – T-37<br>Çoğul: Ç-21, Ç-22, Ç-23, Ç-26, Ç-27, Ç-28, Ç-29 |
| Araç Kredi Kullanım Durumu | Bayi, müşterisinin taşıt kredisinin kullandırılıp kullandırılmadığını ve aracın rehin kaydını kendi sisteminden görür. | Bayi ödemenin geldiğinden emin olarak aracı hızlı teslim eder; bankayı arayıp sorma ihtiyacı kalmaz. | Ticari araç satan bayiler ve markalar. | Kredili satışlarda kredinin kullandırıldığını nasıl takip ediyorsunuz? | Taşıt kredisi akışıyla (Fiyatlama ve Limit API) birlikte kullanılır. | Portalda var | Çoğul: Ç-28 |

### E.3 Tekil Kullanım

Tanım ve Statü her API başlığının altında bir kez yazılmıştır.

#### EHÖ (Hesap Bilgisi + Hesap Hareketleri)

**Tanım:** Firmanın Garanti BBVA'daki kendi hesaplarını kendi sistemine bağlar. Hesap Bilgisi servisi bakiye, bloke tutar, kullanılabilir bakiye, KMH limiti ve KMH dahil kullanılabilir tutarı verir. Hesap Hareketleri servisi seçilen tarih aralığındaki para giriş ve çıkışlarını verir (sorgu başına en fazla 30 gün). Her harekette tutar, açıklama, karşı tarafın adı, VKN/TCKN'si ve IBAN'ı, işlemin türü (havale, EFT, THE, maaş, DTS, masraf, döviz) gelir. THE ve maaş ödemelerinde firmanın kendi referansı, DTS'de ilgili fatura, reddedilen EFT'lerde ret nedeni, döviz işlemlerinde kur da döner. Ödeme İste, Garantili Ödeme ve Hesaptan Öde ile gelen tahsilatlar da harekete eklenen ek bilgilerle (zenginleştirme) ayırt edilir. Firma yalnızca kendi hesaplarını görebilir. Hizmet, banka ile firma sistemi arasındaki doğrudan bağlantı (H2H) üzerinden de sunuluyor.

**Statü:** Aktif. Enrollment ve consent ile kullanılır

| No | Use case | Model | Segment | Hedef müşteri ve sektörler |
|---|---|---|---|---|
| T-01 | ERP'ye bakiye ve hareket akışı, otomatik mutabakat<br>Firma bakiyesini ve hareketlerini İnternet Şube'ye girmeden muhasebe programında görür; tahsilat ve ödemeler karşı taraf bilgisiyle cari hesaplara otomatik kapanır.<br>Örnek: Bir distribütör gün içinde gelen yüzlerce havaleyi ERP'sinde doğru müşterinin cari hesabına otomatik kapatır. | B2B | Kurumsal, Ticari | ERP kullanan, işlem hacmi yüksek firmalar: perakende, dağıtım, lojistik, e-ticaret |
| T-02 | Ön muhasebe programında KOBİ'nin banka hareketlerini görmesi<br>KOBİ, kullandığı ön muhasebe ya da e-fatura programında banka hesabını izler; gelen ve giden paralar faturalarla eşleşir.<br>Örnek: Bir KOBİ, müşterisinin havalesinin hangi faturaya karşılık geldiğini ön muhasebe programında otomatik görür. | B2B2B | KOBİ | Ön muhasebe, e-fatura ve e-defter yazılım sağlayıcıları |
| T-03 | Grup şirketlerinde günlük nakit pozisyonu<br>Hazine birimi, grup şirketlerinin tüm hesaplarındaki kullanılabilir bakiyeyi ve KMH limitini tek ekranda görür, günlük ödeme ve fon planını buna göre yapar.<br>Örnek: Bir holding sabah tüm şirketlerinin bakiyesini görüp gün içindeki ödemeleri hangi hesaptan yapacağını belirler. | B2B | Kurumsal | Holdingler, grup şirketleri, hazine yazılımı (TMS) kullanan firmalar |
| T-04 | Döviz işlemlerinin ve yurt dışı tahsilatların otomatik kaydı<br>İhracatçı, yurt dışından gelen ödemeleri gönderen bilgisiyle, döviz işlemlerini kuruyla birlikte muhasebe sistemine otomatik alır.<br>Örnek: Bir tekstil ihracatçısı Avrupa'dan gelen EUR ödemesini müşterisine ve işlem kuruna göre otomatik kaydeder. | B2B | Kurumsal, Ticari | İhracatçılar, döviz hesabıyla çalışan firmalar |

#### Sanal Hesap

**Tanım:** Firmanın her müşterisine ya da bayisine özel bir hesap numarası (IBAN) vermesini sağlar. Sanal hesap yalnızca para girişi içindir; gelen para firmanın ana hesabına geçer, sanal hesaptan para çıkışı yapılmaz. Firma API ile tek seferde en fazla 20 sanal hesap açar; IBAN anında döner, böylece yeni bir müşteriye ya da bayiye hemen IBAN verilebilir. Sanal hesaplar Toplayıcı Sanal Hesap altında gruplanabilir (örneğin bölge ya da bayi grubu); toplayıcılar birbirine bağlanarak kademeli bir yapı kurulabilir, toplayıcının kendi IBAN'ı yoktur. Firma sanal hesap ve toplayıcıları listeler, adlarını günceller, kapatır; her sanal hesabın hareketlerini (açıklama, işlem zamanı, tutar) tarih aralığına göre sorgular.

**Statü:** Aktif (Q3.26'da canlıya çıktı). Yalnızca tüzel müşteriler kullanabilir; şahıs firmaları kapsam dışı. Hesaplar İnternet Şube'den API kullanımına kaydedilir; hesap bazında yetki şubeden veriliyor. Sanal hesaba yalnızca ana hesaplardan para gelebiliyor; Garantili Ödeme, Ödeme İste ve Hesaptan Öde (QR) ödemeleri sanal hesaba akmıyor.

| No | Use case | Model | Segment | Hedef müşteri ve sektörler |
|---|---|---|---|---|
| T-05 | Müşteri ve bayi bazlı sanal IBAN ile tahsilat ayrıştırma<br>Firma her müşterisine ya da bayisine ayrı sanal IBAN verir; gelen paranın kimden geldiği açıklama aranmadan anlaşılır.<br>Örnek: Bir toptancı 2.000 bakkala ayrı IBAN verir; ödemeler açıklama yazılmasa da doğru cari hesaba düşer. | B2B | Kurumsal, Ticari | Distribütörler, toptancılar, FMCG ve ilaç dağıtım firmaları |
| T-06 | Kira, aidat ve konut taksiti tahsilatı<br>Gayrimenkul firması her kiracıya, daireye ya da konut alıcısına ayrı sanal IBAN verir; kimin ödediği, kimin ödemediği anında görülür.<br>Örnek: Bir site yönetim şirketi 800 dairenin aidatını daire bazlı sanal IBAN'larla toplar. | B2B | Kurumsal, Ticari | Site ve tesis yönetim şirketleri, gayrimenkul geliştiriciler, GYO'lar, özel okullar |
| T-07 | Yeni müşteri kaydında anında sanal IBAN<br>Firma yeni bir müşteri ya da bayi tanımladığında, firmanın sistemi API üzerinden otomatik olarak sanal hesap açar; IBAN anında döner ve faturaya, sözleşmeye ya da müşteri paneline otomatik yazılır.<br>Örnek: Bir enerji tedarikçisi yeni kurumsal abonesini kaydettiği anda aboneye özel IBAN'ı ilk faturasına yazar. | B2B | Kurumsal, Ticari | Sürekli yeni müşteri ya da bayi kazanan firmalar: enerji ve telekom tedarikçileri, distribütörler, kiralama şirketleri |
| T-08 | Bölge ve bayi grubu bazında tahsilat takibi<br>Firma, müşterilerine açtığı sanal hesapları bölge, şube ya da bayi grubuna göre toplayıcı hesaplar altında gruplar. Böylece tahsilatı hem müşteri bazında hem de grup bazında izleyip raporlayabilir.<br>Örnek: Bir ilaç deposu, eczanelere verdiği sanal IBAN'ları il bazında gruplar ve her ilin tahsilatını ayrı ayrı izler. | B2B | Kurumsal, Ticari | Geniş müşteri ve bayi ağı olan, bölge bazında yönetilen firmalar: ilaç ve FMCG dağıtımı, akaryakıt, otomotiv yan sanayi |

#### THE (Toplu Havale/EFT) + IBAN Doğrulama

**Tanım:** Firmanın ödemelerini kendi sisteminden bankaya göndermesini sağlar. Ödeme Transferi servisi tek ya da çok sayıda havale/EFT/FAST emrini anlık ya da ileri tarihli oluşturur; alıcı IBAN, kolay adres (Kolas: telefon, e-posta, VKN, TCKN) veya şube-hesap numarasıyla tanımlanır. Her emre ödeme amacı (kira, çalışan, ticari, eğitim, aidat vb.), işlem açıklaması ve dekont açıklaması eklenebilir. EFT yalnızca TL'dir; havalelerde (yalnızca Garanti BBVA hesaplarına) TL, USD ve EUR kullanılabilir, TL hesaptan kur çevrimiyle döviz de gönderilebilir. Durum Sorgulama her emrin sonucunu (ödendi, yetersiz bakiye, iade edildi, iptal) FAST/EFT referans numarası ve ödeme zamanıyla birlikte verir. Silme servisi henüz gerçekleşmemiş emirleri iptal eder. IBAN Doğrulama, ödemeden önce IBAN'ın ilgili kişiye (TCKN) ya da firmaya (VKN) ait olup olmadığını kontrol eder. API'den gönderilen emirler, firmanın yetkilisi dijital olarak onayladığında çıkar; API'de şube onaylı yapı yoktur. Hizmet, doğrudan bağlantı (H2H) ve dosya yükleme yoluyla da sunuluyor.

**Statü:** Aktif. IBAN doğrulama 2026'dan itibaren sunuluyor. Başvuru İnternet Şube'den (Başvuru > Nakit Yönetimi API, ürün tipi Toplu Havale EFT), firma bazında yapılır. Firma tanımı varsa bir yazılım firması ya da platform, firma adına emir gönderebilir. API'de onay yapısı yalnızca dijital onaydır.

| No | Use case | Model | Segment | Hedef müşteri ve sektörler |
|---|---|---|---|---|
| T-09 | ERP'den toplu ödeme talimatı<br>Firma tedarikçi, hak ediş ve kira ödemelerini muhasebe programından tek seferde, anlık ya da ileri tarihli gönderir; her ödemenin durumunu izler.<br>Örnek: Bir inşaat firması ay sonunda 300 taşerona hak ediş ödemesini ERP'sinden tek seferde gönderir. | B2B | Kurumsal, Ticari | Toplu ödeme yapan firmalar: inşaat, perakende, sigorta, holdingler |
| T-10 | Pazaryerinde satıcı hak edişlerinin planlı ödenmesi<br>Pazaryeri, satıcılarına olan hak edişleri ileri tarihli emirlerle önceden tanımlar; ödeme günü emirler kendiliğinden çıkar.<br>Örnek: Bir pazaryeri haftalık satıcı ödemelerini pazartesi tanımlar, ödemeler perşembe otomatik çıkar. | B2B | Kurumsal, Ticari | Pazaryerleri, yemek ve kurye platformları, B2B ticaret platformları |
| T-11 | Ödeme öncesi ve tedarikçi kaydında IBAN teyidi<br>Firma para göndermeden ya da yeni tedarikçiyi sisteme kaydetmeden önce IBAN'ın ilgili firmaya (VKN) ya da kişiye (TCKN) ait olduğunu kontrol eder; yanlış kişiye ödeme ve dolandırıcılık riski azalır.<br>Örnek: Bir perakende zinciri yeni tedarikçisini kaydederken IBAN'ın tedarikçinin VKN'sine ait olduğunu doğrular. | B2B | Kurumsal, Ticari | Kira, sigorta ve toplu ödeme yapan firmalar; tedarikçi kaydı yapan satın alma birimleri |

#### Ödeme İste

**Tanım:** Firmanın karşı tarafa "şu tutarı öde" diye dijital ödeme talebi göndermesini sağlar. Talep borçlunun IBAN'ıyla ya da kolay adresle (Kolas: telefon, e-posta, VKN, TCKN) gönderilir; tutar yalnızca TL'dir. Talep en fazla 3 ay geçerli kalır, ödeme tarihi en fazla 6 ay sonrasına verilebilir, ödeme bu tarihten sonra en fazla 3 ay ertelenebilir; firma kısmi ve erken ödemeye izin verip vermeyeceğini seçer. Bankalar arası ortak altyapıdan (BKM) geçtiği için ödeyen taraf herhangi bir bankanın müşterisi olabilir; talebi kendi bankasının uygulamasında görür, onaylar ya da reddeder. Servisler: talep oluşturma, sorgulama, iptal; firma her talebe kendi referans numarasını verir ve talebi bu numarayla sorgular ya da iptal eder. Gönderilen talep değiştirilemez; ödemesi yapılmamış talep, borçlu kabul etmiş olsa bile iptal edilip yenisi gönderilebilir. Para, firmanın tanımda seçtiği alacak hesaplarına gelir. Dört ödeme modeli var: hemen kabul-hemen öde, sonra kabul-hemen öde, sonra kabul-sonra öde, hemen kabul-sonra öde. Bağlantıyı her zaman firma başlatır: banka API üzerinden firmaya bildirim göndermez, firma talebin sonucunu sorgulayarak öğrenir. Sorgulamada talebin durumu (bekliyor, kabul edildi, ödendi, iptal), ödeme zamanı, kabul edilen tutar ve iptal edildiyse nedeni (reddedildi, süresinde yanıtlanmadı vb.) döner.

**Statü:** Aktif. Kullanım için API sözleşmesi ve bankalar arası altyapıda (BKM) tanım gerekir. Tanım İnternet Şube'den firmanın kurum kodu (MCC) bazında yapılır (farklı sektör faaliyetleri için ayrı tanım); güvenlik için mesajlar dijital olarak imzalanır, firma tarafında teknik kurulum gerekir. API'de bildirim yok.

| No | Use case | Model | Segment | Hedef müşteri ve sektörler |
|---|---|---|---|---|
| T-12 | Abone faturasının Ödeme İste ile tahsili<br>Firma faturayı kestiğinde aboneye ödeme talebi gönderir; abone hangi bankada olursa olsun kendi uygulamasından onaylayıp öder.<br>Örnek: Bir elektrik dağıtım şirketi faturayı keser, aboneye ödeme talebi gider, abone talebi onaylayıp öder. | B2B (ödeyen bireysel olabilir) | Kurumsal, Ticari | Enerji, telekom, su ve doğalgaz dağıtım şirketleri |
| T-13 | Dijital platformlarda hesaptan tahsilat<br>Platform, kullanıcısından kart yerine ödeme talebiyle tahsilat yapar; kullanıcı onaylayınca para FAST ile gelir. | B2B (ödeyen bireysel olabilir) | Kurumsal, Ticari | Dijital platformlar, oyun ve abonelik uygulamaları, online satış platformları |
| T-14 | Bayi ve kurumsal müşteriden son ödeme tarihli tahsilat<br>Firma bayisine ödeme talebini son ödeme tarihiyle gönderir; bayi talebi kabul eder ve tarihe kadar öder, firma hangi bayinin ödediğini izler.<br>Örnek: Bir içecek üreticisi bayilerine aylık ekstrelerini ödeme talebi olarak gönderir. | B2B | Kurumsal, Ticari | Bayilerinden ve kurumsal müşterilerinden tahsilat yapan üretici ve distribütörler |
| T-15 | Sigorta primi ve üyelik aidatı tahsilatı<br>Firma dönemsel primleri ya da aidatları ödeme talebiyle ister; ödemeyenler anında görülür.<br>Örnek: Bir sigorta şirketi taksitli poliçelerin aylık primini ödeme talebiyle tahsil eder. | B2B (ödeyen bireysel olabilir) | Kurumsal, Ticari | Sigorta şirketleri ve acenteler, meslek odaları, spor kulüpleri, eğitim kurumları |
| T-16 | Yazılım ve SaaS aboneliklerinin yenileme tahsilatı<br>Yazılım firması, yıllık ya da aylık abonelik yenileme döneminde kurumsal müşterilerine son ödeme tarihli ödeme talebi gönderir; ödeyen müşterinin lisansı kesintisiz uzar, ödemeyenler için hatırlatma listesi çıkar.<br>Örnek: Bir muhasebe yazılımı firması binlerce KOBİ müşterisine yıllık lisans yenileme talebini tek seferde gönderir. | B2B | Kurumsal, Ticari | Yazılım, SaaS ve abonelik hizmeti veren firmalar |
| T-17 | Otel ve etkinlik rezervasyonlarında kapora tahsilatı<br>Otel ya da organizasyon firması, kurumsal müşterisinin grup rezervasyonu için kapora tutarında, belirli bir süre geçerli ödeme talebi gönderir; ödeme gelince rezervasyon kesinleşir, gelmezse talep süresi dolunca düşer.<br>Örnek: Bir otel, bir şirketin 80 kişilik toplantı organizasyonu için yüzde 30 kaporayı 5 gün geçerli ödeme talebiyle ister. | B2B | Kurumsal, Ticari | Oteller, kongre ve organizasyon firmaları, seyahat acenteleri |

#### Hesaptan Öde (QR)

**Tanım:** Müşterinin kartsız ve kredisiz, doğrudan banka hesabından ödeme yapmasını sağlar. Firma, sipariş ya da fatura numarası, tutar, son ödeme tarihi ve müşterinin kimlik numarası (TCKN/VKN) ile siparişe özel bir QR oluşturur; müşteri QR'ı mobil bankacılıkla okutup öder. QR'a müşteriye gösterilecek bir not ve dekont açıklaması eklenebilir; firma ödeme koduyla tahsilatları farklı hesaplarında toplayabilir (örneğin marka ya da mağaza bazında). Blokaj seçilirse para önce müşterinin hesabında bloke edilir; firma ürünü ya da hizmeti teyit edince parayı hesabına aktarır, veremiyorsa blokajı kaldırır ve para müşteride kalır. Tahsil edilmiş tutarın tamamı ya da bir kısmı iade edilebilir (iade için firma hesabında bakiye olmalıdır). Firma siparişin her adımını sipariş numarasıyla sorgular.

**Statü:** Kısmi: yalnızca Garanti BBVA hesaplarıyla çalışıyor; bankalar arası ortak QR standardına (TR QR) geçiş gerekli. Firmanın bankada tahsilat kurumu olarak tanımlı ve tahsilata açık olması gerekir

| No | Use case | Model | Segment | Hedef müşteri ve sektörler |
|---|---|---|---|---|
| T-18 | Online siparişte kartsız ödeme<br>Müşteri ödeme adımında QR'ı mobil bankacılıkla okutur ve hesabından öder; firma tahsilatı kartsız ve kredisiz alır.<br>Örnek: Bir B2B gıda tedarik platformu restoranların siparişlerini hesaptan ödemeyle tahsil eder. | B2B; platform üzerinden B2B2B | Kurumsal, Ticari, KOBİ | E-ticaret ve B2B sipariş platformları |
| T-19 | Stok ya da hizmet teyidine bağlı blokajlı ödeme<br>Ödeme önce müşterinin hesabında bloke edilir; firma ürünü ya da hizmeti teyit edince tahsil eder, veremezse blokajı kaldırır.<br>Örnek: Bir yedek parça satıcısı parça stokta varsa tahsil eder, yoksa iade süreci olmadan parayı müşteride bırakır. | B2B | Ticari, KOBİ | Yedek parça, gıda toptan, rezervasyon ve randevu bazlı hizmetler |
| T-20 | Teslimatta ve mağazada QR ile tahsilat<br>Teslimat ekibi ya da mağaza kasası, siparişi ve müşterisi belli olan ödemeyi müşteriye özel QR ile hesaptan alır; nakit taşıma ve kapıda POS ihtiyacı azalır.<br>Örnek: Bir beyaz eşya teslimat ekibi kurulumdan sonra ödemeyi QR ile alır. | B2B | Kurumsal, Ticari, KOBİ | Dağıtım ve teslimat ekipleri, teknik servisler, mağaza zincirleri |
| T-21 | Faturaya basılan QR ile ödeme<br>Firma kurumsal müşterisine kestiği faturaya, fatura numarası ve son ödeme tarihiyle QR basar; müşteri QR'ı okutup hesabından öder, tahsilat fatura numarasıyla otomatik eşleşir.<br>Örnek: Bir toptan gıda tedarikçisi restoranlara kestiği faturalara QR basar; restoran sahibi faturayı mobil bankacılıktan okutup öder. | B2B | Kurumsal, Ticari, KOBİ | Düzenli fatura kesen tedarikçi ve hizmet firmaları; ödeyen tarafı Garanti BBVA müşterisi olan müşteri portföyleri |
| T-22 | Hastane ve klinikte kartsız ödeme<br>Özel hastane, muayene ya da tedavi ücreti için hastaya özel QR oluşturur; hasta mobil bankacılıkla okutup hesabından öder, ödeme hasta kaydıyla otomatik eşleşir.<br>Örnek: Bir özel hastane, kontrol muayenesinden sonra ödeme QR'ını hastane uygulamasında gösterir; hasta vezne sırası beklemeden öder. | B2B (ödeyen bireysel) | Kurumsal, Ticari | Özel hastane grupları, klinikler, tıp merkezleri |

#### Garantili Ödeme

**Tanım:** Çeke dijital alternatif: borçlu firmanın alacaklıya verdiği vadeli ödeme sözü banka garantisi altına girer (TL, vade en fazla 1 yıl). Ödemeyi borçlu başlatabilir (ödeme emri) ya da alacaklı talep edebilir (ödeme talebi; borçlu bir ya da birden fazla talebi toplu onaylayınca garantili emre dönüşür, onay dijital onay akışından geçer). Alacaklı IBAN, hesap ya da kolay adres (Kolas: e-posta, telefon) ile tanımlanır; başka banka hesabına gönderilemez, iki tarafın da Garanti BBVA müşterisi olması gerekir. Emre fatura ve sözleşme numarası eklenebilir. Borçlu emri alacaklının onayı olmadan iptal edemez; devredilmiş ya da iskonto edilmiş emir iptal edilemez. Borçlu kullanılabilir limitini görür: bakiye, bekleyen ve ödenen emirler, toplam ve kullanıcı bazlı üst limit. Alacaklı alacağının tamamını ya da bir kısmını başka bir firmaya devredebilir (devre fatura ve belge eklenebilir) ya da iskonto ettirip vadeden önce nakde çevirebilir (önce net tutarı görür). Emirler ve talepler durum (beklemede, ödendi, ödenmedi, reddedildi, belge onayı bekleniyor), kalan tutar, devir ve iskonto bilgisiyle aranıp izlenebilir. Toplam 16 servis var.

**Statü:** Aktif. İşlem başlatırken mobilden sözleşme onayı gerekiyor. API kullanımı için İnternet Şube'den kayıt gerekir

| No | Use case | Model | Segment | Hedef müşteri ve sektörler |
|---|---|---|---|---|
| T-23 | Çek yerine garantili vadeli ödeme<br>Alıcı, tedarikçisine çek yazmak yerine banka garantili vadeli ödeme emri verir; tedarikçi karşılıksız çek riski taşımaz.<br>Örnek: Bir mobilya üreticisi kereste tedarikçisine 90 gün vadeli garantili ödeme verir. | B2B; ERP üzerinden B2B2B | Ticari, KOBİ | Çekle vadeli çalışan alıcılar: inşaat malzemesi, tekstil, gıda toptan, mobilya |
| T-24 | Firmanın bir kişiye ya da firmaya garantili ödemesi<br>Firma, mal ya da hizmet aldığı bir kişiye veya firmaya bedeli garantili ödemeyle, vadeli olarak öder. Alacaklı, ödemenin vadede banka garantisiyle hesabına geçeceğini bilir; alacaklı bireysel müşteri, şahıs firması ya da tüzel firma olabilir.<br>Örnek: Bir yapı firması, proje danışmanlığı aldığı serbest çalışan bir mühendise ve malzeme aldığı bir firmaya bedelleri 60 gün vadeli garantili ödemeyle öder. | B2B (alacaklı bireysel ya da tüzel) | Kurumsal, Ticari, KOBİ | Kişilerden ve küçük işletmelerden mal ya da hizmet alıp vadeli ödeme yapan firmalar |
| T-25 | Satıcının garantili ödeme talep etmesi<br>Satıcı müşterisine garantili ödeme talebi gönderir; müşteri bir ya da birden fazla talebi toplu onaylar ve talepler garantili emre dönüşür.<br>Örnek: Bir toptancı haftalık siparişler için müşterilerine talep gönderir, müşteri hepsini tek seferde onaylar. | B2B | Ticari, KOBİ | Toptancılar, distribütörler |
| T-26 | Garantili alacağın devri ya da erken nakde çevrilmesi<br>Alacaklı, eline geçen garantili alacağın tamamını ya da bir kısmını kendi tedarikçisine ödeme olarak devreder ya da net tutarı görüp iskonto ettirerek hemen nakde çevirir.<br>Örnek: Bir kumaş üreticisi aldığı garantili ödemeyi iplik tedarikçisine devreder. | B2B | Ticari, KOBİ | Tedarik zincirinin ortasındaki üretici ve toptancılar |
| T-27 | Garantili alacağın parçalı kullanımı<br>Alacaklı, tek bir garantili alacağı ihtiyacına göre böler: bir kısmını kendi tedarikçisine devreder, bir kısmını iskonto ettirip hemen nakde çevirir, kalanını vadesinde tahsil eder; her parçanın durumu emir detayında izlenir.<br>Örnek: 1 milyon TL'lik garantili alacağı olan bir toptancı, 400 bin TL'sini tedarikçisine devreder, 300 bin TL'sini iskonto ettirir, kalan 300 bin TL'yi vadesinde alır. | B2B | Ticari, KOBİ | Tedarik zincirinin ortasında, hem alacaklı hem borçlu olan üretici ve toptancılar |

#### TFS (Tedarikçi Finansmanı)

**Tanım:** Büyük alıcı firmanın tedarikçilerine erken ödeme imkânı sunmasını sağlar. Alıcı firma onayladığı faturaları yükler; her faturada tutarı, vadesini ve ne kadarının iskontoya açık olacağını belirler, gerekirse faturayı günceller ya da iptal eder. Banka alıcı firma ve her tedarikçi için limit tanımlar; firma ve tedarikçi bazında toplam limit, kullanılan tutar (risk), kullanılabilir limit ve ileri tarihli fatura toplamı sorgulanabilir. Tedarikçi vadeyi beklemek istemezse faturanın tamamını ya da bir kısmını iskonto ettirebilir: önce faiz oranını, faiz ve vergi tutarını ve eline geçecek net tutarı görür, sonra iskontoyu başlatır ve parasını hemen alır; banka vadede alıcı firmadan tahsil eder. Faturalar tarih (fatura, vade, ödeme, yükleme), tutar ve durum bilgisine göre listelenir; iskonto edilen ve ödenen tutarlarla izlenir. Tedarikçi de kendi ERP'sinden bağlanabilir.

**Statü:** Aktif (2026'dan itibaren)

| No | Use case | Model | Segment | Hedef müşteri ve sektörler |
|---|---|---|---|---|
| T-28 | Tedarikçi faturası yükleme ve erken ödeme<br>Ana firma onayladığı faturaları yükler, her faturanın ne kadarının erken ödemeye açık olacağını belirler; tedarikçi faturasını vadeden önce bozdurur.<br>Örnek: Defacto fason üreticisinin 2 milyon TL'lik faturasını yükler; üretici yaklaşık 1,6 milyon TL'yi hemen alır. | B2B2B | Kurumsal, büyük Ticari (alıcı); Ticari, KOBİ (tedarikçi) | Fason üretim yaptıran büyük alıcılar: hazır giyim, perakende, otomotiv, beyaz eşya |
| T-29 | Tedarikçinin kendi ERP'sinden iskonto<br>Tedarikçi, faturalarını ve iskonto maliyetini (faiz, vergi, eline geçecek net tutar) kendi ERP'sinde görür; nakde ihtiyaç duyduğunda faturanın tamamını ya da bir kısmını oradan iskonto ettirir.<br>Örnek: Bir otomotiv yan sanayi firması ana sanayiye kestiği faturaları kendi ERP'sinden iskonto ettirir. | B2B2B | Ticari, KOBİ (tedarikçi) | Büyük alıcılara düzenli satış yapan tedarikçiler; ERP ve fatura finansmanı platformları |

#### Fiyatlama API (Ticari Krediler Fiyatlama)

**Tanım:** Platformun, kullanıcısına Garanti BBVA'nın ticari kredi fiyatını göstermesini sağlar. İki fiyat API'si var. Anlaşmalı krediler API'si, platformla anlaşması olan ticari kredi ürünlerinin faiz oranını, vadesini ve tutar aralığını müşteri bilgisi olmadan listeler. Taşıt kredisi API'si, VKN, yetkilinin TCKN'si ve doğum tarihi, kredi tutarı, vade ve araç bilgisiyle (marka, model, sıfır/ikinci el) kişiye özel faiz, taksit tutarı, taksit sayısı ve toplam geri ödemeyi verir. Diğer krediler için fiyat geliştirmesi hızlıca yapılabilir.

**Statü:** Aktif. Entegrasyon için destek hizmetleri sözleşmesi ve talep gerekir. Kişiye özel fiyat bugün yalnızca taşıt kredisinde; diğer krediler için hızlı geliştirme mümkün.

| No | Use case | Model | Segment | Hedef müşteri ve sektörler |
|---|---|---|---|---|
| T-30 | Satış noktasında taşıt kredisi teklifi<br>Araç satış ekranında firma, seçtiği araç için kişiye özel faiz, taksit ve toplam ödeme tutarını anında görür.<br>Örnek: Bir otomobil markasının satış ekranında araç seçen bir şirket aylık taksitini görür. | B2B2B | Ticari, KOBİ | Otomotiv markaları ve bayileri |
| T-31 | Araç ilan ve kredi karşılaştırma platformunda ticari taşıt kredisi<br>Platform, ilandaki araç için Garanti BBVA'nın ticari taşıt kredisi teklifini gösterir; firma teklifi diğer bankalarla karşılaştırabilir.<br>Örnek: Bir araç ilan sitesinde ticari araç arayan şirket, ilan sayfasında kredi taksitini görür. | B2B2B | Ticari, KOBİ | Araç ilan siteleri, kredi karşılaştırma platformları |
| T-32 | Platforma özel anlaşmalı kredi fiyatlarının gösterilmesi<br>Platform, kullanıcısı olan firmalara bankayla anlaştığı ticari kredi ürünlerinin faiz, vade ve tutar seçeneklerini panelinde gösterir; firma hangi vadede ne kadar ödeyeceğini kredi başvurusundan önce görür.<br>Örnek: Bir pazaryeri, satıcılarına özel anlaşmalı taksitli ticari kredi faizlerini satıcı panelinde listeler. | B2B2B | Ticari, KOBİ | Bankayla kredi anlaşması olan pazaryerleri, ön muhasebe programları ve sektörel B2B platformlar |
| T-33 | Filo yazılımında araç yenileme planı<br>Filo yönetim ya da satın alma yazılımı, firmanın yenilemesi gereken araçları için marka-model bazında taşıt kredisi taksitlerini hesaplar; finans ekibi yenileme bütçesini gerçek fiyatlarla planlar.<br>Örnek: 150 araçlık filosu olan bir ilaç firması, gelecek yıl yenilenecek 30 aracın kredi maliyetini filo yazılımında görür. | B2B2B | Kurumsal, Ticari | Filosu olan firmalar (ilaç, FMCG saha satış, lojistik), filo yönetim ve satın alma yazılımları |

#### Limit API (Limit Başvuru ve Durum)

**Tanım:** Platformun, kullanıcısına Garanti BBVA'dan alabileceği ön onaylı ticari kredi limitini anında göstermesini sağlar. Kullanıcının Garanti BBVA müşterisi olması gerekmez. Platform yetkilinin TCKN'si, doğum tarihi ve telefon numarası, firmanın VKN'si ve unvanı, talep edilen tutar ve kendi referans numarasıyla başvuruyu iletir; onay ya da ret, toplam ve kullanılabilir limit ile limit tanım tarihi anında döner. Onaylanırsa kullanıcıyı Garanti BBVA mobil uygulamasına ya da web sayfasına yönlendiren bağlantılar döner ve kullanıcı ticari kredi kullandırım ekranına geçer; reddedilirse ret kodu döner. Platform başvurunun durumunu ve detaylarını sonradan referans numarasıyla sorgulayabilir. Bireysel müşteriler kullanamaz.

**Statü:** Aktif.

| No | Use case | Model | Segment | Hedef müşteri ve sektörler |
|---|---|---|---|---|
| T-34 | Pazaryerinde satıcıya ön onaylı limit<br>Pazaryerindeki satıcı firma, panelinden çıkmadan Garanti BBVA'dan alabileceği ticari kredi limitini görür ve kullandırıma geçer.<br>Örnek: Bir pazaryeri satıcısı panelinden ön onaylı limitini görür. | B2B2B | Ticari, KOBİ | B2B ve B2C pazaryerleri |
| T-35 | Ön muhasebe programında yeni müşteri kazanımı<br>Garanti BBVA müşterisi olmayan KOBİ, kullandığı ön muhasebe programında ön onaylı limitini görür ve başvurusunu orada yapar.<br>Örnek: Başka bankayla çalışan bir KOBİ, ön muhasebe programında limit teklifini görüp Garanti BBVA'dan kredi kullanır. | B2B2B | KOBİ | Ön muhasebe ve ERP sağlayıcıları, sektörel B2B platformlar |
| T-36 | Üreticinin bayi portalında bayiye ön onaylı limit<br>Üretici, bayi sipariş portalında bayisine Garanti BBVA'dan alabileceği ticari kredi limitini gösterir; bayi siparişini finanse etmek için limitini görüp kullandırım ekranına geçer.<br>Örnek: Bir beyaz eşya üreticisinin bayisi, sezon öncesi stok siparişini verirken portalda kredi limitini görür ve krediyle öder. | B2B2B | Ticari, KOBİ | Bayi ağı olan üreticilerin ve distribütörlerin sipariş portalları |
| T-37 | Satış noktasında şirkete anında ticari limit<br>Araç ya da ekipman bayisi, satış görüşmesi sırasında müşteri firmanın Garanti BBVA'dan alabileceği limiti anında sorgular; firma bankaya gitmeden finansmanı netleştirir.<br>Örnek: Bir bayide şirket aracı almak isteyen KOBİ, satış danışmanının ekranında ön onaylı limitini görür. | B2B2B | Ticari, KOBİ | Araç bayileri ve markaları, iş makinesi ve ekipman satıcıları |

### E.4 Çoğul Kullanım

#### Tema: Ödeme ve nakit yönetimi

| No | API seti | Tanım | Statü | Use case | Model | Segment | Hedef müşteri ve sektörler |
|---|---|---|---|---|---|---|---|
| Ç-01 | Uçtan uca ödeme: EHÖ (bakiye) + IBAN Doğrulama + THE + EHÖ (hareket) | Firmanın ödeme sürecini baştan sona kendi sisteminden yönetmesini sağlar. Firma önce KMH dahil kullanılabilir bakiyesini görür, alıcının IBAN'ını doğrular, ödemeyi anlık ya da ileri tarihli ve kendi onay yapısıyla gönderir. Ödeme gerçekleşince hareket kendi referansıyla döner ve ERP'de otomatik kapanır; reddedilen EFT'ler ret nedeniyle birlikte görünür.<br>Örnek: Bir holding maaş ve tedarikçi ödemelerini ERP'den gönderir, ertesi sabah hangi ödemenin neden geri döndüğünü listeler. | Bugün kurulabilir. | Ödemelerin ERP'den gönderilmesi, izlenmesi ve otomatik mutabakatı | B2B | Kurumsal, Ticari | Ödeme hacmi yüksek, ERP veya hazine yazılımı kullanan firmalar |
| Ç-02 | Grup hazine yönetimi: EHÖ (bakiye + hareket) + THE | Hazine biriminin grup şirketlerinin nakdini günlük yönetmesini sağlar. Tüm hesapların kullanılabilir bakiyesi ve KMH limiti görülür, gün içindeki ödemeler en uygun hesaptan THE ile çıkarılır, sonuçlar hareketlerle izlenir.<br>Örnek: Bir holding sabah tüm şirketlerinin bakiyesini görür, tedarikçi ödemelerini fazlası olan şirketin hesabından planlar. | Bugün kurulabilir. | Grup şirketlerinde günlük likidite ve ödeme planlaması | B2B | Kurumsal | Holdingler, grup şirketleri, hazine yazılımı (TMS) kullanan firmalar |
| Ç-03 | Nakit akış öngörüsü: EHÖ + Ödeme İste + Garantili Ödeme | Firmanın bugünkü nakdini ve önümüzdeki haftalarda girip çıkacak parayı tek ekranda görmesini sağlar. Bakiye ve hareketler EHÖ'den; kabul edilmiş ödeme taleplerinin tutarı ve beklenen ödeme tarihi Ödeme İste sorgusundan; vadesi gelecek garantili ödeme borçları ve alacakları ile kullanılabilir garantili ödeme limiti Garantili Ödeme'den gelir. Hazine birimi 30-60-90 günlük nakit tahminini buna göre yapar.<br>Örnek: Bir gıda toptancısı, gelecek ay vadesi gelen garantili ödeme borçlarını ve müşterilerinin kabul ettiği ödeme taleplerini bakiyesiyle birlikte görür, açık verecek haftayı önceden fark eder. | Bugün kurulabilir. Garantili Ödeme kısmı, iki tarafın da Garanti BBVA müşterisi olduğu işlemleri kapsar; Ödeme İste'de tahsilatın sonucu firmanın sorgusuyla öğrenilir | Bakiye, beklenen tahsilat ve vadeli borçlarla nakit akış tahmini | B2B; hazine ve ERP yazılımları üzerinden B2B2B | Kurumsal, Ticari | Vadeli alım-satımı yoğun firmalar: toptan ticaret, gıda, yapı malzemesi, otomotiv yan sanayi; hazine ve ERP yazılım sağlayıcıları |
| Ç-04 | Satın alma ve tedarikçi ödemeleri: IBAN Doğrulama + TFS + THE + EHÖ | Büyük alıcının tedarikçi ödemelerini tek merkezden yönetmesini sağlar. Yeni tedarikçi IBAN'ı doğrulanarak kaydedilir. Erken ödeme isteyen tedarikçilerin faturaları TFS'ye yüklenir ve tedarikçi faturasını vadeden önce bozdurur; diğer tedarikçilere vadede THE ile ödeme yapılır. TFS ve THE ödemeleri hareketlerle kapanır.<br>Örnek: Bir perakende zinciri yeni tedarikçiyi IBAN doğrulamasıyla kaydeder; erken ödeme isteyen tedarikçilerin faturalarını TFS'ye yükler, diğerlerine vadede toplu öder. | Bugün kurulabilir | Tedarikçi kaydı, erken ödeme ve vadeli ödemelerin tek merkezden yönetimi | B2B (alıcı); B2B2B (tedarikçi) | Kurumsal, büyük Ticari (alıcı); Ticari, KOBİ (tedarikçi) | Geniş tedarikçi ağı olan alıcılar: perakende zincirleri, otomotiv ana sanayi, hazır giyim, beyaz eşya |
| Ç-05 | İnşaat projelerinde taşeron ve malzeme ödemeleri: IBAN Doğrulama + THE + Garantili Ödeme + EHÖ | İnşaat firmasının proje ödemelerini türüne göre doğru araçla yapmasını sağlar. Taşeron hak edişleri IBAN'ı doğrulanarak THE ile toplu ödenir; malzeme tedarikçilerine çek yerine garantili vadeli ödeme verilir. Tüm ödemeler hareketlerle proje bazında izlenir.<br>Örnek: Bir müteahhit ay sonunda 120 taşerona hak ediş öder, çimento ve demir tedarikçisine 120 gün vadeli garantili ödeme verir. | Bugün kurulabilir. Garantili Ödeme'de tedarikçinin de Garanti BBVA müşterisi olması ve işlem başlatırken mobil sözleşme onayı gerekiyor | İnşaat projelerinde peşin ve vadeli ödemelerin yönetimi | B2B | Kurumsal, Ticari | İnşaat ve taahhüt firmaları, müteahhitler, inşaat ERP yazılımları |
| Ç-06 | İhracatçının döviz tahsilatı ve ödemeleri: EHÖ + IBAN Doğrulama + THE | İhracatçının dövizli nakit akışını kendi sisteminden yönetmesini sağlar. Yurt dışından gelen ödemeler gönderen bilgisi ve işlem kuruyla hareketlerde görünür; firma döviz hesabından ya da TL hesabından kur çevrimiyle, Garanti BBVA'da hesabı olan yurt içi tedarikçilerine USD ya da EUR havaleyi THE ile toplu gönderir.<br>Örnek: Bir tekstil ihracatçısı Almanya'dan gelen EUR ödemesini otomatik kaydeder, iplik tedarikçisine EUR havaleyi ERP'den gönderir. | Bugün kurulabilir. THE ile döviz yalnızca havaleyle gönderilir (TL, USD, EUR), yani alıcının Garanti BBVA'da hesabı olmalı; EFT yalnızca TL. | Dövizli tahsilat ve ödemelerin ERP'den yönetimi | B2B | Kurumsal, Ticari | İhracatçılar: tekstil, otomotiv yan sanayi, gıda, makine |
| Ç-07 | Bireylere ödeme: IBAN Doğrulama + THE + EHÖ | Firmanın bireylere yaptığı ödemeleri güvenli ve toplu yönetmesini sağlar. Kişinin IBAN'ı TCKN ile doğrulanır, ödemeler THE ile toplu gönderilir; sonuçlar ve geri dönen ödemeler hareketlerle izlenir.<br>Örnek: Bir kurye platformu kayıtlı kuryelerinin IBAN'larını TCKN ile doğrular, haftalık hak edişlerini toplu gönderir. | Bugün kurulabilir. IBAN Doğrulama TCKN ile de çalışır | Bireylere yapılan ödemelerin doğrulanarak toplu gönderilmesi | B2B (alıcı bireysel) | Kurumsal, Ticari | Sigorta, e-ticaret, kurye ve serbest çalışan platformları, mevsimlik işçi çalıştıran tarım firmaları |

#### Tema: Tahsilat

| No | API seti | Tanım | Statü | Use case | Model | Segment | Hedef müşteri ve sektörler |
|---|---|---|---|---|---|---|---|
| Ç-08 | Tahsilat ve mutabakat: Ödeme İste + Sanal Hesap + EHÖ | Firmanın tahsilatlarını iki ayrı yoldan toplayıp tek yerden izlemesini sağlar. Firma ya müşterisine ödeme talebi gönderir ya da her müşterisine özel sanal hesap verir. Ödeme talebiyle gelen para sanal hesaba değil firmanın ana hesabına düşer ve hareketlerde harekete eklenen ek bilgiyle (zenginleştirme) ayırt edilir; havaleyle gelenler sanal hesapta müşteri bazında ayrışır.<br>Örnek: Bir distribütör kurumsal müşterilerine ödeme talebi gönderir, küçük müşterilerinin havalelerini müşteriye özel sanal hesaplarda toplar; tüm tahsilatlar ERP'de cari hesaplara kapanır. | Bugün kurulabilir. Ödeme İste tahsilatları sanal hesaba akmıyor, ana hesaba geliyor. Hesap Hareketleri, Ödeme İste tahsilatlarını harekete eklenen ek bilgilerle (zenginleştirme) ayırt ediyor (ürün ekibi teyidi). | Çok kaynaklı tahsilatın müşteri bazında toplanması ve otomatik mutabakatı | B2B | Kurumsal, Ticari | Çok sayıda müşteriden tahsilat yapan üretici, distribütör ve hizmet firmaları |
| Ç-09 | Sipariş ve nokta tahsilatı: Hesaptan Öde (QR) + Sanal Hesap + EHÖ | Firmanın online ve fiziki satışlarının tahsilatını kartsız toplamasını sağlar. Siparişte ya da kasada QR ile hesaptan ödeme alınır; gerekirse blokajla stok teyidi beklenir. QR ödemeleri ana hesaba gelir; havale ile gelenler sanal hesapta müşteri bazında ayrışır, hepsi tek yerden izlenir.<br>Örnek: Bir yedek parça zinciri online siparişte blokajlı ödeme alır, mağazada QR ile tahsil eder, kurumsal müşterilerinin havalelerini sanal hesapta toplar. | Kısmi. Bugün ödeyen tarafın Garanti BBVA müşterisi olması gerekiyor; bankalar arası ortak QR'a (TR QR) geçişle tüm bankalara açılır (tarih yok) | Kartsız sipariş ve nokta tahsilatı | B2B; sipariş platformları üzerinden B2B2B | Kurumsal, Ticari, KOBİ | E-ticaret ve B2B sipariş platformları, mağaza zincirleri, teknik servis, dağıtım ve teslimat ekipleri |
| Ç-10 | Tüm bankalara açık sipariş tahsilatı: Hesaptan Öde (QR) + Ödeme İste + EHÖ | Sipariş tahsilatını ödeyenin bankasına göre en uygun yoldan yapmayı sağlar. Garanti BBVA müşterisi QR ile hesabından öder, gerekirse blokajlı; diğer bankaların müşterilerine bankalar arası ortak altyapı (BKM) üzerinden ödeme talebi gönderilir. Her iki yolda para firmanın ana hesabına gelir; sipariş durumu ilgili servisin sorgusuyla izlenir.<br>Örnek: Bir B2B gıda platformu Garanti BBVA müşterisi restorana QR gösterir, diğer restoranlara ödeme talebi gönderir. | Bugün kurulabilir. Hesaptan Öde'nin yalnızca Garanti BBVA hesaplarıyla çalışma kısıtını Ödeme İste tamamlıyor | Ödeyenin bankasından bağımsız kartsız sipariş tahsilatı | B2B; platform üzerinden B2B2B | Kurumsal, Ticari, KOBİ | E-ticaret ve B2B sipariş platformları, telefonla ya da sosyal medyadan sipariş alan işletmeler |
| Ç-11 | Abone fatura tahsilatı: Ödeme İste + EHÖ | Abonelik bazlı firmanın kestiği faturayı ödeme talebi olarak göndermesini ve tahsilatı sistemine almasını sağlar. Ödenen talepler sorgulamayla ve hesap hareketleriyle kapatılır.<br>Örnek: Bir elektrik dağıtım şirketi aylık faturaları ödeme talebi olarak gönderir, ödenenleri sorgulama ve hareketlerle kapatır. | Bugün kurulabilir. | Abone faturalarının dijital tahsilatı | B2B | Kurumsal, Ticari | Enerji, telekom ve abonelik bazlı hizmet firmaları |
| Ç-12 | İade yönetimi: Hesaptan Öde (QR) + IBAN Doğrulama + THE + EHÖ | Firmanın iadeleri müşterinin ödeme yöntemine göre tek akışta yapmasını sağlar. QR ile ödenen sipariş aynı servisle tamamen ya da kısmen iade edilir; havaleyle ödeyen müşteriye IBAN'ı doğrulanarak THE ile iade yapılır. İadeler hareketlerle kapanır.<br>Örnek: Bir elektronik perakendecisi iptal edilen siparişlerin iadesini ödeme yöntemine göre doğru kanaldan yapar. | Bugün kurulabilir. Hesaptan Öde yalnızca Garanti BBVA hesaplarıyla | Ödeme yöntemine göre otomatik iade | B2B (alıcı bireysel ya da tüzel) | Kurumsal, Ticari | E-ticaret, perakende, seyahat ve etkinlik firmaları |

#### Tema: Sektörel döngüler

| No | API seti | Tanım | Statü | Use case | Model | Segment | Hedef müşteri ve sektörler |
|---|---|---|---|---|---|---|---|
| Ç-13 | Kira ve gayrimenkul yönetimi: Sanal Hesap + Ödeme İste + IBAN Doğrulama + THE + EHÖ | Gayrimenkul yönetim şirketinin kira ve aidat döngüsünü uçtan uca yönetmesini sağlar. Kiracı ya da daire bazlı sanal IBAN ile tahsil eder, gecikenlere ödeme talebi gönderir (bu ödemeler sanal hesaba değil ana hesaba gelir ve hareketlerde ayırt edilir), mülk sahiplerine kira gelirini IBAN'larını doğrulayarak toplu öder.<br>Örnek: Bir kiralama yönetim şirketi 500 dairenin kirasını sanal IBAN'larla toplar, ev sahiplerine ayın 5'inde toplu öder. | Bugün kurulabilir | Kira ve aidat tahsilatı ile mülk sahibi ödemelerinin tek akışta yönetilmesi | B2B | Kurumsal, Ticari | Site ve tesis yönetim şirketleri, kiralama yönetim şirketleri, GYO'lar |
| Ç-14 | Sigortada prim tahsilatı ve hasar ödemesi: Ödeme İste + IBAN Doğrulama + THE + EHÖ | Sigorta şirketinin prim ve hasar döngüsünü tek yapıda yönetmesini sağlar. Primler ödeme talebiyle her bankadan tahsil edilir; hasar ve servis ödemeleri IBAN'ı doğrulanarak THE ile toplu yapılır. Tüm hareketler poliçe bazında eşleşir.<br>Örnek: Bir sigorta şirketi aylık primleri ödeme talebiyle toplar, anlaşmalı servislere ve poliçe sahiplerine hasar bedelini toplu öder. | Bugün kurulabilir | Prim tahsilatı ile hasar ve servis ödemelerinin tek akışta yönetimi | B2B (ödeyen ve alıcı bireysel olabilir) | Kurumsal, Ticari | Sigorta şirketleri, acenteler, sigorta platformları |
| Ç-15 | Lojistik firmasında tahsilat ve taşeron ödemesi: Hesaptan Öde (QR) + Sanal Hesap + THE + EHÖ | Lojistik firmasının sahadaki tahsilatlarını ve taşeron ödemelerini birlikte yönetmesini sağlar. Kapıda ödemeler QR ile hesaptan alınıp ana hesaba gelir, kurumsal müşterilerin cari ödemeleri müşteriye özel sanal IBAN'a düşer. Taşeron araç sahiplerinin sefer ödemeleri THE ile toplu yapılır.<br>Örnek: Bir kargo firması kapıda ödemeyi QR ile alır, anlaşmalı firmaların aylık faturalarını sanal IBAN'larla toplar, taşeron kamyoncuların hak edişini haftalık öder. | Bugün kurulabilir. Hesaptan Öde yalnızca Garanti BBVA hesaplarıyla | Saha tahsilatı, cari tahsilat ve taşeron ödemelerinin tek akışta yönetimi | B2B | Kurumsal, Ticari | Kargo, nakliye ve dağıtım firmaları |
| Ç-16 | B2B pazaryerinde alıcı tahsilatı ve satıcıya aktarım: Sanal Hesap + Hesaptan Öde (QR) + THE + EHÖ | Pazaryerinin alıcıdan tahsil edip satıcıya aktardığı para akışını yönetmesini sağlar. Alıcı firma ya kendisine özel sanal IBAN'a havale eder ya da QR ile blokajlı öder (QR ödemesi sanal hesaba değil ana hesaba gelir); teslimat teyit edilince blokaj çözülür ve pazaryeri satıcının payını THE ile aktarır.<br>Örnek: Bir inşaat malzemesi pazaryerinde alıcı ödemeyi blokajla yapar; malzeme şantiyeye ulaşınca para tahsil edilir, satıcıya ertesi gün ödenir. | Bugün kurulabilir. Hesaptan Öde yalnızca Garanti BBVA hesaplarıyla | Pazaryerinde teslimata bağlı tahsilat ve satıcı ödemesi | B2B | Kurumsal, Ticari (pazaryeri); Ticari, KOBİ (alıcı ve satıcı) | B2B pazaryerleri: inşaat malzemesi, gıda tedarik, endüstriyel ürün |
| Ç-17 | Eğitim kurumlarında kayıt ve taksit tahsilatı: Sanal Hesap + Hesaptan Öde (QR) + Ödeme İste + EHÖ | Özel okulun ya da kurs merkezinin kayıt ve taksit tahsilatını öğrenci bazında yönetmesini sağlar. Her öğrenciye sanal IBAN verilir, veliler taksitleri bu IBAN'a gönderir; kayıt ücreti okulda QR ile hesaptan alınır; geciken taksitler için son ödeme tarihli ödeme talebi gönderilir. Tüm tahsilatlar öğrenci bazında hareketlerle eşleşir.<br>Örnek: Bir özel okul kayıt döneminde peşinatı QR ile alır, aylık taksitleri öğrenciye özel IBAN'lardan izler, ödemeyen velilere ödeme talebi gönderir. | Bugün kurulabilir. Hesaptan Öde'de velinin Garanti BBVA müşterisi olması gerekiyor; Ödeme İste ve QR tahsilatları sanal hesaba değil ana hesaba gelir, hesap hareketlerinde ayırt edilir | Öğrenci bazında kayıt ve taksit tahsilatı | B2B (ödeyen bireysel) | Kurumsal, Ticari | Özel okul zincirleri, kolejler, kurs ve eğitim merkezleri, vakıf üniversiteleri |
| Ç-18 | Otel ve turizm firmasında tahsilat ve acente ödemeleri: Ödeme İste + Sanal Hesap + IBAN Doğrulama + THE + EHÖ | Otelin ya da turizm firmasının kurumsal müşteri ve acente döngüsünü tek yapıda yönetmesini sağlar. Grup rezervasyonlarında kapora ödeme talebiyle istenir; her acenteye ayrı sanal IBAN verilerek acente ödemeleri ayrıştırılır; acentelere komisyon ve iadeler IBAN'ı doğrulanarak THE ile toplu gönderilir. Tüm hareketler rezervasyon bazında eşleşir.<br>Örnek: Bir otel zinciri acentelerinden gelen ödemeleri acenteye özel IBAN'lardan izler, sezon sonunda acente komisyonlarını toplu öder. | Bugün kurulabilir. Ödeme İste tahsilatları sanal hesaba değil ana hesaba gelir, hesap hareketlerinde ayırt edilir | Rezervasyon tahsilatı ve acente ödemelerinin tek yapıda yönetimi | B2B | Kurumsal, Ticari | Otel zincirleri, tur operatörleri, kongre ve organizasyon firmaları |
| Ç-19 | Özel hastanede hasta tahsilatı ve hekim ödemeleri: Hesaptan Öde (QR) + Ödeme İste + IBAN Doğrulama + THE + EHÖ | Özel hastanenin hasta tahsilatını ve hekim ile tedarikçi ödemelerini tek yapıda yönetmesini sağlar. Hasta veznede ya da hastane uygulamasında QR ile hesabından öder; taburcu sonrası kalan tutar için ödeme talebi gönderilir; hekim hak edişleri ve tıbbi malzeme tedarikçisi ödemeleri IBAN'ı doğrulanarak THE ile toplu yapılır.<br>Örnek: Bir hastane grubu, sigortanın karşılamadığı fark tutarı için taburcu sonrası hastaya ödeme talebi gönderir, ay sonunda hekim hak edişlerini toplu öder. | Bugün kurulabilir. QR ile ödemede hastanın Garanti BBVA müşterisi olması gerekiyor; Ödeme İste tüm bankalara açık | Hasta tahsilatı ve hekim ödemelerinin tek yapıda yönetimi | B2B (ödeyen bireysel) | Kurumsal, Ticari | Özel hastane grupları, tıp merkezleri, diş ve göz klinik zincirleri |
| Ç-20 | Perakende zincirinde mağaza tahsilatı ve tedarikçi ödemeleri: EHÖ + Sanal Hesap + TFS + THE | Mağaza zincirinin mağaza, franchise ve tedarikçi döngüsünü tek yapıda yönetmesini sağlar. Her franchise mağazasına ayrı sanal IBAN verilir, mağaza ödemeleri otomatik ayrışır; onaylanan tedarikçi faturaları TFS'ye yüklenir ve tedarikçiler erken ödeme alabilir; kira ve diğer ödemeler THE ile toplu yapılır; tüm mağaza hesapları EHÖ ile tek ekranda izlenir.<br>Örnek: 300 mağazalı bir giyim zinciri franchise mağazalarının ürün bedeli ödemelerini mağazaya özel IBAN'lardan izler, fason üreticilerine TFS ile erken ödeme imkânı sunar. | Bugün kurulabilir | Mağaza, franchise ve tedarikçi döngüsünün tek yapıda yönetimi | B2B | Kurumsal | Mağaza ve restoran zincirleri, franchise ağı olan markalar |
| Ç-21 | Pazaryeri satıcı finansı: IBAN Doğrulama + THE + Limit API + EHÖ | Pazaryerinin satıcılarıyla para ilişkisini tek yapıda yönetmesini sağlar. Pazaryeri, satıcıyı kaydederken IBAN'ını doğrular, hak edişlerini ileri tarihli toplu emirlerle öder, nakit ihtiyacı olan satıcıya ön onaylı ticari limitini gösterir; ödemeler hareketlerle kapanır.<br>Örnek: Bir B2B pazaryeri yeni satıcının IBAN'ını doğrular, haftalık hak edişleri otomatik öder, stok almak isteyen satıcıya limitini panelde gösterir. | Bugün kurulabilir. | Pazaryerinde satıcı kaydı, hak ediş ödemesi ve satıcı finansmanı | B2B (ödeme); B2B2B (limit) | Kurumsal, Ticari (pazaryeri); Ticari, KOBİ (satıcı) | B2B ve B2C pazaryerleri, yemek ve kurye platformları |

#### Tema: Bayi ve tedarik zinciri

| No | API seti | Tanım | Statü | Use case | Model | Segment | Hedef müşteri ve sektörler |
|---|---|---|---|---|---|---|---|
| Ç-22 | Üretici bayi portalı: Hesaptan Öde (QR) + Limit API + EHÖ | Üreticinin bayi sipariş portalında ödeme ve finansmanı bir arada sunmasını sağlar. Bayi siparişini hesabından QR ile öder; finansman ihtiyacı olan bayiye ön onaylı ticari limit gösterilir. Tüm tahsilatlar hareketlerle izlenir.<br>Örnek: Bir beyaz eşya üreticisinin bayi portalında bayi siparişini hesabından öder, limiti yetmezse ticari kredi limitini görür. | Bugün kurulabilir. Hesaptan Öde'de bayinin Garanti BBVA müşterisi olması gerekiyor | Bayi sipariş portalında peşin ve kredili satış | B2B (tahsilat); B2B2B (limit) | Kurumsal (üretici); Ticari, KOBİ (bayi) | Bayi portalı olan üreticiler: beyaz eşya, otomotiv yan sanayi, FMCG, yapı malzemesi |
| Ç-23 | Bayi ağında garantili vadeli tahsilat: Garantili Ödeme + Limit API + EHÖ | Üreticinin bayilerine vadeli satışta tahsilatını banka garantisine bağlamasını sağlar. Üretici her sipariş için bayiye garantili ödeme talebi gönderir, bayi talepleri toplu onaylar ve ödeme vadede garantili olarak gelir; üretici isterse alacağını vadeden önce iskonto ettirir. Garantili ödeme limiti yetmeyen bayiye portalda ön onaylı ticari limiti gösterilir. Tahsilatlar hareketlerle eşleşir.<br>Örnek: Bir boya üreticisi bayilerinin haftalık siparişleri için garantili ödeme talebi gönderir; limiti dolan bayi portalda ticari kredi limitini görür. | Bugün kurulabilir. İki tarafın da Garanti BBVA müşterisi olması ve işlem başlatırken mobil sözleşme onayı gerekiyor. | Bayi siparişlerinde garantili vadeli tahsilat ve bayiye finansman | B2B (tahsilat); B2B2B (limit) | Kurumsal (üretici); Ticari, KOBİ (bayi) | Bayi ağıyla çalışan üreticiler ve distribütörler: boya, yapı malzemesi, beyaz eşya, FMCG, tarım girdileri |
| Ç-24 | Toptancının vadeli ve peşin satış tahsilatı: Garantili Ödeme + Ödeme İste + EHÖ | Toptancının vadeli ve peşin satışlarının tahsilatını tek yerden yönetmesini sağlar. Vadeli satışlarda müşterisinden garantili ödeme talep eder, peşin satışlarda ödeme talebi gönderir; tüm tahsilatlar hareketlerle izlenir. Garantili Ödeme'de müşterinin de Garanti BBVA müşterisi olması gerekir; Ödeme İste tüm bankalara açıktır.<br>Örnek: Bir gıda toptancısı Garanti BBVA müşterisi olan marketlere vadeli garantili talep, diğer marketlere peşin ödeme talebi gönderir. | Bugün kurulabilir. Garantili Ödeme'de işlem başlatırken mobil sözleşme onayı gerekiyor | Vadeli ve peşin satış tahsilatının tek akışta yönetilmesi | B2B | Ticari, KOBİ | Toptancılar ve distribütörler: gıda, inşaat malzemesi, tekstil |
| Ç-25 | Tarım ürünü alıcısının üretici ödemeleri: TFS + THE + EHÖ | Tarım ve gıda alıcısının, şahıs firması olarak çalışan üreticilere yaptığı ödemeleri yönetmesini sağlar. Alıcı, üreticilerden aldığı ürünlerin faturalarını TFS'ye yükler; parasını hasattan hemen sonra almak isteyen üretici faturasını vadeden önce bozdurur. Vadesini bekleyen üreticilere vadede THE ile ödeme yapılır.<br>Örnek: Bir fındık işleme firması, şahıs firması olan üreticilerin faturalarını yükler; nakde ihtiyacı olan üretici parasını hemen alır, diğerlerine vadede toplu ödenir. | Bugün kurulabilir. Tedarikçi tarafında bireysel çiftçi değil, şahıs firması yer alabilir. Müstahsil makbuzu desteğinin bu senaryoda nasıl kullanılacağı netleşmeli | Üreticiye hasat sonrası erken ödeme ve vadeli ödemelerin yönetimi | B2B2B | Kurumsal, Ticari (alıcı); KOBİ, şahıs firması (üretici) | Tarım ve gıda alıcıları: fındık, un, şeker, süt, çay işleyicileri |

#### Tema: Kredi ve finansman

| No | API seti | Tanım | Statü | Use case | Model | Segment | Hedef müşteri ve sektörler |
|---|---|---|---|---|---|---|---|
| Ç-26 | Platformda ön onaylı limit: Limit API (+ Fiyatlama API) | Platformun, kullanıcısı olan firmalara ön onaylı ticari limitlerini anında göstermesini sağlar; firma banka müşterisi olmasa da limitini görür ve kullandırıma geçer. Taşıt kredisinde fiyat da gösterilir.<br>Örnek: Bir B2B pazaryerinde alım yapan firma, ödeme adımında Garanti BBVA'dan alabileceği limiti görür. | Bugün kurulabilir. Anlaşmalı kredilerde fiyat listesi, taşıt kredisinde kişiye özel fiyat gösterilir; Fiyatlama entegrasyonu için destek hizmetleri sözleşmesi ve talep gerekir. | Platform içinde ticari kredi erişimi ve yeni müşteri kazanımı | B2B2B | Ticari, KOBİ | B2B pazaryerleri, ön muhasebe programları, sektörel B2B platformlar, üreticilerin bayi portalları |
| Ç-27 | B2B alımda vadeli ödeme ve finansman: Ödeme İste + Limit API + EHÖ | B2B satış platformunun alıcıya vadeli ödeme ve finansmanı birlikte sunmasını sağlar. Satıcı siparişte alıcıya, ödeme tarihi ileri bir güne ayarlanmış ödeme talebi gönderir; alıcı talebi hemen kabul eder, ödeme belirlenen tarihte her bankadan çıkar. Nakde ihtiyacı olan alıcı platformda ön onaylı ticari limitini görüp krediyle öder. Tahsilatlar hareketlerle eşleşir.<br>Örnek: Bir yapı malzemesi pazaryeri müteahhide 60 gün sonrasına ödeme talebi gönderir; müteahhit ödeme günü yaklaşınca limitini görüp ticari krediyle öder. | Bugün kurulabilir. Ödeme tarihi en fazla 6 ay sonrasına ayarlanabilir, gerekirse 3 ay daha ertelenebilir. | B2B siparişte vadeli ödeme ve alıcıya finansman | B2B2B | Kurumsal, Ticari (platform); Ticari, KOBİ (alıcı) | B2B e-ticaret ve sipariş platformları, toptan satış portalları, sektörel pazaryerleri |
| Ç-28 | Araç edinimi: Fiyatlama API (taşıt) + Limit API + Araç Kredi Kullanım Durumu | Araç alacak firmanın kredi teklifini görüp başvurmasını, bayinin de satışı kapatmasını sağlar. Firma taksitini görür, ön onaylı limitini öğrenir; bayi kredinin kullandırıldığını ve rehin kaydını sistemden görüp aracı teslim eder.<br>Örnek: Bir otomobil bayisinde bir şirket aracını seçer, kredi taksitini ve limitini görür, kredi kullandırılınca aracını teslim alır. | Bugün kurulabilir. | Bayide uçtan uca kredili araç edinimi | B2B2B | Kurumsal, Ticari, KOBİ | Otomotiv markaları ve bayileri |

#### Tema: Platform paketleri

| No | API seti | Tanım | Statü | Use case | Model | Segment | Hedef müşteri ve sektörler |
|---|---|---|---|---|---|---|---|
| Ç-29 | KOBİ finans uygulaması: EHÖ + THE + Ödeme İste + Hesaptan Öde (QR) + Garantili Ödeme + Limit API | KOBİ'nin, ön muhasebe programından çıkmadan bankacılık işlerini yürütmesini sağlar: hesabını izler, ödemelerini gönderir, ödeme talebi ve QR ile tahsilat yapar, çek yerine garantili ödeme verir ve ön onaylı limitini görür.<br>Örnek: Ön muhasebe programı kullanan bir KOBİ, faturasını kestiği anda müşterisine ödeme talebi gönderir, tedarikçisine garantili ödeme yapar, nakit sıkışırsa limitini görür. | Bugün kurulabilir. | KOBİ'nin bankacılık işlerinin tek uygulamada toplanması | B2B2B | KOBİ | Ön muhasebe ve ERP sağlayıcıları, KOBİ fintekleri |

### E.5 API Kabiliyet Rehberi

#### EHÖ – Hesap Bilgisi ve Hesap Hareketleri: firmanın kendi hesaplarını kendi sistemine bağlar

| İşlem / Servis | Ne işe yarar | Firma ne gönderir | Firma ne alır (dönen bilgiler) | Kurallar ve kısıtlar | Örnek |
|---|---|---|---|---|---|
| Başvuru ve kayıt | API'yi kullanmaya başlamak için yapılan tanım. | İnternet Şube'den hesapların API kullanımına kaydı (enrollment) ve firmanın izni (consent). | Sonraki tüm çağrılarda kullanılan izin bilgisi. | Firma yalnızca kendi hesaplarını görebilir. |  |
| Hesap Bilgisi | Hesapların anlık durumunu verir. | İzin bilgisi; isteğe bağlı olarak tek bir hesabın şube-hesap numarası ya da IBAN'ı. | Her hesap için bakiye, bloke tutar, kullanılabilir bakiye, kredi limiti (KMH), KMH dahil kullanılabilir tutar; hesap tipi (vadeli/vadesiz, TL/döviz, KMH'li/KMH'siz), para birimi, IBAN, son hareket tarihi, hesap durumu. |  | Sabah 08.00'de ERP tüm hesapların kullanılabilir bakiyesini çeker, günün ödeme planını buna göre yapar. |
| Hesap Hareketleri | Seçilen tarih aralığındaki para giriş ve çıkışlarını ayrıntısıyla verir. | İzin bilgisi; tarih aralığı; isteğe bağlı hesap, işlem türü filtresi ve sayfa büyüklüğü. | Her hareket için işlem ve valör tarihi, giriş/çıkış, tutar, işlem sonrası bakiye, açıklama, işlem kodu, sınıflandırma kodu, karşı tarafın VKN/TCKN'si ve müşteri numarası, işlem referansı; ayrıca hareketin türüne göre zenginleştirme bilgileri (aşağıdaki satırlar). | Bir sorguda en fazla 30 günlük aralık, sayfa başına en fazla 500 kayıt. Sık ve düzenli sorgulama için tasarlandı, geçmiş arşiv çekmek için değil. | Muhasebe sistemi her saat başı son hareketleri çeker, tahsilatları müşteri cari hesaplarına kapatır. |
| Sınıflandırma kodları | Hareketin hangi işlemden geldiğini tek bakışta gösterir. | — | Örnekler: NDTS (DTS tahsilatı), MAAS (maaş ödemesi), NTHE (toplu havale/EFT), NCOM (masraf ve komisyon). | Ödeme İste, Garantili Ödeme ve Hesaptan Öde tahsilatları da ayırt edilir (ürün ekibi teyidi); hangi kodla döndüğü dokümanda yer almıyor. | Firma NCOM kodlu hareketleri otomatik olarak banka masrafı hesabına kaydeder. |
| Zenginleştirme: CORRACNT (karşı hesap) | Paranın geldiği ya da gittiği hesabı gösterir. | — | Karşı tarafın hesap numarası, şube numarası ve IBAN'ı. |  | Açıklamasız gelen havalenin hangi müşteriden geldiği IBAN'dan bulunur. |
| Zenginleştirme: MUS (taraf adları) | Hesap sahibinin ve karşı tarafın adını verir. | — | Hesap sahibinin adı; karşı tarafın adı ya da unvanı. |  | Açıklama boş olsa bile ödeyen firmanın unvanı görülür. |
| Zenginleştirme: HES (hesap bilgisi) | Hareketin gerçekleştiği hesabın türünü verir. | — | Hesabın ana tipi (mevduat, kredi, hazine), alt tipi (vadeli, vadesiz), tipi (TL/döviz, KMH'li vb.) ve ürün kodu. |  |  |
| Zenginleştirme: DTS | DTS tahsilatlarını faturaya bağlar. | — | Firmanın kendi metni ve ilgili fatura bilgisi. |  | Bayiden çekilen tutarın hangi faturaya ait olduğu otomatik eşleşir. |
| Zenginleştirme: THE ve MAAS | Firmanın gönderdiği ödemelerde kendi referansını geri verir. | — | Firmanın ödeme emrini gönderirken verdiği referans. |  | ERP'deki ödeme emri numarası harekette geri döner, ödeme birebir kapanır. |
| Zenginleştirme: EFT | EFT'lerin ayrıntısını ve reddedilen ödemelerin nedenini verir. | — | Gönderen ve alıcının adı, IBAN'ı ve VKN'si; karşı banka; EFT referansı; valör tarihi; açıklama; işlem tipi (hesaba ödeme, isme ödeme, kredi kartı ödemesi, iade); reddedildiyse ret tarihi ve ret nedeni. | Ret nedenleri: alıcı bilgisi eksik ya da hatalı, hesap numarası ile ad uyuşmuyor, hesap kapalı, IBAN hatalı, hesap EFT'ye uygun değil (örneğin döviz hesabı), iade talebi, VKN/TCKN uyuşmuyor, gönderen bilgisi hatalı vb. | Hatalı IBAN yüzünden geri dönen tedarikçi ödemesi nedeniyle birlikte görülür, düzeltilip yeniden gönderilir. |
| Zenginleştirme: DIM ve DOV (döviz) | Yurt dışından gelen ödemeleri ve döviz işlemlerini açıklar. | — | Yurt dışı havalede gönderen bilgisi ve referans; döviz alım-satımında işlem kuru. |  | İhracat bedeli müşteriye ve işlem kuruna göre otomatik kaydedilir. |
| Zenginleştirme: DEK (dekont) | Hareketin dekont detayını verir. | — | Dekont açıklama metni. |  |  |

#### Sanal Hesap: her müşteriye ya da bayiye özel IBAN

| İşlem / Servis | Ne işe yarar | Firma ne gönderir | Firma ne alır (dönen bilgiler) | Kurallar ve kısıtlar | Örnek |
|---|---|---|---|---|---|
| Başvuru ve kayıt | API'yi kullanmaya başlamak için yapılan tanım. | İnternet Şube'den hesapların API kullanımına kaydı. | — | Yalnızca tüzel müşteriler kullanabilir, şahıs firmaları kapsam dışı. Hesap bazında yetki şubeden veriliyor. |  |
| Sanal hesap açma | Ana hesaba bağlı, müşteriye özel IBAN'lar üretir. | Ana hesabın şube ve hesap numarası; adet (tek seferde 1–20); isteğe bağlı sanal hesap adı ve bağlanacağı toplayıcı. | Her sanal hesap için IBAN, açılış tarihi ve para birimi; anında döner. | Sanal hesap yalnızca para girişi içindir; gelen para ana hesaba geçer, sanal hesaptan para çıkışı yapılmaz. Sanal hesaba yalnızca hesaplardan yapılan transferler gelir; Ödeme İste, Garantili Ödeme ve QR ödemeleri akmaz. | Yeni bayi kaydında sistem bayiye özel IBAN'ı anında alır ve sözleşmeye basar. |
| Toplayıcı sanal hesap | Sanal hesapları gruplar (bölge, bayi grubu, proje gibi). | Ana hesap; toplayıcı adedi (tek seferde 1–5); isteğe bağlı toplayıcı adı, altına açılacak sanal hesap sayısı (1–10) ve bağlanacağı üst toplayıcı. | Toplayıcılar ve altlarında açılan sanal hesaplar. | Toplayıcının kendi IBAN'ı yoktur. Toplayıcılar birbirine bağlanarak kademeli yapı kurulabilir. Toplayıcı kapanınca bağlı sanal hesaplar açık kalır. | Marmara, Ege ve İç Anadolu toplayıcıları altında bayiler; tahsilat bölge bazında raporlanır. |
| Ad güncelleme ve kapama | Sanal hesap ya da toplayıcının adını değiştirir, hesabı kapatır. | İlgili hesap; yeni ad. | İşlem sonucu. | Yalnızca ad güncellenebilir. | Çalışma ilişkisi biten bayinin sanal hesabı kapatılır. |
| Listeleme | Mevcut sanal hesapları ve toplayıcıları listeler. | Ana hesap ya da toplayıcı. | Sanal hesaplar: ad, IBAN, açılış tarihi, para birimi. Toplayıcılar: ad, bağlı olduğu üst toplayıcı, açılış tarihi, bağlı sanal hesap sayısı. |  |  |
| Hareket sorgulama | Bir sanal hesaba gelen paraları verir. | Sanal hesap; tarih aralığı; sıralama. | İşlem açıklaması, işlem zamanı, tutar, giriş/çıkış bilgisi. |  | Aidat döneminde hangi dairenin ödediği listelenir. |

#### THE (Toplu Havale/EFT) + IBAN Doğrulama: ödemelerin firma sisteminden gönderilmesi

| İşlem / Servis | Ne işe yarar | Firma ne gönderir | Firma ne alır (dönen bilgiler) | Kurallar ve kısıtlar | Örnek |
|---|---|---|---|---|---|
| Başvuru ve kayıt | API'yi kullanmaya başlamak için yapılan tanım. | İnternet Şube > Başvuru > Nakit Yönetimi API; API Portal aboneliğindeki uygulama kimliği; ürün tipi "Toplu Havale EFT"; kullanılacak firmalar. | Her firma için ayrı kayıt bilgisi. | Firma tanımı varsa bir yazılım firması ya da platform, firma adına emir gönderebilir. |  |
| Ödeme Transferi | Tek ya da toplu havale, EFT ve FAST emri oluşturur. | Gönderen hesap (IBAN); her emir için firmanın benzersiz referansı; anlık ya da ileri tarihli; tutar; para birimi; ödeme tarihi; ödeme amacı (kira, çalışan, ticari, eğitim, aidat vb.); işlem ve dekont açıklaması; alıcı adı, isteğe bağlı TCKN ve e-posta; alıcı hesabı IBAN, Kolas (telefon, VKN, TCKN, e-posta, YKN) ya da banka-şube-hesap numarası. | Her emir için durum ve açıklama, FAST/EFT referans numarası, ödeme zamanı. | EFT yalnızca TL. Havale yalnızca Garanti BBVA hesaplarına yapılır ve TL, USD, EUR olabilir; TL hesaptan kur çevrimiyle döviz gönderilebilir. EFT tarihi tatil günü olamaz. Emirler yetkilinin dijital onayıyla çıkar; API'de şube onaylı yapı yok. | Ay sonunda 300 taşeron hak edişi tek istekte, dekont açıklamasında hak ediş numarasıyla gönderilir. |
| Transfer Durumu Sorgulama | Emirlerin sonucunu verir. | Firma; isteğe bağlı tek emrin referansı (boş bırakılırsa tüm emirler). | Durum: ödendi, yetersiz bakiye, iade edildi, iptal edildi, alıcı hesabı kapalı ya da bulunamadı vb.; FAST/EFT referansı; ödeme zamanı. |  | Yetersiz bakiye nedeniyle çıkmayan emirler sabah listelenir. |
| Ödeme Transferi Silme | Henüz gerçekleşmemiş emri iptal eder. | Firma ve emrin referansı. | İşlem sonucu. | Yalnızca ödeme bekleyen emirler silinebilir; gerçekleşmiş transfer geri alınamaz. | Yanlış tutarla girilen ileri tarihli kira ödemesi silinip yeniden girilir. |
| IBAN Doğrulama | IBAN'ın verilen kişiye ya da firmaya ait olup olmadığını kontrol eder. | IBAN ve hesap sahibinin kimlik numarası (kişi için TCKN, firma için VKN). | Geçerli ya da geçersiz. |  | Yeni tedarikçi kaydında IBAN ile VKN eşleşmezse kayıt durdurulur. |

#### Ödeme İste: karşı tarafa dijital ödeme talebi

| İşlem / Servis | Ne işe yarar | Firma ne gönderir | Firma ne alır (dönen bilgiler) | Kurallar ve kısıtlar | Örnek |
|---|---|---|---|---|---|
| Başvuru ve tanım | API'yi kullanmaya başlamak için yapılan tanım. | İnternet Şube > Başvuru > Ödeme İste API: uygulama kimliği (client id), açık anahtar (public key), kurum kodu (MCC); paranın geleceği alacak hesapları. | Kurum kodu (MCC) bazında API tanımı. | Farklı sektör faaliyetleri için ayrı tanım gerekir. Tanımlar Nakit Yönetimi > Ödeme İste API Tanımları'ndan düzenlenir (hesap ekle/sil, tanım iptali). İstek ve yanıtlar dijital imzalıdır. |  |
| Ödeme isteği oluşturma | Karşı tarafa ödeme talebi gönderir. | Firmanın talep referansı; parayı alacak hesap; borçlunun IBAN'ı ya da Kolas'ı (telefon, e-posta, TCKN, VKN, YKN, pasaport) ya da TR Karekod; tutar (TL); akış türü (iş yeri, fatura, vergi/belediye vb.); ödeme amacı; son geçerlilik zamanı; talep edilen ödeme zamanı; kısmi ödeme, erken ödeme ve erteleme izinleri; borçluya açıklama. | Talebin bilgileri, durumu ve oluşturulma zamanı. | Son geçerlilik en az 3 dakika, en fazla 3 ay. Ödeme zamanı en fazla 6 ay sonrası. Erteleme, ödeme zamanından sonra en fazla 3 ay. Talep BKM üzerinden tüm bankalara gider. Borçlu ödeme sırasında IBAN'ını değiştirebilir. | Elektrik faturası kesilince aboneye 10 gün geçerli, kısmi ödemeye kapalı bir talep gönderilir. |
| Dört ödeme modeli | Borçlunun ne zaman kabul edip ne zaman ödeyeceğini belirler. | — | Hemen kabul-hemen öde; sonra kabul-hemen öde; sonra kabul-sonra öde; hemen kabul-sonra öde. |  | Bayi ekstresi "hemen kabul-sonra öde" modeliyle gönderilir: bayi kabul eder, ödeme belirlenen tarihte çıkar. |
| Ödeme isteği sorgulama | Talebin güncel durumunu verir. | Firmanın talep referansı. | Durum: B bekleniyor, K kabul edildi, G ödeme sistemine iletildi, O ödendi, I iptal; kabul, gönderim, ödeme ve iptal zamanları; kabul edilen tutar; beklenen ödeme tarihi; iptal nedeni. | Banka firmaya bildirim göndermez; sonucu firma sorgulayarak öğrenir. Bağlantı kopmalarına karşı günlük periyodik sorgulama önerilir. Banka işlem (FAST) referansı dönmez; tahsilat hesap hareketlerinde zenginleştirmeyle ayırt edilir. |  |
| İptal nedenleri | Talebin neden sonuçlanmadığını açıklar. | — | Borçlu reddetti; süresinde yanıt vermedi; dolandırıcılık şüphesi; ödeme sistemine iletilemedi; alacaklı iptal etti; değer uyumsuzluğu; FAST sistem hatası vb. |  | Süresinde yanıtlanmayan talepler için müşteri temsilcilerine arama listesi çıkarılır. |
| Ödeme isteği iptali | Ödenmemiş talebi geri çeker. | Firmanın talep referansı. | Güncel durum ve iptal zamanı. | Gönderilen talep değiştirilemez. Ödemesi yapılmamış talep, borçlu kabul etmiş olsa bile iptal edilip yenisi gönderilebilir. | Tutarı yanlış girilen talep iptal edilip doğrusu gönderilir. |

#### Hesaptan Öde (QR): siparişe özel QR ile kartsız hesaptan ödeme

| İşlem / Servis | Ne işe yarar | Firma ne gönderir | Firma ne alır (dönen bilgiler) | Kurallar ve kısıtlar | Örnek |
|---|---|---|---|---|---|
| QR oluşturma | Sipariş ya da fatura için QR'a dönüştürülecek tekil bir kimlik (UID) üretir. | Sipariş ya da fatura numarası; tutar; para birimi; son ödeme tarihi; müşterinin kimlik numarası (TCKN/VKN); ödeme kodu; isteğe bağlı blokaj seçimi, dekont açıklaması ve müşteriye gösterilecek not. | Siparişi temsil eden UID; firma bununla QR'ı üretip müşteriye gösterir. | Yalnızca Garanti BBVA hesaplarıyla çalışır (TR QR'a geçiş gerekli). Firmanın bankada tahsilat kurumu olarak tanımlı ve tahsilata açık olması gerekir. Ödeme koduyla tahsilatlar firmanın farklı hesaplarında toplanabilir. | Restoran siparişi için QR oluşturulur, müşteri mobil bankacılıkla okutup öder. |
| Blokaj çözme | Bloke edilen tutarı firmanın hesabına aktarır. | Sipariş numarası. | İşlem sonucu. | QR oluşturulurken blokaj seçilmiş olmalı. | Parça stokta varsa satıcı blokajı çözer, para hesabına geçer. |
| Blokaj kaldırma | Ödemeyi geri bırakır; tutar müşteride kalır. | Sipariş numarası. | İşlem sonucu. | QR oluşturulurken blokaj seçilmiş olmalı. | Ürün tükendiyse blokaj kaldırılır, iade süreci gerekmez. |
| İade | Tahsil edilmiş tutarın tamamını ya da bir kısmını iade eder. | Sipariş numarası, iade talep numarası, iade tutarı. | İşlem sonucu. | İade için firma hesabında bakiye olmalı; daha önce iade edilmiş işlem tekrar iade edilemez. | Kısmen teslim edilen siparişin eksik kısmı iade edilir. |
| Statü sorgulama | Siparişin güncel durumunu verir. | Sipariş numarası. | Siparişin ödeme sürecindeki güncel durumu. |  |  |

#### Garantili Ödeme: çeke dijital alternatif, banka garantili vadeli ödeme (16 servis)

| İşlem / Servis | Ne işe yarar | Firma ne gönderir | Firma ne alır (dönen bilgiler) | Kurallar ve kısıtlar | Örnek |
|---|---|---|---|---|---|
| Başvuru ve kayıt | API'yi kullanmaya başlamak için yapılan tanım. | İnternet Şube'den Garantili Ödeme API kaydı. | — | Kayıt yoksa servisler yetki hatası döner. İşlem başlatırken mobilden sözleşme onayı gerekiyor. |  |
| Transfer emri oluşturma | Borçlu, alacaklıya garantili vadeli ödeme emri verir. | Alacaklının adı ve IBAN'ı, hesap numarası ya da Kolas'ı (e-posta, telefon); tutar; vade; makbuz bilgisi; açıklama; kimlik numarası; isteğe bağlı fatura seri/numarası ve sözleşme numarası. | Emrin ödeme kimliği ve sıra numarası. | TL; vade bugünden sonra ve en fazla 1 yıl. Başka banka hesabına emir verilemez; iki taraf da Garanti BBVA müşterisi olmalı. Alacaklı adı hesap sahibiyle eşleşmeli. Alacaklı ve borçlu aynı firma olamaz. Vadeli hesaba gönderilemez. | Mobilya üreticisi kereste tedarikçisine fatura numarasıyla 90 gün vadeli garantili ödeme verir. |
| Emir detayı ve arama | Emirlerin durumunu ve ayrıntısını verir. | Ödeme kimliği; aramada borçlu/alacaklı, tutar ve tarih aralığı, durum, isim. | Durum (beklemede, ödendi, ödenmedi, reddedildi, belge onayı bekleniyor); devir durumu (kısmi/tam); iskonto durumu (kısmi/tam); iptal talebi durumu; kalan tutar; iskonto bilgileri; taraflar ve hesaplar. | Arama sonuçları sayfalı döner. |  |
| Alacaklı ödeme talebi | Alacaklı, borçludan garantili ödeme ister. | Vade; tutar; borçlunun Kolas'ı, IBAN'ı ya da hesap numarası; alacaklının hesabı; açıklama; isteğe bağlı fatura ve sözleşme numarası. | Talep numarası; listelemede ve detayda talebin durumu, borçlu ve alacaklı, açıklamalar. | Talep hesabı TL olmalı, ortak hesap olamaz. | Toptancı haftalık siparişler için müşterilerine garantili ödeme talebi gönderir. |
| Talep onayı ve reddi | Borçlu talepleri onaylayıp garantili emre çevirir ya da reddeder. | Bir ya da birden fazla talep numarası. | Onaylanan ya da reddedilen talepler. | Toplu onay mümkün. Onay dijital onay akışından geçer ve kullanılabilir limitle sınırlıdır. Alacaklı da kendi talebini geri çekebilir. | Market zinciri, toptancının 40 talebini tek seferde onaylar. |
| İptal akışı | Emrin iptal edilmesini yönetir. | Ödeme kimliği ve sıra numarası. | İşlem sonucu. | Borçlu tek başına iptal edemez; iptal talebi açar, alacaklı onaylar ya da reddeder. Alacaklı kendi tarafında iptal edebilir. Devredilmiş ya da iskonto edilmiş emir iptal edilemez. |  |
| Kullanılabilir limit | Borçlunun ne kadar garantili emir verebileceğini gösterir. | İsteğe bağlı hesap bilgisi. | Kullanılabilir limit, bekleyen ve ödenen emirlerin toplamı, toplam transfer limiti, bakiye, kullanıcı bazlı üst limit, en yüksek emir tutarı. | Limit bakiye, KMH ve bekleyen emirlerden hesaplanır. | Satın alma birimi siparişi onaylamadan önce limitini kontrol eder. |
| Devir (temlik) | Alacaklı, alacağını başka bir firmaya devreder. | Ödeme kimliği; devredilecek tutar; yeni alacaklının IBAN'ı, hesabı ya da Kolas'ı; isteğe bağlı fatura, sözleşme ve belge bilgisi. | Devrin ödeme kimliği. | Alacağın tamamı ya da bir kısmı devredilebilir. | Kumaş üreticisi aldığı garantili ödemenin 400 bin TL'sini iplik tedarikçisine devreder. |
| İskonto hesaplama ve iskonto | Alacaklı, vadesi gelmemiş alacağını nakde çevirir. | Ödeme kimliği; iskonto edilecek tutar; yetkilinin TCKN'si. | Hesaplamada iskonto oranı, faiz ve net ödeme tutarı; işlemde sonuç. | Önce hesaplama yapılması önerilir. Kısmi iskonto mümkün; tutar alt ve üst limitlerle sınırlı; vadesi geçmiş emir iskonto edilemez. | Toptancı 1 milyon TL'lik alacağın 300 bin TL'sini iskonto ettirir. |

#### TFS (Tedarikçi Finansmanı): tedarikçiye erken ödeme imkânı

| İşlem / Servis | Ne işe yarar | Firma ne gönderir | Firma ne alır (dönen bilgiler) | Kurallar ve kısıtlar | Örnek |
|---|---|---|---|---|---|
| Fatura yükleme, güncelleme, iptal | Alıcı firma onayladığı faturaları sisteme verir ve yönetir. | Firma ve tedarikçi kodu; fatura seri ve numarası; fatura tutarı; iskonto edilebilir tutar; vade; fatura tarihi; para birimi; fatura ve belge tipi; satıcı ve alıcı kimlik numarası. | Faturanın sıra numarası, durumu, firma ve tedarikçi adı. | Alıcı, faturanın ne kadarının iskontoya açık olacağını belirler. | Hazır giyim markası fason üreticinin faturasını onaylayıp yükler. |
| Firma ve tedarikçi limit bilgisi | Finansman kapasitesini gösterir. | Firma; tedarikçi kodu. | Toplam limit, kullanılan tutar (risk), kullanılabilir limit, ileri tarihli fatura toplamı. |  | Sezon öncesi hangi tedarikçinin limitinin dolduğu görülür. |
| İskonto hesaplama | Tedarikçi, iskontonun maliyetini önceden görür. | Fatura; iskonto tutarı; vadeye kalan gün sayısı. | Faiz oranı, faiz tutarı, vergi tutarı ve eline geçecek net tutar. |  | Tedarikçi 500 bin TL için net tutarı görüp karar verir. |
| İskonto işlemi | Faturanın tamamını ya da bir kısmını vadeden önce nakde çevirir. | Fatura; iskonto tutarı. | İşlem sonucu. | Banka vadede alıcı firmadan tahsil eder. | Bir hazır giyim markasının fason üreticisi faturasının yarısını bozdurur, kalanını vadesinde alır. |
| Fatura durum listesi | Faturaların durumunu toplu verir. | Fatura, vade, ödeme ve yükleme tarihi aralıkları; tutar aralığı; durum; sayfa büyüklüğü. | Fatura bazında tutar, iskonto edilebilir tutar, iskonto edilen ve ödenen tutar, tarihler, durum. | Sonuçlar sayfalı döner. |  |
| Genel kurallar |  |  |  | İş ortakları (ERP ve fatura finansmanı platformları) için tasarlandı; tedarikçi de kendi ERP'sinden bağlanabilir. Tedarikçi tarafında bireysel çiftçi değil, şahıs firması yer alabilir. |  |

#### Fiyatlama API (Ticari Krediler Fiyatlama): platformda ticari kredi fiyatı

| İşlem / Servis | Ne işe yarar | Firma ne gönderir | Firma ne alır (dönen bilgiler) | Kurallar ve kısıtlar | Örnek |
|---|---|---|---|---|---|
| Anlaşmalı kredi fiyatları | Platformla anlaşmalı ticari kredi ürünlerinin fiyatlarını listeler. | Müşteri bilgisi gerekmez. | Ürün adı (örneğin taksitli ticari kredi), faiz oranı, vade (ay), en düşük ve en yüksek kredi tutarı. |  | Pazaryeri, satıcı panelinde anlaşmalı kredi faizlerini listeler. |
| Taşıt kredisi hesaplama | Araç alan firmaya kişiye özel taşıt kredisi teklifi verir. | Yetkilinin TCKN'si ve doğum tarihi; firmanın VKN'si; kredi tutarı; vade; aracın marka ve modeli; sıfır ya da ikinci el. | Faiz oranı, taksit tutarı, taksit sayısı, toplam geri ödeme, kredi tutarı, banka adı ve kodu, aracın sigortalı olup olmadığı. |  | Bir otomobil markasının satış ekranında şirket aracını seçer, aylık taksitini görür. |
| Genel kurallar |  |  |  | Entegrasyon için destek hizmetleri sözleşmesi ve talep gerekir. Kişiye özel fiyat bugün yalnızca taşıt kredisinde; diğer krediler için hızlı geliştirme yapılabilir. |  |

#### Limit API (Limit Başvuru ve Durum): platformda ön onaylı ticari limit

| İşlem / Servis | Ne işe yarar | Firma ne gönderir | Firma ne alır (dönen bilgiler) | Kurallar ve kısıtlar | Örnek |
|---|---|---|---|---|---|
| Limit başvurusu | Kullanıcıya alabileceği ticari limiti anında gösterir. | Yetkilinin TCKN'si, doğum tarihi ve telefonu; firmanın VKN'si ve unvanı; talep edilen tutar; platformun kendi referans numarası. | Onay ya da ret; ret kodu; toplam ve kullanılabilir limit; limit tanım tarihi; banka başvuru numarası; kullanıcıyı Garanti BBVA mobil uygulamasına ve web'e yönlendiren bağlantılar. | Kullanıcının Garanti BBVA müşterisi olması gerekmez. Yalnızca şahıs firması ve tüzel firmalar; bireysel kullanılamaz. | Pazaryeri satıcısı panelinden limit sorgular, onaylanınca bağlantıyla kredi kullandırım ekranına geçer. |
| Durum ve detay sorgulama | Başvurunun güncel durumunu verir. | Platformun referans numarası. | Durum, ret kodu, limitler, limit tanım tarihi, yönlendirme bağlantıları. |  |  |

#### Araç Kredi Kullanım Durumu: kredili araç satışında kullandırım takibi

| İşlem / Servis | Ne işe yarar | Firma ne gönderir | Firma ne alır (dönen bilgiler) | Kurallar ve kısıtlar | Örnek |
|---|---|---|---|---|---|
| Kullandırım sorgulama | Bayi ya da markaya müşterisinin taşıt kredisinin durumunu verir. | — | Aracın fatura numarası, ödenen tutar, taksit sayısı, şube ve banka kodu, aracın rehin kaydına ait EGM referans kodu, sonuç. | Dokümana göre Garanti BBVA müşterisi olmayan kullanıcılar için de kredi durumu sorgulanabilir. | Bayi, rehin kaydının yapıldığını görüp aracı teslim eder. |

#### Kavramlar

| Kavram | Açıklama |
|---|---|
| B2B / B2B2B / B2B2C | B2B: firma API'yi kendi işi için kendi sistemine bağlar. B2B2B: bir platform API'yi kendi tüzel kullanıcılarına sunar. B2B2C: platform API'yi bireysel kullanıcılarına sunar. |
| Enrollment ve consent | Firmanın hesaplarını ya da firmalarını API kullanımına kaydetmesi (enrollment) ve verilerine erişim izni vermesi (consent). İnternet Şube'den yapılır. |
| Client id ve product id | API Portal aboneliğinde uygulamaya verilen kimlik (client id) ve İnternet Şube'de her firma için üretilen ürün kimliği (product id). Bankanın uygulamayı ve firmayı tanımasını sağlar. |
| Zenginleştirme | Hesap hareketine eklenen ek bilgi: karşı tarafın adı ve IBAN'ı, firmanın kendi referansı, ilgili fatura, ret nedeni, döviz kuru gibi. Otomatik mutabakatı mümkün kılar. |
| Kolas (Kolay Adresleme) | IBAN yerine telefon numarası, e-posta, TCKN ya da VKN ile hesap adreslenmesi. |
| Havale / EFT / FAST | Havale: aynı banka içindeki transfer. EFT: bankalar arası transfer (TL). FAST: bankalar arası anlık transfer (TL). |
| KMH | Kredili mevduat hesabı: hesaba tanımlı kredi limiti; bakiye bitince bu limit kullanılır. |
| Valör | Paranın hesapta kullanılabilir hale geldiği tarih. |
| BKM ve ÖHS | BKM, Ödeme İste altyapısını bankalar arasında işleten kurum. ÖHS ödeme hizmet sağlayıcı; Ödeme İste'de Garanti BBVA alacaklının ÖHS'sidir. |
| TEÖZ | Talep edilen ödeme zamanı: Ödeme İste'de firmanın ödemenin yapılmasını istediği tarih. |
| Kurum kodu (MCC) | Ödeme İste tanımının yapıldığı kod; firmanın faaliyet alanını gösterir. Farklı faaliyet alanları için ayrı tanım gerekir. |
| TR Karekod | Türkiye'de bankalar arası ortak QR standardı. |
| Blokaj | Ödeme tutarının müşterinin hesabında ayrılıp bekletilmesi; firma teyit edince çözülür ya da kaldırılır. |
| İskonto | Vadesi gelmemiş alacağın, faiz düşülerek vadeden önce nakde çevrilmesi. |
| Temlik (devir) | Alacağın tamamının ya da bir kısmının başka bir firmaya devredilmesi. |
| Mahsup | Alacak faturasının (iade, indirim) borç faturasından düşülmesi. |
| Dijital onay | Firmanın yetkilisinin işlemi internet ya da mobil bankacılıktan onaylaması. |
| EGM referansı | Emniyet Genel Müdürlüğü'ndeki araç rehin kaydına ait referans numarası. |
