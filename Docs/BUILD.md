# Derleme Kılavuzu / Build Guide

## Tek komut / One command
| Platform | Komut |
|---|---|
| Windows | `Build\Build.bat` (çift tıkla) |
| Linux | `bash Build/Build.sh` |
| macOS | `Build/Build.command` (çift tıkla) ya da `bash Build/Build.sh` |

Betikler: Python 3.9+ bulur (Windows'ta yoksa `winget` ile kurar) → `Build/.venv` oluşturur → `requirements.txt` + PyInstaller kurar → derler → belgeleri kopyalar → geçici dosyaları siler.

**Çıktı:** proje kökünde `StreamDeck 4.0V/`
- Windows: `4R022 StreamDeck.exe` (tek dosya)
- Linux: `4R022 StreamDeck` (+ `.desktop`, `icon.png`)
- macOS: `4R022 StreamDeck.app`

`Build.bat clean` / `./Build.sh clean`: venv, geçici dosyalar ve çıktı klasörünü siler. Windows'ta otomasyon için `set NOPAUSE=1`.

## Notlar
- `Build/` klasöründe **Python dosyası yoktur**; tüm mantık betiklerin içindedir.
- PyInstaller çalışma klasörü `Build/_pyi_workcache`'tir (`Build/` ile büyük/küçük harf çakışmasını önlemek için bilinçli olarak farklı adlandırıldı).
- Windows'ta simge önbelleği eski logoyu gösterebilir; exe'yi başka klasöre kopyalayın ya da Explorer'ı yeniden başlatın.
- macOS: imzasız `.app` ilk açılışta *Sağ tık › Aç* gerektirebilir.
- Linux: Qt için `libxcb-cursor0` (`sudo apt install libxcb-cursor0`) gerekebilir.

## CI
`.github/workflows/build.yml` üç platformda otomatik derler ve `StreamDeck 4.0V` klasörünü artifact olarak yükler.
