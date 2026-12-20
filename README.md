# Bilişim Kulübü Duyuruları

**Majed Hallak** · BSAT · 2026–2027 Güz

**Port** 8573 · **Yerel adres** http://localhost:8573

Yeni bir duyuru eklemek için `duyurular.txt` dosyasına bir satır yazmam yeterli. `duyuru.sh` sayfayı beş dakikada bir yeniden oluşturuyor.

## Kurulum ve denemeler

**0. GitHub bağlantısı**

GitHub’da herkese açık bir depo oluşturdum. WSL 2 üzerinde Ubuntu 22.04 kullanarak depoyu SSH ile `~/kulup-sunucu` dizinine klonladım.

**1. Makine bilgileri**

Ubuntu’da `free -h` ile 31 GiB bellek, `nproc` ile 12 mantıksal işlemci gördüm. `df -h /` çıktısında disk kullanımının %1 olduğunu, `ip -br addr` çıktısında ise `eth0` arayüzünün IP adresini kontrol ettim.

**2. Dizin izinleri**

Kullanıcımı `kulup` grubuna ekleyip `/srv/kulup` dizinine `775` izni verdim. Böylece dizine yalnızca ben ve grup üyeleri dosya ekleyebiliyoruz.

**3. Nginx ayarları**

Nginx ayarlarında IPv4 ve IPv6 portunu 8573, site dizinini `/srv/kulup` olarak belirledim. `nginx -t` ile ayarları doğruladıktan sonra servisi yeniden başlattım ve açılışta otomatik çalışmasını sağladım.

**4. Duyuru betiği ve cron**

Duyuru sayısını `wc -l`, güncelleme zamanını `date` ile hesaplayan betiği cron ile beş dakikada bir çalışacak şekilde ayarladım. Dördüncü duyuruyu ekledim ve betiği elle çalıştırmadan sayfayı yenilediğimde saat 14.15’teki güncellemede sayının 3’ten 4’e çıktığını gördüm.

**5. Ağ kontrolü**

`ss -tln` çıktısında 8573 portunu hem IPv4 hem de IPv6 için `LISTEN` durumunda gördüm. Windows’taki tarayıcımda duyuruları açtım ve `curl -I` ile `200 OK` yanıtını aldım.

**6. Günlükler**

Nginx hizmet günlüğü ile erişim günlüğünün son beşer satırını inceledim. Saat 14.22.53’te `::1` adresinden gelen `GET /` isteği `200` ile sonuçlanmıştı, `404` yanıtı ise `/favicon.ico` isteğine aitti.

**7. Yedekleme**

`/srv/kulup` dizinini `~/yedek/kulup-2026-12-20.tar.gz` dosyasına yedekledim. `tar -tzf` ile arşivi çıkarmadan listeledim ve içinde `srv/kulup/index.html` dosyasını gördüm.

**8. Git kayıtları ve teslim**

İlk yedi adımın çıktılarını [kanitlar](kanitlar/) dizinine kaydettim ve her adımı ayrı bir Git kaydıyla gönderdim. Yedinci adımda `git status` yerel dalın bir kayıt önde olduğunu gösterince yeni kayıt oluşturmadan `git push origin main` komutunu çalıştırdım.

## Yapay zekâ kullanımı

Yönergeyi anlamak, Linux komutlarını hazırlamak, WSL açılış sorununu çözmek, duyuru metinlerini ve betikteki eksik satırları oluşturmak, komut çıktılarını yorumlamak ve bu README taslağını hazırlamak için ChatGPT’den destek aldım. Komutları kendi Ubuntu ortamımda çalıştırdım ve sonuçları terminalde ve tarayıcıda kontrol ettim.
