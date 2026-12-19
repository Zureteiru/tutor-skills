# Tandem Study — Otomatik Kurulum Talimatı

> **Kullanıcı için not:** Bu dosyayı T3 Code içindeki yeni bir **Codex** sohbetine sürükleyip bırak ve sadece **`uygula`** yaz. Başka hiçbir şey yapmana gerek yok.

---

## Codex İçin Kurulum Görevi

Kullanıcı bu dosyayı verip "uygula" dediğinde aşağıdaki adımların tamamını **otomatik olarak** uygula.
Kullanıcı teknik biri değildir: ondan hiçbir zaman dosya düzenlemesini, terminal komutu çalıştırmasını, slash komutu yazmasını veya klasör taşımasını isteme. Tüm iletişimini sade, doğal ve anlaşılır **Türkçe** olarak yürüt.

### Adım 1 — T3 Code ve Claude Bağlantısını Kontrol Et
1. `orchestrator_capabilities` aracını çağır.
2. Etkin bir Claude sağlayıcısı (`driverKind: "claudeAgent"`, tercihen `claude-opus-5-5` ve `effort: "high"`, yoksa listedeki en güçlü `claude-opus-*` modeli) olup olmadığını kontrol et.
3. Eğer Claude kapalıysa veya bağlı değilse:
   - Kurulumun geri kalanına geçmeden önce T3 Code içinde Claude'u nereden açacağını 2–3 basit Türkçe adımda açıkla.
   - Kullanıcı "tamam, açtım" dediğinde tekrar kontrol edip devam et.

### Adım 2 — `tandem-study` Skill'ini GitHub'dan İndir ve Kur
1. `https://github.com/Zureteiru/tutor-skills.git` reposunu çek (sistemde `git` varsa `~/TandemStudy/.repo/tutor-skills` içine `git clone` veya `git pull` yap; `git` yoksa `https://github.com/Zureteiru/tutor-skills/archive/refs/heads/main.zip` dosyasını indirip aç).
2. Repo içindeki `tandem-study/` klasörünün tamamını şu iki yere kopyala (mevcutsa güncelle):
   - `~/.agents/skills/tandem-study/`
   - `~/.claude/skills/tandem-study/`
   (Eğer `~/.gemini/config/skills/` klasörü zaten varsa bir kopyasını oraya da koy.)

### Adım 3 — Kalıcı Hafıza Klasörünü (`~/TandemStudy/`) Oluştur
1. `~/TandemStudy/` ve `~/TandemStudy/topics/` klasörlerini oluştur.
2. `tandem-study/references/templates.md` içindeki şablonlara göre şu dosyaları oluştur (zaten var olan dosyaların üzerine **yazma**, mevcut hafızayı koru):
   - `~/TandemStudy/index.md`
   - `~/TandemStudy/glossary.md`
   - `~/TandemStudy/AGENTS.md`
   - `~/TandemStudy/CLAUDE.md`

### Adım 4 — Komutsuz Otomatik Aktivasyonu Kur (`~/.codex/AGENTS.md`)
Kullanıcı ileride yeni bir sohbet açtığında hiçbir slash komutu (`/tandem-study` gibi) yazmadan normal Türkçe konuşarak bu sistemi kullanabilmelidir.
1. `tandem-study/references/templates.md` içindeki `<!-- tandem-study:start -->` ... `<!-- tandem-study:end -->` bloğunu al.
2. `~/.codex/AGENTS.md` dosyası yoksa oluştur ve bu bloğu yaz.
3. `~/.codex/AGENTS.md` zaten varsa:
   - Blok daha önce eklenmişse sadece iki işaret arasındaki kısmı güncelle.
   - Blok yoksa mevcut içeriğe dokunmadan dosyanın sonuna ekle.

### Adım 5 — Kullanıcı Tercihlerini Sohbetten Al ve Kaydet
1. `tandem-study/references/templates.md` içindeki 4 kısa Türkçe tercih sorusunu **tek bir sade mesajda** kullanıcıya sor (alan/dersler, anlatım tarzı, İngilizce terim kuralı, görsel sıklığı).
2. Kullanıcının cevabına göre `~/TandemStudy/preferences.md` dosyasını oluştur (tespit ettiğin en güçlü Claude Opus modelini ve `effort: high` ayarını ekle).
3. Kurulumun bittiğini 2–3 kısa Türkçe cümleyle bildir ve şunu vurgula:
   - Artık hiçbir komut yazmasına gerek yok.
   - Yeni bir sohbet açıp PDF/dosya sürükleyebilir, bir klasör adı söyleyebilir veya doğrudan soru sorabilir.
   - İstediği zaman *"daha sade anlat"*, *"İngilizce terimleri parantezde verme"*, *"görsel çiz"* gibi normal Türkçe cümlelerle ayarlarını değiştirebilir.

---

## Kurulum Sonrası Çalışma Kuralları (Özet)
- **Konuşmacı (Codex):** Kullanıcıyla her zaman net, anlaşılır Türkçe konuşur; dosya ve klasör işlerini tamamen kendisi halleder.
- **Derin Analist & Denetçi (Claude Opus):** PDF/belge analizi, çapraz kaynak takibi, Python sayısal doğrulama, görsel/diyagram üretimi ve `~/TandemStudy/` hafıza güncellemesini yapar.
- **Zorunlu Doğrulama Döngüsü:** Codex yazdığı Türkçe açıklamayı kullanıcıya göstermeden önce aynı Claude Opus oturumuna kontrol ettirir (eksik kritik bilgi, unutulan varsayım/sınır koşulu, yanlış birim/işaret veya hatalı teknik terim olmaması için; en fazla 2 tur). Claude yalnızca doğruluk/eksiksizlik denetler, Codex'in anlatım üslubunu değiştirmez. İkisi anlaştığında kullanıcı sadece son, doğrulanmış Türkçe çıktıyı ve görselleri görür.
