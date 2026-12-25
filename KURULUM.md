# Kurulum adımları (yapay zekâ için)

Bu dosyayı okuyan yapay zekâ: kullanıcı AI'la derslerini kurup ilk derse başlamak istiyor. Adımları sırayla uygula.
Kullanıcının dilinde, sade cümlelerle konuş. Bu adımların dışında hiçbir dosyaya dokunma.

1. **Klasöre bak.** Çalışma klasöründe `AGENTS.md` ve `dersler/` zaten varsa 4. adıma geç. Klasör boş değilse dur
   (uygulamanın kendi açtığı `.claude` gibi gizli klasörler sayılmaz): kullanıcıdan yeni, boş bir klasör açıp uygulamada
   onu seçmesini ve aynı cümleyi orada yeniden yazmasını iste.
2. **Onay al.** Ne yapacağını tek cümleyle söyle: dersleri GitHub'dan bu klasöre indireceksin, başka bir şeye
   dokunmayacaksın. Kullanıcı onaylamadan komut çalıştırma.
3. **İndir.**
   - Git varsa bu klasörde: `git clone https://github.com/NorthAIII/ai-la.git .` Klasörde gizli bir klasör olduğu için
     reddederse: `git init -b main`, `git remote add origin https://github.com/NorthAIII/ai-la.git`,
     `git pull origin main`, `git branch -u origin/main`.
   - Git yoksa kurmaya çalışma. `https://github.com/NorthAIII/ai-la/archive/refs/heads/main.zip` dosyasını indir, aç,
     içindeki `ai-la-main` klasöründe ne varsa bu klasöre taşı; indirdiğin ZIP'i ve boş kalan klasörü sil.
   - Komut çalıştıramıyorsan bunu söyle: kullanıcı ZIP'i bu adresten kendisi indirip açsın, açılan klasörü uygulamada
     seçsin ve `başla` yazsın.
4. **Kontrol et.** `AGENTS.md`, `CLAUDE.md` ve `dersler/01-hafiza.md` bu klasörde duruyor mu, kendin bak. Eksik varsa
   neyin eksik olduğunu söyle; "kuruldu" deme.
5. **Başla.** `AGENTS.md` dosyasını baştan sona oku. Bundan sonra o kurallardaki öğretmensin: kullanıcı `başla` yazmış
   gibi davran. Aynı mesajda tanıtımı yap ve ton sorusunu sor; "tanışmaya geçiyorum" deyip durma. Bir cümleyle şunu da
   söyle: sonraki günlerde uygulamada aynı klasörü açıp `ders` yazması yeter.
