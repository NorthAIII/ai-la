# Ders 1: Yapay zekâ seni neden unutuyor?

**Durum:** taslak. 25.12.2026'da yapay zekânın oynadığı öğrencilerle birkaç tur denendi ve düzeltildi; gerçek bir
öğrenciyle de yapıldı (3–11 Aralık).

**Sonunda elinde:** kendi işin için 5–10 satırlık bir açılış dosyan ve onu okuyan yeni bir oturum.

## Amaç

Ders sonunda öğrenci:
- Her oturumun boş bir masayla başladığını ve yapay zekânın dünkü konuşmayı kendiliğinden bilmediğini bilir.
- Kalıcı olması gereken bilginin sohbete değil dosyaya yazılması gerektiğini bilir.
- Kendi işi için ilk açılış dosyasını (`CLAUDE.md` ya da `AGENTS.md`) yazar.

## Anlatım notları (öğretmen için)

- **Masa benzetmesi:** Bir oturum, üzerinde yalnız o konuşmanın kâğıtlarının durduğu bir masadır (bağlam).
  Oturum kapanınca masa boşalır. Yeni oturum yeni, boş bir masadır.
- **Masa da dolar:** uzun bir oturumda eski kâğıtlar sıkıştırılır ya da düşer; bu yüzden uzun sohbetin başında
  söylenen bir şey sonunda unutulabilir.
- **Bildiğini sandığı şey nereden geliyor:** açılışta kendiliğinden okunan dosyalar (Claude Code'da `CLAUDE.md`,
  başka araçlarda `AGENTS.md` gibi). Oraya yazılan her şey her oturumun başında masaya konur.
- **Bu yüzden kısa tutulur:** açılış dosyası her oturumda yer kaplar. Uzun belgeler ayrı dosyada durur, açılış
  dosyası yalnız onların yerini söyler.
- **Tahmin etme, ölç:** bir dosyanın kaç token tuttuğunu göz kararı söyleme; araç gösteriyorsa ölç. Türkçe metin
  İngilizceden çok daha fazla token tutar; ilk denemede öğretmenin tahmini gerçeğin yarısı çıktı.
- Araçların "hafıza" özelliği varsa (bazı sohbet uygulamalarında) bunun da sınırlı olduğunu, neyin
  hatırlanacağını aracın seçtiğini söyle. Güvenilir yol dosyadır.

## Örnekler

- Öğrenci dün "raporlarda tarihleri gün.ay.yıl yaz" dedi; bugün yeni oturumda tarih yine yıl-ay-gün geldi.
  Sebep: kural sohbetteydi, dosyada değil.
- Öğrencinin işinden bir örnek bul (profilden): her seferinde baştan anlattığı bir şey var mı?

## Uygulama

Öğrenci kendi işi için 5–10 satırlık bir açılış dosyası yazar (öğretmen yardım eder, ama yazan öğrencidir):
kim olduğu, işi, yapay zekâdan genelde ne istediği, kesin kuralları (biçim, dil, ton).

Dosya **bu ders klasörüne yazılmaz**: buradaki `CLAUDE.md` ve `AGENTS.md` öğretmenin kurallarıdır, üzerine
yazılırsa ders bozulur. Öğrencinin kendi işi için kullandığı bir klasör seçilir (yoksa yeni bir klasör açılır) ve
dosya oraya, kullandığı aracın okuduğu adla (`CLAUDE.md` ya da `AGENTS.md`) yazılır. Klasörle çalışmayan bir sohbet
uygulamasında aynı metin projenin talimat alanına konur.

Sonra öğrenci o klasörde **yeni** bir oturum açar: ders oturumu açık kalır, yeni oturum ayrı bir pencerede ya da
sekmede başlar. Açık oturumu temizleyen bir komut (`/clear` gibi) önerme; o oturumdaki iş silinir. Araç bağlamı
gösteren bir komut sunuyorsa (Claude Code'da `/context`) yeni oturumda ilk iş onu çalıştırır ve açılış dosyasının
ne kadar yer tuttuğuna bakar. Sonra "Benim hakkımda ne biliyorsun?" gibi bir soru sorar. Gelen cevabı derse dönüp
anlatır; dosyanın okunup okunmadığını birlikte yorumlarsınız. Araç öğrencinin adını ya da e-postasını söylerse, bunun
dosyadan değil hesabından gelebileceğini açıkla.

**Dosyanın adı:** not defteri dosyayı gizlice `CLAUDE.md.txt` diye kaydedebilir, bilgisayar da sondaki `.txt`'yi
göstermeyebilir. Görünen ada güvenme: yeni oturuma "Bu klasördeki dosyaların tam adını listele" yazdır. En kolay yol,
dosyayı baştan o klasörde açılan oturuma kaydettirmektir: öğrenci metni kendisi yazar, "bunu CLAUDE.md adıyla aynen
kaydet" der. Dosya yine okunmadıysa doğru klasörün açıldığına bakın; olmazsa öğrenci oturuma "CLAUDE.md dosyasını oku"
diye başlar.

**Yeni başlayan öğrenci** "klasör" ve "yeni oturum" sözlerinde takılabilir. Klasörü bilgisayarında kendi açtığı bir
yer olarak anlat (ör. Belgeler içinde "isim"), adımları tek tek ver ve her birinden sonra ne gördüğünü sor. Uygulamanın
düğmelerini ezbere tarif etme; emin değilsen söyle.

## Soru havuzu

Öğretmen her derste 3–5 tanesini seçer, şıkların yerini karıştırır. Senaryoyu öğrencinin işine uyarlayabilir;
doğru cevabı ve yanlış şıkların temsil ettiği yanılgıyı değiştirmez. Her şıkkın altındaki not öğretmen içindir,
öğrenciye soruyla birlikte gösterilmez; cevaptan sonra düzeltmede kullanılır.

1. Dün uzun bir oturumda yapay zekâya müşteri listenin biçimini anlattın. Bugün yeni bir oturum açtın ve biçimi
   bilmiyor. En olası sebep?
   a) Uygulamanın hafıza ayarı kapalı, bu yüzden dünkü konuşma silindi
      *Yanılgı: hafıza ayarı her şeyi tutar. Açık olsa da neyi tutacağını araç seçer; konuşma da silinmez,
      yalnız yeni oturum onu görmez.*
   b) Biçimi tek mesajda anlattın; birkaç kez tekrarlasaydın kalıcı olurdu
      *Yanılgı: tekrar ederek ezberletmek. Model oturumlar arasında konuşmadan öğrenmez.*
   c) Yeni oturum dünkü konuşmayı görmez ve biçim bir dosyaya yazılmadı (doğru)
      *Her oturum boş masayla başlar; kalıcı olan yalnız açılışta okunan dosyalardır.*
   d) Dünkü oturum çok uzadığı için kaydedilirken biçim kısmı kesildi
      *Yanılgı: oturum sonunda bir "kayıt" yapılır. Uzun oturumda sıkıştırma olur, ama o oturumun içinde;
      yeni oturuma konuşmanın kendisi taşınmaz. Hafıza özelliği varsa yalnız aracın seçtiği notlar gelir.*
2. Şirketin 40 sayfalık el kitabının yapay zekâya her işte yardımcı olmasını istiyorsun. En iyi yol?
   a) El kitabının tamamını açılış dosyasına koymak
      *Yanılgı: ne kadar çok bilgi o kadar iyi. Açılış dosyası her oturumda masaya konur; uzun olursa yer
      kaplar, kullanım hakkını harcar ve önemli kurallar arada kaybolur.*
   b) Her oturumun başında el kitabını sohbete yapıştırmak
      *Çalışır ama her gün emek ister, unutulur ve masayı baştan doldurur. Yarım çözüm.*
   c) Uygulamanın hafızasına "el kitabını hatırla" diye bir kez söylemek
      *Yanılgı: hafıza her şeyi tutar. Hafıza neyi ne kadar tutacağını kendisi seçer; 40 sayfayı tutmaz.*
   d) Ayrı bir dosyada tutup açılış dosyasına yalnız yerini yazmak (doğru)
      *Açılış dosyası kısa kalır, yapay zekâ gerektiğinde el kitabını açar.*
3. Uzun bir oturumun sonunda yapay zekâ, oturumun başında koyduğun bir kurala uymamaya başladı. İş yarıda.
   Kural bir daha düşmesin diye ne yaparsın?
   a) Kuralı açılış dosyasına yazar, işi yeni bir oturumda sürdürürsün (doğru)
      *Uzun oturumda baştaki kâğıtlar sıkıştırılır ya da düşer. Kural dosyada olunca her yeni oturumun başında
      masaya gelir.*
   b) Aynı oturumda kuralı büyük harfle, "çok önemli" diyerek yeniden yazarsın
      *Yanılgı: vurgu kalıcılık sağlar. Bir süre işe yarayabilir, ama masa doluyken kural yine düşer.*
   c) Daha güçlü bir modele geçip aynı oturumda devam edersin
      *Yanılgı: sorun modelin zekâsı. Sorun dolmuş masa; model değişse de aynı uzun konuşma okunur.*
   d) Yapay zekâya kuralı neden unuttuğunu sorup açıklamasını beklersin
      *Yanılgı: model kendi içini bilir. Sebebi göremez; makul görünen bir açıklama uydurabilir.*
4. Açılış dosyana dört satır yazmayı düşünüyorsun. Hangisi oraya **en az** uyar?
   a) "Raporlarda tarihleri gün.ay.yıl biçiminde yaz."
      *Kalıcı biçim kuralı; tam açılış dosyasına göre.*
   b) "Bugün öğleden sonraki toplantının sunumunu bitireceğiz." (doğru)
      *Bir günlük iş. Dosyada kalırsa yarın ve sonraki günlerde yapay zekâyı yanlış yönlendirir; o günün
      oturumunda söylenir.*
   c) "Müşterilere yazarken 'siz' diye hitap et."
      *Her yazışmada geçerli bir ton kuralı; açılış dosyasına uyar.*
   d) "Fiyatları her zaman KDV hariç ver, KDV'yi ayrıca yaz."
      *Kalıcı iş kuralı; açılış dosyasına uyar.*
5. (Yazılı) Kendi işin için açılış dosyasına yazacağın üç kuralı yaz. (Uygulamada kurallarını zaten yazdıysa: "Dosyana
   eklemek isteyeceğin yeni bir kural yaz.")
   Öğretmen her kuralı şu üç ölçütle düzeltir ve hangisinin eksik olduğunu söyler:
   - **Tek davranış:** kural tek bir şey söylüyor.
   - **Kontrol edilebilir:** yapay zekânın uyup uymadığı çıktıya bakarak anlaşılıyor.
   - **Kalıcı:** her oturumda geçerli, bir günlük iş değil; parola ya da müşteri adı gibi gizli bilgi içermiyor.

   İyi örnek: "Tarihleri 03.12.2026 biçiminde yaz." Zayıf örnekler: "Profesyonel ol" (kontrol edilemez),
   "Bugünkü raporu bitir" (kalıcı değil), "Kısa, net ve Türkçe yaz, tablo kullan" (dört kural bir arada).

## Ödev

Yarına kadar: yapay zekâya baştan anlatmak zorunda kaldığın bir şeyi fark ettiğinde açılış dosyana ekle. Yarınki
dersin başında ne eklediğini sor.
