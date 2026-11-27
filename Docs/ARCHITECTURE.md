# Mimari / Architecture — 4R022 StreamDeck 4.0V

## Katmanlar / Layers

```
Main/Main.py ──► UI/controller.AppController ──► UI (Panel, Settings, Tray, Dialogs)
                          │
                          └──► Core/services.AppCore  (arayüzsüz / UI-free)
                                 ├─ ConfigManager      ayarlar, şema doğrulama, 3.0V içe aktarma
                                 ├─ Theme              tek accent'ten türetilen palet
                                 ├─ TaskManager        worker iş parçacığı havuzu
                                 ├─ PerformanceManager FPS kademesi (Otomatik/Yüksek/Dengeli/Ekonomi)
                                 ├─ RGBEngine          LED renk üretimi + animasyon zamanlayıcısı
                                 ├─ IconService        uygulama/web logosu hattı
                                 └─ HotkeyService      pynput kancası + bekçi
```

`Core/` hiçbir widget'a bağımlı değildir; `UI/` yalnızca `AppCore` üzerinden servislere erişir.

## Worker sistemi (`Core/worker.py`)
`TaskManager.submit(fn, …, on_done=, on_error=)` işi `QThreadPool`'a verir. Geri çağırmalar **her zaman ana (arayüz) thread'inde** çalışır; worker içindeki istisna uygulamayı düşürmez, günlüğe yazılır. Ağ (logo indirme), kısayol başlatma, klavye kancası kurulumu ve otomatik başlatma kaydı worker'da çalışır.

## Klavye motoru (`Core/hotkeys.py`)
Sorun: 3.0V'da kanca açılışta kurulamazsa ya da sonradan sessizce düşerse tuşlar algılanmıyordu.

| Mekanizma | Açıklama |
|---|---|
| Üstel geri çekilme | Başarısız kurulum 3-6-12-30-60 sn aralıkla **süresiz** yeniden denenir. |
| Bekçi (`tick`, 2 sn) | Dinleyici thread'i ölü ya da `running=False` ise yeniden başlatır. |
| Uyku algılama | Bekçi aralığı >10 sn ise (uyku/askı) kanca tazelenir. |
| Periyodik tazeleme | Boşta 20 dakikada bir kanca yenilenir (işletim sisteminin sessizce söktüğü kancalar için). |
| Durum | `running / starting / error / stopped` + neden anahtarı; Ayarlar › Klavye'de canlı. |
| Yazı koruması | Düz (değiştiricisiz) yazı tuşları yalnızca klavye boştayken tetiklenir: önceki 0,6 sn'de yazı yoksa ve sonraki 0,22 sn'de de yazı gelmezse. |

Kısayol biçimi: `ctrl+alt+k`, `f5`, `-`. Kapatma kombinasyonu (varsayılan K+R+S) `combo_window` içinde basılmalıdır.

## RGB motoru (`Core/rgb.py`)
`color_at`-benzeri `base_color(nx, ny, key_id, key_color)` her efekt için renk üretir. Zamanlayıcı yalnızca bir **sahip** (`acquire/release`; panel görünür ya da ayar sayfası açık) varken ve efekt animasyonluysa çalışır — panel gizliyken 0 CPU. `PerformanceManager.report_frame(dt)` gerçek kare aralığını ölçer; Otomatik modda sistem zorlanırsa FPS kademesi düşer, rahatsa yükselir.

## Panel (`UI/panel.py`)
Panel, saydam ve çerçevesiz bir üst düzey pencere; içindeki `PanelSurface` kayar. Pencere her zaman tek ekranın içinde kalır (kayma mesafesi 90 px, şeffaflık animasyonuyla) — başka monitöre taşmaz. Pencere maskesi yalnızca görünen kartı kapsar; saydam alanlar tıklamayı engellemez.

## Veri / Data
`<kullanıcı yapılandırma klasörü>/4R022/StreamDeck/` — `config.json` (+ `.bak`), `icon_cache/`, `logs/streamdeck.log` (döner, 3 yedek). Yazım atomiktir (`tmp` + `os.replace`); bozuk dosyada `.bak`'tan dönülür. Şema her yüklemede ve her `set()` çağrısında doğrulanır/sınırlanır.

## Tuş modeli
Her tuş: `id, name, type (app|url), target, hotkey, icon_path, color, slot`. `slot` doğrusal indekstir (`satır*sütun+sütun`); satır sayısı en yüksek dolu slota göre otomatik büyür, böylece sütun/satır küçültmek **hiçbir tuşu silmez**.
