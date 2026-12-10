# Kali Linux Güvenlik Araçları Rehberi

Kali Linux araçlarını görevlerine göre düzenleyen Türkçe bir güvenlik ve adli bilişim başvuru kitabı. Ağ ve olay analizi, sistem sağlamlaştırma, web güvenliği ve raporlama konularını araç kartları, kaynaklar ve çevrimdışı uygulamalarla bir araya getirir.

**Hazırlayan** Cuma KURT  
**Baskı** 2.0 · Aralık 2026  
**Başvuru ortamı** Kali Linux `kali-rolling`, `amd64` paket envanteri

<p align="center">
  <a href="./Kali-Linux-Guvenlik-Araclari-Rehberi.pdf">
    <img src="./cover.png" alt="Kali Linux Güvenlik Araçları Rehberi kapağı" width="460">
  </a>
</p>

## Depodaki dosyalar

- **[Kitabın PDF’si](./Kali-Linux-Guvenlik-Araclari-Rehberi.pdf)** · Rehberin tamamı ve metin içinde yer alan uygulama çıktıları.
- **[cover.png](./cover.png)** · Kapak sayfasının görüntüsü. README’de bu dosya kullanılır.
- **README.md** · Kitabın kapsamı, okuma rotası ve PDF doğrulama bilgileri.

## Kitapta neler var?

- 10 kısım ve 44 bölümden oluşan 613 sayfalık A4 PDF.
- 520 araç kartı, 1.523 seçenek satırı ve 850 açıklamalı komut örneği.
- 397 açıklamalı görsel, etkileşimli içindekiler, PDF yer imleri, araç dizini ve terimler sözlüğü.
- Ağ kaydı, disk imajı çıktısı ve bulgu raporlama üzerine üç tamamlanmış uygulama.
- Yerelde çalıştırılan 14 örnek için doğrulama tarihi, paket sürümü ve gözlenen sonuç. Belgeyle karşılaştırılan örneklerde ilgili kaynak kartta belirtilir.

Kitap, temel Linux bilgisine sahip öğrencilere, eğitmenlere ve araçların işlevini karşılaştırmak isteyen güvenlik ve adli bilişim uygulayıcılarına yöneliktir. Kurulu paket sürümünü kartta belirtilen sürümle karşılaştırmak, seçenek ve çıktı farklarını yorumlamayı kolaylaştırır.

## Nereden başlamalı?

- **Okuma Rotası, s. 3** · Ağ kaydı, disk incelemesi veya raporlama hedefinize göre ilgili bölüme ve uygulamaya gidin.
- **İçindekiler, s. 4** · Kitabın konu sırasını ve bölüm bağlantılarını kullanın.
- **Ek A, s. 579** · Araç adı, paket, sayfa ve örnek sayısını Araç Dizin Tablosu’ndan bulun.
- **Ek B, s. 601** · Kısaltmaları ve teknik terimleri sözlükten kontrol edin.
- **Ek C, s. 606** · Tablolar ve çıktı alıntıları üzerinden üç uygulamayı takip edin.
- **Konu Dizini, s. 609** · Araç ve kavram adlarıyla doğrudan ilgili sayfaya geçin.

## Konu kapsamı

1. Temel kavramlar, kurulum ve metodoloji
2. Keşif ve bilgi toplama
3. Ağ dinleme, aldatma ve trafik analizi
4. Web uygulama güvenliği
5. Kablosuz ağlar, radyo frekansı ve donanım
6. Parola, özet ve kimlik bilgisi güvenliği
7. Active Directory ve Windows ortamları
8. Zafiyet değerlendirmesi, tersine mühendislik ve hata ayıklama
9. Adli bilişim, olay müdahale ve raporlama
10. İletişim protokolleri, bulut, yapay zekâ ve laboratuvar vaka çalışması

## Uygulamalar

Ek C’deki görevler kitapta basılı örnek çıktılar üzerinden tamamlanabilir.

- **Ağ trafiği** · TCP bağlantısının kuruluşuna ait üç çerçeveyi karşılaştırın.
- **Disk imajı** · Ext2 incelemesinin dosya yolu, inode ve bütünlük özeti çıktılarını yorumlayın.
- **Raporlama** · Ağ gözlemini ve erişim tablosundaki bulguyu dayandıkları kanıtlarla raporlayın.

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

Kitabın künyesindeki lisans bildirimi `AGPL-3.0-only` olarak yer alır. [GNU AGPL v3 lisans metni](https://spdx.org/licenses/AGPL-3.0-only.html)

Kapaktaki Kali Linux ejderhası OffSec’in ticari markasıdır. Proje görsellerinin kaynakları kitaptaki ilgili altyazılarda gösterilir. [Resmî Kali Linux basın kiti](https://gitlab.com/kalilinux/documentation/press-pack), [Kali Linux marka politikası](https://www.kali.org/docs/policy/trademark/)
