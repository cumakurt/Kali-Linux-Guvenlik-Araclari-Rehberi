# Kali Linux Güvenlik Araçları Rehberi

Kali Linux araçlarını görevlerine göre düzenleyen Türkçe bir güvenlik ve adli bilişim başvuru rehberi. Ağ ve olay analizi, sistem sağlamlaştırma, web güvenliği ve raporlama konularını araç kartları, kaynaklar ve çevrimdışı uygulamalarla bir araya getirir.

**Hazırlayan** Cuma KURT  
**Baskı** 2.0 · Aralık 2026  
**Başvuru ortamı** Kali Linux `kali-rolling`, `amd64` paket envanteri

<p align="center">
  <a href="./Kali-Linux-Guvenlik-Araclari-Rehberi.pdf">
    <img src="./cover.png" alt="Kali Linux Güvenlik Araçları Rehberi kapağı" width="460">
  </a>
</p>

## Depodaki dosyalar

- **[Rehberin PDF’si](./Kali-Linux-Guvenlik-Araclari-Rehberi.pdf)** · Rehberin tamamı ve metin içinde yer alan uygulama çıktıları.
- **[cover.png](./cover.png)** · Kapak sayfasının görüntüsü. README’de bu dosya kullanılır.
- **README.md** · Rehberin kapsamı, okuma rotası ve PDF doğrulama bilgileri.

## Rehberde neler var?

Rehber, temel Linux bilgisine sahip öğrencilere, eğitmenlere ve araçların işlevini karşılaştırmak isteyen güvenlik ve adli bilişim uygulayıcılarına yöneliktir. Kurulu paket sürümünü kartta belirtilen sürümle karşılaştırmak, seçenek ve çıktı farklarını yorumlamayı kolaylaştırır.

- **Okuma Rotası** · s. 3
- **Kısım I · Temel Kavramlar, Kurulum ve Metodoloji**
  - Bölüm 1 · Giriş: Etik Hacking ve Sızma Testi Metodolojisi · s. 7
  - Bölüm 2 · Kali Linux Kurulumu, Güncelleme ve Ortam Hazırlığı · s. 11
  - Bölüm 3 · Temel Ağ, İşletim Sistemi ve Kriptografi Kavramları · s. 14
- **Kısım II · Keşif ve Bilgi Toplama (Reconnaissance)**
  - Bölüm 4 · Ağ ve Host Keşfi · s. 19
  - Bölüm 5 · Port Tarama ve Servis Tespiti · s. 30
  - Bölüm 6 · DNS Keşfi ve Alan Adı İstihbaratı · s. 51
  - Bölüm 7 · SMB/NetBIOS Paylaşım ve Windows Keşfi · s. 69
  - Bölüm 8 · Açık Kaynak İstihbaratı (OSINT) ve Kimlik Araştırması · s. 79
  - Bölüm 9 · Web İçerik ve Dizin Keşfi · s. 110
  - Bölüm 10 · Zafiyet Tarama · s. 140
- **Kısım III · Ağ Dinleme, Aldatma ve Trafik Analizi**
  - Bölüm 11 · Paket Dinleme ve Trafik Analizi · s. 147
  - Bölüm 12 · Ortadaki Adam (MITM) Saldırıları · s. 166
  - Bölüm 13 · Protokol Tünelleme ve Pivotlama · s. 187
  - Bölüm 14 · Katman 2/3 Ağ Saldırıları ve Yönlendirme · s. 212
- **Kısım IV · Web Uygulama Güvenliği**
  - Bölüm 15 · Web Zafiyet Tarayıcıları · s. 220
  - Bölüm 16 · SQL Enjeksiyonu ve Veritabanı Saldırıları · s. 250
  - Bölüm 17 · Web Shell, Yükleme ve Kalıcılık · s. 255
- **Kısım V · Kablosuz Ağlar, Radyo Frekansı ve Donanım**
  - Bölüm 18 · Wi-Fi Güvenliği ve Kırma · s. 260
  - Bölüm 19 · Bluetooth ve Yakın Alan Güvenliği · s. 277
  - Bölüm 20 · Yazılım Tanımlı Radyo (SDR) ve RF · s. 288
- **Kısım VI · Parola, Hash ve Kimlik Bilgisi Saldırıları**
  - Bölüm 21 · Hash Tanımlama ve Parola Profilleme · s. 297
  - Bölüm 22 · Çevrimdışı Parola Kırma · s. 309
  - Bölüm 23 · Çevrimiçi Kaba Kuvvet Saldırıları · s. 322
- **Kısım VII · Active Directory ve Windows Ortamları**
  - Bölüm 24 · Active Directory Keşfi ve Saldırıları · s. 333
  - Bölüm 25 · Windows Kimlik Bilgisi Çıkarma ve PTH · s. 342
  - Bölüm 26 · Yanal Hareket ve Uzak Yönetim · s. 349
  - Bölüm 27 · Komuta ve Kontrol (C2) Çerçeveleri · s. 357
- **Kısım VIII · Sömürü, Yük Geliştirme ve Tersine Mühendislik**
  - Bölüm 28 · İlk Erişim ve Sömürü · s. 368
  - Bölüm 29 · Kod Çalıştırma ve PowerShell Saldırıları · s. 380
  - Bölüm 30 · Tersine Mühendislik ve Hata Ayıklama · s. 383
  - Bölüm 31 · Savunmadan Kaçınma ve Steganografi · s. 410
  - Bölüm 32 · Yetki Yükseltme · s. 422
- **Kısım IX · Adli Bilişim, Olay Müdahale ve Raporlama**
  - Bölüm 33 · Adli İmaj Alma ve Disk Kurtarma · s. 428
  - Bölüm 34 · Dosya Sistemi, Bellek ve Dijital İz Analizi · s. 451
  - Bölüm 35 · Olay Müdahale ve Bütünlük Doğrulama · s. 480
  - Bölüm 36 · Raporlama ve İş Birliği Araçları · s. 492
- **Kısım X · İletişim Protokolleri, Bulut, Yapay Zekâ ve Uygulama**
  - Bölüm 37 · VoIP ve Ses Protokolleri · s. 503
  - Bölüm 38 · SMTP, SNMP ve E-posta Güvenliği · s. 520
  - Bölüm 39 · Cisco ve Ağ Cihazları · s. 526
  - Bölüm 40 · SSL/TLS Değerlendirmesi · s. 532
  - Bölüm 41 · Sistem Koruma, Sağlamlaştırma ve Laboratuvar · s. 540
  - Bölüm 42 · Bulut, Konteyner, Kubernetes ve DevSecOps Güvenliği · s. 559
  - Bölüm 43 · Yapay Zekâ, LLM ve MCP Güvenlik Araçları · s. 568
  - Bölüm 44 · Uçtan Uca Laboratuvar Vaka Çalışması: Sızma Testi Yaşam Döngüsü · s. 573
- **Ekler ve dizin**
  - Ek A · Araç Dizin Tablosu · s. 579
  - Ek B · Kısaltmalar ve Terimler Sözlüğü · s. 601
  - Ek C · Doğrulanmış Uygulamalar · s. 606
  - Konu Dizini · s. 609

## Nereden başlamalı?

- **Okuma Rotası, s. 3** · Ağ kaydı, disk incelemesi veya raporlama hedefinize göre ilgili bölüme ve uygulamaya gidin.
- **İçindekiler, s. 4** · Rehberin konu sırasını ve bölüm bağlantılarını kullanın.
- **Ek A, s. 579** · Araç adı, paket, sayfa ve örnek sayısını Araç Dizin Tablosu’ndan bulun.
- **Ek B, s. 601** · Kısaltmaları ve teknik terimleri sözlükten kontrol edin.
- **Ek C, s. 606** · Tablolar ve çıktı alıntıları üzerinden üç uygulamayı takip edin.
- **Konu Dizini, s. 609** · Araç ve kavram adlarıyla doğrudan ilgili sayfaya geçin.

## PDF bütünlüğünü doğrulama

PDF’yi indirdikten sonra dosyanın bulunduğu dizinde SHA-256 özetini hesaplayın.

```bash
sha256sum Kali-Linux-Guvenlik-Araclari-Rehberi.pdf
```

Beklenen çıktı

```text
7ca11684f7794112decbed8ebab0a38220cc394c159fe6cb48b9fd46d334a6f1  Kali-Linux-Guvenlik-Araclari-Rehberi.pdf
```

## Yetkili kullanım

Araçları kendi sistemlerinizde veya yazılı izin aldığınız ortamlarda, belirlenen kapsam içinde kullanın. Komutları uygularken kendi yetkili, çevrimdışı çalışma kopyanızla çalışın. Kamuya açık örneklerde erişim bilgilerini, kişisel verileri ve gerçek sistem adreslerini ayıklayın.

## Geri bildirim

Bir teknik hata, bozuk bağlantı veya sürüm farkı için GitHub Issues üzerinden bildirim açabilirsiniz. Baskıyı, PDF sayfasını, araç adını ve ilgili paket sürümünü belirtin. Uygunsa beklenen ve gözlenen sonucu, hassas bilgileri ayıklayarak ekleyin.

## Lisans ve marka bilgisi

Rehberin künyesindeki lisans bildirimi `AGPL-3.0-only` olarak yer alır. [GNU AGPL v3 lisans metni](https://spdx.org/licenses/AGPL-3.0-only.html)

Kapaktaki Kali Linux ejderhası OffSec’in ticari markasıdır. Proje görsellerinin kaynakları rehberdeki ilgili altyazılarda gösterilir. [Resmî Kali Linux basın kiti](https://gitlab.com/kalilinux/documentation/press-pack), [Kali Linux marka politikası](https://www.kali.org/docs/policy/trademark/)
