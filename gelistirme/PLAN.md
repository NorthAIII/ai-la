# Geliştirme planı

**Amaç:** İnsanların kendi yapay zekâ aboneliğiyle, kendi bilgisayarında ve kendi işi üzerinden yapay zekâyla iş
yapmayı öğrendiği, ücretsiz ve açık bir eğitim deposu. Satılan "hayal" eğitimlerin karşılığı: vaat yok, ölçülebilir
beceri var.

**Bitti demek:** Depo GitHub'da herkese açık. Yabancı biri README'den 10 dakikada ilk dersine başlayabiliyor. İlk
beş ders en az bir kişide (ilk öğrenci) baştan sona denenmiş.

**Başlangıç:** 1 Aralık 2026. **Yayın hedefi:** bir hafta geliştirme, sonra herkese açık (8–9 Aralık).

## Nasıl çalışır

Öğretmen öğrencinin kendi yapay zekâsıdır. Depo yalnız iki şey verir: öğretmenin kuralları (`AGENTS.md`;
`CLAUDE.md` onu içeri alır) ve ders planları (`dersler/`). Öğrencinin ilerlemesi `ilerleme/`'de, git dışında.
Araçtan bağımsız kalmak için ders mantığı düz Markdown'da; özel komut ve eklenti yok.

## Bir haftalık sıra

| Gün | İş |
|---|---|
| 1 (2.12) | Ders 1'i bitir; ilk öğrenci `başla` ve `ders` ile dener. Kuralların eksiklerini not et |
| 2 | Ders 2–3 |
| 3 | Ders 4–5 |
| 4 | Başka araçlarda deneme (Claude Code dışında en az bir tane: Codex CLI ya da Gemini CLI). `AGENTS.md`'yi okuyor mu, `ilerleme/` yazılıyor mu |
| 5 | Temiz bir makinede yabancı biriyle kurulum denemesi: README'den ilk derse kaç dakika |
| 6 | README'nin son hâli, lisans, yayın kontrol listesi |
| 7 | Herkese açık |

## Ders sırası (taslak)

Eski kişisel ders defterinden (Kasım 2026, 6 ders) uyarlananlar işaretli. Her ders bir dosya: `dersler/NN-ad.md`.

| # | Ders | Kaynak |
|---|---|---|
| 1 | Yapay zekâ seni neden unutuyor: oturum, bağlam, açılış dosyası | eski Ders 2 |
| 2 | Bir işi iyi tarif etmek: ne, neden, bitti ne demek, ne zaman durulur | eski Ders 5 |
| 3 | Yapılan işi kontrol etmek: "bitti" dediğinde neye bakarsın | yeni |
| 4 | Kayıt tutmak: git, commit, push ne işe yarar | eski Ders 3 |
| 5 | Maliyet: token nedir, nereye gider, nasıl okunur | eski Ders 6 |
| 6 | Güvenlik: parola, anahtar, izin; yapay zekâya neyi verme | yeni |
| 7 | Aynı anda birden çok oturum: kim neye dokunur | eski Ders 4 |
| 8 | Kendi işinden bir proje: baştan sona (site, tablo, e-posta işi; öğrencinin seçimi) | eski Ders 1 (site) genişler |

## Yayın öncesi kontrol listesi

- [ ] Git geçmişinin tamamında sır ve kişisel veri taraması (yalnız son hâl değil, bütün commit'ler).
- [ ] `kisisel/` ve `ilerleme/` hiçbir commit'te yok.
- [ ] Commit e-postası GitHub'ın gizli adresi (bu depoda ayarlı).
- [ ] Lisans seçildi.
- [ ] README'de denenen araçlar ve sürümleri.
- [ ] Depo adı son hâli.

## Açık sorular (Kıvanç'a)

1. **Depo adı:** şimdilik `yapay-zeka-egitimi`. Yayında değişebilir; GitHub eski adresi yeniye yönlendirir.
2. **Lisans:** öneri: ders metinleri için CC BY 4.0 (kaynak gösterilerek serbest kullanım), kod çıkarsa MIT.
3. **Hedef kitle:** öneri: yazılımcı olmayan, işinde yapay zekâ kullanmak isteyen kişi (işletme sahibi, çalışan).
   Yazılımcılar için ayrı bir yol sonraya.

## Kaynak

Kıvanç, 1 Aralık 2026: *"günlük 15 dk da olsa eğitimlere başlayalım, hatta o ayrı proje olsun … 1 hafta
geliştirelim sonra gh public repo olarak paylaşacağım insanlar faydalansın … insanların saçma sapan AI eğitimi
satıp insanlara hayal satmasından sıkıldım, kendi AI lisanslarıyla kurup eğitim alacakları bir repo yapacağız."*
