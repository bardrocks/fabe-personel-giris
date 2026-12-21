# Değişiklikler

Sürüm numarası `panel.py` içindeki `SURUM` değeridir; panelde sol menünün altında ve Sistem sayfasında görünür.
Yeni sürüm ilk açıldığında veritabanı, güncellenmeden önce `data\yedekler` klasörüne otomatik yedeklenir.

## 1.16.2
- **İzinler: aya / yıla taşan izin artık bölünmüyor.** Örn. 28.12.2026 – 15.01.2027 yıllık izin hem Aralık'ta hem Ocak'ta tek satır olarak, tam tarih aralığı ve toplam gün sayısıyla (15) görünür; önceden her ay yalnız o aya düşen kısmı (4 / 11 gün) gösteriliyordu. Kişi sayfasındaki izinler de aynı.
- Bu satırdaki **Sil** artık iznin tamamını siler (önceden yalnız görünen ayın günlerini silip diğer ayın parçasını bırakıyordu).
- Kayıtlı izin verisi değişmedi; yalnız listeleme düzeltildi.

## 1.16.1
- Personel telefonunda yurt dışı numaralar (ülke koduyla, ör. +7 705…, +380…) kabul edilir.

## 1.16.0
**WhatsApp: rapor resmi + süre kaldırıldı**
- **Resim yöntemi (varsayılan)**: WhatsApp'ta aç'a basınca raporun temiz, beyaz zeminli **resmi panoya kopyalanır** ve sohbet kısa bir mesajla açılır ("Merhaba AD, DÖNEM giriş-çıkış bilginiz aşağıdadır. – Fabe"); sohbete **Ctrl+V** yapıp Gönder'e basarsınız. Pencerede resmin önizlemesi, **Resmi kopyala** ve **Resmi indir** düğmeleri vardır. Toplu gönderimde her kişi için kendi resmi kopyalanır.
- **Pano çalışmazsa** (panele `http://192.168...` adresinden girildiyse ya da tarayıcı izin vermezse) resim otomatik **indirilir** ve "Bu bilgisayarda panoya kopyalanamadı; indirilen resmi sohbete sürükleyin" uyarısı nedeniyle birlikte gösterilir. Panoya yazma yalnız `localhost` / `127.0.0.1` ya da https üzerinde çalışır; KASA 1'deki masaüstü simgesi `localhost` açar.
- **Metin yöntemi** pencerede küçük seçimle (Resim | Metin) durur. Kısa mesaj şablonu Ayarlar > Bildirimler > WhatsApp'tan değiştirilir (`{ad} {donem} {isletme}`).
- **Süreler kaldırıldı**: WhatsApp metninde ve resimde günlük süre ("9 sa 12 dk") ile toplam çalışma süresi yoktur; geç / erken çıkış dakikaları, GELMEDİ / İZİNLİ / KAPALI / ÇIKIŞ YOK / GİRİŞ YOK ve özet sayıları kalır. Panelin kendi ekranlarında süre aynen durur.
- Resimde telefon numarası ve başka personelin bilgisi bulunmaz. Veritabanı değişmedi.

## 1.15.0
**WhatsApp ile giriş-çıkış bilgisi gönderme**: personele günlük / haftalık / aylık özetini WhatsApp'ta hazır mesaj olarak açın.
- **Nasıl çalışır**: Kişi sayfasındaki **WhatsApp'a gönder** düğmesi (ya da Personel sayfasında kişileri seçip **WhatsApp gönder**) bir pencere açar: dönemi seçin (günlük / haftalık / aylık / özel aralık, en çok 31 gün), mesajı önizleyin, isterseniz düzenleyin, **WhatsApp'ta aç**'a basın. Mesaj WhatsApp Web'de (ya da Ayarlar'dan seçerseniz masaüstü uygulamasında) hazır yazılı açılır; **Gönder**'e siz basarsınız. Meta/WhatsApp API'si yoktur, panel dışarıya hiçbir istek yapmaz. **Metni kopyala** düğmesi her zaman çalışır.
- **Toplu gönderim**: dönemi bir kez seçersiniz; kişiler sırayla gelir (**Sonraki ›** / **Atla**, ilerleme "3 / 12"), açılanlar ✓ olur, telefonu olmayanlar "atlanacak" diye işaretlenir.
- **Mesaj içeriği**: her gün için giriş-çıkış-süre ve geç/erken çıkış; GELMEDİ, İZİNLİ (tür), KAPALI, ÇIKIŞ YOK, GİRİŞ YOK açıkça yazar; sonda özet (çalışılan gün, toplam süre, geç kalma, erken çıkış, gelmediği gün, eksik okutma, izinli gün). Sayılar kişi sayfası ve puantajla birebir aynıdır (mağaza geç açılış dahil). Mesajda yalnız o kişinin bilgisi bulunur.
- **Telefon**: kişi düzenleme penceresinde "Telefon (WhatsApp)" alanından **elle** girilir (EnGoPer'den okunmaz); `0532 123 45 67`, `5321234567`, `+90 532...` gibi yazımlar kabul edilir, boş bırakırsanız silinir. Telefonu **yalnız yönetici** görür/değiştirir; izleyiciye hiçbir yanıtta gitmez, CSV/Excel ve Telegram'a girmez. Telefonu olan kişide küçük WhatsApp simgesi çıkar.
- **Kayıt**: her açılış `whatsapp_log` tablosuna ve kişi sayfasındaki "son açılma" bilgisine yazılır (gerçek gönderim doğrulanamaz, "WhatsApp'ta açıldı" anlamındadır).
- **Ayarlar**: Özellikler'de "WhatsApp ile bilgi gönderme" (açık/kapalı); Ayarlar > Bildirimler'de işletme adı (varsayılan "Fabe"), alt bilgi ve açma yöntemi (WhatsApp Web / masaüstü).
- Güncellemede veriler aynen korunur (yalnız `telefon` sütunu ve `whatsapp_log` tablosu eklenir); yeni sürüm ilk açıldığında veritabanı yedeklenir.

## 1.14.0
**Mağaza geç açılış**: mağaza geç açıldığı gün herkes geç kalmış görünmesin.
- **Otomatik algılama**: günün ilk kart okutması (cihazdan gelen; elle eklenen sayılmaz) mağaza açılış saati sayılır. O gün beklenen kişilerin en erken mesai başlangıcından **10 dakikadan** fazla sonraysa o gün "geç açılış günü" olur (eşik Ayarlar > Genel'de). O gün herkesin başlangıcı, kendi başlangıcı ile açılış saatinden **büyük olanıdır** (saatlik izin kaydırması dahil); geç tolerans bunun üstüne uygulanır. Örnek: mesai 09:00, mağaza 09:40'ta açıldı: 09:42 gelen geç değil, 10:05 gelen 25 dk geç. Erken çıkış ve nöbet geldi/gelmedi hesabı değişmez.
- **Bugün henüz hiç okutma yokken** (otomatik mod) kimse "gelmedi" işaretlenmez, mağaza açılmamış sayılır; ilk okutmadan sonra açılış saatine göre değerlendirilir.
- **Bugün ve geçmiş gün sayfasında şerit**: "Mağaza bugün 09:40'ta açıldı (ilk okutma) · geç kalma hesapları buna göre" + [Düzelt] [Geç açılış değil]. Elle girilmişse "elle girildi" ve [Otomatiğe dön]. Geç açılış yoksa şerit çıkmaz; yöneticiye gün seçicinin yanında küçük "Geç açılış gir" bağlantısı vardır (geçmiş günler için de). Etkilenen kişilerin mesai saatinin üzerine gelince "mağaza 09:40'ta açıldı" yazar.
- **Tek hesap**: Bugün, geçmiş gün, kişi sayfası/takvim, puantaj, raporlar, CSV/Excel, Telegram özetleri ve kategori listesi aynı geç dakikayı verir.
- **Ayarlar**: Özellikler'de "Mağaza geç açılış" (açık/kapalı), Genel mesai'de eşik (dk) ve mod (otomatik / yalnız elle girilenler). Elle girilen gün otomatik eşiğe bakılmadan uygulanır (saat mesai başlangıcından büyükse); "Geç açılış değil" o gün hesabı kapatır. Yalnız yönetici yazabilir, her işlem kayda geçer (`gec_acilis_log`).
- Güncellemede yeni tablolar eklenir, mevcut veriler aynen korunur; yeni sürüm ilk açıldığında veritabanı yedeklenir.

## 1.13.1
- Bugün sayfasındaki sekme satırının sağında görünen gereksiz kaydırma çubuğu kaldırıldı.

## 1.13.0
Bugün sayfası sadeleştirildi (dashboard görünümü):
- **Tek ekrana sığar**: üstte küçük bir sayı şeridi (içeride, gelen, geç kalan, erken çıkan, gelmeyen, izinli); altında iki sütun. Sayfa aşağı uzamaz, kaydırma kartların içinde olur. Telefonda sütunlar alt alta dizilir.
- **Solda "Şu an içeride · kategoriye göre"** aynı görünümde. Bir kategoriye tıklayınca satır yerinde açılır ve o kategorinin kişileri gruplu görünür: Gelmeyenler (mesai saati ve "X gündür okutmuyor", [İzin gir]), İzinliler, Geç gelenler (kaç dakika), İçeride, Çıkmış, "Bugün beklenmiyor" (soluk). Toplam sayısıyla gruplar tutar. Tekrar tıklayınca kapanır; aynı anda tek kategori açık kalır. Geçmiş günde de çalışır.
- **Sağda "Bugün gelenler / gelmeyenler"**: sekmeler (İçeride, Gelenler, Geç kalanlar, Erken çıkanlar, Gelmeyenler, İzinli, Giriş okutmadı), isim arama; tablo kartın içinde kayar. Üstteki sayılara tıklamak ilgili sekmeyi seçer.
- Açık kategori ve seçili sekme otomatik yenilemede (1 dk) kapanmaz.
- **Dikkat edilecekler ve Yaklaşanlar** artık menünün en altındaki **Bildirimler** sayfasında. Açılır pencere yok; menüde yalnızca yeni öğe sayısını gösteren küçük kırmızı rozet var. Sayfayı açınca görülmüş sayılır, sonra yalnızca yeni çıkanlar rozete eklenir (görüldü bilgisi bu tarayıcıda tutulur). Rozete yalnızca işlem gerektirenler girer (uzun süredir okutmayan, dünkü eksik giriş/çıkış, tanımsız kart); "gelmeyenler" listesi sayfada görünür ama rozete girmez (her gün yenilenir, Bugün sayfasında zaten var); izin hatırlatmaları da girmez.
- "Canlı okutma akışı" Sistem sayfasına taşındı; "Bu ayın özeti" Bugün'den kalktı (Personel sayfasında var). Nöbet bilgisi tek satırlık şerit oldu.
- Kategori süzgeci ("Süzgeci kaldır") kalktı; yerini akordeon aldı.

## 1.12.0
Güvenlik ve sağlamlık:
- **Yedekler yalnızca yöneticiye**: `/yedek/<ad>` ve `/api/yedekler` giriş açıkken sadece yönetici, kapalıyken yönetim şifresi (varsa) ister; Sistem sayfasındaki İndir bağlantısı şifreyi başlıkla gönderir. Yedek DB'ler oturum jetonu taşımaz
  (`yedek_al` kopyadaki `oturum` tablosunu boşaltır; eski yedekler de ilk açılışta temizlenir). Oturum jetonları DB'de **sha256 olarak** saklanır (çerez aynı); geçişte mevcut oturumlar silinir, kullanıcılar yeniden giriş yapar.
- **CSRF / DNS rebinding**: tüm POST'larda `Content-Type: application/json` zorunlu (nöbet dosyası önizlemesi `application/octet-stream`), değilse 415; `Origin` varsa `Host` ile aynı olmalı, değilse 403; `Host` yalnızca IP ya da `localhost` ve panel portu olabilir
  (bilgisayar adıyla erişim için `config.json` > `izinli_adlar`), değilse 403. Aynı makineden gelen güncelleme POST'u (eski başlatıcılar) Content-Type kuralından muaftır.
- `/api/topla` yetki ister (giriş açıkken yönetici, kapalıyken yönetim şifresi); `/api/guncelleme?yeni=1` uzak kontrolü en fazla 60 sn'de bir yapar.
- `install.ps1`: `C:\EnGoPerPanel` için Users grubuna Modify **verilmez**; yalnızca kurulumu yapan kullanıcıya verilir, eski kurulumlardaki Users izni kaldırılır.
- HTTP: bağlantı zaman aşımı 30 sn (slowloris), geçersiz `Content-Length` 400, bozuk gövde/eksik alan/aşırı değer 400 (500 değil), en fazla 1 yıllık aralık (rapor, ham, personel, detay, karşılaştırma, izin, nöbet, dışa aktarma), yıl 2000-2100, kart no en çok 10^9.
- **Tek örnek**: Windows'ta `allow_reuse_address` kapalı (aynı porta ikinci süreç bağlanamaz); ayrıca `data\panel.kilit` dosya kilidi (ikinci panel / `--bir-kez` "zaten çalışıyor" deyip çıkar; `--yeniden-baslatma` kilidi 30 sn bekler). Cihaz tek bağlantı kabul ettiği için iki toplayıcı aynı anda çalışmaz.
Kimlik / eşleştirme:
- **Personel.DBF yenileme**: KARTNO yalnızca `[0-9]{1,9}`; bozuk satır (ör. `²`) tüm yenilemeyi durdurmaz; yenileme hatası toplama turunu engellemez. 255 karakterden uzun DBF alanları doğru okunur.
- **Aynı KARTNO birden çok kişide**: İSTENCTAR (işten çıkış) boş olan tercih edilir, hepsi boşsa DBF'deki son satır; Sistem sayfasında "EnGoPer'de aynı kart numarası birden çok kişide" uyarısı.
- **ISEGTARIHI / ISTENCTAR** (yalnızca bu iki alan) panelde işe giriş / işten çıkış boşsa varsayılan olur; panelde girilen değer önceliklidir. İşten ayrılanlar otomatik aktif listesinden düşer, işe giriş tarihleri izin bakiyesi kıdemini besler.
- `collector.ps1`: OpenCommPort'tan sonra bir kez `EnableDevice(true)` (önceki tur zaman aşımıyla öldürüldüyse cihaz kapalı kalmasın).
Hesaplama:
- **Veri günü** = o gün okutma VAR ya da en az bir başarılı (OK) okuma turu VAR: nöbet, istatistik, puantaj, kişi takvimi ve geçmiş/bugün ekranları aynı kararı verir (tur kaydı yoksa eski davranış).
- Puantaj "G"/gelmedi, işe giriş ya da ilk okutma öncesi günleri saymaz; tam gün izinli ama okutması olan gün **X** (izin toplamına girmez).
- Rapor "Gelmeyen günleri de göster" dönem içinde ayrılanları da kapsar; uzun süre okutmama uyarısı son izin gününü de sayar (izinli kişi uyarılmaz); Bugün/geçmiş gün izinli listesi ve Telegram özetleri silinmiş/ayrılmış kişileri dışlar.
- **Yıllık izin hakkı** İş Kanunu m.53'e göre: 1-5 yıl (5 dahil) 14, 5'ten fazla 15'ten az 20, 15 ve üzeri 26 gün. Mesaiyi tamamen kapsayan saatlik izin tam gün izinli sayılır.
- Personel sayfası çalışma süresi mola düşülmüş net süredir (puantajla aynı). Kademe tamamlama: giriş ya da çıkış tek başına verilirse eksik alan alt kademeden (kategori → genel) alınır; kayıtta giriş-çıkış (ve cumartesi çifti) birlikte girilmelidir.
- Telegram akşam özeti: "İçeride" olanlar yalnızca mesai bitişi + erken tolerans geçtiyse çıkış okutmayan sayılır. `ayikla`: tam eşik (3 dk) aynı okutma. Nöbet sayfası ayrılmış/silinmiş nöbetçiyi saymaz.
Arayüz:
- Hızlı arama Enter'ı bayat listeyi açmaz; kişi sayfası / Bugün / düzeltme penceresi geç gelen yanıtla ezilmez; toplu kategori ataması yalnızca görünen seçili kişilere uygulanır ("N kişi seçildi (M gizli, uygulanmaz)");
  kategori tablosu ile uzun-okutmama düğmeleri artık aynı `data-k` özniteliğini paylaşmaz.
Başlatıcı:
- `baslat.pyw`: panel ayağa kalkmıyorsa ve son güncelleme 90 sn'den uzun süredir "bekliyor"da kaldıysa kodu geri alıp paneli başlatır. Güncelleme çağrısı zaman aşımı 420 sn (sunucu en kötü ~400 sn: tur kilidi 180 + 7 indirme x 30 + yedek); sunucu senkron çalışmaya devam eder.

## 1.11.1
- **Gelinmeyen günler artık görünür**: kişi sayfasındaki *Günlük kayıtlar* dönemdeki her gün için satır içerir (en yeni üstte): okutmasız beklenen geçmiş günler **GELMEDİ** (nöbet cumartesisi **NÖBETE GELMEDİ**; [İzin gir] ve [Düzelt] düğmeleriyle),
  tam gün izinli günler **İZİNLİ**, mağaza kapalı günler **KAPALI**. Beklenmeyen günler (Pazar, çalışmadığı gün, nöbetsiz cumartesi, işe giriş öncesi/çıkış sonrası) ve sistemde hiç verisi olmayan günler satır olmaz.
  Bugün beklenen, okutması yok ve saat mesai girişi + geç toleransını geçtiyse "GELMEDİ (bugün)" satırı çıkar (takvimde de gelmedi stili); "Gelmedi (gün)" sayısı yalnızca geçmiş günleri sayar ("bugün dahil değil").
  Takvim, "Gelmediği günler" ve liste tek kaynaktan (`eksik_gun_satirlari`) beslenir.
- **Raporlar > Günlük giriş-çıkış**: **Gelmeyen günleri de göster** kutusu (varsayılan kapalı; tek kişi ya da tüm aktif personel) ve durum süzgecinde **Gelmedi** (kutuyu kendiliğinden açar). Özet satırında gelmedi sayısı; Excel/CSV kutuya uyar (`/disa?...&gelmeyen=1`).
- **Bugün sayfasında gün seçici**: [‹] [Bugün] [Dün] [tarih] [›]; adres `#bugun` ya da `#bugun/2026-11-24` (gelecek tarih seçilemez, geçersiz adres bugüne döner; `GET /api/bugun?tarih=` geçersiz/gelecek için 400).
  Geçmiş günde başlıkta "geçmiş gün" rozeti, "Şu an içeride" yerine gelen/beklenen kategori kartı, KPI'lar (gelen, geç, erken, giriş/çıkış okutmayan, gelmeyen, izinli), gelmeyen / izinli satırları (aktif personel, 14 günlük pencere o güne göre) ve her satırda Düzelt (GELMEDİ'de İzin gir);
  Dikkat edilecekler, Yaklaşanlar ve Canlı akış gizlenir; otomatik 60 sn yenileme yalnızca bugün görünümünde çalışır. Veritabanı şeması değişmedi.

## 1.11.0
- **Bugün sayfası yerleşimi**: sıra artık KPI kartları, üst ızgara (solda geniş **Dikkat edilecekler**, sağda **Şu an içeride · kategoriye göre** ve **Yaklaşanlar**), bugünün listesi, canlı akış | bu ayın özeti.
  KPI kartına tıklayınca liste süzülür ve sayfa listeye yumuşakça kayar; liste başlığında aktif süzgeç yazar ve **Süzgeci kaldır** bağlantısı vardır (kategori satırı da aynı şekilde çalışır).
- **Aktif personel tanımı (tek fonksiyon)**: silinmemiş, işten çıkış tarihi geçmemiş ve (bir kategoride ya da son 60 günde okutması olan) kişi. Kategorisi olan kişi okutmasa da aktiftir; kategori sayıları, gelmeyen listesi,
  Personel sayfası, puantaj ve tüm personel listeleri bunu kullanır. "Son 60 günde okutanlar" kutuları **Sadece aktif personel** oldu. Personel sayfasında dönem içinde hiç okutması olmayan aktif kişiler de satır olur (gün 0, gelmedi sayısıyla).
- **Kategori kartı**: "içeride / beklenen" yanında **toplam N** yazar; uzun süredir okutmayan üye varsa uyarı simgesi ve ipucu ("1 kişi 14+ gündür okutmuyor") çıkar. Beklenen ve gelmeyen listelerine kategori üyeleri 14 gün şartı olmadan girer;
  uzun süredir okutmayanların yanında "X gündür okutmuyor" ya da "hiç okutmadı" etiketi görünür.
- **Dikkat edilecekler > Uzun süredir okutma yok · işten mi ayrıldı?** (en üstte, çerçeveli): aktif kişilerden son okutması N gün (Ayarlar > Genel mesai > "Uzun süre okutmama uyarısı (gün)", varsayılan 14) ya da daha eski olanlar ve hiç okutmayan kategori üyeleri.
  Satır: ad, kategori, "son okutma 29.04.2026 · 210 gündür okutmuyor". Düğmeler: **İşten ayrıldı** (tarih son okutma günüyle dolu gelir, düzenlenebilir; `isten_cikis` yazılır, kişi sayılara girmez, kategori üyeliği kalır),
  **İzin gir**, **Personeli sil** (onaylı), **Şimdilik gizle** (7 gün; `personel_ayar.uyari_erteleme`). Satıra tıklayınca kişi sayfası açılır; kişi sayfasında aynı uyarı şeridi ve düğmeler vardır.
  Yeni uç noktalar: `POST /api/ayar/isten_ayrildi`, `POST /api/ayar/uyari_ertele`; işlemler `personel_log`'a yazılır.
- **GİRİŞ YOK**: tek okutmalı günde okutma saati o günkü mesai başlangıcı ile bitişinin ORTASINDAN sonraysa (bitiş tanımsızsa 14:00) durum **GİRİŞ YOK** olur: o okutma çıkış sayılır, giriş boştur, geç hesabı yapılmaz,
  erken çıkış okutma saatine göre hesaplanır. Bugün için de geçerlidir (akşam tek okutma "İÇERİDE" değil "GİRİŞ YOK"; sabah tek okutma yine İÇERİDE; sonra yeni okutma gelirse normal akış). Tam gün izinli ya da mağaza kapalı günde tek akşam okutması normal çalışılmış (OK) sayılır.
  Her yerde yansıdı: Dikkat edilecekler'de **Dün giriş okutmayanlar** (Düzelt: saat alanına mesai GİRİŞ saati önden yazılır), Bugün KPI'ı ve satırında **Giriş ekle**, rapor filtresi/Excel, kişi takvimi ("Giriş okutulmamış", ÇIKIŞ YOK ile aynı kırmızı),
  Personel istatistikleri (`giris_yok` + döneme göre karşılaştırma), puantaj (hücrede g/ç işareti, iki yeni toplam sütunu, Excel), Telegram akşam özeti ve Bu ayın özeti ("en çok okutma eksiği olan": giriş yok + çıkış yok).
- Veritabanı: `personel_ayar.uyari_erteleme` sütunu eklendi (eski veritabanları açılışta otomatik yükseltilir; mevcut veri değişmez).

## 1.10.0
- **Güncelleme sağlamlaştırıldı** (3 düzeltme):
  - Dosyalar artık dal adresinden değil, GitHub API'den (`guncelleme_api`, `{dal}` yer tutucusu) alınan **commit SHA** adresinden iner (`<taban>/<sha>/<dosya>`): raw CDN önbelleği yüzünden yeni panel.py + eski index.html gibi tutarsız set gelmez. SHA alınamazsa güncelleme yapılmaz (dal adresine düşülmez). Kurulu SHA `data/kurulu_sha.txt` ve `guncelleme.json` içinde saklanır, Sistem sayfasında gösterilir.
  - Güncelleme sırasında tutulan toplayıcı kilidi, yeniden başlatma başarısız olursa hemen, süreç hiç çıkmazsa 60 sn sonra bırakılır (cihaz okuması durmaz).
  - `install.ps1`, Görev Zamanlayıcı dışında kalmış (güncellemeyle yeniden başlatılmış) panel python süreçlerini komut satırından bulup sonlandırır (`-Kaldir` dahil).
- **Bugün sayfası yenilendi**: "Son 14 gün" ve "Bugün giriş saatleri" grafikleri kaldırıldı; yerine **Dikkat edilecekler** (dün çıkış okutmayanlar → Düzelt, gelmeyenler → İzin gir, adı bilinmeyen kartlar → Tanımla,
  bu hafta başlayan/biten izinler), **kategoriye göre içeride / beklenen** (tıklayınca liste süzülür), **Yaklaşanlar** (nöbet, izinler), **canlı okutma akışı** ve **bu ayın özeti** kartları geldi. Yeni uç noktalar: `GET /api/ana`, `GET /api/ara`.
- **Kart no**: arayüzde ve Excel başlıklarında "Cihaz no" yerine "Kart no" (DBF'deki KARTNO metni, örn. 0081). Sol menüde **kart no / isim hızlı arama** (mobilde büyüteç). Personel aramaları baştaki sıfırları yok sayar.
- **Resmi tatil özelliği kaldırıldı** (RT/TÇ kodları, 13:00 arife kuralı, tatil tohumu, `tatil`/`tatil_yarim` alanları, Ayarlar > Resmi tatiller). `tatil` tablosu silinmedi ama artık okunmaz.
  Yerine **Mağaza kapalı günler** (Ayarlar > Kapalı günler): kapalı günde kimse beklenmez, okutan olursa geç/erken sayılmaz, puantajda **K**, takvimde ayrı stil, Bugün başlığında açıklama, nöbette "KAPALI".
- **Otomatik güncelleme**: Sistem sayfasında Güncelleme kartı; masaüstü başlatıcı açılışta yeni sürümü indirip kurar ve panel yeni sürümle dönmezse eski sürüme geri alır. Kod ve DB yedeği alınır; `config.json`, `data\`, `port.txt`,
  kısayol ve görev değişmez. Yeni uç noktalar: `GET /api/guncelleme`, `POST /api/guncelleme/uygula` (127.0.0.1'den oturumsuz), `GET /api/surum`, `GET /api/yenilikler`, `POST /api/ayar/guncelleme_ayar`.
  Yeni ayarlar: `guncelleme_dali`, `guncelleme_taban`, `otomatik_guncelleme`. `install.ps1` `C:\EnGoPerPanel` için Users grubuna Modify izni verir.
- `kapali_gun` tablosu eklendi (1.9.1 veritabanından geçişte ayarlar, kategoriler, görünen adlar, izinler ve kullanıcılar aynen korunur).
- Tanımsız (personel listesinde olmayan) numaralar artık "Gelmeyenler"e ve ay özetine girmez.

## 1.9.1
- Personeli bulması kolaylaşsın diye: kişi sayfası başlığında "✎ Adı düzenle" ve "Personeli sil / Geri al" düğmeleri (silinmişse kırmızı "silinmiş" rozeti), Personel sayfasında Ayarlar > Personel listesi'ne giden ipucu satırı (`#ayarlar/personelliste` bağlantısı).

## 1.9.0
- **Toplu kategori atama**: Personel sayfasındaki tabloda (ve Ayarlar > Personel listesi'nde) onay kutuları ve "tümünü seç"; seçince yapışkan çubuk çıkar:
  "N kişi seçildi · Kategoriye ata: [liste / Kategorisiz yap] [Uygula] [Seçimi temizle]". Satıra tıklayınca kişi sayfası açılmaya devam eder, onay kutusu gezinmeyi tetiklemez.
- **Personel yönetimi** (Ayarlar > Personel listesi): görünen adı değiştir (EnGoPer adı korunur, altında "EnGoPer'de: …" yazar), kişiyi **sil / geri al**, EnGoPer'de olmayan kişiyi **ekle**,
  cihazda okutması olup adı bilinmeyen numaraları **tanımla**. Hiçbir şey Personel.DBF'e, EnGoPer'e ya da cihaza yazılmaz; okutmalar cihaz numarasıyla eşleşmeye devam eder.
  Görünen ad her yerde (rapor, puantaj, bugün, nöbet, izin, Excel, Telegram…) tek noktadan çözülür. Silinen kişi Personel/Puantaj/Gelmeyen/izin bakiyesi/seçim listelerinden çıkar,
  geçmiş raporlarda "(silindi)" ile görünür; cihazdan yeni okutması gelirse Bugün'de "silinmiş personel" uyarısı çıkar. DBF yenilemesi görünen adı ve silindi bayrağını ezmez, elle eklenen kişiyi silmez.
  Nöbet isim eşleştirmesi görünen adla da eşleşir. Değişiklikler `personel_log` tablosuna yazılır.
- Yeni API: `GET /api/personel_liste`, `GET /api/tanimsiz_numaralar`, `POST /api/ayar/personel_ekle|personel_duzenle|personel_sil|personel_geri_al`.
- 1.8.0'dan geçişte `personel_ayar.gorunen_ad`, `personel_ayar.silindi`, `personel.kaynak` sütunları ve `personel_log` tablosu otomatik eklenir (otomatik yedek alınır).

## 1.8.1
- **Tablolar pencereye sığar**: Personel sayfasında "En çok geç kalanlar / gelmeyenler" kartları tablonun üstüne (yan yana) alındı, tablo tam genişlik kullanır. Bugün tablosu da tam genişlik,
  grafikler altında. Tablolar sıkılaştırıldı (küçük dolgu, süreler gerekirse iki satıra sarılır). Ayarlar > Kategoriler ve Personel saatleri tabloları saat çiftleri ve çalışma günleri alt satırda olacak şekilde
  yeniden düzenlendi. Puantaj'da aylık toplamlar ızgaranın altında ayrı, kaydırmasız tabloda; ızgarada ad sütunu sabit. 1024 / 1280 / 1366 px'te tablo içi yatay kaydırma yoktur.
- **Kategoriye personel ekleme**: Ayarlar > Kategoriler'de her satırda "Personel (N)" düğmesi (arama, son 60 gün filtresi, onay kutulu liste, taşınacak kişi uyarısı); kişi sayfası > Düzenle'de Kategori seçimi;
  Personel saatleri'ndeki toplu atama çubuğu "Seçili kişileri kategoriye ata: [liste] [Uygula]" olarak belirginleştirildi.

## 1.8.0
- **Puantaj ve fazla mesai**: aylık ızgara (X, İ, R, Ü, HT, RT, TÇ, G), satır toplamları (çalışılan gün, çalışma süresi, fazla mesai, eksik süre, geç, izin/rapor/ücretsiz/gelmedi/tatil çalışması), Excel çıktısı.
  Fazla mesai yöntemi (haftalık eşik ya da günlük) ve günlük mola Genel mesai'den ayarlanır; ay sınırındaki haftalar haftanın tamamı üzerinden hesaplanır ve haftanın son gününün (Pazar) ayına yazılır.
  Kişi sayfasında dönem için fazla mesai ve eksik süre kartları.
- **Yıllık izin bakiyesi**: kıdeme göre hak (14/20/26 gün), kullanılan, elle girilen devir, kalan ve sonraki hak (İzinler > Bakiye, kişi sayfasında "Yıllık izin" kartı).
- **Panel şifresi**: kullanıcılar (yönetici / izleyici), oturum çerezi, giriş sayfası; izleyici salt okunur. `py panel.py --giris-kapat` kilitlenme önlemi. Giriş açıkken `yonetim_sifresi` devre dışıdır.
- **Telegram bildirimleri**: sabah/akşam özeti ve cihaz uyarısı, test mesajı, durum Sistem sayfasında; token maskelenir ve log'a yazılmaz.
- **Önceki dönemle karşılaştırma**: Personel sayfası özet kartlarında değişim yüzdesi.
- Tam gün resmi tatilde okutması olan kişide geç / erken / çıkış yok sayılmaz (tam gün izin gibi); satırda `tatil` alanı kalır, puantajda "tatil çalışması" olarak geçer.
- Ayarlar > Personel saatleri tablosu 1366 px genişlikte kaydırmasız sığar (çalışma günleri ad sütununun altında).
- Eski sürümden geçişte `izin_devir` sütunu ile `kullanici`, `oturum` tabloları otomatik eklenir (ilk açılışta otomatik yedek alınır).

## 1.7.0
- **Özellik anahtarları** (Ayarlar > Özellikler): nöbet, izin, okutma düzeltme ve resmi tatil tek tek kapatılabilir. Kapalı özellik menüden/kartlardan/düğmelerden
  kalkar ve hesaplara katılmaz (izin kapalıysa izinler gelmedi/mesai hesabını etkilemez, tatil kapalıysa tatiller yok sayılır, nöbet kapalıysa cumartesi nöbetten beklenmez).
  Puantaj, izin bakiyesi, panel şifresi ve Telegram bildirimi 1.8.0'da çalışır hale geldi.
- **Kişiye göre çalışma günleri**: genel, kategori ve personel bazında Pt–Ct günleri (öncelik personel > kategori > genel; boş = üst kademeden devral).
  "Gelmedi", Bugün'deki "Gelmeyenler", takvim ve toplu izin girişi artık kişinin kendi günlerine göre çalışır.
  Cumartesi çalışma günü değilse kişi sadece nöbet listesindeki cumartesilerde beklenir. Pazar her zaman kapalıdır.
- **Okutma düzeltme**: unutulan okutma elle eklenir (`cihaz=ELLE`), yanlış okutma silinmez gizlenir; açıklama zorunlu, her işlem `duzeltme_log` tablosuna (işlemi yapanın IP'siyle) yazılır
  ve Geri al ile eski haline döner. Kişi sayfasında "Düzelt" düğmesi, takvimde güne tıklayınca menü, Bugün'de "Çıkış ekle". Düzeltilen günler rapor ve tablolarda ✎ ile işaretlenir; Excel'e "Düzeltme" sütunu eklendi.
  Gizli okutmalar bütün rapor ve hesaplardan düşer; toplayıcı aynı kaydı tekrar okusa da gizli kalır.
- **Resmi tatiller** (Ayarlar > Resmi tatiller): 2026-2027 sabit tatilleri ve 2026 dini bayramları hazır gelir (2027 dini bayramlarını siz ekleyin). Tam gün tatilde kimse beklenmez,
  yarım günde (arife) mesai çıkışı 13:00 kabul edilir. Takvimde ayrı renk, Bugün başlığında tatil adı; tatilde çalışana "Tatil" rozeti.
- **İşe giriş / işten çıkış** tarihi (kişi sayfası > Düzenle): çıkıştan sonra ve girişten önce kişi beklenmez; ayrılanlar Gelmeyenler listesine girmez,
  Ayarlar > Personel saatleri'nde "Ayrılanları gizle" ile saklanır.
- Cihaz okuması toplama aralığının 3 katından uzun süredir yapılamıyorsa üstteki uyarı şeridi kırmızı olur ve Sistem sayfasına link verir.
- Takvimdeki gün adı kısaltması düzeltildi (Pazartesi artık "Pzt", Pazar "Paz").
- Veritabanı geriye uyumlu genişletildi (yeni sütunlar ve `tatil`, `duzeltme_log` tabloları otomatik eklenir; mevcut veri silinmez; ilk açılışta otomatik yedek alınır).

## 1.6.0
- İzin takibi: tam gün ve saatlik izin (yıllık, raporlu, mazeret, ücretsiz, diğer), tarih aralığıyla toplu giriş.
  Tam gün izinli gün "gelmedi" sayılmaz; saatlik izin beklenen giriş/çıkış saatini kaydırır.
- İzinler sayfası, personel takviminden tıklayarak izin girme, Bugün sayfasında "İzinli" kartı.
- Sürüm numarası ve otomatik yedekleme: her gün, her yeni sürümde ve her kurulumda; Sistem sayfasında yedek listesi/indirme.

## 1.5.0
- Süreler "1 saat 10 dakika" biçiminde (panel ve Excel).

## 1.4.0
- Dashboard arayüzü (açık/koyu tema, ikonlar), Personel sayfası, kişi detayı ve renkli takvim, grafikler.
- Demo modu kaldırıldı.

## 1.3.0
- Nöbet isim eşleştirmelerini düzenleme, kayıtlı nöbetleri düzeltme, tek tek nöbet ekleme/çıkarma.

## 1.2.0
- Ayarlar: genel mesai, kategoriler ve personel bazında çalışma saatleri; erken çıkış hesabı.

## 1.1.0
- Aylık nöbet çizelgesi yükleme (Excel/CSV) ve cumartesi nöbet takibi.

## 1.0.0
- Cihazdan salt-okunur toplama, SQLite, web panel, Excel/CSV dışa aktarma, kurulum betiği.
