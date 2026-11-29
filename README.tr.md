# Kesem

[![Android CI](https://github.com/dogukanTufan00/kesem/actions/workflows/android-ci.yml/badge.svg)](https://github.com/dogukanTufan00/kesem/actions/workflows/android-ci.yml)
![Kotlin](https://img.shields.io/badge/Kotlin-2.3-7F52FF?logo=kotlin)
![Platform](https://img.shields.io/badge/platform-Android-3DDC84?logo=android)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)

[English](README.md) | **Türkçe**

Android için çevrimdışı öncelikli bir kişisel finans uygulaması: hesaplar, bütçeler, borçlar, düzenli işlemler ve
yatırım portföyü tek bir yerde. Tüm finansal veriler cihazda kalır. Uygulama internete yalnızca sen portföy
fiyatlarını yenilemek istediğinde, halka açık piyasa kaynaklarından fiyat çekmek için bağlanır.

> **Durum:** v1.0.0. Kişisel kullanım için özellikleri tamam, CI yeşil.

<!-- Ekran görüntüleri: hazır olunca ekle (örnek veri kullan, asla gerçek bakiyeler değil)
<p>
  <img src="docs/screenshots/1.png" width="240" alt="Hesap bakiyeleriyle özet ekranı">
  <img src="docs/screenshots/2.png" width="240" alt="Uyarı eşikleriyle aylık bütçe">
  <img src="docs/screenshots/3.png" width="240" alt="Canlı fiyatlarla yatırım portföyü">
</p>
-->

## Özellikler

**Hesaplar ve işlemler**
- [x] Birden çok hesap (banka, nakit, kredi kartı, yatırım), arşivleme ve bakiye düzeltme
- [x] Limit, hesap kesim günü ve son ödeme günüyle kredi kartları; grup olarak yönetilen taksitli harcamalar; tek dokunuşla kart borcu ödeme transferi
- [x] Etiket ve notlu gelir, gider ve transfer kayıtları
- [x] Kameradan ya da galeriden fiş fotoğrafı; sıkıştırılarak uygulama depolamasında saklanır (güvenli paylaşım için `FileProvider`)

**Bütçeler, düzenli işlemler ve borçlar**
- [x] Özelleştirilebilir uyarı eşikleriyle aylık genel ya da kategori bazlı bütçeler (`OK`, `WARNING`, `EXCEEDED`)
- [x] Haftalık, aylık ve yıllık düzenli işlem kuralları; özet ekranından tek dokunuşla onaylanır ya da atlanır
- [x] Vade tarihli ve kısmi ödemeli borç/alacak defteri; ödemeler istenirse hesap bakiyesine yansır

**Yatırım portföyü**
- [x] 7 varlık türü: döviz, altın/gümüş, BIST hisseleri, ABD hisseleri, TEFAS fonları, kripto ve stopajlı vadeli mevduat
- [x] İstek üzerine halka açık kaynaklardan fiyat yenileme (Truncgil, TCMB, Yahoo Finance, Binance, TEFAS), alış/satış lotları ve elle fiyat girişi

**Analiz, güvenlik ve yedekleme**
- [x] Kişisel dönem başlangıcı (ayın 1–28 arası herhangi bir günü, ör. maaş günü)
- [x] Analiz ekranı: dönemsel gelir/gider karşılaştırması, kategori grafikleri ve tasarruf oranı
- [x] `PBKDF2WithHmacSHA256` ile özetlenmiş 4 haneli PIN (rastgele salt, sabit zamanlı kontrol), biyometrik kilit açma, arka planda 30 sn sonra otomatik kilit, tek dokunuşla bakiye gizleme
- [x] Geri yüklemeden önce önizlemeli tam JSON yedekleme, işlemleri CSV olarak dışa aktarma
- [x] Açık, koyu ve sistem temaları

## Teknolojiler

| Alan | Seçim |
|---|---|
| Dil | Kotlin 2.3 |
| Arayüz | Jetpack Compose + Material 3, Navigation Compose |
| Veritabanı | Room 2.8 (açık migration'larla şema v4), KSP |
| Ayarlar | Jetpack DataStore Preferences |
| Eşzamanlılık | Kotlin Coroutines, `StateFlow` |
| Mimari | MVVM, elle bağımlılık enjeksiyonu (`AppContainer`) |
| Testler | JUnit 4 (11 birim test sınıfı), GitHub Actions CI |

## Mimari

```text
app/src/main/java/io/github/dogukantufan00/kesem/
├── data/
│   ├── backup/        # JSON yedekleme codec'i, BackupManager, CSV dışa aktarıcı
│   ├── local/         # Room veritabanı, DAO'lar, entity'ler, migration'lar
│   ├── preferences/   # DataStore ayarları ve güvenlik tercihleri
│   ├── remote/        # Piyasa verisi servisi ve yanıt ayrıştırıcıları
│   ├── repository/    # WalletRepository (tek doğruluk kaynağı)
│   └── storage/       # Fiş görseli sıkıştırma ve FileProvider
├── model/             # Enum'lar ve UI modelleri
├── ui/                # Ekranlar, ViewModel'lar, bileşenler, tema, navigasyon
├── util/              # Bütçe, taksit, yatırım, dönem ve analiz hesaplayıcıları, PinHasher
├── AppContainer.kt
├── KesemApp.kt
└── MainActivity.kt
```

Her ekranın `StateFlow` durumu sunan bir ViewModel'ı var. ViewModel'lar verileri `WalletRepository` (Room ve piyasa
verisi servisi) ve DataStore ayarları üzerinden okuyup yazar; hepsi `AppContainer` içinde birbirine bağlanır. Para
mantığı (bütçeler, taksitler, dönemler, getiriler) `util/` altındaki saf Kotlin hesaplayıcılarında durur; bu yüzden
Android cihaz olmadan birim testleriyle doğrulanır. Şema değişikliklerine her zaman açık bir Room migration'ı eşlik
eder, asla verileri silen bir geri dönüş (destructive fallback) kullanılmaz; böylece kullanıcı verileri
güncellemelerden sağ çıkar.

## Bu proje nasıl geliştirildi (AI destekli iş akışı)

- Mimariyi ben tasarladım, özellik kapsamına ben karar verdim, test ve doğrulamayı ben yürüttüm.
- **Google Antigravity** (bir yapay zekâ kodlama ajanı) kodun önemli bir kısmını benimle birlikte, eşli programlama
  ortağı olarak yazdı. Claude depo düzenine ve bu README'ye yardım etti.
- Her değişiklik commit'lenmeden önce birim testlerinden ve debug derlemesinden (yerelde ve CI'da) geçmek zorunda.

## Başlarken

Gereksinimler: Android Studio (güncel), JDK 17 ya da 21, Android SDK (`compileSdk 37`, `minSdk 26`, `targetSdk 36`).

```bash
git clone https://github.com/dogukanTufan00/kesem.git
cd kesem
./gradlew testDebugUnitTest   # birim testleri
./gradlew assembleDebug       # debug APK
```

Windows PowerShell'de `./gradlew` yerine `.\gradlew.bat` kullan. Projeyi Android Studio'da açıp bir cihazda ya da
emülatörde de çalıştırabilirsin.

## Lisans

[MIT](LICENSE).
