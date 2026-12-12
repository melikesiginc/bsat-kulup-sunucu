# Bilişim Kulübü Sunucusu

- **Ad Soyad:** Melike Sığınç
- **Port:** 8027

## Adımlar

**Adım 0:** GitHub'da bsat-kulup-sunucu adında herkese açık bir depo açtım. Bilgisayarımda bir SSH anahtarı üretip açık anahtarı GitHub'a ekledim, böylece parola yazmadan depoyu indirip gönderebildim. Depoyu git clone ile ~/kulup-sunucu klasörüne indirdim.

**Adım 1:** free, df, nproc ve ip komutlarıyla makinenin özelliklerine baktım. Makinede 11 GB bellek, yaklaşık 1 TB disk (%1 dolu) ve 16 çekirdek var; eth0 arayüzünün IP adresi 192.168.189.56.

**Adım 2:** kulup adında bir grup oluşturup kendimi bu gruba ekledim. /srv/kulup klasörünü açtım, sahibini kendim ve grubunu kulup yaptım. İzinleri 775 yaptım; diğerlerine okuma ve girme izni verdim çünkü Nginx de bu klasörü okuyabilmeli.

**Adım 3:** Nginx'i apt ile kurdum. Ayar dosyasında iki listen satırındaki 80 portunu 8027 yaptım ve root satırını /srv/kulup olarak değiştirdim. İlk denemede port yerine 8xxx yazdığım için nginx -t hata verdi; düzeltip ayarı denetledim, Nginx'i yeniden başlattım ve açılışta başlaması için enable ettim.

**Adım 4:** Duyuruları duyurular.txt dosyasına yazdım. duyuru.sh betiği bu dosyayı satır satır okuyup /srv/kulup/index.html sayfasını üretiyor. İlk denemede SAYI= ve ZAMAN= satırlarında eşittirden sonra boşluk bıraktığım için değişkenler boş kaldı; boşlukları silince düzeldi. Betiği cron'a her 5 dakikada bir çalışacak şekilde tam yoluyla ekledim ve sayfanın 15:40:01'de kendiliğinden güncellendiğini gördüm.

**Adım 5:** ss -tln ve grep ile Nginx'in 8027 portunu dinlediğini gördüm. curl -I ile sayfaya istek gönderdim ve 200 OK yanıtını aldım. Tarayıcıda localhost:8027 adresinde kulüp sayfası açıldı.

**Adım 6:** journalctl ile Nginx servisinin günlüğüne baktım; WSL kapanınca Nginx'in durduğunu ve yeniden açılınca kendiliğinden başladığını gördüm. Nginx'in erişim günlüğünde tarayıcıdan ve curl ile yaptığım istekleri, saatlerini ve 200 yanıt kodlarını gördüm.

**Adım 7:** Ev dizinimde yedek klasörü açtım ve /srv/kulup klasörünü tar ile sıkıştırılmış bir arşive yedekledim. Arşivin adına $(date +%F) ile bugünün tarihini ekledim, böylece hangi güne ait olduğu belli oluyor. Arşivin içini açmadan tar -tzf ile listeledim.

## Yapay Zekâ Kullanımı

Ödevi yaparken Claude'dan yardım aldım. Hangi ders notlarını okumam gerektiğini belirlemek, komutların ne yaptığını anlamak ve çıktıları yorumlamak için açıklama istedim. Port yerine 8xxx yazmam, betikteki boşluk hatası ve git push sırasında bağlantı zaman aşımı gibi sorunları çözerken de yardım aldım. Komutları çalıştırmadan önce ne yaptıklarını öğrenmeye çalıştım ve çıktıları kendim okudum. 
