# Webhook & Olaylar

Hesabınızda bir olay olduğunda (hizmet kuruldu, askıya alındı, yenilendi …) Verisunucu tanımladığınız adrese imzalı bir `POST` gönderir.
Webhook kuramıyorsanız aynı olayları API `olaylar` eylemiyle çekebilirsiniz.

## Kurulum
1. Bayi Paneli > **Webhook & Olaylar**: `https://` adresinizi girin ve almak istediğiniz olayları seçin.
2. Gösterilen imza anahtarını (`whsec_...`) saklayın; bir kez gösterilir.
3. "Test gönder" ile adresinizi deneyin.

Adres kuralları: yalnız `https`, port 443 ya da 8443, herkese açık bir IP'ye çözülmeli (iç ağ ve yerel adresler reddedilir).

## İstek
```http
POST /verisunucu/webhook HTTP/1.1
Content-Type: application/json
User-Agent: Verisunucu-Bayi-Webhook/1.0
X-Verisunucu-Olay: hizmet.kuruldu
X-Verisunucu-Teslim: 5521
X-Verisunucu-Imza: t=1765525251,v1=5f2c...e9

{"id":812,"olay":"hizmet.kuruldu","zaman":"2026-12-12T10:40:51+03:00","hizmet_id":4321,
 "veri":{"hizmet":{"id":4321,"urun":"VDS 4 GB","durum":"Active","ip":"203.0.113.10","hat":["vds"],"kurulum":"otomatik"}}}
```

## Teslim kuralları
- **6 saniye** içinde `2xx` dönün; uzun işi kuyruğa atın. Yönlendirme (`3xx`) başarısız sayılır.
- Başarısız teslim 1 dk, 5 dk, 30 dk, 2 sa ve 6 sa sonra yeniden denenir (toplam 6 deneme).
- Art arda 50 başarısız teslimde webhook kendiliğinden kapanır; panelden yeniden açın.
- Aynı olay birden çok gelebilir: `id` ile tekrarları ayıklayın.
- Teslim Verisunucu'nun zamanlanmış görevleriyle yapılır; birkaç dakika gecikebilir. Test gönderimi hemen gider.

## İmza doğrulama
`X-Verisunucu-Imza: t=<unix zaman>,v1=<onaltılık imza>`

`v1 = HMAC-SHA256(imza anahtarı, t + "." + ham gövde)`

Gövdeyi JSON olarak çözmeden önce **ham haliyle** doğrulayın, karşılaştırmayı sabit sürede yapın ve `t` 5 dakikadan eskiyse reddedin.

### PHP ([SDK](https://github.com/ceajans/verisunucu-bayi-php) ile)
```php
use Verisunucu\Bayi\Webhook;

try {
    $olay = Webhook::dogrula(file_get_contents('php://input'), $_SERVER['HTTP_X_VERISUNUCU_IMZA'] ?? '', getenv('VS_BAYI_WEBHOOK_GIZLI'));
} catch (\UnexpectedValueException $e) {
    http_response_code(400);
    exit;
}
```

### Laravel
```php
Route::post('/verisunucu/webhook', function (\Illuminate\Http\Request $request) {
    \App\Jobs\VerisunucuOlayi::dispatch($request->attributes->get('verisunucu_olay'));
    return response()->noContent();
})->middleware(\Verisunucu\Bayi\Laravel\WebhookImzasi::class);
```
Rotayı CSRF denetiminin dışında tutun (ayrıntı: [verisunucu-bayi-laravel](https://github.com/ceajans/verisunucu-bayi-laravel#webhook)).

### Node.js
```js
const crypto = require('crypto');

function dogrula(hamGovde, baslik, gizli, tolerans = 300) {
  const m = /^t=(\d+),v1=([a-f0-9]{64})$/.exec(baslik || '');
  if (!m || Math.abs(Date.now() / 1000 - Number(m[1])) > tolerans) return null;
  const beklenen = crypto.createHmac('sha256', gizli).update(m[1] + '.' + hamGovde).digest('hex');
  if (!crypto.timingSafeEqual(Buffer.from(beklenen), Buffer.from(m[2]))) return null;
  return JSON.parse(hamGovde);
}
```

### Python
```python
import hashlib, hmac, json, re, time

def dogrula(ham_govde: bytes, baslik: str, gizli: str, tolerans: int = 300):
    m = re.fullmatch(r"t=(\d+),v1=([a-f0-9]{64})", baslik or "")
    if not m or abs(time.time() - int(m.group(1))) > tolerans:
        return None
    beklenen = hmac.new(gizli.encode(), m.group(1).encode() + b"." + ham_govde, hashlib.sha256).hexdigest()
    return json.loads(ham_govde) if hmac.compare_digest(beklenen, m.group(2)) else None
```

## Olay türleri

| Olay | Ne zaman | `veri` örneği |
|---|---|---|
| `siparis.olusturuldu` | Panelden, API'den ya da modüllerden verilen sipariş bakiyeden ödendi | `{"siparis_id":9001,"fatura_id":15002,"hizmet_id":4321,"pid":12,"urun":"VDS 4 GB","dongu":"monthly","tutar":460,"kurulum":"otomatik","kaynak":"api","istek_no":"S-1001"}` |
| `hizmet.kuruldu` | Hizmet kullanıma hazır (fiziksel sunucuda ekip kurulumu bitirince) | `{"hizmet":{"id":4321,"durum":"Active","ip":"203.0.113.10","hat":["vds"]}}` |
| `hizmet.askiya_alindi` | Hizmet askıya alındı | `{"hizmet":{"id":4321,"durum":"Suspended"},"neden":"Ödeme gecikti"}` |
| `hizmet.askidan_cikarildi` | Hizmet yeniden açıldı | `{"hizmet":{"id":4321,"durum":"Active"}}` |
| `hizmet.sonlandirildi` | Hizmet kalıcı olarak kapatıldı | `{"hizmet":{"id":4321,"durum":"Terminated"}}` |
| `hizmet.yenilendi` | Yenileme faturası ödendi | `{"hizmet":{"id":4321,"sonraki_odeme":"2027-02-11"}}` |
| `hizmet.paket_degisti` | Paket yükseltildi ya da düşürüldü | `{"hizmet":{"id":4321,"urun":"VDS 8 GB"}}` |
| `bakiye.dusuk` | Bakiye asgari tutarın altına düştü (günde en çok bir kez) | `{"bakiye":120.5,"asgari":250,"para_birimi":"TRY"}` |

## Çekme yöntemi (webhook yerine)
```php
$sonuc = $bayi->olaylar($sonOlayNo);   // ['olaylar' => [...], 'son' => 812]
foreach ($sonuc['olaylar'] as $o) { /* ... */ }
$sonOlayNo = $sonuc['son'];             // bir sonraki çağrıda kullanın
```
Birkaç dakikada bir çağırmanız yeterli; olaylar 30 gün saklanır.
