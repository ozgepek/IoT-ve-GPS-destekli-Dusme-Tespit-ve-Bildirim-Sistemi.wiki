# **Proje Özeti**

IoT ve GPS destekli Düşme Tespit ve Bildirim Sistemi, insan hayatını koruma amacıyla geliştirilmiş bir projedir. Sistem, ivme sensörü ve GPS teknolojisinin birleşimiyle çalışır. İvme sensörü düşme durumunu anında algılar, GPS ise düşme noktasının konumunu tespit eder. Bu sayede ciddi kazaların ve ölüm gibi trajedilerin önüne geçilir. Gerçek zamanlı uyarılarla kullanıcının güvenliği sağlanır ve acil müdahale hızlanır. Özellikle yaşlı bireyler, sporcular, riskli işlerde çalışanlar ve düşme riski taşıyan kişiler için büyük bir güvenlik önlemi sunar. IoT ve GPS destekli Düşme Tespit ve Bildirim Sistemi, teknoloji ve yenilikçilik alanında büyük ilerlemeler sağlayarak insanların güvenle hareket etmelerini ve sevdiklerinin endişelenmesini engeller. 

# **Sistem Donanımı**

## [Raspberry Pi Pico W](https://www.raspberrypi.com/documentation/microcontrollers/raspberry-pi-pico.html#raspberry-pi-pico-w)

Proje kapsamında kullanılacak ola [Raspberry pi pico W](https://www.raspberrypi.com/documentation/microcontrollers/raspberry-pi-pico.html#raspberry-pi-pico-w) Çift çekirdekli Arm Cortex M0 + işlemciye, 133MHz saat frekansına, 264KB RAM, 2 MB dahili flash belleğe, 2.4GHz 802.11b/g/n wifi kablosuz bağlantıya, Bluetooth 4.2 ve Bluetooth Low Energye sahiptir. Fiyat olarak en yakın muadilleri [Arduino nano](https://www.arduino.cc/en/uploads/Main/ArduinoNanoManual23.pdf), [Stm32f103c](https://www.st.com/resource/en/datasheet/stm32f103cb.pdf) ve [raspberry pi pico](https://www.raspberrypi.com/documentation/microcontrollers/raspberry-pi-pico.html#raspberry-pi-pico)dur. Arduino nano ARM tabanlı çekirdeğe sahip değildir bu bakımdan maliyet olarak düşük olsa da giyilebilir teknolojiler için uygun bir seçenek değildir. Rapberyy pi pico ve STM32f103c ARM tabanlı işlemciye sahiptir bu bakımdan giyilebilir teknolojiler için uygundur fakat içerisinde bluetooth ya da wifi barındırmamaktadır, dışarıdan harici bir bağlantı istemektedir bu durum maliyeti arttıran bir durumdur bundan dolayı IoT tabanlı bir sistem için tercih edilmemiştir. Raspberyy pi pico W 51mm x 21mm x 3.5mm oldukça ufak boyutlara ve 26-pinli bir GPIO başlığı, 3 adet Analog Giriş, 2 adet UART, 2 adet I2C, 2 adet SPI, 16 adet PWM kanalına sahiptir. Raspberry pi pico W ARM tabanlı işlemci olmasıyla ufak boyutlarıyla içerisine dahil wifi modülü bulunmasıyla yeterli pin sayısı ve hafızası ile IoT ve GPS destekli Düşme Tespit ve Bildirim Sistemi projesi için uygun fiyatlı ve gerekli olan tüm özellikleri barındıran bir geliştirme kartıdır.

![image](https://github.com/ozgepek/IoT-ve-GPS-destekli-Dusme-Tespit-ve-Bildirim-Sistemi/assets/83868162/8b7e9bc0-eb1e-4624-8910-5ebf264aa67d)


## [MPU 6050 Açı İvme Sensörü](https://invensense.tdk.com/wp-content/uploads/2015/02/MPU-6000-Datasheet1.pdf)
IoT ve GPS destekli Düşme Tespit ve Bildirim Sisteminde kişinin düştüğü açı ivme sensörü ile tespit edilecektir. MPU6050 3 eksen(x,y,z) ölçüm yapabilen bir açısal hız ölçer (jiroskop) ve bir ivme ölçer içeren bir IMU (Inertial Measurement Unit) sensörüdür. 16 bit çözünürlüğe, ±2g, ±4g, ±8g, ±16g ivme ve ±250, ±500, ±1000, ±2000 derece/saniye açısal hız ölçme aralığına sahiptir. I2C ve SPI haberleşme protokollerini kullanır hata oranı ± 0.5% dir. 

![image](https://github.com/ozgepek/IoT-ve-GPS-destekli-Dusme-Tespit-ve-Bildirim-Sistemi/assets/83868162/84050a2d-cb85-44af-a54a-a199e91a07ef)


## [NEO7M GPS](https://content.u-blox.com/sites/default/files/products/documents/NEO-7_DataSheet_%28UBX-13003830%29.pdf)
IoT ve GPS destekli Düşme Tespit ve Bildirim Sisteminde kişinin düştüğü konum GPS ile belirlenecektir. NEO 7M GPS modülü 2.5 metre hassasiyete, 56 kanala sahiptir. GLONASS(Rus navigasyon sistemi)'ı destekler ve UART haberleşme protokolünü kullanır. Piyasada oldukça kolay bulunabilmesi ve düşük maliyetlidir.

![image](https://github.com/ozgepek/IoT-ve-GPS-destekli-Dusme-Tespit-ve-Bildirim-Sistemi/assets/83868162/268b922c-c963-49fd-ac81-0cf1cce68d24)

## IoT ve GPS destekli Tespit ve Bildirim Sistemi blok diyagramı
![image](https://github.com/ozgepek/IoT-ve-GPS-destekli-Dusme-Tespit-ve-Bildirim-Sistemi/assets/83868162/a8c92b28-a401-49db-bf2f-3752107f5b46)

## IoT ve GPS destekli Tespit ve Bildirim Sistemi Pin Bağlantıları
![image](https://github.com/ozgepek/IoT-ve-GPS-destekli-Dusme-Tespit-ve-Bildirim-Sistemi/assets/83868162/32217674-f084-4120-99d2-bca9ac2bc68c)

# Raspberry Pi Pico W sistem kurulumu

Raspberry Pi Pico W'nin ilk kullanımdan önce üzerinde herhangi bir firmware yüklü gelmez. Kullanıcı, Pico'yu programlamak için öncelikle bir firmware dosyasını oluşturması veya [indirmesi](https://github.com/ozgepek/IoT-ve-GPS-destekli-Dusme-Tespit-ve-Bildirim-Sistemi/blob/main/rp2-pico-w-20230421-unstable-v1.19.1-1018-gec1eeccab.uf2) gereklidir. Bu firmware dosyası, Pico'nun belleğine aktarılması gerekmektedir. Bu işlemi gerçekleştirmek için Pico'nun bilgisayarla USB bağlantısı kurulur. Dosya aktarma işlemi sırasında, Pico'nun "boot" modunda olması gerekmektedir. Boot moduna geçmek için kullanıcı, Pico'nun üzerindeki "BOOTSEL" düğmesine basılmalıdır. Bu, Pico'yu firmware yükleme moduna geçirir ve bilgisayar, Pico'nun dahili belleğine erişim sağlayabilir. Dosya aktarımı tamamlandıktan sonra, Pico'nun "BOOTSEL" düğmesi bırakılarak normal çalışma moduna geçiş yapılır. Pico, belleğine aktarılan firmware'i çalıştırmaya başlar ve belirtilen programı yürütür. Bu yöntem, Raspberry Pi Pico'nun programlanabilirliği ve esnekliği sağlar. Kullanıcılar, farklı projeler için özelleştirilmiş firmware'leri oluşturabilir ve Pico'yu istedikleri şekilde programlayabilirler.

1- Picoyu bilgisayara bağlarken BOOTSEL butonuna basılı tutun 


![image](https://github.com/ozgepek/IoT-ve-GPS-destekli-Dusme-Tespit-ve-Bildirim-Sistemi/assets/83868162/d2e0a843-edc4-4276-9f65-eae827c0554e)


2- Pico bilgisayara bağlandığında aşağıdaki görselde yer alan klasör açılacaktır. Bu klasörün içine indirdiğiniz yada kendiniz oluşturduğunuz firmware'leri sürükleyerek bırakınız.


![image](https://github.com/ozgepek/IoT-ve-GPS-destekli-Dusme-Tespit-ve-Bildirim-Sistemi/assets/83868162/b58a1f67-84d1-406a-ac53-a9f0ec7644c0)


3- Firmware görseldeki gibi klasörün içine atıldıktan sonra sistem otomatik olarak kendini kapatacaktır ve Pico kodlanmaya hazır hale gelecektir


![image](https://github.com/ozgepek/IoT-ve-GPS-destekli-Dusme-Tespit-ve-Bildirim-Sistemi/assets/83868162/f4ac0d5a-5043-4f8a-b0c4-41bbb1197cf7)

# Sistem yazılımı

Sistemin yazılımı pythonda yapılmıştır. Geliştirme ortamı olarak [Thonny IDE](https://thonny.org/) kullanılmıştır. 
Thony IDE kurulduktan sonra açıldığında arayüz aşağıdaki gibi gözükmektedir. Sol tarafta bulunan Files sekmesi açılır. Bu sekmede indirdiğimiz yada oluşturacağımız kodlar bulunur. 
 

![image](https://github.com/ozgepek/IoT-ve-GPS-destekli-Dusme-Tespit-ve-Bildirim-Sistemi/assets/83868162/9615b50d-252f-43ed-a3a5-9a3deebd43f4)


Herhangi bir yükleme işlemi yapmadan picomuzu sisteme tanıtmamız gerektir bu aşamada Run sekmesinin içine girip Configure interpreter seçeneğine tıklıyoruz. Açılan Options sayfasında kullanacağımız işlemciyi (Raspberry pi pico) ve takılı olduğu portu seçiyoruz ok seçeneğine tıklayarak ayarlamaları bitirmiş oluyoruz. 


![image](https://github.com/ozgepek/IoT-ve-GPS-destekli-Dusme-Tespit-ve-Bildirim-Sistemi/assets/83868162/545cdd9d-e0b3-491b-b0c2-906042d3a46e)


Sol tarafta yer alan files sekmesinden çalıştırmak istediğimiz kodları sağ tıkladıktan sonra upload to seçeneğine seçip raspbery pi picomuzun içine yükleriz. Bu aşamada kütüphanelerimiz olan [PiicoDev_MPU6050.py](https://github.com/ozgepek/IoT-ve-GPS-destekli-Dusme-Tespit-ve-Bildirim-Sistemi/blob/main/PiicoDev_MPU6050.py) ve [PiicoDev_Unified.py](https://github.com/ozgepek/IoT-ve-GPS-destekli-Dusme-Tespit-ve-Bildirim-Sistemi/blob/main/PiicoDev_Unified.py) ayrıca ana kodumuz olan [main.py](https://github.com/ozgepek/IoT-ve-GPS-destekli-Dusme-Tespit-ve-Bildirim-Sistemi/blob/main/main.py) piconun içine yüklenmelidir. Bu aşamadan sonra main.py açılarak üst tarafta bulunan Run (F5) butonuna basılarak yazılım çalıştırılır.


![image](https://github.com/ozgepek/IoT-ve-GPS-destekli-Dusme-Tespit-ve-Bildirim-Sistemi/assets/83868162/3b5cbed6-5eff-4494-9162-e2b1c76dcc99)

## Yazılım Çalışma Prensibi

Sistem üç koşuldan oluşmaktadır. İlk koşulda cihaz ivmelenmeye bakar belli bir değerin üstünde (12 den büyük 3g) ivmelenme varsa ikinci koşula geçer ve ikinci koşulda açı değişimine bakar. Sistem açı değişimi için alt ve üst sınırlar belirlemiştir(30-400 (80-100)) bu aralıkta bir açı değişimi gerçekleşti ise üçüncü koşula geçer. Üçüncü koşulda yine açı değişimine bakılır çünkü kişi artık yerdedir ve sistemde çok büyük bir açı değişimi beklenmemektedir yön aynı kalmalıdır. Açı değişimi belirtilen aralıktaysa eğer sistem kesin olarak düşmeyi kabul eder ve gps verilerini de içeren mail gönderir.

![image](https://github.com/ozgepek/IoT-ve-GPS-destekli-Dusme-Tespit-ve-Bildirim-Sistemi/assets/83868162/1969eee7-19ad-4a45-aff1-ed6e03d1846c)
![image](https://github.com/ozgepek/IoT-ve-GPS-destekli-Dusme-Tespit-ve-Bildirim-Sistemi/assets/83868162/bdabb32d-50c1-4320-b38d-58a2e9abf9bc)

## WİFİ ile E-Posta Gönderme
Raspbery pi pico W ile internete bağlanmak oldukça kolaydır. İçerisinde bulunan wifi modül ile harici bir entegreye gerek duymadan birkaç satır kod ile wifi bağlantısı gerçekleştirebilirsiniz. 

`wlan = network.WLAN(network.STA_IF)`

`wlan.active(True)`

`wlan.connect("wifi adı","wifi şifresi")`

`time.sleep(5)`

`print(wlan.isconnected())`

## [IFTTT](https://ifttt.com/explore)
IFTTT, "If This, Then That" (Eğer Bu, O Zaman Şunu) ifadesinin kısaltması olan bir çevrimiçi hizmettir. IFTTT, farklı web uygulamaları ve hizmetleri arasında bağlantılar kurmayı ve otomatik görevleri gerçekleştirmeyi sağlayan bir otomasyon platformudur. Sistemin kullanıcılara e posta göndermesi bu platform ile sağlanmıştır. IFTTT, kullanıcıların farklı platformlar arasında tetikleyici ve tepki verici olaylar oluşturmasına olanak tanır. Tetikleyici (trigger) olaylar, belirli bir şartın gerçekleşmesi durumunda başlatılan eylemleri ifade eder. Tepki (action) olayları ise tetikleyici olay gerçekleştiğinde gerçekleştirilen eylemleri ifade eder. Düşme tespit sisteminde tetikleyici olarak düşmenin tespit edilmesi kullanılmıştır. 

1- IFTTT web sitesine girilir ve bir hesap oluşturulur ardından sol tarafta bulunan create butonuna tıklanır. 


![image](https://github.com/ozgepek/IoT-ve-GPS-destekli-Dusme-Tespit-ve-Bildirim-Sistemi/assets/83868162/b745859f-c053-48ba-8fda-2c4dd693ef65)


2- Create butonuna tıkladıktan sonra karşımıza aşağıdaki gibi ıf This, Then That seçenekleri gelecektir. İl adım olarak ıf This seçeneği seçilir.


![image](https://github.com/ozgepek/IoT-ve-GPS-destekli-Dusme-Tespit-ve-Bildirim-Sistemi/assets/83868162/8e9dbc5d-2a36-460e-8b58-fcf28a000d42)


3- If This seçeneğinin seçilmesinin ardından site bizden bir servis seçmemizi beklemektedir. Bu proje için [Webhooks](https://en.wikipedia.org/wiki/Webhook) kullanılmıştır


![image](https://github.com/ozgepek/IoT-ve-GPS-destekli-Dusme-Tespit-ve-Bildirim-Sistemi/assets/83868162/988df270-bf11-47fc-9883-848ecced23e9)


4- Webhooks içerisinde iki seçenek sunulmaktadır. Burada receive a web request seçeneği sistem için yeterli gelmektedir.


![image](https://github.com/ozgepek/IoT-ve-GPS-destekli-Dusme-Tespit-ve-Bildirim-Sistemi/assets/83868162/ba09427b-d6a2-4eb5-aa94-c0076f3e8c58)


5- receive a web request seçeneğini seçtikten sonra sistem bizden bir Event Name girmemizi istemektedir. Bu isim kod gömülü sistemimizin kod kısmında kullanılacaktır

 `'https://maker.ifttt.com/trigger/Event name /with/key/API KEY',`


![image](https://github.com/ozgepek/IoT-ve-GPS-destekli-Dusme-Tespit-ve-Bildirim-Sistemi/assets/83868162/6c0eee92-cd25-4623-a687-f12642f5fd40)


6- If kısmının tamamlanmasının ardından Then That seçeneğine geçilir


![image](https://github.com/ozgepek/IoT-ve-GPS-destekli-Dusme-Tespit-ve-Bildirim-Sistemi/assets/83868162/609eb9f4-1f14-494b-8e72-31589fbb22aa)


7- Bu aşama içinde sistem bizden bir web server seçmemizi istemektedir. Sistemde haberleşme için gmail kullanılacağından web server olarak gmail seçilmiştir


![image](https://github.com/ozgepek/IoT-ve-GPS-destekli-Dusme-Tespit-ve-Bildirim-Sistemi/assets/83868162/939d5c72-0d9b-48c4-b971-084b505935ef)


8-  Web server olarak gmail seçildikten açılan sayfada send an e mail seçeneği seçilmelidir


![image](https://github.com/ozgepek/IoT-ve-GPS-destekli-Dusme-Tespit-ve-Bildirim-Sistemi/assets/83868162/71361841-5935-4c66-a791-9b2b1c6204cd)


9-  Bu aşamadan sonra son olarak açılan sayfadan gönderici ve alıcı eposta adresleri yazılmaktadır ardından body kısmına gerekli açıklamalar eklenip Extra data kısmına da Value1 harici diğer değerleri sildikten sonra sistemimiz mail göndermek için hazır hale gelmektedir.


![image](https://github.com/ozgepek/IoT-ve-GPS-destekli-Dusme-Tespit-ve-Bildirim-Sistemi/assets/83868162/69ab093b-0b91-4067-a2fa-ff46a6495a71)


IFTTT içerisinde olan işlemleri tamamladıktan sonra kişiye özel olan API Key sistem içerisinden alınır ve main.py dosyası içerisindeki koda API KEY adlı yere yapıştırılır. 

    `'https://maker.ifttt.com/trigger/Event name /with/key/API KEY',`


Düşme gerçekleştiğinde gönderilen e-mail. Konum bilgisi link olarak gönderilmektedir. Detaylı kod açıklamasına [Yazılım Adımları](https://github.com/ozgepek/IoT-ve-GPS-destekli-Dusme-Tespit-ve-Bildirim-Sistemi/wiki/IoT-ve-GPS-destekli-Dusme-Tespit-ve-Bildirim-Sistemi-Yaz%C4%B1l%C4%B1m-Ad%C4%B1mlar%C4%B1) sayfasından ulaşabilirsiniz

![image](https://github.com/ozgepek/IoT-ve-GPS-destekli-Dusme-Tespit-ve-Bildirim-Sistemi/assets/83868162/0d2d4702-72e7-4edf-98b9-cadeb02184f8)






