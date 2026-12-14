# Sürüm notları

Biçim: [Keep a Changelog](https://keepachangelog.com/tr/1.1.0/). Paketlerin kendi notları kendi depolarındadır.

## 2026-12-14
- Kit beş depoya ayrıldı: [entegrasyon](https://github.com/ceajans/verisunucu-bayi-entegrasyon) (belgeler),
  [whmcs](https://github.com/ceajans/verisunucu-bayi-whmcs), [wisecp](https://github.com/ceajans/verisunucu-bayi-wisecp),
  [php](https://github.com/ceajans/verisunucu-bayi-php), [laravel](https://github.com/ceajans/verisunucu-bayi-laravel).
- MIT lisansıyla açık kaynak; Composer paket adları `ceajans/verisunucu-bayi-php` ve `ceajans/verisunucu-bayi-laravel`.

## 2026-12-12 — Bayi API'si
- `vm` eyleminde `islem=durum` (güç, uptime, CPU/RAM/disk).
- Yeni `olaylar` eylemi ve webhook teslimi (8 olay türü, HMAC-SHA256 imza).
- `secenekler` yanıtında dönem başına bayi fiyatları.
- Fiziksel sunucu hattı (`hat: ["fiziksel"]`, `kurulum: "elle"`); ürün ve hizmetlerde `hat`, `kurulum`, `panel_adresi`.

## 2026-12-11 — Bayi API'si
- IP izin listesinde CIDR, siparişte `istek_no` (çift sipariş koruması), yapılandırma seçeneği doğrulaması.

## 2026-12-10
- Bayi API'si ve WHMCS modülü ilk sürüm.
