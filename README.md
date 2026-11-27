<div align="center">

<img src="Assets/Logo/logo_full.png" alt="4R022 StreamDeck" width="380">

# 4R022 StreamDeck

### `4.0V` · Kızıl Zirve

**Kontrol Et · Otomatikleştir · Performans**<br>
**Control · Automate · Perform**

<p>
<img alt="Version" src="https://img.shields.io/badge/version-4.0V-e11d48?style=for-the-badge">
<img alt="Platforms" src="https://img.shields.io/badge/platform-Windows%20%7C%20Linux%20%7C%20macOS-2f2f36?style=for-the-badge">
<img alt="Python" src="https://img.shields.io/badge/Python-3.9%2B-3776ab?style=for-the-badge&logo=python&logoColor=white">
<img alt="PyQt6" src="https://img.shields.io/badge/UI-PyQt6-41cd52?style=for-the-badge&logo=qt&logoColor=white">
</p>
<p>
<img alt="License" src="https://img.shields.io/badge/license-source--available-ff8a3d?style=flat-square">
<img alt="Permission required" src="https://img.shields.io/badge/reuse-permission%20required-e11d48?style=flat-square">
<img alt="Languages" src="https://img.shields.io/badge/lang-T%C3%BCrk%C3%A7e%20%7C%20English-8b5cf6?style=flat-square">
<img alt="RGB" src="https://img.shields.io/badge/RGB-LED%20engine-ff5fd2?style=flat-square">
<img alt="Made by" src="https://img.shields.io/badge/made%20by-4R022-111111?style=flat-square">
</p>

[🇹🇷 Türkçe](#-türkçe) &nbsp;·&nbsp; [🇬🇧 English](#-english) &nbsp;·&nbsp; [📜 Changelog](CHANGELOG.md) &nbsp;·&nbsp; [⚖️ License](LICENSE.md) &nbsp;·&nbsp; [🛡️ Security](SECURITY.md)

<br>

<img src="Assets/Screenshots/panel.png" alt="Panel" width="270">&nbsp;&nbsp;<img src="Assets/Screenshots/panel-edit.png" alt="Edit mode" width="270">

</div>

> 🔍 **Kaynak kod şeffaflık için herkese açıktır, ancak açık kaynak değildir.** İzinsiz kopyalanamaz, paylaşılamaz, değiştirilemez ve dağıtılamaz — her şey için kurucudan yazılı izin gerekir. Ayrıntı: [`LICENSE.md`](LICENSE.md)
> 🔍 **The source is public for transparency but is not open source.** It may not be copied, shared, modified or distributed — everything requires the founder's written permission. See [`LICENSE.md`](LICENSE.md)

**İçindekiler / Contents:** [Özellikler](#-özellikler) · [Kurulum & Derleme](#-kurulum-ve-derleme) · [Kullanım](#️-kullanım) · [SSS](#-sss) · [Lisans](#-lisans) &nbsp;|&nbsp; [Features](#-features) · [Build](#-install--build) · [Usage](#️-usage) · [FAQ](#-faq) · [License](#-license)

---

# 🇹🇷 Türkçe

## Proje Hakkında

**4R022 StreamDeck**, bilgisayarın için yazılım tabanlı, RGB efektli bir kısayol panelidir. Bir tuşla (ya da sistem tepsisindeki simgeyle) ekranın kenarından kayarak açılan panelde sık kullandığın uygulamalara, klasörlere ve web sitelerine tek tıkla ulaşırsın.

**4.0V**, 3.0V'nin işlevini koruyarak **baştan tasarlanmış** ana sürümdür: tamamen yeni arayüz, sürükle-bırak tuş düzeni, RGB/LED motoru, çok katmanlı performans sistemi, onarım yapabilen klavye motoru, sistem tepsisi ve üç platformda tam otomatik derleme.


## ✨ Özellikler

| | |
|---|---|
| 🎛️ **Premium panel** | Kenardan kayan, yuvarlak köşeli, dönen RGB çerçeveli panel. Sol/sağ kenar, 2–6 sütun, 3 tuş boyutu, saydamlık, kenar boşluğu. |
| 🖱️ **Sürükle-bırak düzen** | Düzenleme modunda tuşları sürükleyip bırakarak yerlerini değiştir; boş yuvaya tıklayıp ekle; sağ tık ile düzenle. |
| 🌈 **RGB / LED motoru** | Her tuşta LED şeridi + parıltı, panelde dönen çerçeve. 7 efekt: Sabit, Nefes, Gökkuşağı, Dalga, Degrade, Tepkili (basınca parlar), Tuş Rengi. Hız, parlaklık, parıltı, 2 renk ve uygulama alanı ayarlanır. |
| 🖼️ **Yüksek kaliteli görseller** | Uygulamalar için işletim sisteminin 256 px ikonu; web siteleri için sayfanın **kendi logosu** (apple-touch-icon / en büyük site ikonu). Özel görsel seçebilirsin. |
| ⌨️ **Sağlam klavye motoru** | Açılışta tuşları algılamama sorunu giderildi: sürekli yeniden deneme, bekçi (watchdog), uyku sonrası kanca tazeleme, canlı durum göstergesi ve tuş testi. |
| 🧰 **Worker + Core mimarisi** | Ağ, ikon ve başlatma işleri ayrı iş parçacıklarında; arayüz asla donmaz. Otomatik performans modu FPS'i sisteme göre ayarlar. |
| 🔔 **Sistem tepsisi** | Tepsi simgesi: tıkla = paneli aç/kapat, sağ tık = menü. **Açma tuşu atanmamışsa** panel yalnızca simgeyle de yönetilir. |
| 🚀 **Başlangıç & arka plan** | Bilgisayar açılınca otomatik başlat (gizli), arka planda çalış, başlarken paneli göster, kısayol çalışınca paneli kapat. |
| 🖥️ **Çoklu monitör** | Sabit ekran ya da fare imlecinin bulunduğu ekran; görsel monitör haritası. |
| 🌍 **Türkçe / English** | Yeniden başlatmadan anında dil değişimi. |
| 🎨 **5 renk teması** | Kızıl Zirve, Buz Mavisi, Zümrüt, Kehribar, Mor Gece. |
| ℹ️ **Hakkında sayfası** | Sürüm, platform, işletim sistemi, Python/Qt sürümleri, veri yolları; tek tıkla teşhis kopyalama. |

## 📸 Ekran Görüntüleri

<details open>
<summary><b>Ayarlar sayfaları</b></summary>

| Kısayollar | Klavye |
|---|---|
| ![](Assets/Screenshots/settings-shortcuts.png) | ![](Assets/Screenshots/settings-keyboard.png) |
| **Görünüm** | **RGB & LED** |
| ![](Assets/Screenshots/settings-appearance.png) | ![](Assets/Screenshots/settings-rgb.png) |
| **Ekran** | **Sistem** |
| ![](Assets/Screenshots/settings-display.png) | ![](Assets/Screenshots/settings-system.png) |
| **Hakkında** | |
| ![](Assets/Screenshots/settings-about.png) | |

</details>

## 🚀 Kurulum ve Derleme

Tüm derleme **tamamen otomatiktir**: Python'u bulur, `Build/.venv` içinde izole sanal ortam kurar, bağımlılıkları yükler ve çalıştırılabilir dosyayı üretir.

| Platform | Komut |
|---|---|
| **Windows** | `Build\Build.bat` dosyasına çift tıkla |
| **Linux** | `bash Build/Build.sh` |
| **macOS** | `Build/Build.command` dosyasına çift tıkla (ya da `bash Build/Build.sh`) |

Derleme bitince proje kökünde **`StreamDeck 4.0V/`** klasörü oluşur ve çalıştırılabilir dosya içinde yer alır:

```
StreamDeck 4.0V/
├── 4R022 StreamDeck.exe      (Windows)
├── 4R022 StreamDeck          (Linux)  + .desktop + icon.png
├── 4R022 StreamDeck.app      (macOS)
└── README.md · LICENSE.md · CHANGELOG.md · CREDITS.md
```

**Kaynaktan çalıştırmak için:**

```bash
python -m venv .venv && . .venv/bin/activate      # Windows: .venv\Scripts\activate
pip install -r requirements.txt
python Main/Main.py
```

Komut satırı seçenekleri: `--background` (gizli başlat), `--settings` (ayarları aç), `--debug` (ayrıntılı günlük).

### Platform notları

- **Windows 10/11:** Ek kurulum gerekmez.
- **Linux:** X11 oturumu gerekir (Wayland'de genel klavye dinleme yoktur — tepsi simgesi yine çalışır). Qt için `libxcb-cursor0` gerekebilir: `sudo apt install libxcb-cursor0`.
- **macOS:** İlk açılışta **Sistem Ayarları › Gizlilik ve Güvenlik › Erişilebilirlik** ve **Girdi İzleme** izinlerini ver (genel kısayollar için gerekli).

## 🕹️ Kullanım

1. Uygulamayı başlat; panel açılır. **Açma tuşu** varsayılan olarak `-` tuşudur (Ayarlar › Klavye'den değiştirilebilir, tek tuş ya da `Ctrl+Alt+D` gibi kombinasyon olur).
2. Sistem tepsisindeki (sağ alt) 4R022 simgesine tıklayarak da paneli açıp kapatabilirsin.
3. Panelde kalem simgesi = **düzenleme modu**. Tuşu sürükle-bırak = yer değiştir, boş kutu = ekle, tuşa tıkla = düzenle.
4. Uygulamayı tamamen kapatmak için tepsi menüsünden **Çıkış** ya da **K + R + S** tuşlarına birlikte bas.

## 🧱 Proje Yapısı

```
4R022-StreamDeck-4.0V/
├── Main/Main.py          Giriş noktası
├── Core/                 Arayüzsüz çekirdek: config, hotkeys, worker, rgb, performance, icons, autostart…
├── UI/                   PyQt6 arayüzü: panel, deck, ayar pencereleri, diyaloglar, tray
│   └── Pages/            Ayarlar sayfaları
├── Assets/               Logo, ikonlar (ico/icns/png), Inter yazı tipi, ekran görüntüleri
├── Build/                Build.bat · Build.sh · Build.command  (Python dosyası yok)
├── Docs/                 Mimari, derleme ve sorun giderme belgeleri
├── .github/              CI iş akışı, issue şablonları
└── README · CHANGELOG · LICENSE · CREDITS · SECURITY
```

Ayrıntılar: [`Docs/ARCHITECTURE.md`](Docs/ARCHITECTURE.md) · [`Docs/BUILD.md`](Docs/BUILD.md) · [`Docs/TROUBLESHOOTING.md`](Docs/TROUBLESHOOTING.md)

## ❓ SSS

**3.0V ayarlarım kaybolur mu?** Hayır. İlk açılışta `3.0V` yapılandırması otomatik içe aktarılır (kısayollar, açma tuşu, saat, monitör).

**Panel açılmıyor / tuşa basınca tepki yok.** Ayarlar › Klavye sayfasında motorun durumunu ve nedenini görürsün; “Yeniden başlat” düğmesi var. Tepsi simgesi her koşulda çalışır.

**Web sitesi logosu gelmedi.** İnternet yoksa harf rozeti görünür; bağlantı gelince otomatik indirilir. Kısayolu düzenleyip “Logoyu yenile”ye basabilir ya da kendi görselini seçebilirsin.

**Ayarlarım nerede?** Ayarlar › Genel › “Veri klasörü”. Yedeklemek için “Dışa aktar”ı kullan.

## 📄 Lisans

**Kaynağı görülebilir (source-available), açık kaynak değil.** Kod güven ve şeffaflık için herkese açıktır; okuyabilir ve inceleyebilirsin. Bunun dışında **kopyalama, paylaşma, çatallama ve yeniden yayınlama, değiştirme, dağıtma, ticari kullanım, yapay zekâ eğitimi — her şey için kurucudan (Kaan Kross / 4R022) yazılı izin gerekir.**

| ✅ Serbest | ⛔ İzin gerekir |
|---|---|
| Kaynak kodu okumak ve incelemek | Kopyalamak, fork'layıp yeniden yayınlamak |
| Resmî sürümü kişisel olarak, değiştirmeden çalıştırmak | Paylaşmak, dağıtmak, yeniden barındırmak |
| | Değiştirmek, türev/mod üretmek |
| | Ticari kullanım, marka/logo kullanımı |
| | Yapay zekâ eğitimi / veri kazıma |

İzin için GitHub'da **4R022** hesabıyla iletişime geç. Tam metin: [`LICENSE.md`](LICENSE.md) · Üçüncü taraf bileşenler: [`CREDITS.md`](CREDITS.md) · © 2026 Kaan Kross / 4R022

---

# 🇬🇧 English

## About

**4R022 StreamDeck** is a software shortcut panel with RGB effects for your PC. Press a key (or click the tray icon) and a panel slides in from the screen edge, giving one-click access to your apps, folders and websites.

**4.0V** is a **ground-up redesign** of 3.0V that keeps its functionality: a completely new interface, drag-and-drop key layout, an RGB/LED engine, a layered performance system, a self-repairing keyboard engine, a system tray icon and fully automatic builds on three platforms.

## ✨ Features

- **Premium panel** — edge-sliding, rounded, with a rotating RGB frame. Left/right edge, 2–6 columns, 3 key sizes, opacity, margin.
- **Drag-and-drop layout** — in edit mode drag keys to swap places, click an empty slot to add, right-click to edit.
- **RGB / LED engine** — per-key LED strip + glow and a panel frame. 7 effects: Static, Breathing, Rainbow, Wave, Gradient, Reactive, Per-key color. Speed, brightness, glow, two colors and target area are adjustable.
- **High-quality visuals** — native 256 px OS icons for apps; the website's **own logo** (apple-touch-icon / largest site icon) for URLs. Custom images supported.
- **Robust keyboard engine** — fixes the "keys not detected on startup" issue: endless retry with backoff, watchdog, post-sleep hook refresh, live status and a key tester.
- **Worker + Core architecture** — network, icon and launch jobs run on worker threads; the UI never freezes. Auto performance mode tunes FPS to the system.
- **System tray** — click = toggle panel, right-click = menu. **If no toggle key is assigned**, the tray icon alone controls the panel.
- **Startup & background** — launch at login (hidden), run in background, show panel on start, close after launch.
- **Multi-monitor** — fixed screen or the screen under the cursor, with a visual monitor map.
- **Turkish / English**, instant switching · **5 color themes** · **About page** with version, platform, OS, Python/Qt versions and a copy-diagnostics button.

## 📸 Screenshots

See the [gallery above](#-ekran-görüntüleri) — Shortcuts, Keyboard, Appearance, RGB & LED, Display, System and About pages.

## 🚀 Install & Build

The build is **fully automatic**: it finds Python, creates an isolated venv in `Build/.venv`, installs dependencies and produces the executable.

| Platform | Command |
|---|---|
| **Windows** | double-click `Build\Build.bat` |
| **Linux** | `bash Build/Build.sh` |
| **macOS** | double-click `Build/Build.command` (or `bash Build/Build.sh`) |

When finished, a **`StreamDeck 4.0V/`** folder is created in the project root containing the executable (`.exe` / binary / `.app`) plus the docs.

**Run from source:**

```bash
python -m venv .venv && . .venv/bin/activate      # Windows: .venv\Scripts\activate
pip install -r requirements.txt
python Main/Main.py
```

CLI flags: `--background` (start hidden), `--settings` (open settings), `--debug` (verbose log).

**Platform notes:** Windows needs nothing extra · Linux needs an X11 session (no global key listening on Wayland; the tray icon still works) and possibly `libxcb-cursor0` · macOS needs **Accessibility** and **Input Monitoring** permissions for global hotkeys.

## 🧱 Project Structure

```
4R022-StreamDeck-4.0V/
├── Main/Main.py     Entry point
├── Core/            UI-free core: config, hotkeys, worker, rgb, performance, icons, autostart…
├── UI/              PyQt6 interface (panel, deck, settings pages, dialogs, tray)
├── Assets/          Logo, icons (ico/icns/png), Inter font, screenshots
├── Build/           Build.bat · Build.sh · Build.command  (no Python files)
├── Docs/            Architecture, build and troubleshooting guides
└── README · CHANGELOG · LICENSE · CREDITS · SECURITY
```

Details: [`Docs/ARCHITECTURE.md`](Docs/ARCHITECTURE.md) · [`Docs/BUILD.md`](Docs/BUILD.md) · [`Docs/TROUBLESHOOTING.md`](Docs/TROUBLESHOOTING.md)

## 🕹️ Usage

1. Launch the app; the panel opens. The default **toggle key** is `-` (change it in Settings › Keyboard; single key or combo such as `Ctrl+Alt+D`).
2. You can also click the 4R022 tray icon (bottom-right) to open/close the panel.
3. Pencil icon = **edit mode**. Drag a key to swap, click an empty slot to add, click a key to edit.
4. To quit completely use tray menu **Quit** or press **K + R + S** together.

## ❓ FAQ

**Do I lose my 3.0V settings?** No — the 3.0V configuration is imported automatically on first launch.

**Hotkeys do nothing.** Settings › Keyboard shows the engine state and the reason, with a Restart button. The tray icon always works.

**No website logo.** Offline you get a letter badge; the logo downloads automatically once online. Use "Refresh logo" in the shortcut editor, or choose your own image.

## 📄 License

**Source-available, not open source.** The code is public for trust and transparency; you may read and inspect it. Beyond that, **copying, sharing, forking-and-republishing, modifying, distributing, commercial use, AI training — everything requires written permission from the founder (Kaan Kross / 4R022).**

| ✅ Allowed | ⛔ Permission required |
|---|---|
| Reading and inspecting the source | Copying, forking and republishing |
| Running the official release personally, unmodified | Sharing, distributing, re-hosting |
| | Modifying, creating derivatives/mods |
| | Commercial use, using the brand/logo |
| | AI training / scraping |

To request permission, contact the **4R022** account on GitHub. Full text: [`LICENSE.md`](LICENSE.md) · Third-party components: [`CREDITS.md`](CREDITS.md) · © 2026 Kaan Kross / 4R022
