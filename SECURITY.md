# Güvenlik Politikası / Security Policy

## Desteklenen sürümler / Supported versions
| Sürüm / Version | Destek / Support |
|---|---|
| 4.0V | ✅ |
| ≤ 3.0V | ❌ |

## Güvenlik açığı bildirimi / Reporting a vulnerability
Lütfen açığı **herkese açık issue olarak paylaşmayın**. GitHub'daki **4R022** hesabı üzerinden özel mesaj / *Security Advisory* ile bildirin. Yanıt vermeye ve düzeltmeyi bir sonraki sürümde yayınlamaya çalışırız.
Please do **not** disclose vulnerabilities in public issues; use a private message / GitHub *Security Advisory* on the **4R022** account.

## Uygulamanın yaptıkları / What the app does
- Genel klavye dinleme (pynput) yalnızca **tanımlı kısayolları** eşleştirir; tuş vuruşları kaydedilmez, saklanmaz ve ağa gönderilmez.
- Ağ erişimi yalnızca **web sitesi logolarını** indirmek içindir (tuş başına, 30 gün önbellek).
- Yapılandırma ve günlükler yalnızca kullanıcının veri klasöründe tutulur.
- Global key listening only matches your configured hotkeys; keystrokes are never logged, stored or transmitted. Network access is used only to download website logos.
