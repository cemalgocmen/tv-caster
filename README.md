# TV Caster Pro (Android)

Bu proje, telefondaki tarayıcıdan açtığınız videoları aynı Wi‑Fi ağındaki TV'ye yansıtmak için hazırlanmış **Android (Kotlin)** uygulama iskeletidir.

## Hedef mimari (performans/senkron odaklı)
- **Öncelik: Google Cast (Cast SDK)**  
  - En iyi A/V senkron, seek ve kumanda deneyimi
  - YouTube için DLNA'dan çok daha stabil
- **Yedek: DLNA/UPnP**  
  - Aynı ağdaki DLNA/UPnP MediaRenderer cihazlara oynatma
  - Yerel proxy ile `Range` / header aktarımı (seek ve uyumluluk için)

## Bu sürümde neler var?
- Uygulama içi `WebView` tarayıcı
- Ağ isteklerinden medya URL yakalama (`m3u8/mp4/mpd` vb.)
- Sayfa içi DOM/JS ile `<video>` kaynaklarını yakalama
- Google Cast butonu + Cast oynatma
- DLNA cihaz keşfi (SSDP / jUPnP)
- DLNA oynatma / duraklat / durdur / seek
- Yerel HTTP proxy (telefonda) ile DLNA için header ve Range iletimi
- Hassas kontrol paneli (-10s / +10s, seek bar, ses barı)

## Önemli notlar (dürüst gerçekler)
- **YouTube + DLNA "kusursuz" garanti edilemez.** YouTube URL'leri ayrık akış/imza/expiring yapıda olabilir. Bu projede YouTube için en doğru yol Cast'tır.
- **DRM'li servisler (Netflix, Prime Video, Disney+ vb.)** WebView yakalama + DLNA/Cast ile genelde çalışmaz.
- Bazı sitelerde medya URL'si yakalanır ama TV/renderer codec/dash desteği sınırlı olabilir.

## Kurulum / Derleme
1. Android Studio ile `tv-caster` klasörünü açın.
2. Android SDK / Gradle sync tamamlansın.
3. Telefona debug APK kurun.

> Not: Bu ortamda Android SDK/Gradle yüklü olmayabilir; bu yüzden proje iskeleti hazırlandı, derleme Android Studio'da yapılmalıdır.

## Kullanım
1. Telefon ve TV aynı Wi‑Fi ağına bağlanın.
2. Uygulamayı açın.
3. Bir sitede videoyu oynatın (medya listesi dolacaktır).
4. **YouTube / Cast destekli TV için:** Cast butonuna basıp cihaz seçin, sonra `Akıllı Yansıt`.
5. **DLNA için:** `Cihazları Tara` -> cihaz seç -> medyayı seç -> `DLNA Oynat`.
6. Seek/ses kontrollerini alttaki panelden kullanın.

## Sonraki iyileştirmeler (önerilen)
- Medya adaylarını puanlayıp "en iyi" olanı otomatik seçme (kısmen var)
- Çoklu ses/altyazı track seçimi (Cast tarafında)
- DASH/HLS için TV uyumluluk kontrolü
- ExoPlayer tabanlı yerleşik "bridge" modu (sadece gerektiğinde remux/proxy)
- Cihaz profili hafızası (hangi site hangi yöntemle iyi çalıştı)

## Yasal / teknik uyarı
Bu araç kişisel medya akışı ve yerel ağ cihaz kontrolü için tasarlanmıştır. Kullanıcı, telif/servis şartlarına uygun hareket etmekten sorumludur.
