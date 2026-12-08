# PalaeoPark – Paleontoloji Keşif Merkezi

Anadolu'nun milyonlarca yıllık jeolojik ve paleontolojik mirasını modern sergileme teknolojileri, etkileşimli eğitim modülleri ve dijital arşiv olanaklarıyla sunan; sunucu taraflı (server-side) kodlama gerektirmeden geliştirilmiş kurumsal web uygulaması ve istemci taraflı İçerik Yönetim Sistemi (CMS).

## Bağlantılar

- **Canlı Web Sitesi:** https://yagmurcengiz.github.io/palaeopark/
- **Yönetici Paneli:** https://yagmurcengiz.github.io/palaeopark/admin
- **GitHub Deposu:** https://github.com/yagmurcengiz/palaeopark
- **Proje Arşivi (Google Drive):** https://drive.google.com/drive/folders/18GW6xJD48S4VvlVsHZdngO2puBOajzr-?usp=sharing
- **Temel Alınan Şablon:** [Zoofari – Free Bootstrap 5 Template (HTML Codex)](https://htmlcodex.com/zoo-website-template/)

## Proje Hakkında

Bu proje, **Kocaeli Üniversitesi Teknoloji Fakültesi Bilişim Sistemleri Mühendisliği** bölümü ** Web Tasarımı** dersi kapsamında geliştirilmiştir.

HTML Codex tarafından üretilen **Zoofari (Bootstrap 5)** şablonu, PalaeoPark Paleontoloji Keşif Merkezi kurumsal kimliğine (**Orman Yeşili** `#1B7F4D` ve koyu antrasit tonları `#282F34`, `#1B2024`) uygun olarak sıfırdan özelleştirilmiştir. Uygulama, tek sayfa uygulaması (SPA) mimarisinde çalışmakta olup tüm dinamik içerikler tarayıcı belleği (`localStorage`) üzerinden yönetilmektedir.

## Özellikler

### Ön Yüz (Front-End) Modülleri

1. **Ana Sayfa:** Bölünmüş giriş (split hero) ekranı, 4,5 saniyede bir otomatik ilerleyen tıklanabilir Ürün Sliderı, istatistik sayaç bandı, Dinozor ve Fosil Galerisi, en yeni 5 duyuru alanı ve ziyaret saatleri bandı.
2. **Hakkımızda & Misyon-Vizyon:** Merkezin kuruluş hikayesi, fiziksel kapasitesi, bilimsel ilkeleri ve kurumsal akreditasyon bilgileri.
3. **Ürünlerimiz (Alt Menülü):** Fosil Kazı Kiti, VR Zaman Yolculuğu Bileti, Rehberli Müze Turu ve Paleontoloji Eğitim Atölyesi kategorilerinde anlık filtreleme ve ürün detay ekranı.
4. **Birimlerimiz (Alt Menülü):** Fosil Restorasyon Laboratuvarı, Dijital Arşiv ve 3D Tarama ile Çocuk Keşif Akademisi birimlerinin tanıtımı.
5. **Fosil Yolculuğu (Etkileşimli Eğitim Modülü):** 5 aşamalı fosilleşme süreci, Jeolojik Zaman Tüneli ve anında geri bildirimli 3 soruluk Genç Paleontolog Bilgi Testi.
6. **Sayılarla PalaeoPark:** Chart.js kütüphanesi ile hazırlanan 3 etkileşimli grafik (Jeolojik Dönem Dağılımı, Yıllık Ziyaretçi Artışı, Aylık Kazı ve Restorasyon Performansı) ve KPI özet kartları.
7. **Duyurular:** En yeniden en eskiye sıralanan, anlık arama yapılabilen ve Bootstrap Modal ile PDF, Word ve görsel ekleri gösteren duyuru arşivi.
8. **İletişim:** Sekapark (İzmit/Kocaeli) Google Haritalar entegrasyonu, kurumsal iletişim bilgileri ve Şikayet / Öneri Formu.
9. **Kaşif Üyeliği:** Tarayıcıda oturum bilgisini saklayan Giriş Yap / Kayıt Ol modülü.

### Arka Yüz (İstemci Taraflı Admin Paneli)

Footer alanında dışarıya açık yönetici butonu bırakılmamıştır. Yetkili girişi aşağıdaki yöntemlerle yapılabilir:

- Site adresinin sonuna `/admin` veya `#admin` ekleyerek
- Klavyeden `Ctrl + Shift + A` kısayolunu kullanarak

**Demo Giriş Bilgileri:**
- **Kullanıcı Adı:** `admin`
- **Şifre:** `palaeo2026`

**Yönetim Modülleri:**
- **Duyuru Yönetimi:** Başlık, kategori, içerik, yayın tarihi ve PDF / Word / Görsel dosya seçimi ile duyuru ekleme ve silme.
- **Ürün / Hizmet Yönetimi:** Kataloğa ürün ekleme, düzenleme ve silme (ana sayfa sliderı ilk 3 ürünü dinamik olarak çeker).
- **İstatistik Yönetimi:** Sayaçları ve Chart.js grafiklerini anında güncelleme.
- **Şikayet & Öneri Gelen Kutusu:** İletişim formundan gelen mesajları görüntüleme.

## Kullanılan Teknolojiler

- **İşaretleme ve Stil:** HTML5, CSS3, Bootstrap 5.3.3
- **Programlama ve Kütüphaneler:** Vanilla JavaScript (ES6+), jQuery 3.7.1, Owl Carousel 2, WOW.js, Chart.js 4.4.3
- **İkon ve Fontlar:** Font Awesome 6.5.2, Bootstrap Icons 1.11.3, Google Fonts (Quicksand, Open Sans)
- **Yayınlama:** GitHub Pages

## Proje Dizin Yapısı

| Dosya / Klasör | Açıklama |
| :--- | :--- |
| `index.html` | Ön yüz uygulaması ve Yönetici Paneli |
| `404.html` | Özel Türkçe 404 hata sayfası ve `/admin` yönlendiricisi |
| `README.md` | Proje tanıtım dokümanı |
| `css/` | Zoofari Bootstrap ve özel stil dosyaları |
| `js/` | Şablon yardımcı betikleri |
| `lib/` | Animate.css, WOW.js ve Owl Carousel kütüphaneleri |
| `img/` | Favicon ve yerel görsel dosyaları |

## Geliştirici

- **Ad Soyad:** Yağmur Cengiz
```[cite: 49, 50, 51]
