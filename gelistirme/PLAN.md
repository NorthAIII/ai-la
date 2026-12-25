# Geliştirme planı

**Amaç:** Yapay zekâyı yeni kullanmaya başlayan, başlamayı düşünen ya da yöntemsiz ("bodoslama") kullanan insanların,
zaten kullandıkları yapay zekâyı öğretmen yapıp onu doğru kullanmayı ve sürekli öğrenmeyi öğrendiği, ücretsiz ve açık
bir eğitim deposu. Satılan "hayal" eğitimlerin karşılığı: vaat yok, ölçülebilir beceri var. Kâr amacı yok.

**Bitti demek:** Depo GitHub'da herkese açık. Yabancı biri README'den 10 dakikada ilk dersine başlayabiliyor. Dersler
yayından önce Kıvanç'la en az 3–4 ders günü baştan sona denenmiş; denenmemiş ders yayında "taslak" diye işaretli.

**Başlangıç:** 1 Aralık 2026. **Yayın:** tarih açık, en erken 8 Aralık. Önce geliştirme ve en az 3–4 günlük deneme;
tarih deneme bitince kesinleşir.

## Kararlar

- **Dil (2.12):** Türkçe başlanır. Dünyada da tutması için sonra İngilizce sürüm çıkar.
- **Ad (4.12):** **AI'la**, depo `NorthAIII/ai-la`. Kıvanç: "hem gazla gibi hem de AI ile öğreniyorsun sonuçta."
  Alt başlık: "Yapay zekâyı kendi yapay zekânla, sana göre öğren." Eski adresler (`yapay-zeka-egitimi`,
  `kendi-yapay-zekanla`) yeniye yönlenir.
- **Herkese açık ama duyurusuz (4.12):** depo 4.12'den beri herkese açık, böylece deneyen kişi GitHub hesabı
  olmadan indirebilir. Duyuru (Facebook vb.) en az 3–5 ders hazır ve denenmiş olunca. Bundan sonra her push anında
  herkese görünür.
- **Deneme (2.12):** yayından önce geliştirilir ve en az 3–4 gün Kıvanç'la birlikte denenir. Dersin aksamaması için
  aşağıdaki "Günlük dersi aksatmamak" bölümü. **İkinci deneyen (4.12):** Kıvanç'ın Kıbrıs'taki bir arkadaşı, ~20 $'lık
  ücretli planla, sıfırdan (yabancı biri gibi) dener.
- **Kişiye özel (4.12):** ders her öğrenciye seviyesine ve işine göre uyarlanır. Kıvanç'ın kendi denemesi ileri
  seviyede ("seviyem yeni başlayana göre çok farklı"); kuralları ve akışı dener, yeni başlayanı temsil etmez.
  Dersler yeni başlayana göre yazılır; yeni başlayan için asıl deneme ikinci deneyenle.
- **Kitle (2.12):** yapay zekâya yeni başlayan, başlamayı düşünen ya da yöntemsiz kullanan kişi. Hedef "kendi
  sistemini kurmak" değil (o işi yapanlar var); yapay zekâyı doğru kullanmak ve sürekli öğrenmek. Çıkış noktası:
  Kıvanç 7 aydır kullanıyor, ne kadar doğru kullandığını ve kendini nasıl geliştireceğini bilmiyor.
- **Araç ve plan (2.12):** yalnız ücretli plan (ayda ~20 $; Claude, ChatGPT vb.) kullananlar için. Ders, öğrencinin
  işletim sistemine kurduğu masaüstü uygulamasından alınır (Claude masaüstü, Codex uygulaması vb.). Ücretsiz plan ve
  tarayıcıdaki sohbet desteklenmez. Hangi aracı kullandığı tanışmada sorulur.
- **Süre ve zaman öğrenciye göre (2.12):** günde 10 dakika da olur, 1–2 saat de; sabah ya da gün sonu. Tanışmada
  sorulur. Ders ek ücret istemez ama öğrencinin kendi aboneliğinden token harcar; bu açıkça söylenir.
- **Kurulum (2.12):** depo GitHub'da, README kurulumu anlatır. Öğrenci depo bağlantısını kendi yapay zekâsına verip
  "bunu nasıl kurup kullanırım" diye sorabilmeli; depoda yapay zekânın okuyup uygulayacağı bir kurulum talimatı olur.
  Git, güncellemeyi de kolaylaştırır (`ilerleme/` git dışında kalır). 25.12: tek cümleyle kurulum, `KURULUM.md`.
- **Ücretsiz resmî eğitimler (2.12):** öğrenci isterse öğretmen ücretsiz resmî kursları ve ücretsiz sertifikaları
  önerir (Anthropic, Google, BTK Akademi gibi). Liste, ücretsiz ve sertifikalı olduğu doğrulanarak yazılır.
- **Kâr amacı yok (2.12):** isteğe bağlı bir bağış bağlantısı sonra düşünülür.

## Nasıl çalışır

Öğretmen öğrencinin kendi yapay zekâsıdır. Depo yalnız iki şey verir: öğretmenin kuralları (`AGENTS.md`;
`CLAUDE.md` onu içeri alır) ve ders planları (`dersler/`). Öğrencinin ilerlemesi `ilerleme/`'de, git dışında.
Araçtan bağımsız kalmak için ders mantığı düz Markdown'da; özel komut ve eklenti yok.

## Sıra

Deneme günleri aynı zamanda geliştirme: dersten sonra görülen eksik aynı gün `AGENTS.md`'ye ya da ders dosyasına
işlenir. Bir gün ders kaçarsa sıra bir gün kayar; deneme "ders günü" sayısıyla ölçülür.

| Gün | Geliştirme | Deneme (Kıvanç, günde bir ders) |
|---|---|---|
| 2.12 | Benzer projeler araştırması (bitti). Açık sorulara gelen cevaplar plana işlendi | — |
| 3.12 | Kural düzeltmeleri (araştırma önerileri; aşağıdaki "aksatmamak" kuralları), Ders 1'in soruları. Ders 2 yazılmadı | 1. gün: `başla`, tanışma, Ders 1 sorulardan önce yarıda |
| 4.12 | Depo herkese açıldı, adı değişti. Kurallar ve ilk deneme notları commit edildi | Ders 1'in kalanı (sorular, ödev) |
| | *Buradan sonrası bir gün kayabilir (yukarıdaki kural).* | |
| — | Ders 2 ve 3. README'de ikinci deneyen için kurulum. Başka bir araçta deneme (Codex ya da Antigravity): `AGENTS.md`'yi okuyor mu, `ilerleme/` yazılıyor mu | 2. gün: Ders 2 |
| 5.12 | Sıradaki ders; denemeden çıkan düzeltmeler | 3. gün: Ders 3 |
| 6.12 | Temiz bir makinede yabancı biriyle kurulum denemesi: README'den ilk derse kaç dakika | 4. gün |
| 7.12 | README'nin son hâli, lisans, yayın kontrol listesi; yayın tarihi kesinleşir | 5. gün |
| 8.12 ve sonrası | Yayın (en erken). Sonra İngilizce sürüm | Ders sürer |

## Günlük dersi aksatmamak

Kıvanç'ın eski ders defteri (Kasım 2026) yarıda kaldı. Araştırmalar da aynı yeri gösteriyor: yapay zekâ öğretmen
denemelerinde asıl darboğaz öğrencinin aracı az kullanması; derse gelinen her ek gün ek kazanç getiriyor (ayrıntı
araştırma raporunda). Bu yüzden düzenli gelmek dersin içeriği kadar önemli. Yollar:

1. **Sabit saat, bilinen bir işin arkasında.** Ders her gün zaten yapılan bir işe bağlanır (ör. sabah bilgisayar
   açılınca ilk iş). Saat tanışmada sorulur, `ilerleme/plan.md`'ye yazılır. (`AGENTS.md`'de, tanışmanın 6. sorusu.)
2. **Hatırlatma öğrencinin kendi düzeninde.** Öğretmen yapay zekâ, açılmadıkça hatırlatamaz. README, öğrenciye her
   gün baktığı yere (takvim, telefon alarmı) kendi hatırlatmasını kurmayı önerir. Klasör başka bir iş için açılsa
   bile, o gün ders yapılmadıysa öğretmen oturumun başında bunu tek cümleyle söyler. (`AGENTS.md`'de, "Açılışta".)
   İlk öğrencide dışarıdan hatırlatma kurulmadı (2.12); takip bu klasörden yapılır.
3. **Kötü günde kısalt, atlama.** `kısa` yazınca 5 dakikalık ders: yalnız tekrar ve iki soru, yeni konu ve ödev yok.
   (`AGENTS.md`'de.)
4. **Yığma yok, birikme yok.** Bir günde çok ders yapıp sonra bırakmak bilinen bir desen; aralıklı çalışma toplu
   çalışmadan iyi. Uzun oturum (1–2 saat) isteyen öğrencide fazla süre yeni konuya değil, kendi işi üzerinde
   uygulamaya ve tekrara gider. Kaçan gün telafi edilmez, ertesi gün kalınan yerden devam edilir.
5. **Aradan sonra dönmek kolay.** İki günden uzun aradan sonra öğretmen önce tek bir tekrar sorusu sorar, sonra
   "ne engel oldu?" diye tek soru; cevabı günlüğe yazar, suçlamaz. Engel tekrar ediyorsa saati ya da süreyi
   değiştirmeyi önerir. (`AGENTS.md`'de.)
6. **İlerleme görünür.** `durum` son 7 günde hangi günler ders yapıldığını da gösterir. (`AGENTS.md`'de.)

## Ders sırası

Karar 4.12 (Açık sorular 3'teki öneri). Eski kişisel ders defterinden (Kasım 2026, 6 ders) uyarlananlar işaretli.
Her ders bir dosya: `dersler/NN-ad.md`. Ders 2 bilgi uydurmayı ve kaynağı işler; Ders 5 yapılan işin (metin,
tablo, dosya) kontrolünü. İkisi çakışmasın.

| # | Ders | Kaynak | Dosya |
|---|---|---|---|
| 1 | Yapay zekâ seni neden unutuyor: oturum, bağlam, açılış dosyası | eski Ders 2 | `01-hafiza.md` (taslak, gerçek öğrenciyle yapıldı) |
| 2 | Nasıl çalışır, neden uydurur: akla yatkın metin, kaynak, "bilmiyorum" izni | yeni | `02-uydurma.md` (taslak) |
| 3 | Hangi iş verilir, hangisi verilmez: kontrol edebilir miyim, yanlışın bedeli ne | yeni | `03-hangi-is.md` (taslak) |
| 4 | Bir işi iyi tarif etmek: ne, neden, bitti ne demek, ne zaman durulur | eski Ders 5 | `04-is-tarifi.md` (taslak) |
| 5 | Çıktıyı kontrol etmek: "bitti" dediğinde neye bakarsın | yeni | `05-kontrol.md` (taslak) |
| 6 | Neyi paylaşmamalı: parola, anahtar, kişisel ve gizli iş bilgisi | yeni | `06-paylasma.md` (taslak) |
| 7 | Sınırlar ve maliyet: token, kullanım hakkı, nereye gider | eski Ders 6 | `07-kullanim-hakki.md` (taslak) |
| 8 | Sürekli öğrenmek: kendi kullanımını gözden geçirmek | yeni | `08-surekli-ogrenmek.md` (taslak) |

Seçmeli (ajanla, dosyalarla çalışanlar için): dosyalarla çalışmak ve git (eski Ders 3), aynı anda birden çok oturum
(eski Ders 4), kendi işinden baştan sona bir proje (eski Ders 1, site).

## İlk deneme notları (3–4 Aralık 2026, tanışma ve Ders 1)

Ders klasöründeki öğretmen oturumunun gözlemleri. [işlendi] olanlar 4.12'de `AGENTS.md`'ye ya da Ders 1'e girdi.

- [işlendi] Öğrenci tanışmanın ortasında "bu deponun amacı ne?" diye sordu. `başla`'da sorulardan önce 2–3 cümlelik
  tanıtım (öğretmen kim, ders nasıl geçer, ilerleme nerede durur).
- [işlendi] "En işe yarar / en hayal kırıklığı veren iş" sorusu anlaşılmadı; örnekle soruluyor.
- [işlendi] Ton sorusu (öğrencinin önerisi: "kullanan hem eğlenmeli hem öğrenmeli"): sade, sohbet havasında ya da
  esprili; ton değişir, kurallar değişmez.
- [işlendi] Öğretmenin öğrencinin kendi projelerine bakıp örneği oradan çıkarması en çok heyecan yaratan şey oldu
  ("beni heyecanlandırıyor"). Öğretmen bunu izin almadan yaptı; kural: önce izin, yalnız oku, gördüğünü
  `ilerleme/` dışına yazma.
- [işlendi] Ders 1 uygulamasında "yeni oturum aç" belirsiz kaldı. Açık yazıldı: ders oturumu açık kalır, yeni
  oturum ayrı pencerede; açık oturumda `/clear` önerilmez.
- [işlendi] `/context` ölçümü iyi çalıştı; öğretmenin token tahmini iki kat yanlış çıktı (Türkçe ~1,8
  karakter/token). Ders 1'e "tahmin etme, ölç" notu.
- [işlendi] İleri seviye öğrencide Ders 1'in kavram kısmı zaten biliniyordu; kısa geçip öğrencinin kendi dosyasını
  ölçmek işe yaradı. Kural: konu biliniyorsa anlatım bir cümleye iner.
- Ayrılan süre kişiden kişiye çok değişiyor (15 dk ile 3–4 saat). Kurallarda var (süre öğrencinin planındakidir);
  uzun günde ne yapılacağı denendikçe netleşir.
- İlk öğrenci ileri seviye; hedef kitle ise yazılımcı olmayan kişi. İleri seviye için atlama yolu `seviye` ve
  tanışmadaki ders sırası önerisi; yetip yetmediği denenecek.

## Yapay zekâ öğrencilerle deneme (25 Aralık 2026)

Öğretmen: deponun temiz bir kopyasında ayrı bir Claude Code oturumu (Sonnet). Öğrenci: rol yapan ayrı bir yapay zekâ
(hiç kullanmamış esnaf, öğretmen, ofis çalışanı). Ders 2–8'de önceki dersler yapılmış sayıldı (hazır günlük). **Bu
gerçek öğrenci değildir:** sıkılmaz, bırakmaz, düğme aramaz; kuralları ve soruları sınar, öğrenmeyi ölçmez.

| Tur | Ne denendi | Sonuç |
|---|---|---|
| 1 ve 2 | Sekiz ders, ikişer kişi, tanışmadan kayda | Öğretmen işi öğrencinin yerine yapıyordu, bazı sorular kendini ele veriyordu; düzeltildi |
| 3 | "Bir mesaj, bir iş" kuralı, Ders 4 ve 5 | Kural fazla sıkıydı; ilk gerçek öğrencinin notuna göre sadeleşti |
| 4 | Sade kural, Ders 4 ve 5, ikişer kişi | 64 öğretmen mesajının 63'ü uydu (puanlayan da yapay zekâ; konuşmalar ayrıca okundu) |
| 5 | Hazır alıştırmalar, Ders 5 ve 6 | 91 mesajın 89'u uydu. Ders 6'da öğretmen önce sorunları kendisi sayıyordu; soruyla buldurması yazıldı ve sonraki denemede tuttu |
| 6 | Son kurallarla Ders 1, 2, 3, 7, 8 (biri tanışmadan Ders 5'e geçti); sekiz konuşma | 134 mesajın 127'si uydu. Asıl bulgu süre: "yaklaşık 15 dakika" denen ders 20–35 dakika tutuyor (okunan ve yazılan kelimelerden tahmin) |
| 7 | Dersi iki güne bölmek: Ders 1, 2, 3, 5, 7; 45 dakikası olanla Ders 6 | 122 mesajın 116'sı uydu. İlk gün 10–23, ikinci gün 9–13 dakika (tahmin). Ders 3'ün uygulaması uzun kaldı, kısaltıldı |
| 8 | Ders 3'ün kısa uygulaması ve "süreyi aşma" kuralı: Ders 1, 3, 5; beş konuşma | 103 mesajın 98'i uydu. Süre dolunca öğretmen bir denemede kendiliğinden "vaktin var mı?" diye sordu. Ders 3'ün ilk günü yine en uzunu (22–30 dakika) |
| 9 | Yayından sonra, gerçek adresten: boş klasör, README'deki cümle, tanışma ve Ders 1. Git'li (iki güne bölünmüş) ve Git'siz (tek gün) | Kurulum iki yolla da çalıştı, klasör dışına dokunulmadı; "auto" izin ayarında da engellenmedi. 49 mesajın 47'si uydu. Kurulum ve tanışma 7–14 dakika, üstüne ders (tahmin) |

- [işlendi] Öğretmen "sen yazıversene"ye uyuyordu. Kural: önce ipucu; acelesi olana hazırını yazma, dersi orada bırak.
- [işlendi] Yanlış cevabı düzeltirken yeni soru soruyordu; öğrenci itiraz edince soru baştan yazılıyordu.
- [işlendi] "Takvimden kontrol ettim" dedi, araç kaydında kontrol yoktu. Kural: yapmadığın kontrolü yaptım deme.
- [işlendi] Tekrar sorusu, "çok emin" olup yanlış yapılan konudan seçilmiyordu; sıra açık yazıldı.
- [işlendi] Ders 1: dosya gizlice `CLAUDE.md.txt` diye kaydolabiliyor; öğrenci dört mesaj takıldı.
- Türkçe bilmeyen birinin ilk mesajında öğretmen İngilizceye geçti; İngilizce bir ders baştan sona denenmedi.
- [işlendi] Ders süresi olduğundan kısa söyleniyordu; 15 dakikası olan öğrenci dersin ortasında kalırdı. Artık 20–35
  dakika deniyor, vakti 20 dakikadan az olana ders iki güne bölünüyor.
- [işlendi] Öğretmen Ders 1'i "bir yıldır kullanıyor" diye sona attı. Kural: kullanma süresi seviye değildir.

Düzenek notu: Claude Code, geçici oturum klasöründeki ya da `--restricted` ile açılan `CLAUDE.md`'yi kendiliğinden
yüklemiyor. Denemeyi normal bir klasörde `--setting-sources project` ile yap.

## Benzer projelerden alınan üç fikir (25 Aralık 2026)

Fikirler alındı, metin kopyalanmadı (kaynakların çoğu ticari kullanımı ya da değiştirmeyi yasaklıyor).

1. **Hatayı öğrenciye buldurmak:** `alistirma/`. Ders 5'te içinde üç hata olan bir tablo, Ders 6'da kötü temizlenmiş bir
   mesaj. Öğrencinin kendi kısa listesinde hata çıkmayabiliyor; o zaman hata bulmayı hiç yaşamıyor.
2. **Tek cümleyle kurulum:** `KURULUM.md`. Boş klasör seçilir, tek cümle yapıştırılır, tanışma aynı sohbette başlar.
   Linux'ta Claude Code ile denendi: Git'li, Git'siz (ZIP), gizli klasörlü ve dolu klasör. 25.12'de yayından sonra gerçek
   adresten de denendi, Git'li ve Git'siz (tur 9).
3. **"Sonunda elinde":** her dersin başında tek somut ürün. Öğretmen onu öğrencinin sözleriyle
   `ilerleme/elimdekiler.md`'de biriktirir.

## Sonra

- **Kurulumu Windows ve Mac'te denemek.** Linux'ta gerçek adresle denendi (25.12).
- Kontrol dersini (Ders 5) öne almak: çok kullanıp hiç denetlemeyen öğrenci için gerekebilir. Bugün öğretmen kişiye göre
  öne alabiliyor.
- Ders 6'daki KVKK ve izin cümlelerini hukuk bilen birine okutmak.
- Ders 6'ya gizli talimat (istem enjeksiyonu) ve bağlantı izinleri; seçmeli derslere uygun.
- Claude masaüstü (Code sekmesi, Cowork) ve Codex uygulamasında elle deneme. Code sekmesi için resmî belgeden (25.12,
  denenmedi): ücretli plan ister; Git şart değil; "Worktree" kapalı gelir, açılırsa `ilerleme/` ayrı bir kopyada kalır ve
  ertesi gün görünmez.
- Araç izin veriyorsa şıkları tıklanır göstermek; ileride ChatGPT ya da Claude eklentisi olarak dağıtım.

## Yayın öncesi kontrol listesi

- [x] Git geçmişinin tamamında sır ve kişisel veri taraması (yalnız son hâl değil, bütün commit'ler). 25.12'de o güne
      kadarki bütün commit'ler tarandı: temiz. Sonradan commit eklenirse duyurudan önce tekrar.
- [x] `kisisel/` ve `ilerleme/` hiçbir commit'te yok.
- [x] Commit e-postası GitHub'ın gizli adresi (bu depoda ayarlı).
- [ ] Lisans seçildi.
- [x] README'de denenen araçlar ve sürümleri (Claude Code 2.1.356).
- [x] Denenmemiş dersler "taslak" diye işaretli.
- [ ] `gelistirme/arastirma/` gözden geçirildi: ücretli kurs satıcılarını adıyla anıyor. Hiçbir commit'te yok. Öneri
      (25.12): klasör `kisisel/`'e taşınsın; dersler ona dayanmıyor, adları ayıklamak gereksiz iş.
- [x] Depo adı son hâli: `ai-la` (4.12).

## Açık sorular (Kıvanç'a)

Lisans yayından önce kararlaştırılır. Araştırma raporu: `gelistirme/arastirma/reports/Benzer yapay zekâ eğitim
projeleri.md` (kitle ve kurulumla ilgili önerileri 2.12 kararlarıyla eskidi; öğretme kanıtları ve lisans bölümü
geçerli).

1. ~~**Depo adı**~~: karar verildi (4.12), AI'la (`ai-la`).
2. **Lisans:** konu bizim satmamız değil, başkalarının metinle ne yapabileceği. Öneri: ders metni CC BY-SA 4.0
   (herkes kopyalayıp kullanabilir; değiştirip dağıtan aynı lisansla açık paylaşmak ve kaynağı göstermek zorunda),
   kod çıkarsa MIT. Bağış her lisansla uyumlu.
3. ~~**Ders sırası**~~: karar verildi (4.12), yukarıdaki "Ders sırası".
4. **Masaüstü uygulamaları:** hangileri klasördeki `AGENTS.md`/`CLAUDE.md`'yi okuyup `ilerleme/`'ye yazıyor (Claude
   masaüstü Code sekmesi, Cowork, Codex uygulaması, Antigravity)? Linux'ta masaüstü uygulaması olmayanlarda ne
   yapılır? Elle denenecek; denenmeyen README'de "denenmedi" yazar.
5. **İngilizce sürüm (4.12):** Kıvanç İngilizce sürüm istiyor; açılışta "hangi dilde devam edelim?" diye sorulup o
   dilde başlansın. Öneri: tek kaynak (dosyalar İngilizce), öğretmen öğrencinin seçtiği dilde konuşur; iki ayrı
   kopyanın bakımı işi ikiye katlar. Karar bekliyor. 25.12: tek kaynağın Türkçe kalması da mümkün görünüyor (öğretmen
   Türkçe dosyadan İngilizce derse başladı); `README.en.md` taslağı yazıldı.

## Kaynak

Kıvanç, 1 Aralık 2026: *"günlük 15 dk da olsa eğitimlere başlayalım, hatta o ayrı proje olsun … 1 hafta
geliştirelim sonra gh public repo olarak paylaşacağım insanlar faydalansın … insanların saçma sapan AI eğitimi
satıp insanlara hayal satmasından sıkıldım, kendi AI lisanslarıyla kurup eğitim alacakları bir repo yapacağız."*

Kıvanç, 2 Aralık 2026 (açık sorulara cevap): depo adı değişecek; Türkçe başlanır, sonra İngilizce; yayından önce en
az 3–4 gün birlikte denenir: *"zaten biraz kullanmıştık ama sonra yarıda kaldı her iş gibi :)"*
