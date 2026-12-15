# Verisunucu Bayi Entegrasyon Kiti

[![Lisans: MIT](https://img.shields.io/badge/lisans-MIT-1d4ed8)](LICENSE)
![Durum: Beta](https://img.shields.io/badge/durum-beta-f59e0b)
[![WHMCS 8](https://img.shields.io/badge/WHMCS-8.x-334155)](https://github.com/ceajans/verisunucu-bayi-whmcs)
[![WiseCP 3 / 5](https://img.shields.io/badge/WiseCP-3.x%20%7C%205.0-334155)](https://github.com/ceajans/verisunucu-bayi-wisecp)
[![PHP 7.2+](https://img.shields.io/badge/PHP-7.2%2B-334155)](https://github.com/ceajans/verisunucu-bayi-php)
[![Laravel 8–12](https://img.shields.io/badge/Laravel-8%E2%80%9312-334155)](https://github.com/ceajans/verisunucu-bayi-laravel)

**[Verisunucu.net](https://verisunucu.net) bayileri için açık kaynak satış ve otomasyon kiti.** Oyun sunucusu, lifetime, VDS/VPS,
fiziksel sunucu ve web hosting ürünlerini kendi markanızla, kendi WHMCS'inizden, WiseCP'nizden ya da kendi yazılımınızdan satın.
Müşteriniz sizin sitenizde öder; hizmet Verisunucu altyapısında **bayi bakiyenizden** ödenir ve otomatik açılır. Askıya alma, iptal,
panel girişi, sunucu güç komutları, canlı durum ve uptime izleme sizin panelinizden yönetilir.

Geliştirici: **[CEAjans](https://cea.net.tr)** — Çetin Kurt · [ceajans.com](https://ceajans.com) · [github.com/ceajans](https://github.com/ceajans)

> **Beta:** Tüm paketler beta aşamasındadır. Canlı satışa açmadan önce kendi hesabınızda test siparişi verin.

<details>
<summary><b>English</b></summary>

Open-source reseller integration kit for [Verisunucu.net](https://verisunucu.net): sell game servers, lifetime servers, VDS/VPS,
dedicated servers and web hosting under your own brand from WHMCS, WiseCP, Laravel or any PHP application. Orders are paid from your
reseller balance and provisioned automatically. Includes a JSON API, signed webhooks (HMAC-SHA256), live server status and uptime data.
Developed and maintained by [CEAjans](https://cea.net.tr). MIT licensed.
</details>

## Paketler

| Paket | Sürüm | Ne için |
|---|---|---|
| [**WHMCS Modülü**](https://github.com/ceajans/verisunucu-bayi-whmcs) | 1.4.0 | WHMCS'inizde Verisunucu ürünlerini satın; ödeme gelince hizmet otomatik açılır, müşteri alanında canlı sunucu durumu |
| [**WiseCP Modülü**](https://github.com/ceajans/verisunucu-bayi-wisecp) | 0.9.1 | WiseCP 3.x ve 5.0'da sunucu ürünlerini satın |
| [**PHP SDK**](https://github.com/ceajans/verisunucu-bayi-php) | 0.9.2 | Kendi siteniz, paneliniz ya da Discord/Telegram botunuz için bağımlılıksız istemci |
| [**Laravel Paketi**](https://github.com/ceajans/verisunucu-bayi-laravel) | 0.9.2 | Servis sağlayıcı, facade, test komutu ve webhook ara katmanı |
| [**Bayi API'si**](docs/API.md) | — | Her dilden kullanılabilen JSON API (12 eylem) |
| [**Webhook & Olaylar**](docs/WEBHOOK.md) | — | 8 olay türü, HMAC-SHA256 imza, otomatik yeniden deneme |
| [**Uptime izleme**](docs/UPTIME.md) | — | DiyoVM canlı durum + Uptime Kuma / UptimeRobot için hedef listesi |

## Desteklenen ürün hatları

| Hat | Kurulum | Yönetim |
|---|---|---|
| [Oyun sunucuları](https://verisunucu.net/oyun-sunucusu) (Minecraft, CS2, FiveM, Rust …) | Otomatik | Oyun paneli bağlantısı |
| [Lifetime](https://verisunucu.net/lifetime-oyunserver) (oyun, [VPS](https://verisunucu.net/lifetime-vps), [hosting](https://verisunucu.net/lifetime-hosting)) | Otomatik | Lifetime paneli bağlantısı, tek seferlik ödeme |
| [VDS / VPS](https://verisunucu.net/vds-satin-al) (DiyoVM) | Otomatik | Başlat, durdur, yeniden başlat; güç, uptime, CPU/RAM/disk |
| [Fiziksel sunucu](https://verisunucu.net/fiziksel-sunucu-kiralama) | Ekibimizce | İşletim sistemi ve ek IP seçenekleri fiyatlı; kurulum bitince `hizmet.kuruldu` olayı |
| [Web hosting](https://verisunucu.net/hosting) (cPanel, Plesk) | Otomatik | Tek kullanımlık panel girişi |

## İşlem desteği

| İşlem | WHMCS | WiseCP | PHP / Laravel | API eylemi |
|---|:---:|:---:|:---:|---|
| Bakiyeden sipariş (çift sipariş korumalı) | ✓ | ✓ | ✓ | `siparis` |
| Yapılandırma seçenekleri (işletim sistemi, ek IP …) | ✓ | — | ✓ | `secenekler`, `siparis` |
| Askıya alma / askıdan çıkarma | ✓ | ✓ | ✓ | `askiya_al`, `askidan_cikar` |
| İptal (dönem sonunda) | ✓ | ✓ | ✓ | `iptal` |
| cPanel / Plesk tek kullanımlık giriş | ✓ | — | ✓ | `cpanel_giris` |
| DiyoVM güç komutları | ✓ | — | ✓ | `vm` (`baslat`, `durdur`, `yeniden`) |
| DiyoVM canlı durum ve uptime | ✓ | — | ✓ | `vm` (`durum`) |
| Oyun / lifetime paneli bağlantısı | ✓ | — | ✓ | `hizmet` → `panel_adresi` |
| IP ve kullanıcı bilgisi eşitleme | ✓ | ✓ | ✓ | `hizmet`, `hizmetler` |
| Olay akışı | — | — | ✓ | `olaylar` |
| Webhook imza doğrulama | — | — | ✓ | — |
| Bakiye ve bağlantı testi | ✓ | ✓ | ✓ | `bakiye` |

## Nasıl başlanır

1. [Verisunucu Bayi Programı](https://verisunucu.net/bayi-programi)'na katılın ve [Bayi Paneli](https://musteri.verisunucu.net/bayi/)'nden bakiye yükleyin.
2. Bayi Paneli > **API & Erişim**'de bir anahtar (`vsb_...`) oluşturun; sunucunuzun IP'sini izin listesine ekleyin.
3. Platformunuza uygun paketi kurun: [WHMCS](https://github.com/ceajans/verisunucu-bayi-whmcs) ·
   [WiseCP](https://github.com/ceajans/verisunucu-bayi-wisecp) · [PHP](https://github.com/ceajans/verisunucu-bayi-php) ·
   [Laravel](https://github.com/ceajans/verisunucu-bayi-laravel) · başka bir dil için [API belgeleri](docs/API.md).
4. Ürün numaralarını (`pid`) Bayi Paneli > Fiyat Listesi'nden alın, kendi satış fiyatınızı belirleyin ve test siparişi verin.

```bash
curl -s https://musteri.verisunucu.net/modules/addons/vs_bayilik/api.php \
  -H "X-Bayi-Anahtar: $VS_BAYI_ANAHTAR" -d eylem=bakiye
```

## Bayi Paneli

Bayilik başvurusu, bakiye, fiyat listesi, hizmet yönetimi, API anahtarları ve webhook ayarları
[musteri.verisunucu.net/bayi](https://musteri.verisunucu.net/bayi/) adresindedir. Seviyeler: Standart, Premium, Gold, Extreme, Diamond.

| Pano | Hizmetler |
|---|---|
| ![Bayi Paneli pano](docs/gorseller/pano.webp) | ![Bayi Paneli hizmetler](docs/gorseller/hizmetler.webp) |
| **API & Erişim** | **Seviyeler** |
| ![Bayi Paneli API](docs/gorseller/api.webp) | ![Bayi Paneli seviyeler](docs/gorseller/seviye.webp) |

## Belgeler

- [API.md](docs/API.md): adres, kimlik doğrulama, limitler, 12 eylem, örnek yanıtlar, hata kodları
- [WEBHOOK.md](docs/WEBHOOK.md): olay türleri, imza doğrulama (PHP, Laravel, Node.js, Python), teslim kuralları
- [UPTIME.md](docs/UPTIME.md): canlı sunucu durumu ve dış izleme araçlarına aktarım

## Güvenlik

- API anahtarı yalnız `X-Bayi-Anahtar` başlığında gider; modüller anahtarı adrese, günlüğe ya da hata mesajına yazmaz.
- Modüllerde API adresi sabittir; anahtar başka bir adrese gönderilemez, yönlendirme izlenmez.
- Siparişler `istek_no` ile gider: zaman aşımında yeniden deneme ikinci sipariş açmaz.
- Webhook gövdesi HMAC-SHA256 ile imzalanır; zaman damgası 5 dakikadan eskiyse reddedin.
- Açık bildirimi: [SECURITY.md](SECURITY.md)


---

## Verisunucu Bayi Entegrasyon Kiti

Kit beş ayrı depodan oluşur; ihtiyacınız olanı kurun:

| Depo | Ne için | Sürüm |
|---|---|---|
| [verisunucu-bayi-entegrasyon](https://github.com/ceajans/verisunucu-bayi-entegrasyon) | Başlangıç noktası: API belgeleri, webhook, uptime izleme | — |
| [verisunucu-bayi-whmcs](https://github.com/ceajans/verisunucu-bayi-whmcs) | WHMCS sunucu modülü | 1.4.0 |
| [verisunucu-bayi-wisecp](https://github.com/ceajans/verisunucu-bayi-wisecp) | WiseCP 3.x / 5.0 sunucu modülü | 0.9.1 |
| [verisunucu-bayi-php](https://github.com/ceajans/verisunucu-bayi-php) | Bağımlılıksız PHP SDK | 0.9.2 |
| [verisunucu-bayi-laravel](https://github.com/ceajans/verisunucu-bayi-laravel) | Laravel 8–12 paketi | 0.9.2 |

## Verisunucu.net hakkında

[Verisunucu.net](https://verisunucu.net); [oyun sunucusu](https://verisunucu.net/oyun-sunucusu),
[Minecraft sunucu kiralama](https://verisunucu.net/minecraft-sunucu-kirala), [VDS sunucu](https://verisunucu.net/vds-satin-al),
[lifetime oyun sunucusu](https://verisunucu.net/lifetime-oyunserver), [lifetime VPS](https://verisunucu.net/lifetime-vps),
[lifetime hosting](https://verisunucu.net/lifetime-hosting), [fiziksel sunucu kiralama](https://verisunucu.net/fiziksel-sunucu-kiralama),
[web hosting](https://verisunucu.net/hosting) ve [reseller hosting](https://verisunucu.net/reseller-hosting-satin-al) hizmetleri sunan bir
altyapı sağlayıcısıdır. Bu kit, [Verisunucu Bayi Programı](https://verisunucu.net/bayi-programi) üyelerinin (Standart, Premium, Gold, Extreme,
Diamond) bu ürünleri kendi markalarıyla, kendi sitelerinden ve panellerinden satabilmesi için hazırlandı.

- Bayi olmak: [verisunucu.net/bayi-programi](https://verisunucu.net/bayi-programi)
- Bayi Paneli: [musteri.verisunucu.net/bayi](https://musteri.verisunucu.net/bayi/)
- Kurumsal: [verisunucu.net/hakkimizda](https://verisunucu.net/hakkimizda)

## Geliştirici

**[CEA — CEAjans](https://cea.net.tr)** · Çetin Kurt

Kurumsal web sitesi, e-ticaret altyapısı, özel yazılım, sosyal medya ve SEO hizmetleri veren dijital çözüm ajansı.
Bu kit CEAjans tarafından geliştirilir ve açık kaynak olarak bakımı yapılır.

| | |
|---|---|
| Web | [cea.net.tr](https://cea.net.tr) · [ceajans.com](https://ceajans.com) |
| GitHub | [github.com/ceajans](https://github.com/ceajans) |
| Telefon / WhatsApp | +90 541 139 32 97 |

Özel entegrasyon, kurulum desteği ya da size özel modül için [CEAjans](https://cea.net.tr) ile iletişime geçin.
Bayilik, bakiye ve hizmet sorunları için [Bayi Paneli](https://musteri.verisunucu.net/bayi/) > Destek Talepleri'ni kullanın.

## Lisans

[MIT](LICENSE) © 2026 [CEAjans](https://cea.net.tr) — Çetin Kurt. Kodu kullanabilir, değiştirebilir ve dağıtabilirsiniz; telif ve lisans
metnini korumanız yeterlidir. "Verisunucu" adı ve logosu [Verisunucu.net](https://verisunucu.net)'e aittir.
