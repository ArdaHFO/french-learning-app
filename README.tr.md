French Learning App, kelime kartları, fiil çekimleri, hikâyeler ve kısa sınavlarla Fransızca çalışmanı sağlar.

<h1 align="center">French Learning App</h1>

<p align="center">
  <a href="README.md">English</a> · <strong>Türkçe</strong><br />
  <a href="#androidde-çalıştırma">Android'de çalıştırma</a> ·
  <a href="docs/DEVELOPMENT.md">Geliştirme rehberi</a> ·
  <a href="TEST.md">Cihaz testleri</a>
</p>

Uygulamanın arayüzü Türkçedir. Fransızca öğrenme içeriği, uygulamayla gelen SQLite veritabanında tutulur. Kelime çalışmaları, dersler ve sınavlar çevrimdışı kullanılabilir. Sözlüğe internetten ek bilgi getirme ve şarkı oynatma özellikleri bağlantı gerektirir.

Flutter ile geliştirilen Android uygulamasının sürümü **`0.1.0+1`**, cihazda görünen adı ise **FrenchApp**. Henüz GitHub Releases üzerinden indirilebilen bir paket yok. Denemek için kaynak koddan derlemek gerekiyor. Ayrıntılı proje belgelerinin çoğu Türkçe.

## Android'de çalıştırma

| Gereksinim | Sürüm veya kurulum |
| --- | --- |
| Flutter | CI'da kullanılan sürüm 3.44.9 |
| Dart | `>=3.4.0 <4.0.0` |
| Android araçları | JDK 17, Android SDK ve bir cihaz ya da emülatör |
| İçerik | Repoda bulunan `assets/db/content.db` ve sürüm dosyası |

```sh
git clone https://github.com/ArdaHFO/french-learning-app.git
cd french-learning-app
flutter pub get
flutter run --debug
```

Seviyeni seç veya seviye tespit sınavına gir. Ardından kelime çalışmasına ya da öğrenme yolculuğuna başlayabilirsin. Bağımlılıkları indirirken internet bağlantısı gerekir.

Debug APK oluşturmak için `flutter build apk --debug` komutunu kullan. Çıktı `build/app/outputs/flutter-apk/app-debug.apk` dosyasına yazılır. Release derlemesi için kendi özel imzalama yapılandırman gerekir. Bu yapılandırma eksikse derleme durur. Ayrıntılar [geliştirme rehberinde](docs/DEVELOPMENT.md).

## Çalışma alanları

- **Kelime.** Kartları kaydırarak çalışabilir, aralıklı tekrarla öğrendiklerini gözden geçirebilir, zor kelimeler, yıldızlılar, temalar ve deyimler arasından seçim yapabilirsin.
- **Fiiller ve dil bilgisi.** Zaman seçimi, çekim tabloları, dönüşlü fiil alıştırmaları ve A1–C2 düzeylerine yayılmış 19 dil bilgisi dersi bulunur.
- **Okuma ve cümle kurma.** Seçimlere göre ilerleyen hikâyeler, cümle oluşturma alıştırmaları, istasyon haritası ve serbest sınavlar vardır.
- **Dinleme.** Cihazın sesli okuma özelliği, hikâye dinleme ve çevrimiçi şarkı etkinlikleri kullanılır. Harici video ve ses kayıtları APK'ya dahil değildir.
- **Sözlük.** Aksan işaretlerini yazmadan Fransızca–Türkçe arama yapabilir, kelime ailelerini inceleyebilir ve istersen internetten ek sözlük bilgisi alabilirsin.

İlerleme, günlük seriler, XP, jetonlar, başarımlar ve yoldaş ayarları cihazda saklanır. Yedekleme ve geri yükleme, öğrenme ilerlemesini ve oyun profilini kapsar.

## İçerik ve veri saklama

Mevcut içerik envanterinde **128 deyim dahil 15.423 madde**, **17.832 örnek cümle**, **2.698 fiil** ve **121.354 çekim satırı** bulunur. Bu sayılar içeriğin büyüklüğünü gösterir. Her kaydın elle incelendiği anlamına gelmez.

Öğrenme ilerlemesi `progress.db` dosyasına, internetten alınan sözlük bilgileri ayrı bir önbelleğe yazılır. Sözlük servisine ulaşılamadığında temel çalışmalar kullanılabilir. Yalnızca sözlükte gösterilen veya yeterince doğrulanmamış çeviriler, projenin içerik kuralları gereği öğrenme, yolculuk ve sınav havuzlarına alınmaz. Hatalı içeriği karttaki bildirme düğmesiyle işaretleyebilirsin.

İçerik incelemesi, özellikle ileri seviyelerde, henüz tamamlanmadı. Bazı tema atamaları ve deyim çevirileri üzerinde çalışılması gerekiyor. Verinin hazırlanması ve incelenmesi [veri işleme belgesinde](DATA_PIPELINE.md) ve [içerik raporlarında](content/reports/) anlatılıyor.

## Testler ve eksikler

[27 Eylül 2026 doğrulama raporunda](codex_reports/17_FINAL_VALIDATION_AND_RELEASE_BASELINE.md) 304 başarılı Flutter testi, ortam kaynaklı 10 atlama içeren 86 Python testi, başarılı analiz ve içerik kontrolleri ile debug APK derlemesi kayıtlı. Bu sonuçlar raporda belirtilen sürüme aittir. README düzenlemesi için testler yeniden çalıştırılmadı.

[Kalite iş akışı](.github/workflows/quality.yml) analiz, veritabanı, Python ve Flutter kontrollerini çalıştırır. Sesli okuma, ses odağı, YouTube/WebView davranışı ve işlem sonlandırıldıktan sonra toparlanma gerçek cihazda ayrıca denenmeli. Bildirimler henüz uygulanmadı. Play Store dağıtımı veya release anahtarıyla imzalanmış bir paket yok.

## Kod ve belgeler

```text
lib/app/            Uygulama durumu, tema ve gezinme
lib/features/       Kelimeler, fiiller, dil bilgisi, hikâyeler, şarkılar ve ilerleme
lib/domain/         Öğrenme modelleri ve aralıklı tekrar kuralları
lib/data/           SQLite erişimi, kayıt ve yedekleme
lib/services/       Sesli okuma ve isteğe bağlı sözlük zenginleştirmesi
lib/motion/, lib/ui/ Ortak animasyonlar ve görsel bileşenler
assets/db/          Öğrenme veritabanı ve sürüm dosyası
content/            Dil bilgisi, içerik düzeltmeleri, veri işleme ve raporlar
test/               Flutter testleri
codex_reports/      Önceki incelemeler ve doğrulama kayıtları
```

Ayrıntılar için [geliştirme rehberine](docs/DEVELOPMENT.md), [cihaz testlerine](TEST.md), [proje planına](PLAN.md) ve [tamamlanan çalışmalar raporuna](codex_reports/MASTER_COMPLETION_REPORT.md) bakabilirsin.

Hata bildirirken uygulama ve Android sürümünü, cihazı ve hatayı oluşturan adımları yaz. İçerik düzeltmelerinde kelimeyi veya dersi ve sorunlu metni belirt. Öğrenme verisindeki değişikliklerde sürüm dosyalarını ve kaynak atıflarını koru.

## Lisans

Kod [MIT lisansıyla](LICENSE) sunulur. Öğrenme verilerinin, ses kayıtlarının ve diğer üçüncü taraf içeriklerin koşulları ayrıdır. İçeriği yeniden dağıtmadan önce FLELex kısıtları dahil [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md) dosyasını oku.
