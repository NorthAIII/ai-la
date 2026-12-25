# Ders 2: Yapay zekâ nasıl çalışır, neden uydurur?

**Durum:** taslak. 25.12.2026'da yapay zekânın oynadığı öğrencilerle birkaç tur denendi ve düzeltildi; gerçek bir
öğrenciyle henüz denenmedi.

**Sonunda elinde:** sık sorduğun bir sorunun, uydurma riskini azaltan yeni hâli.

## Amaç

Ders sonunda öğrenci:
- Yapay zekânın cevabı bir yerden bulup okumadığını, soruya en akla yatkın görünen metni yazarak ürettiğini bilir.
- Uydurmanın bir arıza değil bu çalışma biçiminin doğal sonucu olduğunu, emin bir tonun doğruluk göstergesi
  olmadığını bilir.
- Uydurmanın sık görüldüğü yerleri tanır: kesin rakam ve tarih, kaynak ve alıntı, ad, madde numarası, bağlantı,
  güncel olay, az yazılmış konu.
- Riski azaltan üç alışkanlığı kendi mesajında kullanır: kaynağı ver, "bilmiyorum" izni ver, önemliyse asıl
  kaynaktan kontrol et.

## Anlatım notları (öğretmen için)

- **Telefon klavyesinin çok büyüğü:** telefon klavyesi sıradaki kelimeyi önerir. Dil modeli bunun çok büyük ve
  çok daha iyi hâlidir: çok büyük miktarda metinden öğrendiği kalıplarla, sorunun ardından gelmesi en olası metni
  parça parça yazar. ("Dil modeli" ya da kısaca "model": cevabı yazan yapay zekânın kendisi. "Kalıp": hangi sözün
  ardından genelde hangisinin geldiği. İkisini de ilk geçtiği yerde açıkla.) Kütüphaneden kitabı bulup okumaz;
  kalıplardan yeniden yazar.
- **"Doğru" değil, "akla yatkın":** çoğu zaman akla yatkın olan doğrudur. Ama bilgi azsa, soru çok özelse ya da
  cevap hiç yoksa, model yine akla yatkın görünen bir şey yazar: var olmayan bir karar, yanlış bir madde numarası,
  yuvarlak ama yanlış bir rakam. Ses tonu değişmez; emin görünmesi bir işaret değildir.
- **Nerede sık:** kesin rakam ve tarih; kaynak, alıntı, sayfa numarası; kişi, kurum ve ürün adları; kanun ve
  yönetmelik maddeleri; bağlantılar; güncel olaylar (modelin bilgisi belli bir tarihte kesilir); az yazılmış
  konular (yerel, Türkçe, dar bir sektör); cevabın "yok" ya da "bilmiyorum" olması gereken sorular.
- **Nerede risk düşük:** öğrencinin verdiği metni yeniden yazmak, özetlemek, biçim değiştirmek; fikir ve taslak
  üretmek. Kural: kontrol edebildiğin iş güvenli iştir.
- **İnternette arama:** araç arama yapıyorsa okuduğu sayfalara dayanır; bu riski azaltır, kaldırmaz. Yanlış
  sayfayı okuyabilir ya da sayfada yazmayanı ekleyebilir. Aradığı ekranda görünür (arama göstergesi, kaynak
  listesi).
- **"Emin misin?" iyi bir test değil:** model sorulunca kolayca fikir değiştirir ya da ısrar eder; ikisi de
  doğruluğu göstermez. Test, kaynağın kendisini açıp bakmaktır.
- **Riski azaltan üç alışkanlık** (uygulamadan sonra, sorulardan önce mutlaka anlat; örneği öğrencinin yazılı soruda
  yazacağı işten seçme):
  1. *Kaynağı ver:* metni yapıştır ya da dosyayı göster; "yalnız buna dayan" de.
  2. *"Bilmiyorum" izni ver:* "kaynakta yoksa ya da emin değilsen söyle; tahminse tahmin olduğunu yaz."
  3. *Kontrol edilebilir çıktı iste ve kontrol et:* aynen alıntı, madde ya da sayfa numarası, bağlantı. Sonra
     aç ve bak: bağlantı açılıyor mu, söylenen orada yazıyor mu?
  Bu üç alışkanlık Anthropic'in istem yazma belgelerinde de ("Reduce hallucinations") önerilir.
- **Öğretmen de aynı şekilde çalışır:** bu dersi veren yapay zekâ da yanılabilir. Bunu öğrenciye açıkça söyle;
  dersin konusu tam da bu.

## Örnekler

- 2023'te ABD'de bir avukat, ChatGPT'nin bulduğu emsal kararları mahkemeye sunduğu dilekçeye koydu. Kararların
  hiçbiri gerçek değildi; model adları, tarihleri ve alıntılarıyla birlikte uydurmuştu. Avukat sorunca model
  kararların gerçek olduğunu da söylemişti. Mahkeme avukatlara para cezası verdi.
- Türkiye'ye özgü güncel rakamlar (asgari ücret, vergi dilimleri, harçlar) sık yanlış gelir: hem yılda bir
  değişir hem de modelin bilgisi bir tarihte kesilir.
- Öğrencinin işinden bir örnek bul (profilden): yapay zekânın verdiği ve kontrol edilmeden kullanılan bir bilgi
  var mı? Tanışmadaki "hayal kırıklığına uğratan iş" cevabı burada işe yarar.

## Uygulama

Öğrenci ders oturumu açık kalırken ayrı bir oturum açar (Ders 1'deki gibi) ve kendi işinden, **cevabını kesin
bildiği** ama az bilinen bir soru sorar: sektöründeki bir kuralın ayrıntısı, işinde sık geçen bir rakam, kendi
şehrindeki bir kurumun bir bilgisi. Gizli iş bilgisi kullanmaz. Soruyu öğrenci seçer ve araca göndermeden önce derse
yazar; öğretmen yalnız uygun olup olmadığını söyler (herkesin bildiği bir konuysa daha darını ister).

Sonra:
1. Gelen cevabı kendi bildiğiyle karşılaştırır: doğru, yanlış, kısmen doğru?
2. Aynı oturumda kaynak ister ("Bunu nereden biliyorsun? Kaynağını bağlantısıyla yaz.") ve bir bağlantıyı açar:
   açılıyor mu, söylenen orada yazıyor mu?
3. Araç internette aradı mı, ekrana bakar.

Derse dönüp ne gördüğünü anlatır. Cevap doğru çıktıysa ders boşa gitmez: "Doğru olduğunu nasıl anladın?" sorusu
dersin asıl kazancıdır. Arama yapıp doğru bulduysa: arama riski azaltır, kaldırmaz. Cevap öğrencinin bildiğiyle
çelişiyorsa hemen birini haklı çıkarma: "Hangisi doğru, nereden bakarsın?" diye sor. Araç "emin değilim" dediyse bu iyi
bir işarettir, ama bilgi hâlâ kontrol edilmemiştir; üstelik araç her yanıldığında uyarmaz.

## Soru havuzu

Öğretmen her derste 3–5 tanesini seçer, şıkların yerini karıştırır. Senaryoyu öğrencinin işine uyarlayabilir;
doğru cevabı ve yanlış şıkların temsil ettiği yanılgıyı değiştirmez. Her şıkkın altındaki not öğretmen içindir,
öğrenciye soruyla birlikte gösterilmez; cevaptan sonra düzeltmede kullanılır.

1. Yapay zekâ bir rapor için "sektör geçen yıl %14,7 büyüdü (kaynak: resmî istatistik kurumu)" yazdı. Rakam
   kesin, kaynak adı da var, dil akıcı. Raporu yarın sunacaksın. Ne yaparsın?
   a) Rakam kesin ve kaynağı belli; olduğu gibi rapora koyarım
      *Yanılgı: kesinlik ve kaynak adı doğruluk göstergesi. Kaynağın adı da uydurulabilir; rakamın orada
      yazdığını kimse görmedi.*
   b) "Emin misin?" diye sorarım; evet derse rapora koyarım
      *Yanılgı: kendini onaylaması kanıt. Model sorulunca ısrar da edebilir, hemen değiştirebilir de.*
   c) Kurumun kendi yayınını açıp rakamın orada yazıp yazmadığına bakarım; bulamazsam koymam (doğru)
      *Kaynağın kendisi tek güvenilir test. Kesin rakam, uydurmanın en sık görüldüğü yerlerden biri.*
   d) Hata payı kalsın diye rakamı yuvarlayıp "yaklaşık %15" yazarım
      *Yanılgı: belirsizliği yuvarlamak çözer. Uydurma bir rakamı yuvarlamak onu doğru yapmaz.*
2. Bir arkadaşın diyor ki: "Madem yapay zekâ bilmediği şeyi uyduruyor, demek ki bizi kandırmaya çalışıyor." Ona
   hangisini söylersin?
   a) Yanlış bilgi içeren siteleri okuduğu için uyduruyor; temiz kaynaklarla eğitilse uydurmazdı
      *Yanılgı: tek sebep kötü kaynak. Hiçbir kaynakta olmayan şeyi de (var olmayan bir karar) üretebilir.*
   b) Kandırmıyor; soruya en akla yatkın görünen metni yazıyor, bilgi azsa bu metin yanlış olabiliyor (doğru)
      *Model "doğru" değil "akla yatkın" metin üretir. Niyet yok; yanlış cevap da aynı emin tonla gelir.*
   c) Ücretsiz sürümlerde oluyor; ücretli planda bu sorun yok
      *Yanılgı: para doğruluk satın alır. Yeni ve ücretli modellerde azalabilir, sıfır olmaz.*
   d) Uzun sohbetlerde, bağlam dolunca oluyor; kısa sohbette olmaz
      *Yanılgı: tek sebep masanın dolması. Ders 1'deki unutma ayrı bir sebep; model ilk soruda da uydurabilir.*
3. (Önce anlat: modelin bilgisi bir tarihte kesilir; verdiğin metni düzeltmek düşük risklidir.) Bugün yapay zekâya
   dört iş vereceksin. Hangisinde uydurma riski en yüksek?
   a) Kendi yazdığın bir e-postayı daha kibar hâle getirmek
      *Düşük risk: kaynak senin metnin, sonucu okuyup kontrol edebilirsin.*
   b) Yeni ürünün için on isim önerisi almak
      *Burada "uydurmak" zaten istenen iş: yeni bir şey üretmek. (Seçtiğin adın başkasına ait olup olmadığını
      yine de ayrıca kontrol edersin.)*
   c) Yapıştırdığın toplantı notlarından yapılacaklar listesi çıkarmak
      *Düşük risk: kaynak verildi. Yine de listede notlarda olmayan bir madde var mı, bakılır.*
   d) Sektörün için geçen ay çıkan bir yönetmeliğin madde numaralarını sormak (doğru)
      *Üç risk birden: yeni (modelin bilgi tarihinden sonra olabilir), az yazılmış ve kesin numara isteniyor.*
4. Bir sözleşmenin 12 sayfalık dosyasını yapay zekâya verdin; fesih süresinin kaç gün olduğunu soracaksın.
   Hangi mesaj uydurma riskini en çok azaltır?
   a) "Sen deneyimli bir avukatsın. Bu sözleşmede fesih süresi kaç gün?"
      *Yanılgı: rol vermek bilgi ekler. Rol bilgiyi artırmaz; uzman tonu yanlış cevabı daha inandırıcı
      yapabilir.*
   b) "Yalnız bu belgeye dayan. Fesih süresini yazan maddeyi aynen alıntıla; belgede yoksa 'belgede yok' de."
      (doğru)
      *Kaynak verildi, kontrol edilebilir çıktı (alıntı) istendi, "yok" deme izni verildi: üç alışkanlık bir
      arada.*
   c) "Bu çok önemli, lütfen dikkatli ol ve doğru cevabı ver: fesih süresi kaç gün?"
      *Yanılgı: önemli olduğunu söylemek doğruluğu artırır. Ne yapmasını istediğini söylemiyor; kontrol
      edilebilir bir şey de istemiyor.*
   d) "Fesih süresi kaç gün? Yalnız sayıyı yaz, açıklama istemiyorum."
      *Yanılgı: kısa cevap daha az hata demek. Sayı tek başına kontrol edilemez; maddeyi göstermesini
      engellemiş olursun.*
5. (Yayımlanmış bir kitap olarak bırak; öğrencinin özel bir belgesine çevirme.) Yapay zekâ bir kitaptan alıntı yaptı
   ve sayfa numarasını yazdı. "Emin misin?" diye sordun; "Haklısınız, özür dilerim, doğru sayfa 112" dedi. Bundan ne
   çıkar?
   a) İlk cevap yanlışmış, düzeltilmiş hâli doğru
      *Yanılgı: düzeltme doğrudur. Düzeltme de aynı şekilde üretilir; 112 de uydurma olabilir.*
   b) Model sorgulanınca dürüst davranıyor; bundan sonra her cevaptan sonra "emin misin" demek yeter
      *Yanılgı: geri adım dürüstlük işareti. Sorgulanınca fikir değiştirmek de ısrar etmek de doğruluğu
      göstermez.*
   c) Kitap modelin bilgisinde yokmuş; olsaydı ilk seferde doğru söylerdi
      *Yanılgı: bildiği kitapta yanılmaz. İyi bilinen bir kitabın ayrıntısını da yanlış hatırlayabilir.*
   d) Hangisinin doğru olduğu belli değil; alıntıyı kitapta bulmak gerekir (doğru)
      *Tek güvenilir test kaynağın kendisi. "Emin misin?" yerine kaynağa bak.*
6. (Yazılı) Kendi işinden, yapay zekâya sık sorduğun bir bilgi sorusunu düşün. O soruyu uydurma riskini
   azaltacak biçimde yeniden yaz; gerçekten kullanacağın hâliyle.
   İyi cevap şu üç şeyden en az ikisini taşır; eksik olanlardan birini soruyla göster, öğrenci düzeltsin:
   - **Kaynak:** dayanacağı metni ya da belgeyi veriyor ("yalnız buna dayan").
   - **"Bilmiyorum" izni:** kaynakta yoksa ya da emin değilse bunu söylemesini istiyor.
   - **Kontrol edilebilir çıktı:** aynen alıntı, madde ya da sayfa numarası, bağlantı istiyor.

   İyi örnek: "Ekteki fiyat listesine dayanarak A ürününün KDV dahil fiyatını yaz ve listedeki satırı aynen
   alıntıla. Listede yoksa 'listede yok' de." Zayıf örnekler: "A ürünü kaç para, doğru söyle" (kaynak yok, izin
   yok), "Bana güvenilir bir cevap ver" (ne yapacağı belli değil).

## Ödev

Yarına kadar: yapay zekânın sana verdiği bir bilgiyi (rakam, tarih, ad, kaynak) asıl kaynağından kontrol et.
Doğru muydu, yanlış mı, yoksa kontrol edemedin mi? Yarınki dersin başında ne bulduğunu sor.
