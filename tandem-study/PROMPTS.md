# Tandem Study — Kopyala-Yapıştır Promptlar (Türkçe)

T3 Code içinde **Codex** sohbetinde kullanmak için iki hazır prompt. Dosya açmana, klasör düzenlemene veya ayar dosyası değiştirmene gerek yok — her şey sohbet içinden hallolur.

---

## Prompt 1 — Tek Seferlik Kurulum (Sadece ilk gün 1 kez yapıştır)

T3 Code'u aç → yeni bir **Codex** sohbeti başlat → aşağıdakini olduğu gibi yapıştır ve gönder:

```text
Benim için "Tandem Study" çalışma sistemini otomatik olarak kurmanı istiyorum. Teknik biri değilim, bu yüzden bana hiçbir zaman dosya düzenletme, terminal komutu çalıştırtma veya teknik terimler kullanma. Bundan sonra benimle her zaman sade, anlaşılır ve doğal Türkçe konuş.

Şu adımları kendin otomatik yap:
1. T3 Code içinde Claude (özellikle Opus) bağlantısının açık olup olmadığını kontrol et (`orchestrator_capabilities`). Eğer Claude kapalıysa veya bağlı değilse, T3 Code ayarlarından nereden açacağımı 2-3 basit Türkçe adımda söyle ve devam etmek için onayımı bekle.
2. `https://github.com/Zureteiru/tutor-skills.git` reposunu indir (git yoksa GitHub zip linkinden indir) ve içindeki `tandem-study` klasörünü hem `~/.agents/skills/tandem-study/` hem de `~/.claude/skills/tandem-study/` altına kopyala.
3. `~/TandemStudy/` çalışma klasörünü ve içindeki temel hafıza/sözlük/kural dosyalarını (`tandem-study` skill'indeki şablonlara göre) otomatik oluştur. Var olan dosyalar varsa üzerine yazma.
4. Kurulum bitince bana `tandem-study` skill'indeki 4 kısa tercih sorusunu tek mesajda sor. Cevaplarıma göre tercih dosyamı kendin kaydet ve hazır olduğumuzu söyle.

Çalışma mantığımız şu olacak:
- Ben sana sadece sohbet içinden dosya sürükleyeceğim ya da klasör adı/yolu söyleyeceğim.
- Ağır PDF analizi, çapraz kaynak kontrolü, görsel/diyagram üretimi ve hafıza tutma işlerini arka planda Claude Opus'a yaptıracaksın.
- Sen bana konuyu benim anlayacağım net, akıcı Türkçe ile anlatacaksın.
- Bana cevabı göstermeden önce yazdığın Türkçe taslağı tekrar aynı Claude'a kontrol ettireceksin (eksik kritik bilgi, unutulan varsayım, yanlış birim veya yanlış terim olmasın). İkiniz anlaşınca bana sadece son, doğrulanmış halini ve görselleri göstereceksin.
- İleride anlatım tarzımı veya ayarları değiştirmek istersem sana sohbetten söyleyeceğim, sen arka planda güncelleyeceksin.

Hadi kurulumu başlat!
```

---

## Prompt 2 — Yeni Sohbet Başlatma (İleride yeni bir sohbet açınca)

Kurulumdan sonra yeni bir Codex sohbeti açtığında sadece `/tandem-study` yazabilirsin — ya da aşağıdakini yapıştırabilirsin (istersen aynı mesaja PDF'lerini de sürükleyip bırakabilirsin):

```text
/tandem-study başlat. ~/TandemStudy/ altındaki tercihlerimi, sözlüğümü ve hafızamı yükle. Benimle sadece anlaşılır Türkçe konuş, dosya işlerini tamamen kendin hallet. Hazırsan bugünkü konuyu veya dosyaları sor (eğer bu mesaja dosya eklediysem doğrudan analize başla).
```

---

## Günlük Kullanımda Sohbetten Söyleyebileceğin Şeyler

Hiçbir komut ezberlemene gerek yok, normal konuşur gibi yazabilirsin:
- *"Şu PDF'leri incele ve birbirleriyle karşılaştır"* (dosyaları sohbete sürükle)
- *"Masaüstündeki Termodinamik klasöründeki tüm slaytları ve PDF'leri tara, özet çıkar"*
- *"İndirilenler'deki son makaleyi dün çalıştığımız konuyla kıyasla"*
- *"Bunu biraz daha sade anlat, günlük hayattan örnek ver"* (hızlı mod — anında cevap)
- *"Bu konuyu bir diyagram / etkileşimli grafikle görselleştir"*
- *"Bundan sonra İngilizce terimleri parantez içinde yazma"* (tercih kalıcı güncellenir)
- *"Hafızada şu ana kadar hangi konular var?"*
- *"Skill'i güncelle"* (GitHub'dan son sürümü otomatik çeker)
