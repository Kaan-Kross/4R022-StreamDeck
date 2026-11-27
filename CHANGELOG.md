# 📜 Değişiklik Günlüğü / Changelog

Format: [Keep a Changelog](https://keepachangelog.com/) · Sürüm düzeni / Versioning: 4R022 `X.YV`
**Dil / Language:** [🇹🇷 Türkçe](#-türkçe) · [🇬🇧 English](#-english)

---

# 🇹🇷 Türkçe

## [4.0V] — 2026-11-25 · *Kızıl Zirve*

Baştan tasarlanmış ana sürüm: 3.0V'nın işlevi korunarak tüm uygulama yeniden yazıldı.

### ✨ Eklendi
- **Tamamen yeni arayüz (PyQt6):** kenardan kayan panel, dönen RGB çerçeve, vektör ikonlar, gömülü Inter yazı tipi, 5 renk teması (Kızıl Zirve, Buz Mavisi, Zümrüt, Kehribar, Mor Gece).
- **Sürükle-bırak tuş düzeni:** slot tabanlı ızgara, düzenleme modu, boş yuvaya ekleme, 2–6 sütun, 3 tuş boyutu.
- **RGB / LED motoru:** 7 efekt (Sabit, Nefes, Gökkuşağı, Dalga, Degrade, Tepkili, Tuş Rengi); hız, parlaklık, parıltı, 2 renk ve uygulama alanı; tuş başına özel LED rengi.
- **Yeni ayar penceresi:** 9 renk kodlu sayfa (Kısayollar, Klavye, Görünüm, RGB & LED, Saat, Ekran, Sistem, Genel, Hakkında).
- **Hakkında sayfası:** sürüm, platform, işletim sistemi, Python/Qt sürümleri, veri yolları, teşhis bilgisini kopyalama.
- **Sistem tepsisi simgesi:** tıkla = paneli aç/kapat, sağ tık menüsü. Açma tuşu atanmamışsa panel yalnızca simgeyle yönetilir.
- **Başlangıç seçenekleri:** bilgisayar açılınca otomatik başlat (Windows kayıt defteri / macOS LaunchAgent / Linux autostart), arka planda çalış, başlarken paneli göster, kısayol çalışınca paneli kapat.
- **Worker + Core mimarisi:** `TaskManager` (iş parçacığı havuzu), `AppCore` servis kabı, `PerformanceManager` (Otomatik / Yüksek / Dengeli / Ekonomi).
- **Yüksek kaliteli görseller:** yerel 256 px uygulama ikonları, web sitelerinin kendi logosu (apple-touch-icon / en büyük site ikonu), özel görsel seçimi, harf rozeti yedeği, 30 günlük disk önbelleği.
- **Kombinasyon kısayolları** (`Ctrl+Alt+K` gibi) ve canlı tuş testi.
- **Çoklu monitör:** fare imlecinin ekranında aç, görsel monitör haritası, sol/sağ kenar seçimi.
- Ayarları dışa/içe aktarma, fabrika ayarlarına dönüş, 3.0V ayarlarının otomatik içe aktarımı.
- Tek kopya koruması: ikinci başlatma mevcut paneli açar.
- Üç platform desteği (Windows · Linux · macOS); `Build/Build.bat`, `Build/Build.sh`, `Build/Build.command`; GitHub Actions CI.
- Yeni **kaynağı görülebilir lisans**: kod şeffaflık için açık, her türlü kullanım/paylaşım için kurucudan yazılı izin gerekir.

### 🛠️ Düzeltildi
- **Açılışta tuşların algılanmaması:** kanca başarısız olursa üstel geri çekilmeyle süresiz yeniden denenir; bekçi ölü dinleyiciyi ve uykudan dönüşü algılayıp onarır; durum Ayarlar'da canlı görünür.
- Yazı yazarken `-` gibi düz tuşların paneli yanlışlıkla açması (yazı koruması geliştirildi).
- Panelin kayarken başka monitöre taşması.

### 🔄 Değişti
- Yapılandırma `4R022/StreamDeck/` klasörüne taşındı (atomik yazım + `.bak` yedek, şema doğrulama).
- Klavye altyapısı `keyboard` yerine çapraz platform `pynput`; `pywin32` / `requests` artık gerekmez.
- Proje yapısı: `Main/`, `Core/`, `UI/`, `Assets/`, `Build/`, `Docs/`.
- Lisans: tescilli lisanstan **kaynağı görülebilir lisansa** geçildi (ayrıntı için `LICENSE.md`).

## [3.0V]
- Tkinter tabanlı sürüm: kayan panel, Windows klavye kancası, TR/EN dil, çoklu monitör.

## [2.0V]
- Kişisel kısayol betiğinden yeniden yazılan ilk genel sürüm.

---

# 🇬🇧 English

## [4.0V] — 2026-11-25 · *Crimson Summit*

Ground-up redesign: the whole app was rewritten while keeping the functionality of 3.0V.

### ✨ Added
- **Completely new interface (PyQt6):** edge-sliding panel, rotating RGB frame, vector icons, bundled Inter font, 5 color themes (Crimson Summit, Ice Blue, Emerald, Amber, Violet Night).
- **Drag-and-drop key layout:** slot-based grid, edit mode, add to empty slots, 2–6 columns, 3 key sizes.
- **RGB / LED engine:** 7 effects (Static, Breathing, Rainbow, Wave, Gradient, Reactive, Per-key color); speed, brightness, glow, 2 colors and target area; per-key LED color.
- **New settings window:** 9 color-coded pages (Shortcuts, Keyboard, Appearance, RGB & LED, Clock, Display, System, General, About).
- **About page:** version, platform, operating system, Python/Qt versions, data paths, copy-diagnostics button.
- **System tray icon:** click = toggle panel, right-click menu. If no toggle key is assigned the panel is controlled by the icon alone.
- **Startup options:** launch at login (Windows registry / macOS LaunchAgent / Linux autostart), run in background, show panel on start, close panel after launching.
- **Worker + Core architecture:** `TaskManager` (thread pool), `AppCore` service container, `PerformanceManager` (Auto / High / Balanced / Eco).
- **High-quality visuals:** native 256 px app icons, websites' own logos (apple-touch-icon / largest site icon), custom image choice, letter-badge fallback, 30-day disk cache.
- **Combo hotkeys** (like `Ctrl+Alt+K`) and a live key tester.
- **Multi-monitor:** open on the cursor's screen, visual monitor map, left/right edge.
- Settings export/import, factory reset, automatic import of 3.0V settings.
- Single-instance guard: a second launch opens the existing panel.
- Three-platform support (Windows · Linux · macOS); `Build/Build.bat`, `Build/Build.sh`, `Build/Build.command`; GitHub Actions CI.
- New **source-available license**: code is public for transparency; any use or sharing requires the founder's written permission.

### 🛠️ Fixed
- **Keys not detected on startup:** a failed hook is retried indefinitely with exponential backoff; a watchdog detects a dead listener and wake-from-sleep and repairs it; live status in Settings.
- Plain keys like `-` accidentally opening the panel while typing (improved typing guard).
- The panel spilling onto another monitor while sliding.

### 🔄 Changed
- Configuration moved to `4R022/StreamDeck/` (atomic writes + `.bak` backup, schema validation).
- Keyboard backend is now cross-platform `pynput` instead of `keyboard`; `pywin32` / `requests` are no longer needed.
- Project layout: `Main/`, `Core/`, `UI/`, `Assets/`, `Build/`, `Docs/`.
- License: moved from a proprietary license to a **source-available license** (see `LICENSE.md`).

## [3.0V]
- Tkinter-based release: sliding panel, Windows keyboard hook, TR/EN languages, multi-monitor.

## [2.0V]
- First public release rewritten from a personal shortcut script.
