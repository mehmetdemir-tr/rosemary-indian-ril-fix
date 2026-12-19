# hwlevel-p0-fix

Redmi Note 10S (rosemary / secret, MT6785) cihazlarında `+ENVSIGERR: 1` sebebiyle mobil radyonun ~5 saniye sonra kapanmasını, `IMEI0 null` ve radyo kapanma sorununu çöleyen Magisk modülü.

## Sorun

Xiaomi'nin MP (Mass Production) modunda zorunlu tuttuğu "signed critical data" kapısı sebebiyle cihazdaki `ro.boot.hwlevel` değeri `MP` olarak kalıyorsa, modem `AT+EFUN=1` komutuna `ERROR` + `+ENVSIGERR: 1` dönüp RIL radyoyu kapatıyor. Sonuç olarak:

- Mobil radyo açılıp ~5 saniye sonra kapanıyor
- `+ENVSIGERR: 1` URC'si görünüyor
- IMEI null veya görünmüyor
- Şebeke kaydı olmuyor

P79 modem yazımı bu sorunu çözmez; asıl sebep `ro.boot.hwlevel=MP` imzalı NV veri kapısıdır.

## Çözüm

Bu Magisk modülü, `post-fs-data.sh` aşamasında (RIL başlatılmadan önce) `ro.boot.hwlevel` değerini `MP` → `P0` olarak spoof eder. Bu sayede:

- `+ENVSIGERR: 1` tüketmez
- `AT+EFUN=1` başarılı olur (`OK`)
- `mRadioPowerState = 1` (Radyo açık)
- Değişiklik **kalıcıdır** (reboot sonrası da `P0` kalır)

## Gereksinimler

- Cihazda **Magisk** kurulu olmalı
- ADB erişimi (isteğe bağlı doğrulama için)
- SIM kartı (şebeke/arama testleri için)

> **Not:** `ro.boot.hwlevel` bootloader/kernel cmdline'dan (`androidboot.hwlevel=MP`) gelmesi nedeniyle normal `setprop` ile değiştirilemez. Magisk'in `resetprop` komutu, `/data` üzerindeki prop alanını override ederek bunu geçici kalıcı olarak çözer.

## Kurulum

### 1. Modül zip'ini oluştur (eğer kaynak dosyalarınız varsa)

Klasör yapısı şöyledir:

```
hwlevel-p0-fix/
├── module.prop
├── post-fs-data.sh
└── META-INF/
    └── com/
        └── google/
            └── android/
                ├── update-binary
                └── updater-script (#MAGISK)
```

Zip oluşturmak için:

```powershell
# Windows PowerShell örneği
Set-Location 'A:\home\mehmetdemir-tr\hwlevel-p0-fix'
python -c "
import zipfile
z = zipfile.ZipFile('hwlevel-p0-fix.zip', 'w', zipfile.ZIP_DEFLATED)
for f in ['module.prop','post-fs-data.sh','META-INF/com/google/android/update-binary','META-INF/com/google/android/updater-script']:
    z.write(f)
z.close()
print('Zip olusturuldu: hwlevel-p0-fix.zip')
"
```

### 2. Modülü Magisk'a yükle

1. `hwlevel-p0-fix.zip` dosyasını telefonun hafızasının/kartının bir yerine kopyala.
2. Magisk uygulamasını aç → **Modüller** → `+` (artı) düğmesine bas.
3. Zip dosyasını seç → **Yeniden başlat**.

Veya TWRP gibi bir recovery kullanıyorsan zip'i doğrudan recovery'den flash'layabilirsin.

### 3. Doğrula

Reboot sonrası terminal/ADB'de:

```powershell
adb shell getprop ro.boot.hwlevel
```

Çıktı `P0` olmalı.

Radyo durumunu kontrol etmek için:

```powershell
adb shell dumpsys telephony.registry | grep mRadioPowerState
```

`mRadioPowerState=1` ise radyo açık demektir.

SIM kartı takılıyken şebeke kaydı, arama ve mobil veri testi yapabilirsin.

## Dosya İçerikleri

### `module.prop`
Modül tanımlama dosyası. Kimlik: `hwlevel_p0_fix`.

### `post-fs-data.sh`
Çalıştırılan asıl betik:

```sh
#!/system/bin/sh
resetprop -n ro.boot.hwlevel P0
```

`post-fs-data` aşamasında çalıştığı için RIL başlatılmadan önce `ro.boot.hwlevel` değeri `P0` olarak değiştirilir.

## Kaynaklar ve Teşekkür

- [hwlevel-fix (MahdiEslami0)](https://github.com/MahdiEslami0/hwlevel-fix) — Aynı semptomu gösteren Redmi Note 11 Pro 4G (viva, MT6781) için `resetprop ro.boot.hwlevel P0` yaması.
- [redmi-note9-nvram-restore (killindodo)](https://github.com/killindodo/redmi-note9-nvram-restore) — Redmi Note 9 (merlin) için aynı `hwlevel=P0` yaması.
- mtkclient — Partition yedekleme ve analizi için kullanıldı.

## Uyarı / Disclaimer

- Bu modül `ro.boot.hwlevel` özelliğini `P0` olarak değiştirir. Bu, cihazın engineering moduna geçtiği anlamına gelebilir; garantiyi etkileyebilir.
- Modül Magisk gerektirir; bootloader kilitli cihazlarda Magisk kurmak için kilidin açılması gerekebilir (veri silinir).
- Yedek almayı unutma. Yazardan kaynaklanabilecek herhangi bir sorumluluk kabul edilmemektedir.
- Kendi cihazın üzerinde denemen ve sorumluluğunu alמנak şartıyla kullanım önerilir.

## Lisans

MIT