# AI'la

**Yapay zekâyı kendi yapay zekânla, sana göre öğren.**

> **Durum:** deneme aşamasında (Aralık 2026). Sekiz ders yazıldı, hepsi taslak. Dersler yapay zekânın oynadığı
> öğrencilerle denendi; gerçek bir öğrenciyle yalnız Ders 1 yapıldı.

Kendi bilgisayarında, kendi yapay zekâ aboneliğinle ve kendi işinin üzerinden öğren. Ücretsiz ve açık.

## Kimin için

Yapay zekâyı yeni kullanmaya başlayan, başlamayı düşünen ya da yöntemsiz ("bodoslama") kullanan herkes. Amaç,
zaten kullandığın yapay zekâyı doğru kullanmak ve kendini sürekli geliştirmek. Yazılımcı olman gerekmez.

## Neden

Yapay zekâ eğitimi diye satılan şeylerin çoğu hayal satıyor: "30 günde uzman ol", "hazır komut paketi",
"ayda şu kadar kazan". Yapay zekâyla iş yapmayı öğrenmenin yolu, gerçek bir işi yaptırırken neyin neden
yanlış gittiğini görmek. Bu depo bunu yapar:

- **Öğretmen senin yapay zekân.** Depoyu kendi aracında açarsın, dersi o verir. Biz yalnız ders planını ve
  öğretmenin kurallarını yazdık.
- **Ders senin işinden.** Örnekler ve ödevler senin gerçek işin üzerinden yürür. Yalnız iki derste, hatayı kendin
  bulasın diye içine bilerek hata konmuş hazır bir alıştırma var.
- **Kısa ve düzenli.** Süreyi sen seçersin: günde 10 dakika da olur, 1–2 saat de. Bir ders 20–35 dakika tutar; vaktin
  daha azsa öğretmen onu iki güne böler. Her ders birkaç test sorusuyla biter; cevabın gerekçesiyle düzeltilir.
- **Vaat yok.** Öğretmen bilmediğini "bilmiyorum" diye söyler, aracın sınırlarını gizlemez.
- **İlerlemen sende.** Cevapların ve notların senin bilgisayarında durur (`ilerleme/` klasörü); GitHub'a ya da bize
  gelmez. Ama öğretmen senin yapay zekân olduğu için okuduğu ve yazdığı her şey, her sohbetin gibi, o aracın
  şirketine gider. Notlarına müşteri adı ya da gizli iş bilgisi yazma.

## Ne gerekiyor

- **Ücretli bir yapay zekâ planı** (ayda yaklaşık 20 $; ör. Claude ya da ChatGPT'nin ücretli planı). Dersler ek
  ücret istemez, ama aboneliğinin kullanım hakkından harcar. Ücretsiz plan desteklenmez.
- **O aracın bilgisayara kurulan uygulaması**, bir klasörle çalışabilen (ör. Claude masaüstü uygulaması, Codex
  uygulaması). Tarayıcıdaki sohbet ekranı yetmez: öğretmen bu klasördeki kuralları okumalı ve ilerlemeni dosyaya
  yazabilmeli.

Hangi araçlarda denendi:

| Araç | Durum |
|---|---|
| Claude Code (Linux; son deneme sürüm 2.1.356, 25 Aralık 2026) | Tanışma ve Ders 1 gerçek öğrenciyle; sekiz ders yapay zekânın oynadığı öğrencilerle |
| Claude masaüstü uygulaması (Code sekmesi, Cowork) | Denenmedi |
| Codex uygulaması | Denenmedi |

Denenmemiş bir araçta denediysen sonucu bu sayfadaki **Issues** bölümüne yazabilirsin; buraya ekleriz.

## Nasıl başlanır

1. Bilgisayarında yeni, boş bir klasör aç (ör. Belgeler içinde `ai-la`) ve yapay zekâ uygulamanda **bu klasörü** seç.
2. Şu cümleyi yapıştır:

       https://raw.githubusercontent.com/NorthAIII/ai-la/main/KURULUM.md adresindeki adımları oku ve sırayla uygula.

3. Sorduğunda onay ver. Dersler o klasöre iner, tanışma aynı sohbette başlar.

Sonraki her gün aynı klasörü açıp `ders` yazman yeter. Kötü bir günde `kısa` (5 dakika), ilerlemeni görmek için `durum`.

Tanışmada öğretmen kendini kısaca tanıtır, sonra seni tanır: ne iş yaptığını, yapay zekâyı neye kullandığını, neyi
öğrenmek istediğini ve derse ne zaman, ne kadar süre ayırabileceğini sorar.

**Bilmen gereken üç şey:**
- Yukarıdaki cümle, yapay zekâna internetteki bir sayfanın dediklerini yaptırır. Bunu yalnız güvendiğin bir adres için
  yap. Ne yapacağını önce görmek istersen [KURULUM.md](KURULUM.md) dosyasını oku, bir sayfadan kısa.
- Uygulamada yalnız bu klasörü seç, bütün Belgeler klasörünü değil. Dosya değiştirmeden önce onay soran ayarda kal.
- Kurulum yalnız Linux'ta, Claude Code ile denendi. Windows ve Mac'te takılırsan **Issues** bölümüne yaz.

**Elle kurmak istersen:** `git clone https://github.com/NorthAIII/ai-la.git` (Git yoksa bu sayfada **Code → Download
ZIP**), klasörü uygulamada aç, yeni bir oturumda `başla` yaz. ZIP ile kurduysan güncellemeyi de elle yaparsın.

## Güncelleme

Yeni dersler eklendikçe klasörde `git pull` (ya da yapay zekâna "dersleri güncelle" de). `ilerleme/` git dışında
durur; güncellemede silinmez.

## Dersler

Hepsi taslak; her dersin durumu kendi dosyasının başında yazar.

| Ders | Sonunda elinde |
|---|---|
| 1. [Yapay zekâ seni neden unutuyor?](dersler/01-hafiza.md) | Kendi işin için bir açılış dosyası |
| 2. [Yapay zekâ nasıl çalışır, neden uydurur?](dersler/02-uydurma.md) | Sık sorduğun bir sorunun, uydurma riskini azaltan hâli |
| 3. [Hangi iş verilir, hangisi verilmez?](dersler/03-hangi-is.md) | Kendi işlerinin listesi: hangisi verilir, hangisi bölünür |
| 4. [Bir işi iyi tarif etmek](dersler/04-is-tarifi.md) | Gerçekten gönderdiğin bir tarif ve boş kalıbı |
| 5. ["Bitti" dediğinde neye bakarsın?](dersler/05-kontrol.md) | Kendi işin için üç maddelik bir kontrol listesi |
| 6. [Neyi paylaşmamalı?](dersler/06-paylasma.md) | İşindeki bilgiler üç grupta: verilmez, temizlenir, verilir |
| 7. [Kullanım hakkın nereye gidiyor?](dersler/07-kullanim-hakki.md) | Bir işi yeni sohbete taşıyan devir notu |
| 8. [Kendi kullanımına bakmak ve öğrenmeyi sürdürmek](dersler/08-surekli-ogrenmek.md) | Gelecek hafta deneyeceğin tek alışkanlık |

Ders dosyalarında soruların cevapları da yazar. Öğrenciysen dosyaları açma, dersi öğretmenden al; `alistirma/`
klasörünü de öğretmen söyleyince aç.

## Lisans

Henüz seçilmedi; duyurudan önce seçilecek.
