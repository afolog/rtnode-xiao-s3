# RTNode for Seeed XIAO ESP32-S3 + Wio-SX1262 — tested fixes

🇬🇧 English · 🇹🇷 [Türkçe aşağıda](#türkçe)

This fork of [GrayHatGuy/RTNode-2400](https://github.com/GrayHatGuy/RTNode-2400) makes the **Seeed XIAO ESP32-S3 + Wio-SX1262 kit** work as a standalone, PC-less **Reticulum transport relay**. Every change below was tested on real hardware (Dec 2026) against RNS 1.6.x, NomadNet and Columba.

Build environment: `seeed_xiao_esp32s3_sx1262_boundary`

## What's fixed

| # | File | Problem | Fix |
|---|------|---------|-----|
| 1 | `sx126x.cpp` | Radio did not work: Wio-SX1262 TCXO was driven at 3.3 V | TCXO **1.8 V** |
| 2 | `Boards.h` | No RX: Wio-SX1262 RF switch not configured | `HAS_RF_SWITCH_RX_TX`, `pin_rxen = 38` |
| 3 | `platformio.ini` | Board has 8 MB flash, env assumed 16 MB | 8 MB, `default_8MB.csv` |
| 4 | `RNode_Firmware.ino` | The 2nd half of **split packets** (>255 B) from standard RNodes was mistaken for a raw packet and corrupted, so large NomadNet pages and resources never arrived | Skip the raw-shift path for the matching split continuation |
| 5 | `RNode_Firmware.ino` | Firmware waited for a USB serial host, so it **never booted on a power bank** | XIAO added to the no-wait list |
| 6 | `lib/microReticulum/src/Transport.cpp` | In FIREWALL (boundary) mode only local TCP clients were trusted: unsolicited announces from LoRa were dropped and packets to unknown destinations not forwarded, so **LoRa→LoRa relaying did not work** | All interfaces trusted. LoRa announces are stored and rebroadcast, with or without Wi-Fi |
| 7 | `Advertise.h` | Interface Discovery stamp cost 14, but RNS 1.6 receivers require **16** | Cost 16 |
| 8 | `Advertise.h` | Stamp generation (20-round, 5 KB workblock) blocked the main loop for **minutes**. Relaying stopped meanwhile | SHA256 midstate of the workblock computed once; each attempt hashes only the 32-byte candidate. Same result, ~80× faster (seconds). Compatible with RNS 1.6.0+ |
| 9 | `Advertise.h` | Discovery sent 0,0 when no location was set (showed as "thousands of km away") | Sends nil like Python RNS. Interval 6 h → 30 min |
| 10 | `Advertise.h` | Height always 0 m | `AFO_YUKSEKLIK` define (metres), sent only when a location is set |

## Added features

- **Own Wi-Fi network (AP mode):** in the setup portal, set the Wi-Fi SSID to `AP:YourName`. The XIAO then opens a network called `YourName` (password = Wi-Fi password, min. 8 chars) at `10.0.0.1`, and clients connect over TCP `10.0.0.1:4242`. Up to 8 clients. Without the `AP:` prefix it joins an existing network as before. Devices on the AP can talk to each other through the XIAO without touching LoRa: a field chat point.
- **Wi-Fi sleep:** if no client is connected for **10 minutes** (AP: associated stations; client mode: TCP connection), Wi-Fi shuts down without a reboot and **LoRa relaying continues**. A **short press** of the USER button (on the Wio board) reboots with Wi-Fi on.

## Usage notes

- Setup portal: first boot, or hold USER **>5 s** → AP `RTNode-Setup`, `http://10.0.0.1`.
- After a reboot the path table is empty: on the phone, restart Reticulum or announce once.
- In this mode **Bluetooth is off** (FIREWALL mode).
- Build & flash: `python -m platformio run -e seeed_xiao_esp32s3_sx1262_boundary -t upload --upload-port COMx`

## ⚠️ RNS 1.6.2 and announce stamps

RNS 1.6.2 (Dec 2, 2026) turns `STAMPS_ENFORCED` on by default: announces and link requests without an **announce stamp** (cost 23.5) are rejected. microReticulum does not add announce stamps yet, so **a 1.6.2 node will ignore this relay's own announces** (relayed announces from other nodes are unaffected).

On closed/local networks you can turn enforcement off on the RNS host (no config option exists; edit `RNS/Transport.py`, re-apply after every upgrade):

```
F=$(python3 -c "import RNS,os;print(os.path.dirname(RNS.__file__))")/Transport.py; sudo sed -i -E 's/^(\s*)(LR_)?STAMPS_ENFORCED(\s*)= True/\1\2STAMPS_ENFORCED\3= False/' $F
```

The stamp material (destination hash + public key + name hash) never changes, so it can be precomputed once on a PC, e.g. with varna9000's [gen_announce_stamp.py](https://github.com/varna9000/micropython-reticulum/blob/master/tools/gen_announce_stamp.py). Adding it to RTNode is planned.

## License

GPL-3.0, same as upstream. See `LICENSE`.

---

## Türkçe

Bu çatal (fork), [GrayHatGuy/RTNode-2400](https://github.com/GrayHatGuy/RTNode-2400) yazılımını **Seeed XIAO ESP32-S3 + Wio-SX1262** kitinde bilgisayarsız, bağımsız çalışan bir **Reticulum transport rölesi** haline getiriyor. Aşağıdaki her değişiklik gerçek donanımda (Aralık 2026) RNS 1.6.x, NomadNet ve Columba ile test edildi.

Derleme ortamı: `seeed_xiao_esp32s3_sx1262_boundary`

### Düzeltilenler

1. **TCXO 1.8 V:** Wio-SX1262 3.3 V ile sürülüyordu, radyo çalışmıyordu.
2. **RF anahtarı GPIO38:** ayarlı olmadığı için alım yoktu.
3. **8 MB flash:** ortam 16 MB varsayıyordu.
4. **Bölünmüş paketler:** standart RNode'ların 255 baytı aşan paketlerinin ikinci parçası bozuluyordu, büyük NomadNet sayfaları açılmıyordu.
5. **Power bank'ta açılma:** yazılım USB seri bağlantı bekliyordu.
6. **LoRa→LoRa röle:** FIREWALL modunda LoRa'dan gelen duyurular engelleniyordu. Artık saklanıp tekrar yayınlanıyor, Wi-Fi kapalıyken de.
7. **Keşif damgası 16:** RNS 1.6 alıcıları 16 istiyor, yazılımda 14 vardı.
8. **Hızlı damga:** hesap ana döngüyü dakikalarca kilitliyordu, bu sırada röle duruyordu. SHA256 ara durumu yöntemiyle birkaç saniyeye indi. RNS 1.6.0 ve sonrasıyla uyumlu.
9. **Konum yoksa nil:** 0,0 yerine boş gönderiliyor. Duyuru aralığı 6 saatten 30 dakikaya indi.
10. **Yükseklik:** `AFO_YUKSEKLIK` (metre). Sadece konum girildiyse gönderiliyor.

### Eklenen özellikler

- **Kendi Wi-Fi ağı (AP):** portalda Wi-Fi adını `AP:AdınızAğ` yazın. XIAO `AdınızAğ` adında bir ağ açar (şifre = Wi-Fi şifresi, en az 8 karakter), adresi `10.0.0.1`, TCP bağlantısı `10.0.0.1:4242`. En fazla 8 cihaz bağlanabilir. Önek yoksa eskisi gibi mevcut bir ağa bağlanır. Ağa bağlanan cihazlar birbirleriyle LoRa'ya çıkmadan XIAO üzerinden konuşabilir: sahada yerel sohbet noktası.
- **Wi-Fi uykusu:** 10 dakika kimse bağlı değilse Wi-Fi yeniden başlatmadan kapanır, **LoRa röle devam eder**. USER düğmesine **kısa** basınca Wi-Fi açık şekilde yeniden başlar.

### Notlar

- Ayar portalı: ilk açılışta ya da USER düğmesine 5 saniyeden uzun basınca açılır. Ağ adı `RTNode-Setup`, adres `http://10.0.0.1`.
- Yeniden başlatınca yol tablosu boşalır. Telefonda Reticulum'u yeniden başlatın ya da bir kez duyuru yapın.
- Bu modda Bluetooth kapalı.
- **RNS 1.6.2 uyarısı:** yukarıdaki İngilizce bölüme bakın. Kısaca: 1.6.2 damgasız duyuruları reddediyor, bu yüzden kapalı ağlarda zorunluluğu kapatmak gerekiyor.

Lisans: GPL-3.0.
