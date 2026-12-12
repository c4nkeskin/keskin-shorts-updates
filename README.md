# Keskin Shorts — Güncelleme Kanalı

Bu depo, **Keskin Shorts** masaüstü uygulamasının otomatik güncelleme kanalıdır.

- Uygulama, açılışta ve açık kaldığı sürece belirli aralıklarla
  `releases/latest/download/manifest.json` adresini kontrol eder.
- Yeni sürüm varsa paketi arka planda indirir, **SHA-256** ile doğrular ve
  uygulama kapanırken kendini günceller.
- Kullanıcıların yeniden kurulum yapmasına gerek yoktur.

## Kurulum

Releases bölümündeki `KeskinShorts-Setup-<sürüm>.exe` dosyasını indirip çalıştırın.
Kurulum; WebView2, Ollama ve makineye uygun modeli otomatik hazırlar.

## Sürümler

Her sürümde şu dosyalar yayınlanır:

| Dosya | Açıklama |
|---|---|
| `manifest.json` | Sürüm bilgisi ve SHA-256 özeti |
| `keskin-shorts-<sürüm>.zip` | Otomatik güncelleme paketi |
| `KeskinShorts-Setup-<sürüm>.exe` | Yeni kurulumlar için kurulum paketi |
