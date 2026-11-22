# HAFTA 3 RAPORU : AĞ TEMELLERİ (NETWORKING)

# 3.1 IP - Port - DNS - TCP - UDP

## 3.1.1 IP 
* IP (Internet Protocol) : Ağ üzerinde verilerin adreslenmesini ve yönlendirilmesini sağlar.

* IP Adresi : Ağdaki bir cihazın / ağ arayüzünün iletişim için kullandığı mantıksal adres.

* IPv4 adresi noktalarla ayrılmış dört sayıdan oluşur, her sayı 0-255 arasındadır (örn : 192.168.1.10).

* Özel IP (Private IP):
    * Bu adresler internette doğrudan yönlendirilmez.
    * Evdeki Wi-Fi ağına bağlı cihazların yerel ağdaki adresleridir.

* Genel IP (Public IP):
    * İnternette yönlendirilebilen IP adresleridir.
    * İnternet servis sağlayıcısının modem / router üzeribden evdeki ağa atadığı adrestir diyebiliriz.

* IP adresinin temel amacı ağ iletişiminde adresleme yapmaktır.

------------------------------------------------------------------------

## 3.1.2 Port
* İnternetten gelen bir verinin bilgisayardaki hangi uygulamaya yönlendirileceğini tanımlar.

* Port numaralarının farklı olmasının sebebi bilgisayarın gelen trafiği doğru servise yönlendirmek zorunda olmasıdır.

* Port numaraları 0 ile 65535 arasındadır.

* Aynı port numarası TCP ve UDP için ayrı ayrı kullanılabilir.

* NOT: IP arayüzü adresler, port servis iletişimini ayırt eder.

------------------------------------------------------------------------

## 3.1.3 DNS (Domain Name System)
* Alan adlarının IP adresleri vs. gibi bilgilere dönüşmesini sağlar.

* İşleyiş : Tarayıcıya bir website adı yazdıktan sonra bilgisayarımız önceden önbelleğe alınmış DNS bilgileri veya DNS resolver yardımıyla öğrenmiş olduğu IP adresini kullanarak web sunucusutla iletişim kurar, sunucu cevap verir ve web sayfasının içeriği tarayıcıya aktarılır.

* DNS web sitenin kendisini göndermez, ilgili alan adının adresini bulur.

* Farklı işlevlerde DNS sunucuları vardır (örn : DNS resolver)

* DNS olmasaydı internet sitelerinin IP adreslerini bilmemiz gerekirdi, bu konuda pratiklik sağlar

------------------------------------------------------------------------

## 3.1.4 TCP (Transmission Control Protocol)
* İki cihaz / uygulama arasında : 
    1. Güvenilir
    2. Sıralı
    3. Bağlantı odaklı 
veri iletişimi sağlayan protokoldür.

* Bazı görevler, :
    1. Gelen verilerin doğru sıraya konulması
    2. Eksik verilerin yeniden gönderilmesini sağlamak
    3. Alıcının ne kadar veri kabul edeceğinin dikkate alınması
    4. İletişim başlamadan önce bağlantı kurmak

* TCP veri akışını uygun büyüklükteki parçalara ayırabilir, bu parçalara " TCP segmentleri " denir.

* TCP, verileri sıralamak için "sequence number " (sıra numarası kullanır). Numaralandırılmalar veri akışındaki bayt konumlarına göre belirlenir.

* Bir parça kaybolursa TCP, göndericiye ACK (Acknowledgement) denilen onay bilgileri gönderir.

* TCP bağlantısı nasıl kurulur (3- Way Handshake) : 
    1. SYN : Bilgisayar sunucuya bağlantı kurma isteğini bildirir
    2. SYN-ACK : Sunucu isteği aldığını ve bağlantı kurmaya hazır olduğunu belirtir
    3. ACK : Bilgisayar sunucunun yanıtını onaylar.

* TCP, verilerin eksiksiz ve doğru sırayla iletilmesinin önemli olduğu uygulamalarda kullanılır (örn : web siteleri, e posta ...)

## 3.1.5 UDP (User Datagram Protocol)
* Verilerin bağlantı kurulmadan, hızlı ve düşük ek yükle gönderir.

* UDP, verinin karşı tarafa eksiksiz veya doğru sırada gelmesini garanti etmez.

* UDP kullanımı tek başına bir uygulamanın daha hızlı olması anlamına gelmez.

* Örnek : Online oyunlar, görüntülü görüşmeler ...

------------------------------------------------------------------------

# 3.2 PAKET YAPISI
* Paket : ağ üzerinden gönderilen verinin belirli kurallara göre düzenlenmiş bir parçası.

* Basitleştirilmiş IP paketi iki ana bölümden oluşur : 
    1. Header (Başlık) : Yönlendirme bilgileri
    2. Payload (Taşınan veri) : İçerik

* Süreç :
    1. Veri hazırlanır
    2. Veri paketlenir
    3. Paketler router lar üzerinden ilerler
    4. Alıcı veriyi işler

------------------------------------------------------------------------

# 3.3 PING

* Ping, ağ üzerindeki bir hedefin yanıt verip vermediğini ve yanıtın gidiş-dönüş süresini ölçmek için kullanılan test aracıdır.

* Ping süresi (ms) : Kontrol mesajının hedefe gidip geri yanıt alması için geçen süre.

* NOT : Ping süresi ne kadar düşükse gecikme o kadar azdır.

* NOT : Ping, Mbps ölçmez.

* Ping in belirtilen sürede yanıt alamamasının bazı sebepleri :
    1. İnternet / yerel ağ bağlantısında sorun olması.
    2. Hedef sunucunun yanıt vermemesi.
    3. Ping mesajlarının güvenlik duvarı tarafından engellenmesi.
    4. Ağ üzerinde paket kaybı yaşanması.

* Ping, IPv4 ağlarında genellikle ICMP protokolü kullanır.

* Temel iki mesaj :
    1. ICMP Echo Request
    2. ICMP Echo Reply

* Ping'in çalışması için TCP bağlantısı kurulması gerekmez.

------------------------------------------------------------------------

# 3.4 TRACEROUTE

* Paketlerin hedefe giderken geçtiği ağ noktalarını ve bu noktalara olan yaklaşık yanıt sürelerini gösterir.

* Traceroute ağ yolunu bulmak için TTL (Time To Live) kavramından yararlanır.

* TTL, IPv4 paketinin sınırsız sayıda dolaşmasını engelleyen bir değerdir. Her router paketi yönlendirdiğinde TTL değeri 1 azalır, derğer sıfıra düşerse paket atılır.

* ICMP Time Exceeded : Paketin TTL değeri tükendiğinde gönderilebilen hata mesajı.

* Traceroute çıktısında * işaretinin anlamı : İlgili denemede beklenen yanıt alınamadı

* Hop : Bir paketin ağdaki yönlendirme adımı

* Tracert : Traceroute aracının Windows'taki komut adı

------------------------------------------------------------------------

# 3.5 Nslookup (Name Server Lookup)

* Bir alan adının DNS kayıtlarını sorgulamak için kullanılır








