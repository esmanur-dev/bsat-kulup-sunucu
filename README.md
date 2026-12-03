
# Bilişim Sistemleri Altyapı ve Teknolojileri
## Kulüp Sunucusu Dönem Ödevi

**Ad Soyad:** Esmanur Seven  
**Sunucu Portu:** 8025  
**GitHub:** esmanur-dev

### Proje Hakkında
Bu projede Ubuntu Linux ortamında Bilişim Kulübü için bir web sunucusu kurdum. Nginx kullanarak kulüp duyurularını yayınlayan ve otomatik güncellenen bir web sayfası oluşturdum.

### Adım 0 – Depoyu Alma
GitHub üzerinde bsat-kulup-sunucu adında herkese açık bir depo oluşturdum. SSH anahtarı ile Ubuntu ortamını GitHub'a bağladım ve depoyu bilgisayarıma indirdim.

### Adım 1 – Makineyi Tanıma
Bilgisayarın bellek, disk, işlemci çekirdeği ve ağ bilgilerini öğrendim. Sonuçları kanitlar/1-makine.txt dosyasına kaydettim.

### Adım 2 – Kulüp Klasörü
Linux üzerinde kulup adında bir kullanıcı grubu oluşturdum. Kendi kullanıcı hesabımı bu gruba ekledim. /srv/kulup klasörünü oluşturarak sahiplik ve erişim izinlerini ayarladım.

### Adım 3 – Web Sunucusu
Nginx web sunucusunu kurdum. Sunucunun 8025 portunda çalışmasını ve web sayfalarını /srv/kulup klasöründen yayınlamasını sağladım. Ayarları test ettim.

### Adım 4 – Duyuru Betiği
duyurular.txt dosyasına kulüp etkinliklerini ekledim. Duyuruları HTML sayfasına dönüştüren duyuru.sh betiğini hazırladım. Cron kullanarak betiğin her 5 dakikada bir otomatik çalışmasını sağladım.

### Adım 5 – Ağdan Kontrol
8025 portunun dinlendiğini kontrol ettim. curl komutuyla sunucuya istek göndererek 200 OK yanıtını aldım. Web sayfasını Windows tarayıcısında açtım.

### Adım 6 – Günlükler
Nginx servis günlüklerini ve erişim günlüklerini inceledim. Son kayıtları kanitlar/6-gunluk.txt dosyasına kaydettim.

### Adım 7 – Yedekleme
/srv/kulup klasörünü tarih bilgisi içeren tar.gz biçiminde sıkıştırılmış bir arşive yedekledim. Arşivin içeriğini açmadan listeledim.

### Yapay Zekâ Kullanımı
Bu ödevde yapay zekâdan Linux komutlarını anlamak, hata mesajlarını yorumlamak ve işlemlerimi kontrol etmek amacıyla yararlandım. Komutları kendi Ubuntu ortamımda çalıştırdım ve sonuçlarını kontrol ettim.
