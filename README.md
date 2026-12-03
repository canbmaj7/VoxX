# VoxX

**Sarix Studio** · Tek düğmeyle temiz, parlak vokal. EQ, kompresör bilmene gerek yok.


## Ne yapar?

Vokal kanalına efekt olarak takılır. Üç düğme var:

| Düğme | Ne yapar |
|---|---|
| **Temizle** | Alttaki uğultuyu, boğukluğu ve hafif arka plan gürültüsünü alır |
| **Parlat** | Sesi öne çıkarır, toparlar; "s" seslerinin batmasını kendiliğinden azaltır |
| **Oda** | Sese ortam katar: kurudan salona |

Üstte **hazır ayarlar** (Doğal, Rap, Pop, Konuşma, Türkü / Arabesk) ve **Dinle: Önce / Sonra** anahtarı var: tek tıkla ham sesinle efektli sesini karşılaştırırsın. Sağda **Çıkış** düğmesi ve seviye göstergeleri var. Ses en sonda tavanı aşmaz, patlamaz. Gecikme yok: kayıt yaparken rahatça dinleyebilirsin.

## İndir

En son sürüm: **[Releases](../../releases/latest)** sayfası.

| Sistem | Dosya |
|---|---|
| macOS (Apple Silicon + Intel) | `VoxX-macos.pkg`: çift tıkla, kur |
| Windows 10/11 (64-bit) | `VoxX-windows.exe`: çift tıkla, kur |
| Linux | `VoxX-linux.zip`: aç, `install.sh` çalıştır |

Kurulumla iki şey gelir: DAW'da kullanılan **plugin** ve DAW'sız açılan **VoxX uygulaması** (mikrofonla canlı denemek için).

**Bir kez kurman yeter.** Yeni sürüm çıkınca VoxX'in üstünde **Güncelle** düğmesi görünür; basınca yeni sürüm iner ve kurulur.

## macOS

1. `VoxX-macos.pkg` dosyasına çift tıkla.
2. "Doğrulanamayan geliştirici" uyarısı çıkarsa: **Sistem Ayarları → Gizlilik ve Güvenlik → Yine de Aç**, sonra dosyayı tekrar aç.
3. Devam → Yükle (Mac şifren istenir).
4. Plugin AU ve VST3 olarak kurulur (VST3: `/Library/Audio/Plug-Ins/VST3/Sarix Studio`). Uygulama: **Uygulamalar → Sarix Studio → VoxX**.

## Windows

1. `VoxX-windows.exe` dosyasına çift tıkla.
2. "Windows bilgisayarınızı korudu" uyarısı çıkarsa: **Ek bilgi → Yine de çalıştır**.
3. Kur. Plugin `C:\Program Files\Common Files\VST3\Sarix Studio` klasörüne gider. Uygulama: **Başlat menüsü → Sarix Studio → VoxX**.

## Linux

Zip'i aç, klasörde `./install.sh` çalıştır. VST3 `~/.vst3/Sarix Studio`, LV2 `~/.lv2` içine kurulur (sudo gerekmez).

## DAW'da açma

Bütün Sarix uygulamaları bilgisayarında ve DAW'ın plugin listesinde **Sarix Studio** adı altında toplanır.


Plugin listesini yeniden tara. FL Studio: **Options → Manage plugins → Find plugins**. Logic: açılışta kendisi tarar. Reaper: **Preferences → Plug-ins → VST → Re-scan**. VoxX, *Sarix Studio* altında **efekt** olarak görünür; vokal kanalının efekt yuvasına ekle.
