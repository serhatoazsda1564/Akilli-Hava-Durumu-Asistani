# 🌤️ Akıllı Hava Durumu Asistanı

Bu proje, **n8n otomasyon platformu** ve **Telegram Bot API** kullanılarak geliştirilmiş otomatik bir hava durumu asistanıdır.

Kullanıcılar Telegram üzerinden şehir adı yazarak veya konum paylaşarak hava durumu bilgilerine ulaşabilir. Ayrıca sistem, her gün saat 09.00'da otomatik hava durumu raporu gönderir.

## 🚀 Proje Özellikleri

- 📍 Telegram üzerinden konum paylaşarak hava durumu sorgulama.
- 🏙️ Şehir adı girerek hava durumu bilgisi alma.
- 🌡️ Anlık sıcaklık ve hissedilen sıcaklık bilgisi.
- 💧 Nem oranı bilgisi.
- 💨 Rüzgar hızı bilgisi.
- 🌧️ Yağış miktarı bilgisi.
- ⏰ Her gün saat 09.00'da otomatik hava durumu bildirimi.

## 🛠️ Kullanılan Teknolojiler

- **n8n:** İş akışı ve otomasyon yönetimi.
- **Telegram Bot API:** Kullanıcı ile iletişim.
- **Open-Meteo API:** Hava durumu ve coğrafi konum verileri.
- **JSON:** İş akışlarının dışa aktarılması ve paylaşılması.

## 📂 Proje Dosyaları

| Dosya | Açıklama |
|---|---|
| `Akilli-Hava-Durumu-Asistani.json` | Şehir ve konum sorgulama iş akışı |
| `Gunluk-Hava-Durumu.json` | Günlük otomatik hava durumu iş akışı |

## ⚙️ Kurulum ve Kullanım

1. JSON dosyalarını GitHub deposundan indirin.
2. n8n hesabınıza giriş yapın.
3. İş akışlarını JSON dosyaları üzerinden içe aktarın.
4. Telegram bot bağlantınızı yapılandırın.
5. Gerekli Chat ID ve konum ayarlarını düzenleyin.
6. İş akışlarını yayınlayın.

## 📸 Ekran Görüntüleri

### Ana İş Akışı
![Ana İş Akışı](screenshots/ana-is-akisi.png)

### Günlük Hava Durumu İş Akışı
![Günlük Hava Durumu](screenshots/gunluk-hava-durumu.png)

### Günlük Hava Durumu Telegram Mesajı
![Günlük Telegram Mesajı](screenshots/gunluk-hava-durumu-telegram-mesaj.png)

### Şehir Sorgulama
![Şehir Sorgulama](screenshots/sehir-sorgulama.png)

### Konum Sorgulama
![Konum Sorgulama](screenshots/konum-sorgulama.png)

## 📌 Proje Hakkında

Bu proje, API kullanımı, otomasyon sistemleri, Telegram bot entegrasyonu ve gerçek zamanlı veri aktarımı konularında uygulamalı deneyim kazanmak amacıyla geliştirilmiştir.

**Geliştirici:** Mehmet Serhat Özer
