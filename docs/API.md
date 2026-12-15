# Bayi API'si

| | |
|---|---|
| **Adres** | `https://musteri.verisunucu.net/modules/addons/vs_bayilik/api.php` |
| **Yöntem** | Yalnız `POST`; gövde form (`application/x-www-form-urlencoded`) ya da JSON |
| **Kimlik** | `X-Bayi-Anahtar: vsb_...` başlığı (`Authorization: Bearer vsb_...` da olur). Anahtarı adrese koymayın. |
| **Eylem** | Gövdedeki `eylem` alanı |
| **Yanıt** | UTF-8 JSON. Başarıda `"ok": true`; hatada `"ok": false`, `"hata"` (makine kodu), `"mesaj"` (Türkçe açıklama) |
| **Para** | Hesap para biriminde, KDV hariç, bayi indiriminiz uygulanmış |

```http
POST /modules/addons/vs_bayilik/api.php HTTP/1.1
Host: musteri.verisunucu.net
X-Bayi-Anahtar: vsb_...
Content-Type: application/x-www-form-urlencoded

eylem=bakiye
```

```bash
curl -s https://musteri.verisunucu.net/modules/addons/vs_bayilik/api.php \
  -H "X-Bayi-Anahtar: $VS_BAYI_ANAHTAR" -d eylem=hizmet -d hizmet_id=4321
```

## Limitler
- Dakikalık istek sınırı (aşılırsa HTTP 429, `sinir`). Değer Bayi Paneli > API Belgeleri'nde görünür.
- IP başına 10 dakikada 20 hatalı anahtar denemesi (`cok_deneme`).
- Bakiye asgari tutarın altındayken yalnız `bakiye` çalışır (HTTP 402).
- Aynı anda tek sipariş işlenir; çakışırsa `mesgul`.
- IP izin listesi: tek IP ya da CIDR, en çok 20 kayıt.

## Eylemler

### `bakiye`
Bakiye, para birimi, seviye ve indirim. Bakiye yokken de çalışır; bağlantı testi için kullanın.
```json
{"ok":true,"bakiye":1250.5,"para_birimi":"TRY","seviye":"Gold","indirim_yuzde":8,"araclar_acik":true}
```

### `urunler`
Sipariş verilebilir ürünler ve bayi fiyatları. `liste` indirimsiz fiyattır.
```json
{"ok":true,"para_birimi":"TRY","urunler":[{"pid":12,"ad":"VDS 4 GB","gid":3,"grup":"VDS","modul":"diyovm",
 "donguler":{"monthly":{"ad":"Aylık","fiyat":460,"liste":500,"kurulum":0,"kurulum_liste":0}},
 "hat":["vds"],"kurulum":"otomatik","secenek_var":true}]}
```
`hat`: `oyun`, `lifetime`, `vds`, `fiziksel`, `hosting` (birden fazla olabilir). `kurulum`: `otomatik` ya da `elle` (fiziksel sunucu).

### `secenekler`
| Parametre | | Açıklama |
|---|---|---|
| `pid` | zorunlu | Ürün numarası |

Yapılandırma seçenekleri ve dönem başına bayi fiyatları. Tek seferlik üründe `monthly` geçerlidir.
```json
{"ok":true,"pid":12,"secenekler":[
 {"id":45,"ad":"İşletim sistemi","tur":"acilir","secimler":[
   {"id":210,"ad":"Ubuntu 24.04","fiyat":{"monthly":0,"annually":0}},
   {"id":211,"ad":"Windows Server 2022","fiyat":{"monthly":180,"annually":1800}}]},
 {"id":46,"ad":"Ek IP","tur":"adet","en_az":0,"en_cok":4,"birim_fiyat":{"monthly":55,"annually":550}}]}
```
`tur`: `acilir`, `radyo`, `evet_hayir` (`fiyat`), `adet` (`en_az`, `en_cok`, `birim_fiyat`).

### `siparis`
Bakiyeden ödenen sipariş. Bakiye yetmezse sipariş oluşmaz (HTTP 402).

| Parametre | | Açıklama |
|---|---|---|
| `pid` | zorunlu | Ürün numarası |
| `dongu` | zorunlu | `monthly`, `quarterly`, `semiannually`, `annually`, `biennially`, `triennially`, `onetime` |
| `alan_adi` | isteğe bağlı | Alan adı / sunucu adı (hostingde zorunlu) |
| `hostname` | isteğe bağlı | Sunucu ana makine adı |
| `secenekler` | isteğe bağlı | JSON: `{"45":211,"46":2}`; açılır/radyo için seçim id, evet/hayır 0/1, adet için sayı |
| `istek_no` | önerilir | Kendi sipariş numaranız (en çok 64 karakter: harf, rakam, `. _ : -`). Aynı numarayla gelen ikinci istek yeni sipariş açmaz, ilkini `"tekrar":true` ile döner. |
| `musteri_ad`, `musteri_iletisim` | isteğe bağlı | Yazılırsa hizmete girişsiz bir müşteri sayfası açılır; yanıtta `musteri_sayfasi` bağlantısı döner |
| `sifre_goster` | isteğe bağlı | Müşteri sayfasında şifre görünsün mü: `1` (varsayılan) ya da `0` |

```json
{"ok":true,"siparis_id":9001,"fatura_id":15002,"hizmet_id":4321,"tutar":460,"kurulum":"otomatik",
 "kurulum_durumu":"onay_bekliyor","mesaj":"Sipariş #9001 oluşturuldu ve bakiyeden ödendi. Siparişiniz onaya gönderildi; onaylanınca hizmet otomatik kurulur ve erişim bilgileri e-posta ile gelir."}
```
`kurulum_durumu`: `onay_bekliyor`, `kuruluyor`, `kuruldu`, `gecikti` (ekibimiz ilgilenir), `elle_kurulum` (fiziksel sunucu), `reddedildi` (tutar bakiyenize iade edilir), `iptal`, `odeme`, `bekliyor`.

### `hizmetler` · `hizmet`
`hizmetler`: bekleyen, aktif ve askıdaki hizmetler (en yeni 500). `hizmet`: tek hizmet (`hizmet_id` zorunlu).
```json
{"ok":true,"hizmet":{"id":4321,"pid":12,"urun":"VDS 4 GB","alan_adi":"musteri.com","ip":"203.0.113.10","ek_ipler":[],
 "kullanici":"root","durum":"Active","aski_nedeni":"","dongu":"Monthly","sonraki_odeme":"2027-01-11","tutar":460,
 "modul":"diyovm","hat":["vds"],"panel_adresi":null,"kurulum":"otomatik","kurulum_durumu":"kuruldu"}}
```
`durum`: `Pending`, `Active`, `Suspended`, `Terminated`, `Cancelled`. `panel_adresi` oyun ve lifetime hizmetlerinde yönetim paneli adresidir.

### `askiya_al` · `askidan_cikar` · `iptal`
| Parametre | | Açıklama |
|---|---|---|
| `hizmet_id` | zorunlu | Hizmet numarası |
| `neden` | isteğe bağlı | Not (`askiya_al` 120, `iptal` 200 karakter) |

`askidan_cikar` yalnız sizin askıya aldığınız hizmeti açar; ödeme ya da kötüye kullanım askısı açılamaz. `iptal` dönem sonunda iptal talebi açar.

### `cpanel_giris`
Aktif cPanel/Plesk hizmetine tek kullanımlık giriş adresi (`hizmet_id` zorunlu). Adresi müşterinize yalnız tıklama anında verin.

### `vm`
| Parametre | | Açıklama |
|---|---|---|
| `hizmet_id` | zorunlu | DiyoVM hizmet numarası |
| `islem` | zorunlu | `durum`, `baslat`, `durdur`, `yeniden` |

`islem=durum` yanıtı:
```json
{"ok":true,"hizmet_id":4321,"guc":"acik","uptime_sn":93784,"uptime":"1 gün 2 sa","cpu_yuzde":12.3,
 "ram_mb":2048,"ram_toplam_mb":4096,"ram_yuzde":50,"disk_gb":20.6,"disk_toplam_gb":50,"disk_yuzde":41,
 "ag_kbps":300,"cekirdek":2,"ip":"203.0.113.10","guncelleme":"2026-12-12 10:41:05"}
```

### `olaylar`
| Parametre | | Açıklama |
|---|---|---|
| `sonra` | isteğe bağlı | Bu numaradan sonraki olaylar (ilk çağrıda 0) |
| `limit` | isteğe bağlı | 1–100, varsayılan 50 |

Olaylar eskiden yeniye döner ve 30 gün saklanır. Olay türleri: [WEBHOOK.md](WEBHOOK.md#olay-türleri)
```json
{"ok":true,"olaylar":[{"id":812,"olay":"hizmet.kuruldu","zaman":"2026-12-12T10:40:51+03:00","hizmet_id":4321,
 "veri":{"hizmet":{"id":4321,"urun":"VDS 4 GB","durum":"Active","ip":"203.0.113.10"}}}],"son":812}
```

## Hata kodları

Yeniden denenebilir: `kapali`, `sinir`, `cok_deneme`, `mesgul`, `vm_hatasi`.

| hata | HTTP | Anlamı |
|---|---|---|
| `yontem` | 405 | Yalnız POST kabul edilir |
| `kapali` | 503 | API geçici olarak kapalı |
| `anahtar` | 401 | Anahtar geçersiz ya da bayilik/API erişimi kapalı |
| `cok_deneme` | 429 | Bu IP'den çok hatalı anahtar denemesi; 10 dakika bekleyin |
| `ip` | 403 | İstek IP'si izin listesinde değil |
| `hesap` | 403 | Hesap aktif değil |
| `sinir` | 429 | Dakikalık istek sınırı aşıldı |
| `bakiye_yok` | 402 | Bakiye asgari tutarın altında |
| `bakiye_yetersiz` | 402 | Siparişin tutarı bakiyeden fazla |
| `eylem` | 400 | Bilinmeyen eylem |
| `urun_yok` · `dongu_yok` | 400 | Ürün bayi siparişine açık değil ya da dönem yok |
| `alan_gecersiz` · `hostname_gecersiz` | 400 | Alan adı ya da sunucu adı biçimi geçersiz |
| `secenek_gecersiz` | 400 | Yapılandırma seçeneği ürüne ait değil ya da değer geçersiz |
| `istek_no` | 400 | `istek_no` biçimi geçersiz |
| `mesgul` | 400 | Başka bir sipariş işleniyor; aynı `istek_no` ile yeniden deneyin |
| `siparis_hatasi` · `odeme_hatasi` | 400 | Sipariş oluşturulamadı; geri alındı |
| `hizmet_yok` | 400 | Hizmet bulunamadı ya da size ait değil |
| `durum` · `yetki` | 400 | Hizmet bu işlem için uygun durumda değil |
| `desteklenmiyor` | 400 | İşlem bu hizmet türünde yok |
| `hazir_degil` · `vm_hatasi` | 400 | Sunucu henüz kurulmadı ya da durum okunamadı |
| `islem_hatasi` · `sunucu` | 400 | İşlem sırasında hata oluştu |
