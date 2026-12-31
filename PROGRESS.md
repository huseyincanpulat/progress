# PROGRESS — Merkez (tüm projeler)

**Son güncelleme:** 2026-12-31

**Yeni oturum mu?** Önce [YENI-OTURUM.md](YENI-OTURUM.md): bilgisayara bağlı açma, depolar, kurallar, yayın düzeni, Melis robotları ve kendiliğinden çalışan izleme.

Bu dosya bütün projelerin giriş noktası. Her projenin ayrıntısı kendi deposundaki PROGRESS.md'de.

## Hatırlatmalar (her oturumun başında söylenir)
- mutabakat-platform: "Sistem sağlığı" için Supabase'de Backups + Disk config "Read only" yetkili anahtar (yalnız Mutabakat projesi) oluşturulup Vercel'e `SUPABASE_YONETIM_ANAHTARI` adıyla girilecek; kod `yayin-bekleyen` dalında, yayından sonra denenecek.
- robbot-dijital-sirket: Supabase + Vercel kurulumu yapılmadı (demo modunda).
- robotik-temizlik (Pırıl): KVKK metni avukat onayı; alan adı ve marka tescili kontrolü; CIT A.Ş. amaç-konu / faaliyet kodu kontrolü; tedarikçi teklifleri.

## Projeler bir bakışta
| Proje | Ne | Depo | Canlı adres | Durum |
|---|---|---|---|---|
| mutabakat-platform | mutabakat.com: ekstre karşılaştırma, e-Mutabakat robotu, hedef kitle, dijital şirket ve diğer modüller | huseyincanpulat/mutabakat-platform | app.mutabakat.com, mutabakat.com | Canlı, günlük geliştirme |
| robbot-dijital-sirket | Robbot Dijital Şirket (dijital ikiz şirket platformu, modül mağazası, Blueprint) | huseyincanpulat/robbot-dijital-sirket | Vercel: robbot-dijital-sirket (demo modu) | Kod tamam, veritabanı kurulumu bekliyor |
| dijital-sirket-moduller | Dijital Şirket modül paketleri (dalga 1–4) | huseyincanpulat/dijital-sirket-moduller | – | Paketler hazır |
| tahsila-platform | Tahsila: alacak yönetimi, tahsilat, itiraz, kredi riski (SaaS) | huseyincanpulat/tahsila-platform | tahsila-platform.vercel.app (`o2c-forum` dalı) | 13.12.2026: Order to Cash, Forum One gerçek veri hesabı, Tahsilat Odası / Canlı Ofis ve Dynamics 365 terimleri hazır; Forum sunumu 14.12.2026 10:00 |
| servis-kapinda | Servis Kapında: beyaz eşya / ev arızası acil servis yönlendirme | huseyincanpulat/servis-kapinda | ? | Demo (28.10'dan beri bekliyor) |
| kronnika-ikiz | Kronnika Dijital Şirket demosu | huseyincanpulat/kronnika-ikiz | kronnika-dijital-sirket.vercel.app | 31.10'da Kıvanç'a devredildi; devir tamam (Hüseyin, 20.11.2026) |
| robotik-temizlik | Robotik temizlik şirketi (çalışma adı: Robotic Cleaning – Smart Facility Services): robotik zemin + cam temizliği ve şirketi yöneten platform | huseyincanpulat/robotik-temizlik | robotik-temizlik.vercel.app | Marka: Pırıl. Site 3. sürüm (sinematik, temsili fotoğraflı) yayında, form kayıt alıyor; yönetim paneli (talepler) canlıda |
| kronnika-dijital-sirket | Kıvanç'ın Kronnika deposu | KivancSurel/kronnika-dijital-sirket | – | Kıvanç'ın; bu düzene alınmadı |

## Ortak altyapı
- GitHub: huseyincanpulat (özel depolar)
- Barındırma: Vercel (Pro), bölge Frankfurt
- Veritabanı: Supabase (Pro), Frankfurt
- E-posta: mutabakat.com Google Workspace'e taşınıyor; eski posta sunucusu (MailEnable) geçiş sürecinde
- Alan adları: GoDaddy (mutabakat.com)
- Yapay zekâ: Anthropic API (ANTHROPIC_API_KEY Vercel'de), Claude (claude.ai, Claude Code)
- Bilgisayardaki robot: e-Mutabakat robotu (Playwright; İndirilenler › Hedef Kitle › emrobot)

## Çalışma kuralları (tüm projeler)
- PROGRESS kuralı: **Oturum başı / sonu (PROGRESS):** Oturum başında bu repodaki PROGRESS.md'yi ve `huseyincanpulat/progress`/PROGRESS.md'deki Hatırlatmalar bölümünü oku ve bana söyle; oturum sonunda PROGRESS.md'yi güncelle, tarih ekle ve pushla. Bu kural her ortamda geçerlidir (claude.ai sohbet, Claude Code, Cowork, ChatGPT, Codex; Mac, Windows, mobil). Doğrudan yazılamıyorsa güncel kayıt kopyalanmaya hazır tek blok olarak verilir. Bu kuralı hatırlatmadan uygula.
- Anahtarlar asla depoya, sohbete ya da belgeye yazılmaz; yalnız adı geçer.
- Kişisel veri ve müşteri listesi PROGRESS dosyalarına girmez; yalnız sayı ve durum.
- Kullanıcıyla Türkçe yazışılır; hitap "Hüseyin".
- SQL'i Hüseyin çalıştırır; şema dosyaları tekrar çalıştırılabilir yazılır.
- Bitmiş işler için her seferinde "yayınla" onayı istenmez (mutabakat-platform'da commit + push + Vercel kontrolü).
- Her projenin kendi kuralları o deponun CLAUDE.md'sinde.

## Açık sorular (genel)
- servis-kapinda için canlı adres / Vercel projesi var mı?
- Tahsila (14.12.2026 10:40): Forum One ekibine (4 kişi) Teams daveti (bugün 11:00–11:45), tanıtım e-postası ve kişiye özel şifresiz giriş bağlantıları (7 gün) gitti. E-postada Dynamics entegrasyonu (bir saatte bağlantı) ve WhatsApp / sesli kanallar yazıldı; ikisi de platformda henüz bağlı değil, sırada.
- Tahsila (13.12.2026): Forum sunumu 14.12.2026 Pazartesi 10:00. Sunumdan önce Forum'dan verinin tahsilat platformuna yüklenmesi için tek satırlık yazılı teyit; takibe başlamadan önce güncel açık kalem dökümü. Kiracılara ileti gönderimi kapalı, açıkça onay verilmeden açılmaz. Tahsilat Odası canlandırmadır (gerçek gönderim yok). 14.12.2026 gece: Ses ve Karakter Stüdyosu ve ekip görseli canlıda; gerçek ses için Vercel'e `ELEVENLABS_API_KEY` girilmesi ve yeni yayın gerekiyor (girilmezse tarayıcı sesi). Ekip görselinin herkese açık giriş sayfasına konması Hüseyin'in kararını bekliyor. Dynamics ekran adları (Müşteri Defter Girişleri, Hatırlatıcılar) Forum'dan ekran görüntüsüyle teyit edilecek.

## Gelen kayıtlar
Yeni kayıtlar en alta eklenir; aktarılınca başına "→ aktarıldı" yazılır.

### 2026-11-05 · Claude Code (bulut) · tüm projeler
- Yapılanlar: PROGRESS düzeni kuruldu; mutabakat-platform, robbot-dijital-sirket, tahsila-platform, servis-kapinda, dijital-sirket-moduller depolarına PROGRESS.md, AGENTS.md ve CLAUDE.md kuralı eklendi; Claude GitHub uygulamasına bu depoya erişim verildi.
- Sıradaki: claude.ai profil tercihleri, Cowork ve ChatGPT talimatlarına kural metni yapıştırılacak.

### 2026-11-05 · Claude Code (bulut, ana oturum) · mutabakat-platform
- Yapılanlar: claude.ai "Claude için talimatlar"a PROGRESS kuralı eklendi. Ekstre motoru regresyon seti kalıcı yapıldı: betikler depoda `scripts/regresyon/`, veri (23 karşılaştırma + referans çıktı) Hüseyin'in bilgisayarında `Belgeler\mutabakat-regresyon-seti`.
- Karar: motor ve tasarım işleri ayrı oturumlarda; ana oturum kapatılmaz.
- Sıradaki: ChatGPT talimatı (isteğe bağlı, sonra).

### 2026-11-17 · claude.ai sohbet (bulut) · robotik-temizlik
- Yapılanlar: Master prompt alındı. "Robotik Temizlik Şirketi – Kuruluş Öncesi Ön Çalışma" belgesi hazırlandı (claude.ai artifact, Docs): iş modeli, pazar ve rakipler, cam/zemin robot karşılaştırması ve puanlama, satın alma/finansman, başlangıç bütçesi, aylık gider, personel, 12 aylık projeksiyon, hukuk/İSG kontrol listesi, teknik mimari, veritabanı taslağı, ekran haritası, 8 fazlı takvim, 36 görev, pilot planı.
- Ana bulgular: taşınabilir cam robotları ev tipi, yüksek dış cephe için uygun değil; zemin robotları Türkiye'de satılıyor ve kiralanıyor; ilk 12 ay kaynak ihtiyacı yaklaşık 7,4 milyon TL (varsayımlı model).
- Karar (varsayım, onay bekliyor): ilk yıl kapsamı zemin + iç cephe cam; ilk robotlar kiralık pilotla; teknoloji Next.js + Supabase + Vercel.
- Sıradaki: Hüseyin'in kararları (kapsam, şirket türü, pilot bölge, depo açılması); tedarikçi teklifleri; depo açılınca Faz 2 (marka, web sitesi, teklif formu) ve şema dosyaları.
- Kararlar (Hüseyin, 17.11): kapsam zemin + iç cephe cam; şirket CIT Alacak Yönetimi ve Risk Danışmanlık Hizmetleri A.Ş. üzerinden; robotlarda kiralama ve satın alma birlikte; pilot bölge Kartal ve Ataşehir iş merkezleri; depoyu Hüseyin açacak (ad: robotik-temizlik).
- Depo açıldı (huseyincanpulat/robotik-temizlik); PROGRESS.md, CLAUDE.md, AGENTS.md ve docs/KARARLAR.md eklendi.
- Marka Pırıl seçildi; Faz 2 ilk sürüm pushlandı (site, teklif formu, API, talepler şeması). Yayın ve veritabanı bağlantısı Hüseyin'in Vercel/Supabase adımlarını bekliyor.
- Vercel projesi kuruldu, site yayında: robotik-temizlik.vercel.app.
- Supabase projesi (robotik-temizlik) bağlandı; canlı formdan deneme talebi başarıyla gönderildi.
- Emil Kowalski tasarım skill'leri depoya eklendi; site bu kurallarla elden geçirildi; yönetim paneli (giriş, talepler, işlem kayıtları) yazıldı ve pushlandı.
- Yönetim paneli canlıda: Hüseyin giriş yaptı, talepler listesi çalışıyor.
- Site yeniden tasarlandı (2. sürüm): yeni giriş, örnek operasyon ekranı, önce/sonra karşılaştırması, sık sorulan sorular, zemin ve cam hizmet sayfaları, arama motoru ayarları. Sitedeki iki vaat (bir iş günü içinde arama, ücretsiz keşif) Hüseyin'in onayını bekliyor.
- ui-ux-pro-max rehberiyle site ve panel denetlendi: cep menüsü, odak ve kontrast, dokunma hedefleri, form hata özeti, panelde bekleme göstergeleri ve şifre göster/gizle eklendi.
- Site 3. sürüm: Hüseyin'in seçimiyle sinematik, fotoğraflı tasarıma geçildi; 3 temsili görsel (yapay zekâ) eklendi ve etiketlendi.

### 2026-12-28 · Claude (bulut) · tahsila-platform
- Gece / gündüz görünümü yayında (28.12.2026 04:23, Hüseyin'in onayı: "Al al."): düğme sağ üstte, bütün firmalarda görünür; açılış gündüz, seçim tarayıcıda hatırlanır. Borçlu sayfası, e-postalar ve yazdırma hep gündüz.
- Canlıda ana sayfa, Fiyatlar ve giriş sayfası iki görünümde kontrol edildi. Giriş arkasındaki ekranlara canlıda bakılmadı; 50 ekran yayından önce uydurma veriyle kontrol edildi.
- Fiyat paketleri de ana dalda ve yayında; birleştirmede korundu.
- Kalan: `claude/gece-gunduz-ornek` yalnız örnek için açılmış geçici dal, silinebilir.

### 2026-12-30 · Claude (bulut) · e-Mutabakat (eski platform)
- Yapılanlar: Erişilebilen 222 projenin Kullanıcı Yönetimi listeleri okundu (yalnız okuma, yetki değişikliği yok); 217 projenin listesi alındı, 5 projede yetki yok. 4.666 yetki satırı, 1.206 farklı e-posta. Liste claude.ai'de özel tabloda: "e-Mutabakat yetkili kullanıcılar".
- Sıradaki: Hüseyin listeye bakıp hangi yetkilerin kaldırılacağına karar verecek (sadeleştirme).

### 2026-12-31 · claude.ai sohbet (mobil) · genel (yapay zekâ video)
- Yapılanlar: Instagram reel'i (yonguzellikvetarifler, limonlu kek) incelendi: "AI içeriği" etiketli, araç adı yok.
- Tahmin: Seedance, ikinci olasılık Kling 3.0/4.0 (doğrulanmadı).
- Sıradaki: aynı sahneyi Dreamina (Seedance) ve Kling'de Türkçe konuşmayla dene, karşılaştır.

### 2026-12-31 · claude.ai sohbet (mobil) · mutabakat-platform
- Yapılanlar: İlk üç hatırlatma ele alındı. Eski motorlu rapor 05.11'de zaten yeniden analiz edilip onaylanmış. 8 rehberin 6'sı dizinde, kalan 2'si (Rusça, Özbekçe) için dizine ekleme istendi. Sistem sağlığı sayfası yazıldı (`yayin-bekleyen` dalı), SQL'i çalıştırıldı.
- Sıradaki: Hüseyin anahtarı Vercel'e girecek; yayından sonra ilk saatlik ölçüm kontrol edilecek.
