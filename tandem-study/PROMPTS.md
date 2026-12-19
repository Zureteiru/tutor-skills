# Tandem Study — Tek Kopyala-Yapıştır Kurulum Promptu (Türkçe)

T3 Code içinde **Codex** sohbetinde sadece **1 kez** kullanılır. Kurulumdan sonra hiçbir slash komutu (`/tandem-study` gibi) yazmana veya başka bir başlangıç promptu yapıştırmana gerek kalmaz — yeni bir Codex sohbeti açıp doğrudan Türkçe konuşman yeterlidir.

---

## Tek Seferlik Kurulum Promptu (Sadece ilk gün 1 kez yapıştır)

T3 Code'u aç → yeni bir **Codex** sohbeti başlat → aşağıdakini olduğu gibi yapıştır ve gönder:

```text
Benim için "Tandem Study" çalışma sistemini otomatik olarak kurmanı istiyorum. Teknik biri değilim, bu yüzden bana hiçbir zaman dosya düzenletme, terminal komutu çalıştırtma, slash komutu yazdırma veya teknik terimler kullanma. Bundan sonra benimle her zaman sade, anlaşılır ve doğal Türkçe konuş.

Şu adımları kendin otomatik yap:
1. T3 Code içinde Claude (özellikle Opus) bağlantısının açık olup olmadığını kontrol et (`orchestrator_capabilities`). Eğer Claude kapalıysa veya bağlı değilse, T3 Code ayarlarından nereden açacağımı 2-3 basit Türkçe adımda söyle ve devam etmek için onayımı bekle.
2. `https://github.com/Zureteiru/tutor-skills.git` reposunu indir (git yoksa GitHub zip linkinden indir) ve içindeki `tandem-study` klasörünü hem `~/.agents/skills/tandem-study/` hem de `~/.claude/skills/tandem-study/` altına kopyala.
3. `~/TandemStudy/` çalışma klasörünü ve içindeki temel hafıza/sözlük/kural dosyalarını (`tandem-study/references/templates.md` şablonlarına göre) otomatik oluştur. Var olan dosyalar varsa üzerine yazma.
4. İleride yeni bir sohbet açtığımda hiçbir özel komut yazmama gerek kalmadan bunu otomatik tanıman için, `tandem-study/references/templates.md` içindeki global `~/.codex/AGENTS.md` otomatik aktivasyon bloğunu (`<!-- tandem-study:start -->` ... `<!-- tandem-study:end -->`) `~/.codex/AGENTS.md` dosyasına ekle (dosya zaten varsa mevcut içeriği silmeden sonuna ekle veya bloğu güncelle).
5. Kurulum bitince bana `tandem-study` skill'indeki 4 kısa tercih sorusunu tek mesajda sor. Cevaplarıma göre tercih dosyamı kendin kaydet ve hazır olduğumuzu söyle.

Bundan sonra yeni bir sohbet açtığımda çalışma mantığımız otomatik olarak şu olacak:
- Ben hiçbir komut yazmadan normal Türkçe konuşacağım; dosyaları sohbete sürükleyeceğim ya da klasör adı/yolu söyleyeceğim.
- Ağır PDF analizi, çapraz kaynak kontrolü, görsel/diyagram üretimi ve hafıza tutma işlerini arka planda Claude Opus'a yaptıracaksın.
- Sen bana konuyu benim anlayacağım net, akıcı Türkçe ile anlatacaksın.
- Bana cevabı göstermeden önce yazdığın Türkçe taslağı tekrar aynı Claude'a kontrol ettireceksin (eksik kritik bilgi, unutulan varsayım, yanlış birim veya yanlış terim olmasın). İkiniz anlaşınca bana sadece son, doğrulanmış halini ve görselleri göstereceksin.
- İleride anlatım tarzımı veya ayarları değiştirmek istersem sana sohbetten normal Türkçe söyleyeceğim, sen arka planda güncelleyeceksin.

Hadi kurulumu başlat!
```

---

## Kurulumdan Sonra Nasıl Kullanılır?

Yeni bir Codex sohbeti aç ve normal biriyle konuşur gibi Türkçe yaz (komut yok):
- *"Şu PDF'leri incele ve birbirleriyle karşılaştır"* (dosyaları sohbete sürükle)
- *"Masaüstündeki Termodinamik klasöründeki tüm slaytları ve PDF'leri tara, özet çıkar"*
- *"İndirilenler'deki son makaleyi dün çalıştığımız konuyla kıyasla"*
- *"Bunu biraz daha sade anlat, günlük hayattan örnek ver"* (hızlı mod — anında cevap)
- *"Bu konuyu bir diyagram / etkileşimli grafikle görselleştir"*
- *"Bundan sonra İngilizce terimleri parantez içinde yazma"* (tercih kalıcı güncellenir)
- *"Hafızada şu ana kadar hangi konular var?"*
- *"Çalışma sistemini güncelle"* (GitHub'dan son sürümü otomatik çeker)
