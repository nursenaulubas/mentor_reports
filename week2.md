# İŞLETİM SİSTEMLERİ (OS BASICS)

## 1. Kernel (Çekirdek) Nedir?
* Uygulamalar ve donanım arasındaki ara katmandır
* Uygulama izinlerini ve erişimlerini kontrol eder ve uygulama isteklerine bunların doğrultusunda yanıt verir
* İşletim sisteminin çekirdeğidir
* Kernelin 3 temel görevi : CPU yönetimi, RAM yönetimi ve donanım yönetimi.
* Sistem kaynaklarını yönetir

### CPU Yönetimi
* Uygulamaların CPU yu ne zaman kullanacağı Kernel'in zamanlayıcısı tarafından belirlenir

### RAM Yönetimi
* RAM de bir uygulama için ayrılmış bir bölümü, diğer programların izinsiz erişimlerine karşı korur ve bellek ayrılmasını yönetir

### Donanım Yönetimi
* Programların kamera, disk, yazıcı gibi donanımlarla sürücüler aracılığıyla iletişim kurmasını sağlar
* Donanım kaynaklarını yönetir

------------------------------------------------------------------------

# 2.PROCESS (SÜREÇ) VE THREAD (İŞ PARÇACIĞI)

## 2.1 PROCESS
* Çalışmakta olan programdır
* Process, işletim sisteminin çalışan programları ayrı çalışma ortamlarında yönetmesini sağlar
* İşletim sistemi tarafından oluşturulan ve yönetilen çalışma ortamıdır
* İşletim sistemi tarafından verilmiş bir sanal bellek alanı bulunur, bu process çökünce başka bir programın da çökmesi her zaman beklenmez. Çünkü farklı process'ler için olan bellek alanları genellikle yalıtışmış vaziyettedir.


* NOT: Program- diskte saklanan komutlar bütünü
Bu program çalıştırılırsa "Process" olur

## 2.2 THREAD (İŞ PARÇACIĞI)
* Process içindeki komutları yürütme birimi (yani process deki komutlaru çalıştırır)
* Bir process içinde birden fazla thread olabilir
* Birden fazla thread olması, bir uygulamada aynı anda birden fazla iş yapılmasına olanak sağlayabilir(dosya indirirken aynı anda o uygulamada farklı yerlere tıklamak)
* Birden fazla thread olması her zaman yüksek hız demek değildir. Tek CPU çekirdeğinde thread ler CPU zamanını paylaşır, birden fazla çekirdek olduğunda ise thread ler paralel olarak aynı anda çalışabilirler
* Aynı process'in thread leri ortak bellek alanını paylaşır

------------------------------------------------------------------------

# 3.BELLEK YÖNETİMİ (MEMORY MANAGEMENT)

# 3.1 BELLEK YÖNETİMİ NEDİR?
* İşletim sisteminin RAM kullanımını programları arasında düzenlemesidir
* Kernel in burada üç önemli işi vardır:

1. Bellek ayırma (Allocation) : Halihazırda çalışmakta olan bir program daha fazla belleğe ihtiyaç duyduğunda işletim sistemi, uygun bellek alanlarının kullanılmasını sağlar.

2. Bellek koruma (Protection) : Programlar birbirlerinin korumalı bellek alanına izinsiz erişemez. Bu sayede programlar birbirlerinin verilerini bozamazlar.

3. Belleği geri kazanma (Reclamation) : Program kapatıldığında artık kullanılmayan bellek alanlarının sistem tarafından tekrar kazanılır ve artık başka programlar tarafından kullanılabilir.

* Bellek yönetimi sayesinde : 
1. Birden fazla program aynı anda çalışabilir
2. Programların bellek alanları korunur
3. Sınırlı RAM kapasitesi daha verimli kullanılır


# 3.2 SANAL BELLEK (VIRTUAL MEMORY)
* Sanal bellek, programların fiziksel RAM adreslerini doğrudan bilmek zorunda kalmadan kendilerine ait sanal adresler kullanmalarını sağlar.

* Bazı avantajları : 
    1. Kolaylık : Programlar RAM'in fiziksel düzenini öğrenmek zorunda kalmaz.
    2. Koruma : Her programın kendilerine ait sanal adres alanları olduğundan başka process'lerin özel belleklerine erişmesi engellenir.


- ----
* NOT : Programların bellek ihtiyacı bilgisayarın RAM kapasitesinden büyük olduğunda işletim sistemi bu durumu yönetmek için belli yöntemler uygular (örn :  Paging ve disk destekli bellek kullanımı)

* NOT : RAM'de yer açılması gerektiğinde işletim sistemi, o anda kullanılmayan bazı bellek sayfalarını SSD veya HDD üzerindeki özel alana taşıyabilir.

* Page Fault : Bir process'in erişmek istediği sanal bellek sayfası için geçerli bizik fiziksel bellek eşleşmemesi durumu.

------------------------------------------------------------------------

# 4.CPU SCHEDULING (CPU Zamanlama)

*  CPU Scheduling : İşletim sisteminin çalışmaya hazır process / thread lerden hangisinin CPU'yu ne zaman kullanacağını belirlemesi.

* CPU Scheduler, Kernel'in bir parçasıdır.

* Zamanlayıcının temel amaçları : 
    1. CPU'nun mümkün olduğunca verimli kullanılmasını sağlamak.
    2. Programların gereksiz yere uzun süre beklemesini azaltmak.
    3. Kullanıcının yaptığı işlemlerde hızlı yanıt almasına yardımcı olmak.
    4. Programlar arası adil kaynak paylaşımı sağlamak.

* NOT : CPU Scheduling in avantajlarından biri de programların işlemciyi düzenli ve verimli paylaşmasını çok daha kolay hale getirmesi

* NOT : Context Switch çalışılan iş değiştirilirken gerekli durumları kaydeder ve geri yükler. Bu sayede programlar CPU'yu paylaşıp kaldıkları yerden devam edebilirler.

## 4.3.1 CPU Scheduling Algoritmaları

1. FCFS (First Come, First Served) 

* CPU'yu kullanmak için kuyruğa ilk gelen process önce çalıştırılır.
* FCFS avantajı : Basit ve anlaşılır olması.
* FCFS dezavantajı : Çok uzun sürecek olan bir process önce gelirse, sonra gelmiş olan kısa process'ler uzun süre bekler. (CONVOY EFFECT)

- ----

2. SJF (Shortest Job First)

* Gelen process'lerden Burst Time'ı (CPU çalışma süresi) en kısa olanın önce çalıştıran algoritma.
* Avantajlar: 
    1. Kısa process işlerini önce tamamlar.
    2. Ortalama bekleme süresi kısalır.

* Dezavantajlar:
    1. Bir process için CPU'da tam olarak ne kadar süreceğini tahmin etmek zordur.
    2. Starvation : Sürekli kısa işlerin gelmesi ve bunun sonucunda uzun işlerin çok fazla beklemesi.

* Burada kullanılan SJF sürümü non-preemotive çalışır.

- ----

3. Round Robin (RR)

* Her process'e belli bir CPU çalışma süresi verilir ve process'ler sırayla çalıştırılır.

* Bu belirli süreye "Time Quantum" denir.

* Avantajları:
    1. Her hazır process belli aralıklarla CPU kullanma fırsatı bulduğundan kullanıcı etkileşimşerine daha hızlı yanıt verilir.

* Dezavantajları:
    1. Time Quantum çok küçük seçilirse CPU sürekli process'ler arasında geçiş yapar ve bu da fazla Context Switch oluşmasına neden olur.

* Round Robin, preemptive bir algoritmadır (yani bir process in zamanı dolduğunda işi bitmemiş olsa bile CPU kullanımı kesilir)





