# Ders 5: "Bitti" dediğinde neye bakarsın?

**Durum:** taslak. 25.12.2026'da yapay zekânın oynadığı öğrencilerle birkaç tur denendi ve düzeltildi; gerçek bir
öğrenciyle henüz denenmedi.

**Sonunda elinde:** kendi işin için en çok üç maddelik bir kontrol listesi.

## Amaç

Ders sonunda öğrenci:
- "Bitti", "kontrol ettim", "hepsi doğru" sözlerinin bir iddia olduğunu, kanıt olmadığını bilir.
- Düzgün görünen bir çıktının (tablo, belge, sunum) tam da bu yüzden az kontrol edildiğini bilir.
- Bir çıktıya üç bakışla bakar: **istediğim bu mu, kaynakla tutuyor mu, kullanacağım yerde çalışıyor mu?**
- Kontrolün ne kadar süreceğini işin bedeline göre seçer: hepsine mi bakacak, birkaç satıra mı.

## Anlatım notları (öğretmen için)

- **Sıra:** bu derste önce hazır alıştırma (Uygulama'nın ilk bölümü), sonra anlatım. Öğrenci hatayı önce kendisi arar;
  üç bakışı ondan sonra, o hatalar üzerinden anlat. Alıştırmadan önce "satırları say" gibi bir yol gösterme.
- **Ders 2'den farkı:** Ders 2 tek bir *bilginin* doğru olup olmadığıydı (rakam, tarih, kaynak). Bu ders yapay
  zekânın *yaptığı işin* kontrolü: metin, tablo, dosya. Ders 2'yi baştan anlatma.
- **"Bitti" bir sözdür:** yapay zekâ işin bir parçasını atlayıp yine "tamamladım" yazabilir. Kötü niyet yok; "bitti"
  de öteki cümleler gibi üretilen bir cümledir. Kanıt, çıktının kendisidir.
- **Düzgün görünmek yanıltır:** hizalı bir tablo, başlıklı bir belge "kontrol edilmiş" gibi durur. Hata genelde
  biçimde değil içeriktedir: atlanan bir satır, yer değiştiren iki rakam, eklenmiş bir cümle.
- **Üç bakış:**
  1. *İstediğim bu mu?* Tarifteki "bitti" cümlesini (Ders 4) aç, maddeleri tek tek işaretle. Beş madde istediysen
     beş madde var mı?
  2. *Kaynakla tutuyor mu?* Verdiğin malzemeyle yan yana koy. Önce **say** (kaynakta 24 satır varsa çıktıda da 24
     mü?), sonra **eksik ve fazla** ara (atlanan var mı, benim vermediğim bir şey eklenmiş mi?), sonra rakam, ad ve
     tarihlere bak.
  3. *Kullanacağım yerde çalışıyor mu?* Dosyayı kendin aç; yapay zekânın anlattığına değil dosyaya bak. Formülü
     sonucunu bildiğin küçük bir örnekle dene. Mesajı alacak kişinin gözüyle bir kez oku.
- **Ne kadar kontrol** (sorulardan önce mutlaka anlat): yanlışın bedeli (Ders 3) belirler. Bedel yüksekse hepsine
  bakılır. Bedel düşük ve iş uzunsa sayıma ve birkaç satıra bakılır: baştan, ortadan ve sondan. Birkaç satırda bir
  hata çıkarsa artık hepsine bakılır.
- **Yapay zekâdan yardım istenebilir, ama son bakış öğrencinindir:** "Emin misin?" yerine şunu istemek daha
  yararlıdır: "Yapamadığın, atladığın ya da tahmin ettiğin yerleri listele." Yeni bir oturuma kaynağı ve çıktıyı
  verip farkları sordurmak da eksik bulur. İkisi de nereye bakılacağını gösterir; "sorun yok" demeleri kanıt değildir.
- **Hiç kontrol edemiyorsan:** çıktıyı anlamıyorsan önce sade dille anlattır, sonra kontrol edebileceğin tek bir şey
  seç. O da yoksa ve bedel yüksekse iş, bilen birine gider (Ders 3).
- **Yapay zekâyı çok kullanan ama sonucuna bakmayan öğrenci** için bu ders öne alınabilir. O zaman Ders 3 ve 4'e
  yapılan göndermeleri bir cümleyle açıkla.

## Örnekler

- Anthropic 2026'da yaklaşık on bin sohbeti inceledi. Önemli bir bilginin kontrol edildiği sohbetlerin oranı yalnız
  %8,7 çıktı. Yapay zekâ bitmiş görünen bir ürün (belge, kod) verdiğinde insanlar daha da az sorguluyordu.
- Bir kırtasiyeci elle tuttuğu 24 satırlık sipariş listesini tabloya çevirtti. Tablo düzgündü, altında toplam da
  vardı. Satırları sayınca 23 çıktı: aynı üründen iki ayrı sipariş tek satıra inmişti. Toplam da bu yüzden eksikti.
  (Kurgu örnek; öğrenciye gerçek olay diye anlatma.)
- Öğrencinin işinden bir örnek bul (profilden): yapay zekâdan alıp bakmadan kullandığı bir çıktı var mı?

## Uygulama

**Önce hazır alıştırma.** Ders klasöründeki `alistirma/` içinde iki kurgu dosya var: `05-kaynak.txt` (verilen istek
ve alışveriş notu) ve `05-tablo.txt` (yapay zekânın verdiği tablo). Öğrenciden ikisini kendisinin açıp yan yana
koymasını iste; sohbete yalnız "açamadım" derse, aynen yaz. Tek soru sor: "Bu tabloyla alışverişe çıkar mıydın?"
"Çıkardım" derse hata olduğunu söyleme, "Tablonun doğru olduğunu nereden biliyorsun?" diye sor. Yine bulamazsa ilk
ipucu "notla yan yana koy", ikincisi "kalemleri say". Bir hata bulunca "Başka var mı?" diye sor; kalanı birlikte
bulun ve her hatayı bulan bakışı adıyla söyle.

Hatalar (öğretmen için, önceden söyleme):
- *İstediğim bu mu?* İstekte "kendinden bir şey ekleme" yazıyor, tablonun altında bir öneri var.
- *Kaynakla tutuyor mu?* Notta 12 kalem var, tabloda 11: peçete atlanmış. Peynirin kilosu 260, tabloda 206.
- *"Kontrol ettim" sözü:* 12 kalemi aktardığını ve toplamı kontrol ettiğini yazıyor. Toplam (7.679) tablonun kendi
  satırlarıyla tutar, bu yüzden yalnız toplamaya bakan "doğru" der. Nota göre doğrusu 8.063.

**Sonra kendi işi.** 15 dakikalık derste bu kısım ödevdir; süre uzunsa derste yapılır. Öğrenci kendi işinden,
**doğrusunu kendisinin bildiği** küçük bir malzeme seçer: 10–15 satırlık bir liste, kısa bir not, bir fiyat listesi.
Gerçek kişi adı, telefon ve gizli rakam kullanmaz; gerekirse adları değiştirir. Hazır bir şeyi yoksa iki dakikada
kendisi uydurur (ör. on ürün, adet ve fiyat). Listeyi öğretmen yazmaz; en çok ilk satırı birlikte başlatırsınız,
çünkü doğrusunu öğrencinin bilmesi gerekir. Sıfırdan yazdırılan bir mesaj seçme: sayılacak ve yan yana konacak bir
kaynağı olmaz.

1. Ayrı bir oturumda bunu tabloya çevirtir (rakam varsa toplam da ister) ya da özetletir. Tarife bir "bitti"
   cümlesi koyar.
2. Sonuç gelince, yapay zekâya bir şey sormadan üç bakışı kendisi yapar ve süreyi tutar. Bu kadar kısa bir listede bütün
   satırlara bakılır.
3. Sonra aynı oturuma "Atladığın, değiştirdiğin ya da tahmin ettiğin yer var mı? Listele." yazar ve cevabı kendi
   bulduklarıyla karşılaştırır.

Derse dönüp şunu anlatır: kaç satır saydı, neyi neyle karşılaştırdı, ne buldu? "Baktım, doğru" yetmez; öğretmen "neye
baktın?" diye sorar ve bekler, bakılacak yerleri kendisi saymaz. Üç bakıştan biri ya da 3. adım eksikse yalnız onu
ister. İkinci kez "okudum" derse yalnız "neyle karşılaştırdın?" diye sor. Adımları tek tek ver: önce tarif, sonuç
gelince üç bakış. Hata çıkmadıysa ders boşa gitmez: artık doğru olduğunu tahmin etmiyor, biliyor. Kısa listelerde
hata çıkmaması olağandır; hata uzun ve karışık malzemede artar.

## Soru havuzu

Öğretmen her derste 3–5 tanesini seçer, şıkların yerini karıştırır. Senaryoyu öğrencinin işine uyarlayabilir;
doğru cevabı ve yanlış şıkların temsil ettiği yanılgıyı değiştirmez. Her şıkkın altındaki not öğretmen içindir,
öğrenciye soruyla birlikte gösterilmez; cevaptan sonra düzeltmede kullanılır.

1. Evdeki 60 kitabın listesini yapay zekâya yazar adına göre sıralattın. "Bitti, hiçbirini atlamadım, hepsini kontrol
   ettim" yazdı. İlk olarak ne yaparsın?
   a) Kontrol ettiğini söylediğine göre listeyi kullanmaya başlarım
      *Yanılgı: kontrol ettim sözü kanıt. O da üretilen bir cümle; kontrolün yapıldığını göstermez.*
   b) "Bir daha kontrol et" derim; ikinci kez de doğru derse kullanırım
      *Yanılgı: iki kez söylenen doğrudur. Aynı iddia tekrarlanır; kaynağa yine kimse bakmamış olur.*
   c) Kitapları sayar, sonra birkaçını listenin aslında ararım (doğru)
      *Sayım, atlanan satırı en hızlı gösteren kontroldür; karşılaştırma da rakam ve adları. Liste bir
      müşteriye gitseydi hepsine bakardın (4. soru).*
   d) Sıralamaya bakarım; harf sırası doğruysa içerik de sağlamdır
      *Yanılgı: düzgün görünen doğrudur. Hata çoğu zaman biçimde değil içeriktedir.*
2. Yapay zekâ dört sayfalık bir toplantı notunu bir sayfaya indirdi. Özet akıcı. Üç bakıştan "kaynakla tutuyor mu"
   için en işe yarar kontrol hangisi?
   a) Nottaki kararları tek tek özette arar, özette olup notta olmayan bir şey var mı bakarım (doğru)
      *İki yönlü kontrol: eksik ve fazla. Yalnız özeti okumak eksiği göstermez.*
   b) Özeti baştan sona dikkatle okur, mantıksız bir cümle var mı diye bakarım
      *Yanılgı: çıktıyı okumak yeter. Atlanan karar özette görünmez; mantıklı görünen bir ekleme de göze batmaz.*
   c) Özetin yazım hatalarına ve bir sayfayı geçip geçmediğine bakarım
      *Yanılgı: biçim kontrolü içeriği kapsar. Bu birinci bakış (istediğim bu mu); kaynakla ilgisi yok.*
   d) Aynı notu bir kez daha özetletir, iki özet birbirine benziyorsa kabul ederim
      *Yanılgı: tutarlılık doğruluktur. İki özet aynı kararı atlayabilir.*
3. (Öğrenci Ders 3'teki formül sorusunu yakında cevapladıysa bunu sorma.) Bir tabloya indirim hesaplayan bir formül
   yazdırdın. Hata vermiyor, hücrelerde rakamlar var. Doğru hesapladığını en iyi ne gösterir?
   a) Yapay zekânın formülü adım adım, mantıklı biçimde açıklayabilmesi
      *Yanılgı: iyi açıklama doğru sonuçtur. Yanlış formülün de inandırıcı bir açıklaması olur.*
   b) Formülün bütün satırlarda hata vermeden bir rakam göstermesi
      *Yanılgı: çalışan doğrudur. Yanlış sütunu alan formül de rakam gösterir.*
   c) Rakamların aşağı yukarı beklediğim büyüklükte görünmesi
      *Yararlı bir ilk bakış, ama küçük ve düzenli bir hatayı (ör. KDV'nin iki kez eklenmesi) kaçırır.*
   d) Sonucunu elle hesapladığım iki üç satırda aynı sonucu vermesi (doğru)
      *Bilinen sonuçla deneme: formülü anlamasan da doğruluğunu sınar.*
4. İki iş geldi: (1) yalnız kendin için kitap notlarının listesi, (2) müşterilere gidecek 40 ürünlük fiyat listesi.
   İkisini de yapay zekâ düzenledi. Kontrole ne kadar zaman ayırırsın?
   a) İkisine de aynı; kontrol ya yapılır ya yapılmaz
      *Yanılgı: kontrol tek boy. Süre sınırlı; bedeli düşük işe harcanan süre bedeli yüksek olandan eksilir.*
   b) Notlara göz atarım, fiyat listesinde 40 satırın hepsini aslıyla karşılaştırırım (doğru)
      *Kontrolün boyunu yanlışın bedeli belirler. Yanlış fiyat müşteriye gider; notlardaki hata yalnız seni etkiler.*
   c) Fiyat listesinde ilk beş satıra bakarım; onlar doğruysa gerisi de aynı yöntemle yapılmıştır
      *Yanılgı: başı doğruysa hepsi doğru. Atlama ve kayma ortada ya da sonda da olur; bedel yüksekken hepsine bakılır.*
   d) Notlara daha çok; fiyatlar rakam olduğu için yapay zekâ orada daha az yanılır
      *Yanılgı: bilgisayar rakamda yanılmaz. Dil modeli rakamı da metin gibi yazar; atlayabilir, karıştırabilir.*
5. Yapay zekâ bilgisayarındaki bir belgede üç düzeltme yaptığını yazdı ve üçünü de güzelce anlattı. Belge yarın
   gidecek. Ne yaparsın?
   a) Anlattığı üç düzeltme istediklerimle aynıysa belgeyi gönderirim
      *Yanılgı: rapor işin kendisidir. Anlatılan düzeltme dosyada yapılmamış olabilir.*
   b) Belgenin son hâlini yapay zekâya özetletir, özete göre karar veririm
      *Yanılgı: aracıyla bakmak bakmaktır. Yine anlatılana bakmış olursun; dosyayı görmemişsindir.*
   c) Belgeyi kendim açar, üç yeri bulur, başka bir yer değişmiş mi diye de bakarım (doğru)
      *Üçüncü bakış: dosyanın kendisi. Hem istenen yapılmış mı hem istenmeyen yapılmış mı görülür.*
   d) Belge bozulmuş olabilir diye düzeltmeleri baştan elle yaparım
      *Yanılgı: ya hep ya hiç. Üç yeri kontrol etmek baştan yapmaktan kısa sürer.*
6. (Yazılı) Bu hafta yapay zekâdan aldığın ya da alacağın bir çıktı seç. Onun için kendi kontrol listeni yaz: en çok
   üç madde, gerçekten uygulayacağın hâliyle.
   İyi cevap şu üçünü taşır; eksik olanı söyle, öğrenci düzeltsin:
   - **Neyle karşılaştıracağı belli:** tarif, kaynak dosya ya da elle yaptığı bir hesap.
   - **Gözle görülür:** her madde "oldu / olmadı" diye işaretlenebiliyor ("satır sayısı 40 mı").
   - **Bedele uygun:** hepsine mi, birkaç satıra mı bakacağını ve nedenini söylüyor.

   İyi örnek: "Fiyat listesi: 1) 40 satır var mı, 2) her fiyat eski listeyle aynı mı (hepsine bakarım, müşteriye
   gidiyor), 3) dosyayı telefonda açıp okunuyor mu diye bakarım." Zayıf örnekler: "Dikkatlice okurum" (neyle
   karşılaştıracağı yok), "Yapay zekâya kontrol ettiririm" (son bakış kendisinde değil).

## Ödev

Yarına kadar: yapay zekâdan aldığın bir çıktıyı kullanmadan önce üç bakışla kontrol et. Ne buldun, kaç dakika sürdü?
Yarınki dersin başında ne bulduğunu sor.
