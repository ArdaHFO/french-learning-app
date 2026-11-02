French Learning App, kelime kartları, kısa dersler, hikâyeler ve sınavlarla Fransızca çalışmana yardımcı olur.

<h1 align="center">French Learning App</h1>

<p align="center"><strong>Her gün biraz Fransızca. Her gün biraz ilerleme.</strong></p>
<p align="center">Fransızca kelime, fiil çekimi ve dilbilgisini oyunlaştırılmış bir öğrenme yolculuğunda birleştiren Flutter tabanlı Android uygulaması.</p>

<p align="center">
  <a href="README.md">English</a> · <strong>Türkçe</strong><br />
  <a href="#androidde-çalıştır"><strong>Android'de çalıştır</strong></a> ·
  <a href="docs/DEVELOPMENT.md">Geliştirme rehberi</a> ·
  <a href="TEST.md">Cihaz testi rehberi</a>
</p>

---

Kaydırmalı kartlarla çalış, dallanan hikâyeleri keşfet, Fransızca cümle kur ve aralıklı tekrarla öğrendiklerini pekiştir. Paketle gelen SQLite veritabanı temel öğrenmeyi çevrimdışı kullanılabilir tutar. İsteğe bağlı sözlük zenginleştirmesi ve şarkı oynatma çevrimiçi hizmetlerden yararlanır.

**Proje, Türkçe arayüz ve Fransızca öğrenme içeriği sunan bir Android geliştirme çalışmasıdır.** Kurulu uygulamada şu anda FrenchApp adı kullanılır. Paket sürümü `0.1.0+1`. Şu anda GitHub Releases üzerinden indirilebilir bir sürüm yoktur. README belgeleri İngilizce ve Türkçedir, ayrıntılı proje belgelerinin çoğu Türkçedir.

## Android'de çalıştır

| Gereksinim | Proje yapılandırması |
| --- | --- |
| Flutter | Repo CI iş akışında 3.44.9 |
| Dart | `pubspec.yaml` içinde `>=3.4.0 <4.0.0` |
| Android araçları | JDK 17, Android SDK ve yapılandırılmış cihaz veya emülatör |
| İçerik | Paketlenmiş `assets/db/content.db` ve sürüm işaretçisi |
| Bağlantı | Bağımlılık kurulumu, çevrimiçi sözlük ve şarkılar için gerekli |

```sh
git clone https://github.com/ArdaHFO/french-learning-app.git
cd french-learning-app
flutter pub get
flutter run --debug
```

Seviyeni seç veya yerleştirme testini tamamla. Ardından kelime oturumu başlatabilir ya da ders yolculuğunu açabilirsin. Yerel debug APK için `flutter build apk --debug` çalıştır. Çıktı `build/app/outputs/flutter-apk/app-debug.apk` yolundadır.

Release derlemesi için kendi özel imza yapılandırman gerekir. İmza ayarları eksikse Android derlemesi bilinçli olarak durur. Ayrıntılar [geliştirme rehberinde](docs/DEVELOPMENT.md).

## Uygulamada neler var?

- **Zamanında geri gelen kelimeler.** Kaydırmalı oturumlar, aralıklı tekrar, zorlanılan ve yıldızlanan kartlar, temalar ve deyimler.
- **Bağlam içinde fiil çekimi.** Zaman seçimi, çekim tabloları ve dönüşlü fiillere özel çalışma alanı.
- **A1'den C2'ye dilbilgisi.** İlgili alıştırmalara bağlanan 19 ders.
- **Çeşitli bir öğrenme yolculuğu.** Dallanan hikâyeler, cümle kurma, duraklı quiz haritası ve serbest quiz oturumları.
- **Dinleme ve şarkılar.** Cihaz seslendirmesi, hikâye dinleme modları ve çevrimiçi şarkı etkinlikleri. İnternet videoları ve kayıtları APK'ya gömülmez.
- **Saklanabilen ilerleme.** Yerel kayıt, günlük seri, XP, coin, başarımlar, yol arkadaşı özelleştirmesi ve yedekleme.
- **Bağlantılı sözlük.** Fransızca–Türkçe arama, aksan duyarsız eşleştirme, kelime aileleri ve isteğe bağlı çevrimiçi ayrıntılar.

Mevcut içerik envanteri 128 deyim dahil 15.423 madde, 17.832 örnek cümle, 2.698 fiil ve 121.354 çekim satırı bildirir. Bu sayılar paketlenmiş veri havuzunu tanımlar, her maddenin elle incelendiği anlamına gelmez.

## Öğrenme ve veriler

| Alan | Çalışma biçimi |
| --- | --- |
| Temel içerik | Paketlenmiş SQLite veritabanından okunur |
| Öğrenme ilerlemesi | Yerel `progress.db` içinde tutulur |
| Yedekler | Öğrenme ilerlemesini ve oyun profilini içerir |
| Sözlük zenginleştirmesi | Ayrı önbellek kullanan isteğe bağlı ağ sorgusu |
| Ses ve medya | Cihaz TTS motoru ve dış oynatma hizmetleri |

Zenginleştirme kullanılamadığında temel öğrenmenin çalışmaya devam etmesi amaçlanır. Yalnızca sözlükte gösterilen veya zayıf doğrulanmış çeviriler, reponun içerik güvenliği kurallarına göre öğrenme, yolculuk ve quiz havuzlarına alınmaz. İncelenmesi gereken içeriği karttaki bayrak düğmesiyle kaydet.

## Doğrulama ve mevcut sınırlar

[27 Eylül 2026 tarihli doğrulama kaydı](codex_reports/17_FINAL_VALIDATION_AND_RELEASE_BASELINE.md), 304 geçen Flutter testi, ortam nedeniyle atlanan 10 test dahil 86 Python testi, başarılı analiz ve içerik kontrolleri ile başarılı debug APK derlemesi bildirir. Bunlar raporda belirtilen aday sürümün tarihsel sonuçlarıdır. Bu belge güncellemesi sırasında yeniden çalıştırılmamıştır.

[Kalite iş akışı](.github/workflows/quality.yml) analiz, veritabanı, Python ve Flutter kontrollerini tanımlar. Masaüstü testleri fiziksel cihazdaki TTS, ses odağı, YouTube/WebView veya ani süreç sonlandırma davranışını kanıtlamaz.

İçeriğin elle incelenmesi özellikle üst seviyelerde tamamlanmamıştır. Tema atamaları ve bazı deyim çevirileri geliştirmeye açıktır. Bildirim özelliği yoktur. Play Store yayını veya release imzalı dağıtım iddiası bulunmaz.

## Proje yapısı

```text
lib/app/            Uygulama durumu, tema ve gezinme
lib/features/       Kelime, fiil, dilbilgisi, hikâye, şarkı ve ilerleme
lib/domain/         Öğrenme modelleri ve aralıklı tekrar kuralları
lib/data/           SQLite erişimi, kalıcılık ve yedekleme
lib/services/       Seslendirme ve isteğe bağlı sözlük zenginleştirmesi
lib/motion/, lib/ui/ Ortak hareket ve arayüz bileşenleri
assets/db/          Paketlenmiş öğrenme veritabanı ve sürüm işaretçisi
content/            Dilbilgisi, editoryal düzeltmeler, veri hattı ve raporlar
test/               Flutter testleri
codex_reports/      Tarihsel denetimler ve doğrulama kanıtları
```

## Belgeler ve katkı

- [Geliştirme ve derleme](docs/DEVELOPMENT.md)
- [Cihaz testi](TEST.md)
- [Ürün ve teknik plan](PLAN.md)
- [İçerik veri hattı](DATA_PIPELINE.md) · [İçerik raporları](content/reports/)
- [Tamamlanan çalışmalar](codex_reports/MASTER_COMPLETION_REPORT.md)

Hata bildiriminde sürüm, cihaz, Android sürümü ve tekrar adımlarını belirt. İçerik hatası için kelimeyi veya dersi ve sorunlu metni ekle. Değişiklikleri belirli bir amaca odakla. İş doğrudan veri hattını kapsamıyorsa paketlenmiş veritabanını, sürüm işaretçilerini ve kaynak bildirimlerini koru.

## Lisans ve kaynaklar

Proje kodu [MIT lisansı](LICENSE) altındadır. Öğrenme verileri, kayıtlar ve üçüncü taraf içerikler kendi koşullarına tabidir. İçeriği yeniden dağıtmadan önce FLELex kısıtları dahil [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md) belgesini oku. Kod lisansı, veri kaynaklarının ayrı koşullarının yerine geçmez.
