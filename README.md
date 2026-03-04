1  # ==============================================
2  # JMeter Kurulum ve Test Çalıştırma Rehberi
3  # ==============================================
4
5  ## 1️⃣ Java Kurulumu
6
7  1. Önerilen Java sürümü: 64-bit JDK 17+ (OpenJDK veya Adoptium)
8  2. Önce eski 32-bit Java varsa kaldır:
9     - Denetim Masası → Program Ekle/Kaldır → Java → Kaldır
10 3. Yeni JDK kurulumu sırasında:
11    - ✅ JAVA_HOME değişkeni ayarla (ör. `C:\Program Files\Adoptium\jdk-17.0.9`)
12    - ✅ PATH ortam değişkenine ekle
13 4. CMD’de doğrula:
14
15    ```bat
16    java -version
17    javac -version
18    ```
19
20    - Çıktıda mutlaka **64-Bit Server VM** yazmalı
21
22 ## 2️⃣ JMeter Kurulumu
23
24 1. Apache JMeter 5.6.3 veya güncel sürümü indir:
25    [https://jmeter.apache.org/download_jmeter.cgi](https://jmeter.apache.org/download_jmeter.cgi)
26 2. ZIP dosyasını aç: `D:\personal-repostories\apache-jmeter-5.6.3`
27 3. GUI modda test planı oluşturmak için:
28
29    ```bat
30    cd D:\personal-repostories\apache-jmeter-5.6.3\bin
31    jmeter.bat
32    ```
33
34    ⚠️ GUI mod sadece test planı oluşturmak ve debug için. Load test **non-GUI modda** çalıştırılmalı.
35
36 ## 3️⃣ JMeter Heap Ayarları (Büyük Testler için)
37
38 - `jmeter.bat` içinde veya CMD’de set et:
39
40    ```bat
41    set HEAP=-Xms4g -Xmx14g -XX:MaxMetaspaceSize=2g
42    ```
43
44 - Min heap: 4 GB  
45 - Max heap: 14 GB (16 GB RAM sistemler için)  
46 - MaxMetaspaceSize: 2 GB
47
48 ## 4️⃣ Test Planı ve Thread Ayarları
49
50 - `.jmx` dosyan: `C:\Users\3249703\Desktop\e_ogrenci_yuk_test.jmx`
51 - Örnek yükleme: 1531 thread
52 - Ramp-up süresi: 300 saniye (thread’ler kademeli başlar)
53
54 ## 5️⃣ Non-GUI Test Çalıştırma
55
56 ```bat
57 cd D:\personal-repostories\apache-jmeter-5.6.3\bin
58
59 jmeter -n ^
60 -t C:\Users\3249703\Desktop\e_ogrenci_yuk_test.jmx ^
61 -l D:\personal-repostories\jmeter-results\result.jtl ^
62 -Jthreads=1531 ^
63 -Jrampup=300 ^
64 -Jduration=900 ^
65 -e ^
66 -o D:\personal-repostories\jmeter-results\html-report
67 ```
68
69 - `-n` → Non-GUI  
70 - `-t` → Test planı  
71 - `-l` → Sonuç dosyası  
72 - `-Jthreads` → Thread sayısı  
73 - `-Jrampup` → Ramp-up süresi  
74 - `-Jduration` → Test süresi  
75 - `-e -o` → HTML rapor oluştur 
76
77 ## 6️⃣ Test Sonrası ve Raporlama
78
79 1. Test bitince `result.jtl` oluşur:
80    `D:\personal-repostories\jmeter-results\result.jtl`
81 2. HTML rapor üretmek için (eğer -e -o kullanmadıysan):
82
83    ```bat
84    jmeter -g D:\personal-repostories\jmeter-results\result.jtl -o D:\personal-repostories\jmeter-results\html-report
85    ```
86
87  - Aç: `html-report/index.html`  
88  - Görselleştirme: Response Time, Errors, Throughput, Active Threads
89
90 ## 7️⃣ İpuçları ve Öneriler
91
92 - GUI modda büyük test çalıştırma → JVM crash / sistem yavaşlar
93 - Ramp-up ve thread sayısını kademeli artır
94 - CPU ve RAM kullanımını Task Manager veya Resource Monitor ile izle
95 - Hata oranı %1’in altındaysa test başarılı kabul edilir
96 - Max Response Time çok yüksekse backend darboğaz olabilir
97
98 💡 **Not:** 16 GB RAM ve 1531 thread için heap mutlaka artırılmalı (`-Xmx14g`).  
99 Güvenli ramp-up ile test sırasında kendi tarayıcını da kullanabilirsin.
