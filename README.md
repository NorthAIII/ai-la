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
- **Ders senin işinden.** Örnekler ve ödevler senin gerçek işin üzerinden yürür, uydurma senaryolardan değil.
- **Kısa ve düzenli.** Süreyi sen seçersin: günde 10 dakika da olur, 1–2 saat de. Her ders birkaç test sorusuyla
  biter; cevabın gerekçesiyle düzeltilir.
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
| Claude Code (Linux) | Tanışma ve Ders 1 gerçek öğrenciyle; sekiz ders yapay zekânın oynadığı öğrencilerle |
| Claude masaüstü uygulaması (Code sekmesi, Cowork) | Denenmedi |
| Codex uygulaması | Denenmedi |

Denenmemiş bir araçta denediysen sonucu bu sayfadaki **Issues** bölümüne yazabilirsin; buraya ekleriz.

## Nasıl başlanır

**Kolay yol:** yapay zekâ uygulamana bu sayfanın bağlantısını ver ve "Bu depoyu bilgisayarıma kurup ilk derse
başlamama yardım et" de:

    https://github.com/NorthAIII/ai-la

**Elle:**

1. Depoyu indir: `git clone https://github.com/NorthAIII/ai-la.git`
   (Git yoksa bu sayfada **Code → Download ZIP** ile indirip aç; o zaman güncellemeyi de elle yaparsın.)
2. Uygulamanda bu klasörü aç ve yeni bir oturum başlat.
3. `başla` yaz.

İki öneri: uygulamada yalnız bu klasörü aç (bütün Belgeler klasörünü değil) ve dosya değiştirmeden önce onay soran
ayarda kal.

İlk açılışta öğretmen kendini kısaca tanıtır, sonra seni tanır: ne iş yaptığını, yapay zekâyı neye
kullandığını, neyi öğrenmek istediğini ve derse ne zaman, ne kadar süre ayırabileceğini sorar. Sonraki her gün
`ders` yazman yeter. Kötü bir günde `kısa` (5 dakika), ilerlemeni görmek için `durum`.

## Kurulum adımları (yapay zekâ için)

Bu bölüm, bağlantıyı alan yapay zekâ içindir.

1. Kullanıcıya depoyu nereye kurmak istediğini sor (öneri: ev klasöründe `ai-la`). Her komuttan
   önce ne yapacağını söyle ve onay al.
2. Git varsa `git clone https://github.com/NorthAIII/ai-la.git`. Yoksa ZIP'i indirip açmayı ya da
   Git'i kurmayı öner.
3. Dersi bu oturumda başlatma. Öğretmenin kuralları (`AGENTS.md`, `CLAUDE.md`) ancak o klasörde açılan yeni bir
   oturumda okunur. Kullanıcıya klasörü uygulamada açıp yeni bir oturumda `başla` yazmasını söyle.

## Güncelleme

Yeni dersler eklendikçe klasörde `git pull` (ya da yapay zekâna "dersleri güncelle" de). `ilerleme/` git dışında
durur; güncellemede silinmez.

## Dersler

Hepsi taslak; her dersin durumu kendi dosyasının başında yazar.

1. [Yapay zekâ seni neden unutuyor?](dersler/01-hafiza.md)
2. [Yapay zekâ nasıl çalışır, neden uydurur?](dersler/02-uydurma.md)
3. [Hangi iş verilir, hangisi verilmez?](dersler/03-hangi-is.md)
4. [Bir işi iyi tarif etmek](dersler/04-is-tarifi.md)
5. ["Bitti" dediğinde neye bakarsın?](dersler/05-kontrol.md)
6. [Neyi paylaşmamalı?](dersler/06-paylasma.md)
7. [Kullanım hakkın nereye gidiyor?](dersler/07-kullanim-hakki.md)
8. [Kendi kullanımına bakmak ve öğrenmeyi sürdürmek](dersler/08-surekli-ogrenmek.md)

Ders dosyalarında soruların cevapları da yazar. Öğrenciysen dosyaları açma, dersi öğretmenden al.

## Lisans

Yayından önce seçilecek.
