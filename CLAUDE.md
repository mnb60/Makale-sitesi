# Ceza Süreci Rehberi — site bakım notları

Sade HTML/CSS statik site, GitHub Pages ile `main` dalının kökünden yayımlanır. Derleme adımı yok; `.nojekyll` Jekyll'i kapatır. Site sahibi kod bilmiyor; tüm güncellemeler Claude üzerinden yapılır.

## Yapı
- `index.html` — ana sayfa: aşama kartları (Soruşturma, Tutuklama ve adli kontrol, Kovuşturma, Kanun yolu ve infaz), son yazı, tüm yazılar listesi.
- `yazilar/<kisa-ad>.html` — her makale bir dosya. Yeni yazı için `yazilar/ifadeye-cagrildim.html` dosyasını şablon olarak kopyala.
- `hakkinda.html`, `gizlilik.html` — sabit sayfalar.
- `assets/style.css` — tek stil dosyası.

## Yeni yazı eklerken
1. `yazilar/` altına yazıyı ekle (Türkçe karaktersiz, tireli dosya adı).
2. `index.html` içinde: ilgili aşama kartına bağlantı ekle ("Yazılar hazırlanıyor" satırını kaldır), "Son yazı" bölümünü güncelle, "Tüm yazılar" listesinin en üstüne ekle.
3. Yazı yapısı: başlık, kısa özet kutusu, alt başlıklar, sonuç, mevzuat ve kaynakça, sonda "bilgi genel niteliktedir…" uyarısı.

## Kurallar
- Harici betik, yazı tipi, analitik veya çerez ekleme. Eklenirse `gizlilik.html` KVKK m.10'a göre güncellenmeli ve çerez bildirimi gerekir.
- Yargıtay kararları yalnızca doğrulanmışsa, esas/karar no ve tarihiyle kullanılır.
- Site sahibi avukatsa TBB Reklam Yasağı Yönetmeliği m.7 geçerlidir: iş elde etmeye yönelik çağrı, telefon/randevu yönlendirmesi, SEO amaçlı anahtar kelime doldurma, çevrimiçi reklam ve dava/müvekkil anlatımı eklenmez.
