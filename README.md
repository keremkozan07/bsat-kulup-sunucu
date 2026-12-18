# Bilişim Kulübü Sunucusu

- **Hazırlayan:** Kerem Doğan Kozan
- **Yayın Portu:** 8015

## Yapılan Adımlar

1. **Adım 1 (Makineyi Tanıma):** Sistemin bellek, disk alanı, işlemci çekirdeği sayısı ve ağ arayüzü/IP bilgileri `free`, `df`, `nproc` ve `ip` komutları ile `kanitlar/1-makine.txt` dosyasına kaydedildi.
2. **Adım 2 (Kulüp Klasörü):** `kulup` grubu oluşturularak kullanıcı bu gruba eklendi. `/srv/kulup` dizini oluşturuldu, sahipliği kullanıcı ve `kulup` grubuna verildi, izinleri `drwxrwxr-x` (775) olarak ayarlandı.
3. **Adım 3 (Web Sunucusu):** Nginx kuruldu ve `/etc/nginx/sites-available/default` dosyasındaki portlar `8015`, kök dizin ise `/srv/kulup` olarak güncellendi. `nginx -t` ile test edilip servis yeniden başlatıldı ve başlangıçta çalışacak şekilde etkinleştirildi.
4. **Adım 4 (Duyuru Betiği ve Cron):** `duyurular.txt` dosyası oluşturuldu. `duyuru.sh` betiğindeki satır sayısı (`SAYI`) ve tarih/saat (`ZAMAN`) kısımları tamamlanıp çalıştırma izni verildi. Betik her 5 dakikada bir çalışacak şekilde `cron` görevine eklendi.
5. **Adım 5 (Ağ Kontrolü):** `ss` ve `grep` ile `8015` portunun dinlendiği doğrulandı. `curl -I` ile `200 OK` yanıtı alındı ve tarayıcıdan `http://localhost:8015` üzerinden sayfanın açıldığı kontrol edildi.
6. **Adım 6 (Günlükler):** Nginx servisinin `systemd` günlüğünün son 5 satırı (`journalctl`) ve `/var/log/nginx/access.log` erişim günlüğünün son 5 satırı (`tail`) `kanitlar/6-gunluk.txt` dosyasına kaydedildi.
7. **Adım 7 (Yedekleme):** `~/yedek` klasörü oluşturuldu ve `/srv/kulup` dizini `kulup-YYYY-AA-GG.tar.gz` adıyla arşivlendi. Arşivin boyutu ve içindeki dosyalar `kanitlar/7-yedek.txt` dosyasına yazdırıldı.

## Yapay Zekâ Kullanımı

Bu ödevde Gemini yapay zekâ asistanından WSL (Ubuntu) kurulumu, Git/SSH yapılandırması, Nginx ve cron ayarlarında kullanılan Linux komutlarının açıklanması, `duyuru.sh` betiğindeki eksik satırların tamamlanması ve komut çıktılarının yorumlanması konularında destek alınmıştır.
