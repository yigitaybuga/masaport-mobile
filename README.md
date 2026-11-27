# MasaPort Mobil

MasaPort'un native iOS uygulamaları. İkisi de SwiftUI ile yazılmış, birbirinden bağımsız Xcode projeleridir ve web
uygulamalarıyla UI kodu paylaşmaz. Android istemcisi henüz yok.

| Uygulama | Kim için | Proje | Hedef |
| --- | --- | --- | --- |
| MasaPort Operasyon | İşletme ekibi (Host Masası, bekleme listesi, QR check-in, walk-in, etkinlik katılımcıları; ana ekran widget'ı) | `ios/MasaPortOperation/MasaPortOperation.xcodeproj` | iOS 17+ |
| MasaPort | Misafir (restoran/etkinlik keşfi, rezervasyon, hesap ve rezervasyonlarım) | `ios/MasaPort/MasaPort.xcodeproj` | iOS 26+ (Liquid Glass) |

Ayrıntılı kapsam, kullanılan API uçları, ödeme akışı, Universal Links ve widget/App Group notları her uygulamanın
kendi README'sindedir: [`ios/MasaPortOperation/README.md`](ios/MasaPortOperation/README.md),
[`ios/MasaPort/README.md`](ios/MasaPort/README.md).

API iki uygulama için de tek gerçek kaynaktır. Mobil kimlik doğrulama, cihaz kaydı ve push sözleşmeleri
`api.masaport`'ta tanımlanır; istemci tarafında geçici çözümle kurulmaz.

## Kurulum ve çalıştırma

Xcode 26+ ile ilgili `.xcodeproj` dosyasını açın. Paylaşılan şemalar `MasaPortOperation` ve `MasaPort`; ikisinin de
test hedefi şemaya bağlıdır (`MasaPortOperationTests`, `MasaPortTests`). Komut satırından:

```bash
cd ios/MasaPort
xcodebuild -project MasaPort.xcodeproj -scheme MasaPort -destination 'platform=iOS Simulator,name=iPhone 17 Pro' test

cd ios/MasaPortOperation
xcodebuild -project MasaPortOperation.xcodeproj -scheme MasaPortOperation -destination 'platform=iOS Simulator,name=iPhone 17 Pro' test
```

## Ortam (Debug / Release)

Adresler `Configuration/Debug.xcconfig` ve `Configuration/Release.xcconfig` içinde tanımlanır, `Info.plist`
üzerinden uygulamaya geçer (`MASAPORT_API_BASE_URL`; tüketici uygulamasında ek olarak `MASAPORT_WEB_BASE_URL` ve
`MASAPORT_BOOKING_BASE_URL`) ve `Core/Configuration/AppConfiguration.swift` tarafından okunur.

- **Debug** yerel sunuculara bağlanır, canlı veriye yazmaz: API `http://127.0.0.1:3000/api`; tüketici uygulaması
  ayrıca landing `:3001` ve web'e devredilen rezervasyon/ödeme akışı için app `http://localhost:5173`.
- **Fiziksel cihaz** (Debug) Mac'e aynı Wi-Fi üzerinden Bonjour adıyla (`Yigit-MacBook-Pro-2.local`) ulaşır.
  Sunucular tüm arayüzlerde dinlemeli ve ilk açılışta iOS'un yerel ağ iznine onay verilmelidir. Başka bir Mac ya da
  sabit IP için git'e girmeyen `Configuration/Debug.local.xcconfig` dosyasına örneğin
  `MASAPORT_DEV_HOST[sdk=iphoneos*] = 192.168.1.20` yazın.
- **Release** production adreslerini kullanır: `https://api.masaport.com/api` (tüketici uygulamasında ayrıca
  `https://www.masaport.com` ve `https://app.masaport.com`).

Bundle kimlikleri: Operasyon `com.masaport.operation` (Debug `com.masaport.operation.debug`, widget
`.widget` ekiyle); tüketici `com.masaport.app` (Debug `com.masaport.app.debug`). Debug ve Release aynı cihazda yan
yana kurulabilir.

## Demo modu (yalnızca Debug)

Gerçek API'ye bağlanmadan denemek için Debug derlemesini `MASAPORT_DEMO=1` ortam değişkeni ya da `-masaport-demo`
başlatma argümanıyla çalıştırın. İstekler `Core/Networking/DemoAPI.swift` içindeki örnek verilerle yanıtlanır; kod
`#if DEBUG` içinde olduğu için Release'e girmez.

```bash
SIMCTL_CHILD_MASAPORT_DEMO=1 xcrun simctl launch --terminate-running-process <UDID> com.masaport.operation.debug
SIMCTL_CHILD_MASAPORT_DEMO=1 xcrun simctl launch --terminate-running-process <UDID> com.masaport.app.debug
```

## Dikkat edilecekler

- **Yeni Swift dosyası (Operasyon):** `MasaPortOperation.xcodeproj` klasör senkronizasyonu kullanmaz; yeni dosyalar
  `project.pbxproj`'a elle (ya da Xcode'dan hedefe ekleyerek) eklenmelidir, yoksa derlemeye girmez. Tüketici
  uygulaması (`MasaPort.xcodeproj`) "file system synchronized group" kullanır; `MasaPort/` altına eklenen dosya
  otomatik dahil olur.
- **Gizlilik manifestleri:** iki uygulamada da `Resources/PrivacyInfo.xcprivacy` var; yeni bir "required reason"
  API'si ya da veri toplama eklenirse güncelleyin.
- **Entitlements:** Operasyon uygulaması ve widget'ı `group.com.masaport.operation` App Group'unu paylaşır; tüketici
  uygulamasında `masaport.com` / `www.masaport.com` için Associated Domains tanımlıdır. Cihaz ve App Store
  dağıtımında bunların Apple Developer hesabındaki App ID'lerle eşleşmesi gerekir (ayrıntı uygulama README'lerinde).
- Yerel ayar ve sırlar (`*.local.xcconfig`, `.env*`) git'e girmez.

İlk kapsam ve API boşluk listesi çalışma alanının kökündeki
[`docs/mobile-operations-ios-phase-0.md`](../docs/mobile-operations-ios-phase-0.md) dosyasındadır (bu deponun
dışında).
