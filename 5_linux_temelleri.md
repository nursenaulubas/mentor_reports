# HAFTA 5 - LİNUX TEMELLERİ

* **Linux** = Bilgisayarın kaynaklarını yöneten sistem çekirdeği (kernel), ayrıca bu çekirdek tabanlı işletim sistemleri de Linux olarak adlandırılır.

* **Kernel** = İşletim sistemlerinin donanım, bellek, işlemci ve cihazlarla ilgili temel görevlerini gerçekleştiren bölüm.

* **Linux Distribution (Dağıtım)** = Linux çekirdeğinin çeşitli programlarla birleştirilerek kullanılabilir bir işletim sistemi oluşturan yazılım paketi. Örn: Ubuntu.

--------

* **Terminal** = Bilgisayara metin tabanlı komutlar girip sonuçlarını görebildiğimiz arayüz.

* **Shell (Kabuk)** = Terminalde komutları yorumlayan program.

-----------------------------------------

## 5.1.TERMİNAL KOMUTLARI (ls, cd, grep, mkdir, chmod, top)

### 5.1.1. ls KOMUTU

* Görevi, bir klasörün içindeki dosya ve klasörleri listelemek.

* Dosyaları açamaz veya değiştiremez, sadece listeler.

* Linux' ta . ile başlayan dosyalar gizli kabul edilir, bu dosyalar "ls -a" ile listelenir.

* Bazı kullanım alanları : 
    1. **ls** :  Bulunduğun klasörün içeriğini listeler.
    2. **ls -l** : Dosyaları izin, boyut, zaman vb ayrıntılarla listeler.
    3. **ls -a** : Gizli dosyalar dahil tüm girdiler listelenir.
    4. **ls -la** : Gizli dosyalar dahil ayrtıntılı liste oluşturulur.
    5. **ls Documents** : "Documents" klasörünün içeriğini listeler.


### 5.1.2. cd KOMUTU

* Bulunduğumuz dizini (klasörü) değiştirmek için kullanırız.

* Bazı kullanım alanları : 
    1. **cd Documents** : Documents klasörüne gider.
    2. **cd ..** : Bir üst klasöre çıkar.
    3. **cd ~** : Kullanıcının ev klasörüne gider.
    4. **cd /** : Kök dizine gider.
    5. **cd -** : Bir önceki çalışma dizinine döner.
    6. **cd /home/nur/Downloads** : Belirtilen tam dizin yoluna gider.

* Bazı kavramlar : 
    1. **Current Directory** : Terminalin o andaki çalıştığı klasör
    2. **Parent Direcotry (..)** :  Mevcut klasörün hiyerarşideki bir üstündeki klasör.
    3. **Home Directory (~)** : Kullanıcının kişisel ev klasörü.
    4. **Root Directory (/)** : Linux dosya sisteminde hiyerarşideki en üst klasör.


### 5.1.3. pwd KOMUTU

* Terminalin o anda bulunduğu klasörün tam yolunu gösterir.


### 5.1.4. grep KOMUTU

* Metinde belirli bir kelime / metin deseni bulmak için kullanırız.

* **Örnek Kullanım** : grep "Linux" notlar.txt (komut + aranan metin + aranacak dosya)
    - Aranacak Kelime : Linux
    - Hangi dosyada aranacak :  notlar.txt

* İçerik değiştirmez, yalnızca arama yapar ve aranan kelimeyi içeren tüm metinleri getirir.

* Bazı kullanımlar : 
    1. **grep "Linux" notlar.txt** : Linux geçen satırları gösterir.
    2. **grep -i "linux" notlar.txt** : Büyük/küçük harf farkını önemsemez.
    3. **grep -n "Linux" notlar.txt** : Eşleşen satırların numaralarını gösterir.
    4. **grep -v "Linux" notlar.txt** : Linux geçmeyen satırları gösterir.
    5. **grep -c "Linux" notlar.txt** : Eşleşen satırların sayısını gösterir.

* Linux'ta bir komutun çıktısını başka bir komuta göndermek için pipe (|) operatörü kullanırız.



### 5.1.5. mkdir KOMUTU

* Yeni klasör oluşturmak için kullanılır

* Kullanım : mkdir Projem 

* Birden fazla klasör de aynı anda oluşturulabilir : mkdir proje1 proje2

* **mkdir -p** : Gerekli üst klaösrler yoksa onları da oluşturur.
    - **Kullanım** : mkdir Projem/frontend/images

* Bazı kullanımlar : 
    1. **mkdir Projem** : Proje klasörünü oluşturur.
    2. **mkdir A B C** : Üç ayrı klasör oluşturur.
    3. **mkdir -p A/B/C** : İç içe klasör yapısını oluşturur.
    4. **mkdir "Yeni Proje"** : Adında boşluk bulunan klasör oluşturur.
        - eğer boşluklu bir klasör adı istiyorsak ve tırnak işareti kullanmadan yazarsak iki ayrı klasör oluşturulur.



### 5.1.6. chmod KOMUTU

* Linux'ta dosya ve dizinlerin erişim izinlerini değiştirmek için kullanılan komut(change mode)

* Linux'ta 3 temel izin vardır : 
    1. **r (Read)** : Dosyanın içeriğini okumak
    2. **w (Write)** : Dosyanın içeriğini değiştirmek
    3. **x (Execute)** : Dosyayı program olarak çalıştırmak


* Linux'ta dosya izinleri için 3 kullanıcı sınıfı vardır :
    1. **Owner (u)** : Dosyanın sahibi
    2. **Group (g)** : Dosyanın ait olduğu grup
    3. **Others (o)** : Diğer kullanıcılar

* Örnek kullanıcı - dosya izni eşleştirmeleri :
    1. Owner -> rwx (oku-yaz-çalıştır)
    2. Group -> r-x (oku-çalıştır)
    3. Others -> r--(yalnızca oku)

* ***NOT*** : Dosya izinlerini okumak için ls -l komutunu kullanıyoruz. Örn: ls -l program.py

* **Permission String** : Dosyanın türünü ve kullanıcı sınıflarına göre erişim izinlerini karakterlerle gösteren ifadedir(-rwxr-xr--)

* **chmod komutu kullanımı** : chmod u+x program.py
    1. **chmod** : izinleri değiştiren komut
    2. **u** : Dosyanın sahibi
    3. **+** : İzin ekle
    4. **x** : Çalıştırma izni
    5. **program.py** : İşlem yapılacak dosya

* Örn: chmod o-r program.py (grubun yazma iznini kaldırır)

*   1. **+** -> izin ekle
    2. **-** -> izin kaldır
    3. **=** -> izinleri belirtilen değere ayarla

* **Sayısal izinler** : 
    read = 4, write = 2, execute = 1

    örn: chmod 755 program.py
    - her bir sayı sırasıyla owner, group ve others ı temsil eder. toplamlarına göre izinleri belirlenir.


* **İzinlerin dosya vs klasör karşılaştırılması:**
        **DOSYA**                 VS                 **DİZİN**
    
**r**   içerik okumak                      dizindeki isimleri listelemek
____________________________________________________________________________________________
**w**  içeriği değiştirmek              dizin input create/delete/rename
____________________________________________________________________________________________
**x**  dosyayı çaçlıştırmak            dizinin içinden geçmek + içindeki öğelere erişmek
____________________________________________________________________________________________


### 5.1.7. top KOMUTU

* Linux'ta çalışan işlemleri ve sistem kaynaklarının kullanımını düzenli aralıklarla gösterir.

* Terminale sadece "top" yazarak bu konumu kullanabiliriz

*  **CPU KULLANIMI** : %Cpu(s): 15.0 us, 5.0 sy, 80.0 id
    - **us** : Kullanıcı alanındaki işlemlerin kullandığı CPU zamanı
    - **sy** : İşletim sistemi çekirdeğinin kullandığı CPU zamanı
    - **id** : CPU'nun boşta kaldığı zaman.

    * **CPU Usage** : İşlemcinin belirli bir zamanda ne kadar meşgul olduğunu gösteren ölçüm.

* **RAM KULLANIMI** : MiB Mem : 8192 total, 2048 free
                                4096 used, 2048 buff/cache
    - **total** : Toplam fiziksel RAM
    - **free** : Tamamen boş RAM
    - **used** : Kullanımda hesaplanan RAM
    - **buff / cache** : Tampon ve önbellek için kullanılan bellek

    * **Memory Usage** : Sistemin ve çalışan işlemlerin ne kadar bellek kullandığını gösteren ölçümdür.

* top komutu bazı tuşlarla kontrol edilebilir : 
    * **P** : İşlemleri CPU kullanımına göre sıralar.
    * **M** : İşlemleri bellek (RAM) kullanımına göre sıralar.
    * **k** : PID belirterek bir işleme sinyal göndermeyi sağlar.
    * **q** : top programından çıkar.
    * **h** : Yardım ekranını açar.

* **NOT** : Bir programın yüksek CPU kullanması, mutlaka en fazla RAM'i de kullandığı anlamına gelmez.

* **PID** : İşlemin kimlik numarası

* Linux'ta boş RAM'in az olması her zaman bellek sorunu değişdir, Linux kullanılmayan belleği önbellek olarak değerlendirebilir. Bu yüzden yalnızca free değerine bakmak yeterli değildir.


------------------------------------------------------------------------------------------------------------------------------------------------

## 5.2.PAKET YÖNETİMİ (apt/pacman/dnf)

* **Paket Yöneticisi** : Yazılımları kuran, güncelleyen, kaldıran ve gerekli bağımlılıklarını yöneten sistem aracıdır. Windows'ta internetten kurulum dosyası indirirken, Linux'ta genellikle doğrudan terminalden yükleyebiliriz.


### 5.2.1. apt

* Açılımı : Advanced Package Tool

* Debian / Ubuntu tabanlı Linux sistemlerinde yazılımları kurmak, güncellemek ve kaldırmak için kullanılan paket yöneticisidir.

* apt, programları repository (yazılım deposu) adı verilen kaynaklardan edinir

* **örnek kullanım** : sudo apt install curl
    - **sudo** : Komutu gerekli yönetici yetkileriyle çalıştırır.
    - **apt** : Paket yönetim aracını çağırır.
    - **install** : Paketin kurulmasını ister.
    - **curl** : Yüklenecek paketin adıdır.

* **Akış** : 
    1. Kullanıcı kurulum komutu verir (sudo apt install curl)
    2. APT Paket yöneticisi, paketi ve gerekli bağımlılıkları belirler
    3. Repository, gerekli paketlerin indirildiği kaynak
    4. Program kurulur, indirilen paketler sisteme yüklenir


* **Dependency** : Bir yazılımın çalışması için ihtiyaç duyduğu başka yazılım veya kütüphane.

* **Bazı apt komutları** : 
    1. **sudo apt update** : Depolardaki güncel paket bilgilerini alır.
    2. **sudo apt upgrade** : Kurulu paketlerin uygun güncellemelerini yükler.
    3. **sudo apt install curl** : curl paketini yükler.
    4. **sudo apt remove curl** : curl paketini kaldırır.
    5. **apt search curl** : Paket listesinde curl kelimesini arar.
    6. **apt show curl** : Paket hakkında ayrıntılı bilgi gösterir.



### 5.2.2. pacman

* Arch Linux ve Arch tabanlı Linux dağıtımlarında kullanılan paket yönetim aracıdır.

* APT ile temel amaçları aynı olsa da şöyle bir fark mevcuttur : kullandıkları komutlar ve paket yönetim sistemleri farklıdır.

* örnek kullanım : sudo pacman -S curl

* Bazı pacman komutları : 
    1. **sudo pacman -S curl** : curl paketini kurar.
    2. **sudo pacman -Syu** : Paket veritabanlarını yeniler ve sistemi günceller.
    - S: Paket depolarıyla eşitleme, y:paket veritabanlarını yenileme, u: kurulu paketleri güncelleme
    3. **sudo pacman -R curl** : curl paketini kaldırır.
    4. **sudo pacman -Rs curl** : Paketi ve artık gerekmeyen uygun bağımlılıklarını kaldırır.
    5. **pacman -Ss curl** : Depolarda curl ile ilgili paketleri arar.
    6. **pacman -Qs curl** : Kurulu paketlerde curl ifadesini arar.
    7. **pacman -Qi curl** : Kurulu curl paketinin bilgilerini gösterir.

* **NOT** : Rolling Release, güncellemelerin yeni büyük işletim sistemi sürümünü beklemeden sürekli sunulduğu dağıtım modeli.


### 5.2.3. dnf

* Açılımı : Dandified YUM

* RPM tabanlı Linux sistemlerinde yazılımları kurmak, güncellemek ve kaldırmak için kullanılan paket yöneticisidir(örn : Fedora)

* Akış : 
    1. komut (sudo dnf install curl)
    2. DNF paket yöneticisi paket ve bağımlılıkları belirler
    3. curl sisteme kurulur

* **RPM(RPM Package Manager)** : RPM tabanlı Linux sistemlerinde kullanılan paket biçimi ve temel paket yönetim sistemidir.

* Bazı komutlar : 
    1. **sudo dnf install curl** : Paket yükler.
    2. **sudo dnf upgrade** : Kurulu paketleri günceller.
    3. **sudo dnf remove curl** : Paket kaldırır.
    4. **dnf search curl**: Paket arar.
    5. **dnf info curl** : Paket hakkında bilgi gösterir.
    6. **dnf list --installed** : Kurulu paketleri listeler.

* **NOT** : DNF üst düzey paket yönetimi yaparken RPM paket biçimi ve düşük seviyeli paket işlemlerini sağlar.



------------------------------------------------------------------------------------------------------------------------------------------------

## 5.3. DOSYA İZİNLERİ

* **File Permissions (Dosya izinleri)** : Kullanıcıların dosya ve klasörler üzerinde hangi işlemleri yapabileceğini belirleyen kurallar

* Dosya sahibini ve grubunu öğrenmek için ls -l komutu kullanılır

* **chown** komutu - dosya sahibi değiştirir
    örn : sudo chown nur rapor.txt (nur:yeni dosya sahibi, rapor.txt:işlem yapılacak dosya)

* **NOT**: chmod- yetkiyi değiştirir

* sahip ve grubu birlikte değiştirme:
    sudo chown nur:developers rapor.txt
    (dosya sahibi nur, grup developers oldu)

* **Principle of Least Privilege(En az yetki ilkesi)** : Bir kullanıcıya veya programa yalnızca görevini yerine getirmek için ihtiyaç duyduğu yetkiler verilmelidir. (ihtiyaç duyulan en düşük yetkiler verilmelidir)


------------------------------------------------------------------------------------------------------------------------------------------------

## 5.4. SERVİSLER (systemctl)

* Servis, bir görevi yerine getirmek için genelde arka planda çalışılan bir yazılım bileşeni. Sistem tarafından yönetilir.

* **NOT** : Her arka plan işlemi servis değildir ve her servis sürekli çalışmak zorunda değildir. Bazı servisler ihtiyaç duyulduğunda kısa süreli çalışır.

* systemd: Linux'ta sistem başlangıcını ve servisler dâhil çeşitli sistem birimlerini yönetir.

* **systemctl** : systemd tarafından yönetilen servisleri terminalden yönetmek için kullandığımız komut.

* **NOT** : 
    1. **systemctl** : kullanıcının terminalden verdiği komut
    2. **systemd** : Komutu işleyen yönetim sistemi
    3. **Linux servisi** : Başlatılır, durdurulur veya durumu sorgulanır


* Bazı systemctl komutları : (nginx servisini kullanalım)
    1. **sudo systemctl start nginx** : Servisi başlatır.
    2. **sudo systemctl stop nginx** : Servisi durdurur.
    3. **sudo systemctl restart nginx** : Servisi yeniden başlatır.
    4. **systemctl status nginx** : Servisin durumunu gösterir.
    5. **sudo systemctl enable nginx** : Servisi uygun başlangıç hedeflerinde otomatik başlatılacak şekilde etkinleştirir.
    6. **sudo systemctl disable nginx** : Otomatik başlatma etkinliğini kaldırır.

* "enable", açılışta otomatik başlatmayı etkinleştirir.

* **systemctl status** çıktıları ve anlamları:
    1. **active (running)** : Servis şu anda çalışıyor.
    2. **inactive (dead)** : Servis şu anda çalışmıyor.
    3. **failed** : Servis hata durumuna geçmiş.
    4. **enabled** : Otomatik başlatma etkin.
    5. **disabled** : Otomatik başlatma etkin değil.


* **NOT** :  enable otomatik başlatmayı yapılandırır. Hemen başlatmak için start veya enable --now gerekir.



