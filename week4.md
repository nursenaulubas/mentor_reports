# 4.1. DOSYA SİSTEMLERİ VE DEPOLAMA MANTIĞI

## 4.1.1.NTFS (New Technology File System)?

* NTFS, dosya ve klasörleri düzenleyen, erişim izinleri ve veri bütünlüğünü destekleyen dosya sistemi.

* Microsoft tarafından geliştirilmiştir ve Windows işletim sistemlerinde yaygın olarak kullanılır.

* Yalnızca içerik saklamaz, dosyayla ilgili bilgileri de yönetir. Bunun için de MFT (Master File Table) kullanır. 

* MFT, NTFS de dosya ve klasörlerle ilgili kayıtları tutar.

* **MFT içeriği** : dosya adı, boyut, konum, özellikler

* NTFS'nin önemli özellikleri:
    1. **Permissions** : Dosyaya kimin erişeceğini kontrol etme
    2. **Journaling** : Önemli dosya sistemi değişikliklerini takip eden mekanizma. Beklenmedik kesintilerden sonra tutarlılığın sağlanmasına yardımcı olur. Kaydedilmemiş dosya içeriğinin kurtarılmasını garanti etmez.
    3. **Büyük dosya desteği** : Büyük dosyalrı ve yüksek kapasiteli depolama birimlerini desteklemesi.

------------------------------------------------------------------------

## 4.1.2.ext4 Nedir? (Fourth Extended File System)

* Linux işletim sisteminde dosya ve klasörleri depolamak, düzenlemek ve yönetmek için kullanılan bir dosya sistemidir.

* NTFS ile çözdüğü problem aynı olsa da bunu yapmak için kullandığı iç yapı farklıdır.

* **inode** : "Dosyanın içeriğinin nerede saklandığı" ve "Dosyaya ait bilgiler neler" in bilinmesi için kullanılan yapı.

* inode şu bilgileri içerebilir:
    1. Dosya boyutu
    2. Dosya sahibi
    3. Erişim izinleri
    4. Zaman bilgileri
    5. Dosya verilerinin depolamadaki konumları

* NOT: inode, dosya adını tutmaz. Adlar, dizin kayıtları aracılığıyla inode numaralarıyla eşleştirilir.

* ext4'ün önemli özellikleri:
    1. **Journaling** : dosya sistemindeki değişiklikleri günlükleyerek beklenmedik kesintiler durumunda tutarlılığın korunmasını sağlar.
    2. **Extents** : Depolama alanındaki ardışık blokları tek bir aralık olarak tanımlar.
    3. **Dosya izinleri** : Sistemdeki kullanıcıların hangi dosyaya erişebileceğini kontrol eder.

------------------------------------------------------------------------

## 4.1.3.APFS (Apple File System)

* Apple tarafından geliştirilen ve macOS, iOS ve iPadOS gibi işletim sistemlerinde kullanılan modern bir dosya sistemidir.

* Görevi aynıdır : Dosyaları saklamak, düzenlemek, bulmak ve yönetmek.

* APFS, SSD ve flash depolama kullanan modern cihazların ihtiyaçlarına göre tasarlanmıştır.

* SSD için optimize edilmiştir.

* Şifreleme, snapshot ve Copy-on-Write gibi özellikleri destekler.

* **Copy-on-Write(CoW)** : Dosyanın içeriği değiştirildiğinde mevcut veri hemen değiştirilmez. Güncel içerik farklı bir alana kaydedilir, sistemin ilgili kayıtları yeni veriyi gösterecek şekilde güncellenir.

    - Güncellenirken beklenmedik kesintilerde CoW sayesinde mevcut verinin üzerine yazılmaması durumu, tutarsızlık riskini azaltır.
    - CoW, tüm dosyaların eski sürümlerini otomatik olarak saklayan bir yedekleme sistemi değildir.

* APFS'nin önemli özellikleri:
    1. **Snapshot** : Dosya sisteminin belirli bir andaki durumunu daha sonra erişilebilir şekilde kaydeden mekanizma.
    2. **Cloning** : Dosyaların veri bloklarını başlangıçta paylaşır bu sayede hızlı ve alan açısından verimli kopyaların oluşmasını sağlayan yöntemdir.
    3. **Encryption** : Verilerin yetkisiz kişilerce okunmasını önlemek amacıyla kriptografik yöntemler kullanılarak dönüştürülmesi.


----
* **NOT : NTFS - ext4 - APFS arasındaki bazı farklar** 
    1. **Yaygın işletim sistemi** :
        - NTFS -> Windows
        - ext4 -> Linux
        - APFS -> Apple
    
    2. **Temel dosya kayıt yapısı** :
        - NTFS -> MFT
        - ext4 -> inode
        - APFS -> B-tree tabanlı yapılar

    3. **Şifreleme** : 
        - NTFS -> EFS desteği
        - ext4 -> ek mekanizmalarla
        - APFS -> yerleşik destek

------------------------------------------------------------------------

# 4.2. BLOCK STRUCTURE (BLOK YAPISI)

* **Blok** : Dosya sistemlerinin depolama alanını yönetilebilir birimlere ayırır. Her bir birime "blok" denir.

* Dosya sistemi, dosyaların hangi bloklarda saklandığını takip eder.

* **Internal Fragmantation** : Bir dosya için ayrılan depolama bloğunun kullanılmayan kısmının, başka bir dosya tarafından kullanılamaması sebebiyle oluşan alan kaybı.

* **File geçFragmentation** : Dosya parçalarının depolama alanında farklı (ardışık olmayan) konumlara dağılması 

------------------------------------------------------------------------

# 4.3 HDD vs SSD ÇALIŞMA PRENSİPLERİ

## 4.3.1.HDD Nedir? (Hard Disk Drive)

* HDD, verileri dönen manyetik diskler üzerinde saklayan mekanik bir depolama aygıtıdır.

* İçinde 3 önemli parça bulunur : 
    1. Platter : Verilerin manyetik olarak saklandığı dönen yüzey.
    2. Read / Write Head : Verileri okuyan ve yazan parça.
    3. Actuator Arm : Okuma / yazma kafasını uygun konuma hareket ettiren mekanizma.

* HDD nin veriye ulaşması için mekanik hareket gerekir.

* Bir dosyanın parçaları diskin farklı yerlerindeyse, kafa sürekli hareket etmek zorunda kalır be bu da HDD nin görece daha yavaş olmasına, gecikmeye yol açar.

* **Seek Time (Arama süresi)** : Okuma / yazma kadasının istenen iz konumuna ulaşması için gereken süredir.

* **Rational Latency (Dönme gecikmesi)** : İstenen veri bölgesinin dönen disk üzerinde okuma / yazma kafasının altına gelmesini bekleme süresidir.

* HDD nasıl çalışır : 
    1. İşletim sistemi, dosyanın hangi depolama alanlarında olduğunu belirler.
    2. HDD'nin okuma/yazma kafası ilgili konuma hareket eder.
    3. Manyetik disk döner ve istenen veri bölgesi kafanın altına gelir.
    4. Kafa manyetik bilgiyi okur ve HDD veriyi bilgisayara aktarır.

-----

## 4.3.2 SSD Nedir? (Solid State Drive)

* SSD, verileri NAND flash bellek hücrelerinde elektronik olarak saklayan depolama aygıtıdır.

* Kalıcı (non-volatile) bir depolama türüdür.

* SSD nasıl çalışır : 
    1. İşletim sistemi dosyanın okunmasını ister.
    2. SSD'nin denetleyicisi (controller) ilgili verilerin flash bellekteki konumlarını belirler.
    3. NAND bellek hücrelerindeki veriler elektronik olarak okunur.
    4. Veriler bilgisayara aktarılır.

--------

## 4.3.3. HDD ve SSD ARASINDAKİ HIZ FARKI

* Bu hız farkının nereden kaynaklandığını anlamamız için birkaç kavram öğrenmemiz lazım : 
    1. **Access Time (Erişim Süresi**) : Bir depolama aygıtının istenen veriye erişmesi için gereken süre.
        - HDD mekanik olduğu için gecikme olulabilir (kafa hareketi, disk dönüşü)
        - SSD de mekanik hareket olmadığı için rastgele veri erişimi daha hızlı.
    
    2. **Sequential ve Random Access** : 
        - **Sequential Access (Ardışık erişim)** : Verilerin ardışık konumlarda olması
        - **Random Access (Rastgele erişim)** : Depolama alanında farklı konumlara dağılmış olan veriye erişilmesi.

-----

* **NOT** : 
        - **Wear Leveling** : SSD bellek hücrelerinin yıpranmasını dengeler.
        - **SATA** : HDD ve SSD'lerin bilgisayarlarla veri alışverişinde kullanabildiği bir bağlantı teknolojisi.
        - **NVMe** : SSD - PCle bağlantısının hızlı ve verimli çalışmasını sağlar.

