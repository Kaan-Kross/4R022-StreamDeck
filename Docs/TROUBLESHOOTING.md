# Sorun Giderme / Troubleshooting

| Belirti / Symptom | Çözüm / Fix |
|---|---|
| Açma tuşuna basınca panel açılmıyor | Ayarlar › **Klavye**: motor durumu ve nedeni görünür. “Yeniden başlat”a bas. Tuş testi alanında tuşların göründüğünü doğrula. Tepsi simgesi her zaman çalışır. |
| Açılışta (otomatik başlatmada) tuşlar çalışmıyor | 4.0V kancayı süresiz yeniden dener (3–60 sn). Durum “Aktif” olunca çalışır. Hâlâ hata varsa nedeni Klavye sayfasında yazar. |
| `-` yazarken panel açılıyor | Ayarlar › Klavye › **Yazı koruması** açık olmalı; ya da açma tuşunu `Ctrl+Alt+D` gibi bir kombinasyona değiştir. |
| Linux: “Wayland desteklenmiyor” | X11 oturumu seç (giriş ekranında “Xorg”). Tepsi simgesi Wayland'de de çalışır. |
| Linux: `xcb` eklentisi yüklenemedi | `sudo apt install libxcb-cursor0` |
| macOS: kısayollar çalışmıyor | Sistem Ayarları › Gizlilik ve Güvenlik › **Erişilebilirlik** ve **Girdi İzleme** → uygulamaya izin ver, uygulamayı yeniden başlat. |
| Windows: yönetici penceresinde kısayol çalışmıyor | Windows, yönetici yetkili pencerelerin tuşlarını normal uygulamalara vermez; 4R022'yi yönetici olarak çalıştır. |
| Web logosu gelmiyor | İnternet gerekir. Kısayolu düzenle › **Logoyu yenile**, ya da kendi görselini seç. |
| Panel yanlış monitörde | Ayarlar › **Ekran**: monitörü seç ya da “fare imlecinin ekranı”nı aç. |
| Animasyonlar takılıyor | Ayarlar › Sistem › Performans: **Ekonomi** ya da “Animasyonları azalt”. RGB'yi kapatmak CPU'yu sıfırlar. |
| Ayarlar bozuldu | Uygulama otomatik olarak `config.json.bak`'tan döner. Elle: Ayarlar › Genel › Fabrika ayarları. |

**Günlük dosyası:** Ayarlar › Genel › **Günlük**. Hata bildirirken Hakkında sayfasındaki **“Teşhis bilgisini kopyala”** çıktısını ekle.
