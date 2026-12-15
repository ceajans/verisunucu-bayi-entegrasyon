# Uptime izleme

Müşterilerinize sattığınız hizmetleri iki yolla izleyebilirsiniz.

## 1. Canlı sunucu durumu (DiyoVM)
API `vm` eylemi `islem=durum` ile güç durumu, uptime, CPU, RAM, disk ve ağ ölçümünü döner. Kendi panelinizde gösterebilir
ya da eşik aşıldığında uyarı üretebilirsiniz.

```php
$d = $bayi->vmDurum(4321);
if ($d['guc'] !== 'acik') {
    // sunucu kapalı: müşteriye bildir, gerekirse $bayi->vm(4321, 'baslat')
}
if ($d['ram_yuzde'] >= 90 || $d['disk_yuzde'] >= 90) {
    // kaynak uyarısı: paket yükseltme öner
}
```

Öneriler:
- Hizmet başına en çok dakikada bir okuyun; API'nin dakikalık istek sınırı vardır.
- `hazir_degil` kurulum sürüyor demektir; `vm_hatasi` geçicidir, biraz sonra yeniden deneyin.
- WHMCS Modülü (1.3 ve üstü) aynı bilgiyi müşteri alanında ve yönetim hizmet sekmesinde kendiliğinden gösterir.

## 2. Dış izleme araçları
Bayi Paneli > **Webhook & Olaylar** > Uptime izleme > "CSV indir" aktif hizmetlerinizin izleme hedeflerini verir:

| Sütun | Açıklama |
|---|---|
| Ad | Hizmet adı (ürün + alan adı) |
| Tür | `http` (web hosting) ya da `ping` (sunucular) |
| Hedef | `https://alanadi/` ya da IP adresi |
| Hizmet No, Ürün, Ürün hattı, IP, Sonraki ödeme | Eşleştirme için |

Bu listeyi Uptime Kuma, UptimeRobot, Better Stack gibi araçlara aktarabilirsiniz:
- **Web hosting:** HTTP(S) izleme, 1–5 dakika aralık, anahtar kelime denetimi isteğe bağlı.
- **VDS ve fiziksel sunucu:** ping ya da TCP port (SSH 22, RDP 3389) izleme.
- **Oyun sunucusu:** oyunun portuna TCP/UDP izleme (Minecraft 25565, CS2 27015 …).

Hizmet kesintisi yaşarsanız `hizmet.askiya_alindi` olayı gelmediyse Bayi Paneli > Destek Talepleri'nden hizmet numarasıyla bildirin.
