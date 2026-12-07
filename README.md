# DailyHub

Günlük bilgileri tek uygulamada toplayan .NET MAUI mobil uygulaması: haberler, hava durumu, döviz ve altın kurları ile kişisel yapılacaklar listesi. Kullanıcı girişi Firebase Authentication ile, yapılacaklar listesi Firebase Realtime Database ile çalışır.

## Özellikler

- **Giriş ve kayıt:** E-posta ve şifre ile Firebase Authentication (REST API)
- **Todo List:** Görev ekleme, listeleme ve silme. Veriler Firebase Realtime Database'de tutulur.
- **Haberler:** TRT Haber RSS akışlarından kategoriye göre haberler (Manşet, Son Dakika, Gündem, Ekonomi, Spor). Detay sayfası ve haberi paylaşma.
- **Hava Durumu:** Şehirlere göre MGM 5 günlük tahmin görselleri
- **Piyasalar:** Güncel döviz kurları ve altın fiyatları
- **Ayarlar:** Açık, koyu ve sistem teması arasında geçiş

## Mimari

```
Pages/      Ekranlar (XAML + code-behind)
Models/     API yanıt modelleri (haber, kur, altın, hava durumu, todo)
Services/   API ve Firebase istemcileri
```

Her veri kaynağı ayrı bir servis sınıfında: `NewsService`, `WeatherService`, `CurrencyService`, `GoldService`, `FirebaseAuthService`, `TodoFirebaseService`. Sayfalar veriyi bu servisler üzerinden `HttpClient` ile asenkron olarak alır ve JSON yanıtları modellere dönüştürülür.

## Kullanılan API'ler

| Veri | Kaynak |
|---|---|
| Haberler | TRT Haber RSS (rss2json ile JSON'a dönüştürülerek) |
| Hava durumu | MGM, wttr.in |
| Döviz | finans.truncgil.com |
| Altın | genelpara.com |
| Kimlik doğrulama, todo | Firebase Authentication, Realtime Database |

## Çalıştırma

Visual Studio 2022'de `.NET Multi-platform App UI` iş yükü kurulu olmalı. `GorselOdev3.sln` dosyasını açıp Android emülatörü ya da Windows Machine seçerek çalıştırın. Kendi Firebase projenizle kullanmak için `Services/FirebaseAuthService.cs` ve `Services/TodoFirebaseService.cs` içindeki proje bilgilerini değiştirin.

## Teknolojiler

C#, .NET MAUI, XAML, Firebase, REST API, JSON
