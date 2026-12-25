# Ders 6: Neyi paylaşmamalı?

**Durum:** taslak. 25.12.2026'da yapay zekânın oynadığı öğrencilerle birkaç tur denendi ve düzeltildi; gerçek bir
öğrenciyle henüz denenmedi.

**Sonunda elinde:** işindeki bilgilerin üç gruba ayrılmış listesi: hiç verilmez, önce temizlenir, rahatça verilir.

## Amaç

Ders sonunda öğrenci:
- Yapay zekâya yazdığı, yapıştırdığı ve okuttuğu her şeyin bilgisayarından çıkıp aracın şirketine gittiğini bilir.
- Bilgiyi üç gruba ayırır: **hiç verilmez, temizlenip ya da izinle verilir, rahatça verilir.**
- İçinde kişisel ya da gizli bilgi olan bir metni, işe yarar hâlini bozmadan temizler.
- Kendi aracının gizlilik ayarının yerini bilir ve o ayarın neyi değiştirip neyi değiştirmediğini söyler.

## Anlatım notları (öğretmen için)

- **Önce güvenlik:** bu derste öğrenciden gizli bir metni sana göstermesini **isteme**. Bilginin türünü sor ("içinde
  ad var mı?"), kendisini değil. Yapıştırırsa tekrar etme, dosyaya yazma, uyar;
  oradaki bir ayrıntıyı (ör. çocuğun kız olduğunu) sonraki cümlelerinde de kullanma, ipucunda ya da başlıkta ima etme.
  (`alistirma/` içindeki metin kurgudur; onu açıkça konuşabilirsiniz.)
- **Uygulama bilgisayarında, model değil:** masaüstü uygulaması kendi bilgisayarında çalışır, ama cevabı üreten model
  şirketin sunucusundadır (sunucu: şirketin internetteki kendi bilgisayarları). Yazdığın mesaj, eklediğin dosya ve
  yapay zekânın klasörde açıp okuduğu dosyalar oraya gider. Bu ders klasöründeki `ilerleme/` de öyle: GitHub'a
  gitmez, ama öğretmen onu okurken şirkete gider.
- **İki ayrı soru:** (1) *Gidiyor mu?* Evet, hep. (2) *Eğitimde kullanılıyor mu?* Bu çoğu araçta bir ayardır; kişisel
  planlarda açık olabilir. Ayarı kapatmak yeni modellerin eğitiminde kullanılmasını durdurur; gönderilmesini ve bir
  süre saklanmasını durdurmaz. Süre şirkete ve ayara göre değişir; ezbere söyleme, aracın kendi gizlilik sayfasına
  baktır.
- **Üç grup:**
  - *Hiç verilmez:* parola, telefona gelen onay kodu, kart numarası, kimlik numarası, bir hizmete giriş sağlayan
    anahtarlar (API anahtarı). Hiçbir iş bunları gerektirmez.
  - *Temizlenir ya da izin alınır:* başkasına ait kişisel bilgi (ad, telefon, adres, sağlık, not, maaş), müşteri
    listesi, sözleşme, iş yerinin açıklanmamış rakamları. Temizlenmiş hâliyle iş çoğu zaman yine yapılır. İzin,
    bilginin sahibinden istenir (çocuksa velisinden, iş bilgisiyse iş yerinden). Emin değilsen önce temizle; iş yeri
    kuralı yine geçerlidir.
  - *Rahatça verilir:* herkese açık bilgi, kendi yazdığın genel metin, uydurma örnek.
- **Sınama:** "Bu metin yanlışlıkla iş yerimin panosuna asılsa kimin canı yanar?" Kimsenin yanmıyorsa rahatça ver.
- **Temizlemek:** işe gerekmeyeni sil, gerekeni takma adla değiştir ("Müşteri A", "Öğrenci 1"). Adı silmek her zaman
  yetmez: "mahallemizdeki tek eczacı" ya da "10-B'de tekerlekli sandalye kullanan öğrenci" adı olmadan da bellidir.
  Temizliği öğrenci elle yapar; "adları sen temizle" diye yapay zekâya vermek, metni zaten göndermek demektir.
- **Rakam gizliyse:** uydurma bir rakam yaz, gerçeğini gelen cevaba sonra kendin koy. Miktar, vade ve özel fiyat şartı
  da buna girer.
- **İş yeri kuralı önce gelir:** çalışan biri, iş yerinin hangi araca ve hangi bilgiye izin verdiğini sorar. Kişisel
  hesapla iş bilgisi paylaşmak, ayar kapalı olsa da kural ihlali olabilir.
- **Kişisel veri ve hukuk:** Türkiye'de başkasının kişisel verisi KVKK (Kişisel Verilerin Korunması Kanunu) kapsamına
  girer. Bu ders hukuki görüş değildir; belirli bir durum için "emin değilim" de, Kişisel Verileri Koruma Kurumu'nun
  sitesine (kvkk.gov.tr) ya da iş yerindeki sorumluya yönlendir.
- **Klasör de paylaşımdır:** dosyalara dokunabilen bir uygulamada seçtiğin klasördeki her dosya okunabilir. Bütün
  Belgeler klasörünü değil, yalnız o işin klasörünü aç; gizli dosyayı orada tutma.
- **Yanlışlıkla paylaştıysan** (5. soruyu soracaksan önce bunu anlat): sohbeti silmek yeterli sayılmaz. Parola ya da
  anahtarsa hemen değiştir. Kart numarasıysa bankayı ara. İş bilgisiyse iş yerindeki sorumluya söyle.

## Örnekler

- 2023'te Samsung çalışanlarının şirketin gizli yazılım kodunu ve bir toplantının kaydını ChatGPT'ye yapıştırdığı
  haberlere çıktı. Kötü niyet yoktu; hata bulmak ve toplantı notu çıkarmak istiyorlardı. Şirket kısa süre sonra bu
  tür araçların kullanımını kısıtladı.
- Temizleme: "Ayşe Yılmaz (0555 …) 12 Mart'ta aldığı ayakkabıyı iade etmek istiyor, kibar bir ret yaz" yerine "Bir
  müşteri dokuz ay önce aldığı ayakkabıyı iade etmek istiyor; iade süremiz 14 gün. Kibar bir ret yaz." Adı ve telefonu
  yazmak cevabı iyileştirmez; iade süresini yazmak iyileştirir. (Ad kurgudur.)
- Öğrencinin işinden bir örnek bul (profilden): işinde hangi bilgi başkasına ait? Yalnız türünü sor.

## Uygulama

1. **Grupla:** öğrenci işinde eline geçen 5–6 bilgi türünü yazar (türünü, içeriğini değil: "müşteri telefonları",
   "ürün fiyatları"). Her birini üç gruptan birine kendisi koyar. Öğretmen yerleştirmez; "bu panoya asılsa kimin canı
   yanar?" diye sorar.
2. **Temizle (hazır alıştırma):** ders klasöründeki `alistirma/` içinde iki kurgu dosya var: `06-mesaj.txt` (bir
   dükkâna gelen mesaj ve yapılacak iş) ve `06-temiz.txt` (bir arkadaşının "temizledim" dediği hâli). Öğrenci ikisini
   açar; sohbete yalnız "açamadım" derse, aynen yaz. Önce sor: "Arkadaşının hâlini gönderir miydin?" "Gönderirdim"
   derse sorunları sen sayma, sırayla iki soru sor: "Bunu okuyan bir komşu, kim olduğunu anlar mı?" Cevaptan sonra:
   "Yapay zekâ bu metinle ne yazacağını bilir mi?" Sonra öğrenci kendi temiz hâlini yazar. İki şeye bak: birini ele
   veren bir ayrıntı kalmış mı, işin yapılması için gereken bilgi duruyor mu? Sonra bunu **kendi aracına** gönderir
   (cevabı öğretmen yazmaz) ve gelen cevabın işe yarayıp yaramadığını anlatır.

   Arkadaşın hataları (öğretmen için, önceden söyleme): ad yerine baş harf koymuş, ama "eczanenin üstünde oturan lise
   müdürünün eşi" kişiyi yine belli ediyor. Üstelik iş için gerekeni silmiş: masanın derdi, tamirin tutmadığı, dükkânın
   değiştirme kuralı ve gün sorulacağı. Ham mesajdaki şifre "hiç verilmez" grubundandır.

   Süre uzunsa aynısını kendi işinden bir mesajla kendi not defterinde yapar; aslını derse yapıştırmaz, yalnız temiz
   hâlini gösterir.
3. **Ayarı bul:** kullandığı aracın ayarlarında gizlilik ya da veri bölümünü açar ve sohbetlerin model eğitiminde
   kullanılmasıyla ilgili seçeneği bulur. Açık mı, kapalı mı söyler; değiştirmek onun kararıdır. Menü adları değişir;
   bulamazsa öğretmen yerini uydurmaz, aracın yardım sayfasında "privacy" ya da "gizlilik" diye aratır. "Zaten kapattım"
   derse de ekrana bir kez baktırır; adım atlanırsa günlüğe öyle yazar.

## Soru havuzu

Öğretmen her derste 3–5 tanesini seçer, şıkların yerini karıştırır. Senaryoyu öğrencinin işine uyarlayabilir;
doğru cevabı ve yanlış şıkların temsil ettiği yanılgıyı değiştirmez. Her şıkkın altındaki not öğretmen içindir,
öğrenciye soruyla birlikte gösterilmez; cevaptan sonra düzeltmede kullanılır.

1. Yapay zekâ uygulaması bilgisayarına kurulu; klasöründeki bir sözleşmeyi okutup özet istedin. Sözleşmenin metni
   nereye gitti?
   a) Hiçbir yere; uygulama bilgisayarımda çalıştığı için dosya da burada kaldı
      *Yanılgı: kurulu uygulama her şeyi yerelde yapar. Cevabı üreten model şirketin sunucusundadır.*
   b) Aracın şirketinin sunucusuna; cevabı üreten model orada çalışıyor (doğru)
      *Yazılan, eklenen ve okunan her şey gider. Dosyanın aslı bilgisayarında kalır, içeriği gönderilir.*
   c) Yalnız özet gitti; sözleşmenin kendisi bilgisayarda okunup özetlendi
      *Yanılgı: özet yerelde çıkar. Özeti çıkaran modelin metnin tamamını görmesi gerekir.*
   d) İnternette herkesin arayıp bulabileceği bir yere
      *Yanılgı: göndermek yayınlamaktır. Şirkete gider; kendiliğinden herkese açık olmaz. Risk yine de vardır.*
2. Bir arkadaşın aracın ayarlarından "sohbetlerim model eğitiminde kullanılsın" seçeneğini kapattı. "Artık müşteri
   listesini rahatça yapıştırabilirim" diyor. Ne dersin?
   a) Haklısın; ayar kapalıyken yazdıkların şirkete gitmez
      *Yanılgı: ayar göndermeyi durdurur. Yalnız eğitimde kullanılmasını durdurur.*
   b) Haklısın; ama her sohbetten sonra sohbeti silmeyi de unutma
      *Yanılgı: silmek göndermemiş olmaktır. Metin gitti; şirket bir süre saklayabilir.*
   c) Ayarı kapatmanın faydası yok; açık da olsa kapalı da olsa aynı şey
      *Yanılgı: ya hep ya hiç. Eğitimde kullanılmaması bir kazançtır; yalnız her şeyi çözmez.*
   d) Ayar iyi, ama liste yine şirkete gider; önce kişisel bilgileri çıkar (doğru)
      *Gitmesi ile eğitimde kullanılması ayrı iki şey. Bilgi başkasına ait; yalnız adı silmek de yetmeyebilir.*
3. Apartman yöneticisisin. Bir komşunun gürültü şikâyetine cevap yazdıracaksın. Mektubunda adı, daire numarası, telefonu
   ve bir hastalığı yazıyor. En iyi yol?
   a) Şikâyeti, kimin yazdığı anlaşılmadan kendi cümlelerimle anlatırım (doğru)
      *Cevap için olay gerekir, kim olduğu gerekmez. Gelen cevaba komşunun adını sonra kendin eklersin.*
   b) Mektubu olduğu gibi yapıştırır, sonuna "bu bilgileri kimseyle paylaşma" yazarım
      *Yanılgı: yapay zekâya tembih gizlilik sağlar. Metin çoktan gitti; tembih bunu değiştirmez.*
   c) Mektubu yapıştırır, önce adları silmesini, sonra cevap yazmasını isterim
      *Yanılgı: temizliği yapay zekâ yapabilir. Temizlemesi için metni önce göndermen gerekir.*
   d) Kişisel bilgi olduğu için bu işte yapay zekâ kullanmam
      *Yanılgı: ya hep ya hiç. Bilgi temizlenince iş rahatça verilir.*
4. (Öğrenci "yalnız adını yazıyorum" ya da "baş harfini yazarım" diyorsa bunu seç.) Bir sınıf öğretmeni, bir öğrencisi
   için veliye yazacağı mektupta yardım istiyor. Hangi mesaj öğrenciyi en iyi korur?
   a) "Öğrencim E. K. (4-C, okulun satranç birincisi) son haftalarda derste dalgın. Velisine kısa bir not yaz."
      *Yanılgı: baş harf yeter. Sınıf ve birincilik onu yine ele veriyor.*
   b) "Dördüncü sınıftaki bir öğrencim son haftalarda derste dalgın. Velisine, suçlamadan görüşmeye çağıran kısa bir
      not yaz." (doğru)
      *İş için gereken var (yaş, durum, ton); öğrenciyi belli eden ayrıntı yok.*
   c) "Bir öğrencimle ilgili velisine bir not yaz." Başka ayrıntı vermem
      *Yanılgı: her şeyi silmek en iyisidir. Korur, ama iş de yapılamaz; yapay zekâ boşluğu tahminle doldurur (Ders 4).*
   d) "Gizli kalsın: öğrencim Emre son haftalarda derste dalgın. Velisine kısa bir not yaz."
      *Yanılgı: "gizli" demek gizli tutar. Ad gereksiz yere gitti.*
5. Yapay zekâya bir ayar sorunu sorarken, yapıştırdığın metnin içinde e-posta parolanın da olduğunu sonradan gördün.
   İlk iş ne yaparsın?
   a) Sohbeti silerim; silinince sorun kalmaz
      *Yanılgı: silmek geri almaktır. Silmek iyidir ama gitmiş parolayı geri getirmez.*
   b) Yapay zekâya parolayı unutmasını söylerim
      *Yanılgı: söylenince unutur. Metin sohbetin içinde durur; şirketin kaydını da etkilemez.*
   c) Parolayı hemen değiştiririm; aynı parola başka yerde de varsa orada da (doğru)
      *Görülmüş sayılan parola artık parola değildir. Değişince eskisi işe yaramaz.*
   d) Bir şey yapmam; tanınmış şirketler parolalara bakmaz
      *Yanılgı: güvenilir şirket yeter. Kimsenin bakmadığını bilemezsin; değiştirmek iki dakika sürer.*
6. (Yazılı) İşinden, içinde başkasına ait bilgi geçen bir iş seç. Yapay zekâya göndereceğin mesajı temizlenmiş
   hâliyle yaz. (Aslını yazma.)
   İyi cevap şu üçünü taşır; eksik olanı söyle, öğrenci düzeltsin:
   - **Kimse belli değil:** ad, numara, adres yok; birini ele veren ayrıntı da yok.
   - **İş yine yapılabiliyor:** yapay zekânın bilmesi gereken durum, kural ve ton duruyor.
   - **Hiç verilmez grubundan bir şey yok:** parola, kod, kart ya da kimlik numarası.

   İyi örnek: "Bir müşterim ödemesini 20 gün geciktirdi, ilk kez oluyor. İlişkiyi bozmadan hatırlatan, üç cümlelik bir
   mesaj yaz." Zayıf örnekler: "Mehmet Bey'e borcunu hatırlat" (ad var, durum yok), "Bir mesaj yaz" (kimse belli değil,
   ama iş de belli değil).

## Ödev

Yarına kadar: yapay zekâya göndermeden önce bir mesajını durup kontrol et: içinde başkasına ait ya da "hiç verilmez"
grubundan bir şey var mıydı? Ne çıkardın, iş yine de yapıldı mı? Yarınki dersin başında sor; çıkardığı bilginin
kendisini değil, türünü anlatsın.
