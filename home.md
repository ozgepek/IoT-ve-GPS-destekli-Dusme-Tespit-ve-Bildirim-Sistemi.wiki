# **IoT and GPS-Supported Fall Detection and Notification System Project Steps**
# **Project Summary**

The IoT and GPS-Supported Fall Detection and Notification System is a project developed with the aim of protecting human life. The system operates through the combination of an accelerometer and GPS technology. The accelerometer instantly detects falls, while GPS determines the exact location of the incident. In this way, serious accidents and tragedies such as fatalities can be prevented. With real-time alerts, user safety is ensured and emergency response is accelerated. It provides a major safety measure, especially for elderly individuals, athletes, workers in high-risk jobs, and people prone to falling. By integrating technology and innovation, the IoT and GPS-Supported Fall Detection and Notification System enables people to move with confidence while relieving their loved ones of unnecessary worry. 

# **System Hardware**

## [Raspberry Pi Pico W](https://www.raspberrypi.com/documentation/microcontrollers/raspberry-pi-pico.html#raspberry-pi-pico-w)

Within the scope of the project, the [Raspberry Pi Pico W](https://www.raspberrypi.com/documentation/microcontrollers/raspberry-pi-pico.html#raspberry-pi-pico-w) will be used. It features a dual-core Arm Cortex M0+ processor, 133 MHz clock frequency, 264 KB RAM, 2 MB of internal flash memory, 2.4 GHz 802.11b/g/n Wi-Fi connectivity, Bluetooth 4.2, and Bluetooth Low Energy. Its closest alternatives in terms of price are [Arduino Nano](https://www.arduino.cc/en/uploads/Main/ArduinoNanoManual23.pdf),[STM32F103C](https://www.st.com/resource/en/datasheet/stm32f103cb.pdf), and [Raspberry Pi Pico](https://www.raspberrypi.com/documentation/microcontrollers/raspberry-pi-pico.html#raspberry-pi-pico) .The Arduino Nano does not have an ARM-based core, which makes it less costly but not a suitable option for wearable technologies. Both the Raspberry Pi Pico and STM32F103C feature ARM-based processors, making them suitable for wearable technologies. However, they do not have built-in Bluetooth or Wi-Fi support, requiring external modules, which increases costs. For this reason, they were not preferred for an IoT-based system. The Raspberry Pi Pico W has very compact dimensions of 51 mm x 21 mm x 3.5 mm, and it includes a 26-pin GPIO header, 3 analog inputs, 2 UART interfaces, 2 I2C interfaces, 2 SPI interfaces, and 16 PWM channels. Thanks to its ARM-based processor, small size, built-in Wi-Fi module, sufficient pin count, and memory capacity, the Raspberry Pi Pico W is an affordable development board that incorporates all the necessary features for the IoT and GPS-Supported Fall Detection and Notification System project.

![image](https://github.com/ozgepek/IoT-ve-GPS-destekli-Dusme-Tespit-ve-Bildirim-Sistemi/assets/83868162/8b7e9bc0-eb1e-4624-8910-5ebf264aa67d)


## [MPU 6050 Angle-Acceleration Sensor](https://invensense.tdk.com/wp-content/uploads/2015/02/MPU-6000-Datasheet1.pdf)
In the IoT and GPS-Supported Fall Detection and Notification System, the angle at which a person falls will be detected using an accelerometer sensor. The MPU6050 is an IMU (Inertial Measurement Unit) sensor that includes both a gyroscope for measuring angular velocity and an accelerometer capable of measuring across 3 axes (x, y, z). It offers 16-bit resolution, acceleration measurement ranges of ±2g, ±4g, ±8g, ±16g, and angular velocity measurement ranges of ±250, ±500, ±1000, ±2000 degrees per second. It supports I2C and SPI communication protocols, with an error margin of ±0.5%

![image](https://github.com/ozgepek/IoT-ve-GPS-destekli-Dusme-Tespit-ve-Bildirim-Sistemi/assets/83868162/84050a2d-cb85-44af-a54a-a199e91a07ef)


## [NEO7M GPS](https://content.u-blox.com/sites/default/files/products/documents/NEO-7_DataSheet_%28UBX-13003830%29.pdf)
In the IoT and GPS-Supported Fall Detection and Notification System, the location of a person’s fall will be determined using GPS. The NEO-7M GPS module offers 2.5-meter accuracy and supports 56 channels. It is compatible with GLONASS (the Russian navigation system) and uses the UART communication protocol. It is widely available on the market and is a low-cost solution.

![image](https://github.com/ozgepek/IoT-ve-GPS-destekli-Dusme-Tespit-ve-Bildirim-Sistemi/assets/83868162/268b922c-c963-49fd-ac81-0cf1cce68d24)

## Block Diagram of the IoT and GPS-Supported Detection and Notification System
![image](https://github.com/ozgepek/IoT-ve-GPS-destekli-Dusme-Tespit-ve-Bildirim-Sistemi/assets/83868162/a8c92b28-a401-49db-bf2f-3752107f5b46)

## IoT and GPS-Supported Detection and Notification System Pin Connections
![image](https://github.com/ozgepek/IoT-ve-GPS-destekli-Dusme-Tespit-ve-Bildirim-Sistemi/assets/83868162/32217674-f084-4120-99d2-bca9ac2bc68c)

# Raspberry Pi Pico W System Setup

Before first use, the Raspberry Pi Pico W does not come with any pre-installed firmware. To program the Pico, the user must first create or [download](https://github.com/ozgepek/IoT-ve-GPS-destekli-Dusme-Tespit-ve-Bildirim-Sistemi/blob/main/rp2-pico-w-20230421-unstable-v1.19.1-1018-gec1eeccab.uf2)
a firmware file. This firmware file needs to be transferred to the Pico’s memory. To perform this process, the Pico is connected to the computer via USB. During the file transfer, the Pico must be in “boot” mode. To enter boot mode, the user must press and hold the BOOTSEL button on the Pico. This puts the Pico into firmware upload mode, allowing the computer to access its internal memory. Once the file transfer is complete, the BOOTSEL button is released, and the Pico switches back to normal operation mode. At this point, the Pico begins to run the firmware that was written to its memory and executes the specified program. This method ensures programmability and flexibility of the Raspberry Pi Pico. Users can create customized firmware for different projects and program the Pico according to their specific needs.

1- Hold down the BOOTSEL button while connecting the Pico to the computer.


![image](https://github.com/ozgepek/IoT-ve-GPS-destekli-Dusme-Tespit-ve-Bildirim-Sistemi/assets/83868162/d2e0a843-edc4-4276-9f65-eae827c0554e)


2- When the Pico is connected to the computer, the folder shown in the image below will open. Drag and drop the firmware you have downloaded or created into this folder.


![image](https://github.com/ozgepek/IoT-ve-GPS-destekli-Dusme-Tespit-ve-Bildirim-Sistemi/assets/83868162/b58a1f67-84d1-406a-ac53-a9f0ec7644c0)


3- Once the firmware is placed into the folder as shown in the image, the system will automatically close, and the Pico will be ready for programming.


![image](https://github.com/ozgepek/IoT-ve-GPS-destekli-Dusme-Tespit-ve-Bildirim-Sistemi/assets/83868162/f4ac0d5a-5043-4f8a-b0c4-41bbb1197cf7)

# System Software

The system software has been developed in Python. [Thonny IDE](https://thonny.org/) was used as the development environment. After installing Thonny IDE and launching it, the interface appears as shown below. On the left side, the Files tab can be opened. This tab contains the codes that we have downloaded or created.
 

![image](https://github.com/ozgepek/IoT-ve-GPS-destekli-Dusme-Tespit-ve-Bildirim-Sistemi/assets/83868162/9615b50d-252f-43ed-a3a5-9a3deebd43f4)


Before performing any upload process, we need to introduce our Pico to the system. At this stage, go to the Run menu and click on Configure interpreter. In the Options window that opens, select the processor you will use (Raspberry Pi Pico) and the port it is connected to. By clicking OK, the setup is completed.


![image](https://github.com/ozgepek/IoT-ve-GPS-destekli-Dusme-Tespit-ve-Bildirim-Sistemi/assets/83868162/545cdd9d-e0b3-491b-b0c2-906042d3a46e)


From the Files tab on the left side, right-click on the code you want to run, then select Upload to and load it into your Raspberry Pi Pico. At this stage, the libraries [PiicoDev_MPU6050.py](https://github.com/ozgepek/IoT-ve-GPS-destekli-Dusme-Tespit-ve-Bildirim-Sistemi/blob/main/PiicoDev_MPU6050.py) and [PiicoDev_Unified.py](https://github.com/ozgepek/IoT-ve-GPS-destekli-Dusme-Tespit-ve-Bildirim-Sistemi/blob/main/PiicoDev_Unified.py), as well as the main code [main.py](https://github.com/ozgepek/IoT-ve-GPS-destekli-Dusme-Tespit-ve-Bildirim-Sistemi/blob/main/main.py), must be uploaded to the Pico. After this step, open main.py and click the Run (F5) button at the top to execute the software.


![image](https://github.com/ozgepek/IoT-ve-GPS-destekli-Dusme-Tespit-ve-Bildirim-Sistemi/assets/83868162/3b5cbed6-5eff-4494-9162-e2b1c76dcc99)

## Software Working Principle

The system consists of three conditions. In the first condition, the device checks acceleration; if there is acceleration above a certain value (greater than 12, 3g), it moves to the second condition and in the second condition it checks the angle change. The system has defined lower and upper limits for angle change (30–40 (80–100)); if an angle change occurs within this range, it moves to the third condition. In the third condition, it again checks the angle change because the person is now on the ground, and a very large angle change is not expected, the direction should remain the same. If the angle change is within the specified range, the system definitely accepts the fall and sends an email including GPS data.

![image](https://github.com/ozgepek/IoT-ve-GPS-destekli-Dusme-Tespit-ve-Bildirim-Sistemi/assets/83868162/1969eee7-19ad-4a45-aff1-ed6e03d1846c)
![image](https://github.com/ozgepek/IoT-ve-GPS-destekli-Dusme-Tespit-ve-Bildirim-Sistemi/assets/83868162/bdabb32d-50c1-4320-b38d-58a2e9abf9bc)

## Sending Email via Wi-Fi
Connecting to the internet with the Raspberry Pi Pico W is quite simple. With its built-in Wi-Fi module, you can establish a Wi-Fi connection with just a few lines of code, without the need for any external components.

`wlan = network.WLAN(network.STA_IF)`

`wlan.active(True)`

`wlan.connect("wifi adı","wifi şifresi")`

`time.sleep(5)`

`print(wlan.isconnected())`

## [IFTTT](https://ifttt.com/explore)
IFTTT, short for “If This, Then That,” is an online service that enables connections between different web applications and services, allowing automated tasks to be carried out. In this system, email notifications to users are provided through this platform. IFTTT allows users to create triggers and actions between different platforms. Trigger events refer to actions initiated when a specific condition is met, while action events are the responses executed once the trigger occurs. In the fall detection system, the detection of a fall is used as the trigger.

1- Go to the IFTTT website and create an account, then click the Create button on the left side.


![image](https://github.com/ozgepek/IoT-ve-GPS-destekli-Dusme-Tespit-ve-Bildirim-Sistemi/assets/83868162/b745859f-c053-48ba-8fda-2c4dd693ef65)


2- After clicking the Create button, the options If This, Then That will appear as shown below. As the first step, select the If This option.


![image](https://github.com/ozgepek/IoT-ve-GPS-destekli-Dusme-Tespit-ve-Bildirim-Sistemi/assets/83868162/8e9dbc5d-2a36-460e-8b58-fcf28a000d42)


3- After selecting the If This option, the site will ask you to choose a service. For this project, [Webhooks](https://en.wikipedia.org/wiki/Webhook)
 was used.


![image](https://github.com/ozgepek/IoT-ve-GPS-destekli-Dusme-Tespit-ve-Bildirim-Sistemi/assets/83868162/988df270-bf11-47fc-9883-848ecced23e9)


4- Within Webhooks, two options are offered. Here, the Receive a web request option is sufficient for the system.


![image](https://github.com/ozgepek/IoT-ve-GPS-destekli-Dusme-Tespit-ve-Bildirim-Sistemi/assets/83868162/ba09427b-d6a2-4eb5-aa94-c0076f3e8c58)


5- After selecting the Receive a web request option, the system asks us to enter an Event Name. This name will be used in the code section of our embedded system.

 `'https://maker.ifttt.com/trigger/Event name /with/key/API KEY',`


![image](https://github.com/ozgepek/IoT-ve-GPS-destekli-Dusme-Tespit-ve-Bildirim-Sistemi/assets/83868162/6c0eee92-cd25-4623-a687-f12642f5fd40)


6- After completing the If part, proceed to the Then That option.


![image](https://github.com/ozgepek/IoT-ve-GPS-destekli-Dusme-Tespit-ve-Bildirim-Sistemi/assets/83868162/609eb9f4-1f14-494b-8e72-31589fbb22aa)


7- At this stage, the system asks us to select a web service. Since Gmail will be used for communication in the system, Gmail has been chosen as the web service.


![image](https://github.com/ozgepek/IoT-ve-GPS-destekli-Dusme-Tespit-ve-Bildirim-Sistemi/assets/83868162/939d5c72-0d9b-48c4-b971-084b505935ef)


8-  After selecting Gmail as the web service, choose the Send an email option on the page that appears.


![image](https://github.com/ozgepek/IoT-ve-GPS-destekli-Dusme-Tespit-ve-Bildirim-Sistemi/assets/83868162/71361841-5935-4c66-a791-9b2b1c6204cd)


9-  At this final stage, enter the sender and recipient email addresses on the page that opens. Then, add the necessary explanations in the Body section, and in the Extra data section, delete all values except Value1. After this, the system is ready to send emails.


![image](https://github.com/ozgepek/IoT-ve-GPS-destekli-Dusme-Tespit-ve-Bildirim-Sistemi/assets/83868162/69ab093b-0b91-4067-a2fa-ff46a6495a71)


After completing the processes in IFTTT, the user-specific API Key is obtained from the system and pasted into the code inside the main.py file where it says API KEY.

    `'https://maker.ifttt.com/trigger/Event name /with/key/API KEY',`


The location information is sent as a link. For this, the real-time latitude and longitude data obtained from the GPS are appended to the Google Maps link.  

`url = "https://www.google.com/maps/search/?api=1&query=" + str(fallGPS[0]) + '+' + str(fallGPS[1])`

After all these steps, the system will be ready to operate. When the user falls, an email is sent to their address. This email states that the user has fallen and includes a location link which, when clicked, directly shows the person’s position on Google Maps.

![giphy](https://github.com/ozgepek/IoT-ve-GPS-destekli-Dusme-Tespit-ve-Bildirim-Sistemi/assets/83868162/25c72419-8fd9-458e-a170-bca689789c07) 

![image](https://github.com/ozgepek/IoT-ve-GPS-destekli-Dusme-Tespit-ve-Bildirim-Sistemi/assets/83868162/0d2d4702-72e7-4edf-98b9-cadeb02184f8)

# Things to Consider When Using GPS
1. The 7M GPS module has two LEDs: one red and one green. The red LED lights up when the GPS is powered, while the green LED lights up when the GPS locks onto a satellite signal.
2. You may not be able to receive a GPS signal indoors, or even when the weather is cloudy.
3. After the system is started, you may need to wait for a while to get a GPS signal, depending on your location.
4. If the green LED on the GPS is blinking, you should definitely be able to see the location on the serial port screen.
5. For location accuracy, the number of satellites the GPS connects to is very important. If it connects to only two or three satellites, your location may appear a few meters off.


![giphy](https://github.com/ozgepek/IoT-ve-GPS-destekli-Dusme-Tespit-ve-Bildirim-Sistemi/assets/83868162/6d8e33da-1188-40d6-9916-538646be42f0)


# Düşme Tespit Sistemi Test Edilirken Dikkat Edilmesi Gerekenler
1. Projeyi bir kol saatine entegre ettiğimizi düşünelim kolunuzu bir yerlere çarptığınızda veya hareket ettirdiğinizde düşme algılandı diye sahte bir mesaj göndermemesi için sistemin eşik düzeyleri sadece düşmeyi algılayabilecek düzeyde ayarlanmıştır bundan dolayı sistemi board üzerinde test etmek istediğinizde güçlü bir şekilde açıları değişebilecek konumda sistemi düşürmeniz gerekmektedir. 
2. Sistemi test etmek için yere attığınızda özellikle GPS alıcısının antenine dikkat ediniz mümkünse hareket etmeyecek şekilde sabitleyiniz aksi takdirde antenin kablosu kopabilir ve GPS sinyali alınmayabilir. 

# Things to Consider When Testing the Fall Detection System
##  Project Libraries

* `from PiicoDev_MPU6050 import PiicoDev_MPU6050` MPU6050 için gerekli olan kütüphanedir
* `from PiicoDev_Unified import sleep_ms`         MPU6050 için gerekli olan kütüphanedir
* `import time`                                   time modülünü içe aktarır, programı belirli bir süre bekletmek için kullanılır
* `import network`                                Wifi bağlantısı için gerekli olan kütüphanedir
* `import urequests`                              HTTP istekleri göndermek için kullanılan urequests modülünü içe aktarır.
* `from machine import Pin, UART`                 GPS UART bağlantısı için gerekli olan kütüphanedir
* `import utime`                                  Gps için gerekli olan zaman modülünü içeri aktarır
* `from math import sqrt`                         Açı değişimini tespit edebilmek için kullanılan matematiksel fonksiyon için gerekli olan kütüphanedir

##  Trigger ve counter ayarları
* `motion = PiicoDev_MPU6050()`
* `fall = False`                                 Başlangıçta düşme durumunu yok olarak kabul ediyoruz
* `trigger1 = False`                             Trigger 1 başlangıçta false olarak ayarlanır
* `trigger2 = False`                             Trigger 2 başlangıçta false olarak ayarlanır
* `trigger3 = False`                             Trigger 3 başlangıçta false olarak ayarlanır
* `trigger1count = 0`
* `trigger2count = 0`
* `trigger3count = 0`
* `angleChange = 0`
* `statusGPS = True`                             Değişkenin başlangıçta GPS durumunun aktif olduğunu veya GPS sinyalinin alındığını ifade eder.

* `gpsModule = UART(1, baudrate=9600, tx=Pin(4), rx=Pin(5))`   GPS in UART pinleri ve baudrate ayarı yapılır

* `TIMEOUT = False`                             Zaman aşımı durumunun başlangıçta olmadığını veya zaman aşımının gerçekleşmediğini ifade eder.
* `FIX_STATUS = False`                          Başlangıçta düzeltme durumunun olmadığını veya düzeltmenin gerçekleşmediğini ifade eder.
* `counterGPS = 0`                              21 denemenin sonunda GPS sinyali alınamazsa konum olmadan düşme maili atılacaktır. Bu işlem için gerekli olan counterın başlangıç değeri 0 olarak atanmıştır 

##  İnternet bağlantısı
* `wlan = network.WLAN(network.STA_IF)`               WLAN modülünü İstasyon (Station) modunda çalışacak şekilde yapılandırır. cihazın bir kablosuz ağa (router'a) bağlanmasını sağlar.
* `wlan.active(True)`                                 wifi bağlantısını etkinleştirmek için kullanılır
* `wlan.connect("wifi adı","wifi şifresi")`           Bağlantı için gerekli olan wifi adı ve şifresi girilir
* `time.sleep(5)`
* `print(wlan.isconnected())`                         İnternet bağlantısı gerçekleştiğinde seri porta True mesajı gönderir

##  IFTTT bağlantısı
* `url = "https://www.google.com/maps/search/?api=1&query=" `   Konum bilgisi e posta ya link şeklinde gönderilecektir google maps linki değişten olarak atandı
* `def mesaj_gonder():`                                         Mesaj gönder fonksiyonu oluşturuluyor

Bu aşamada IFTTT sitesindeki yönlendirme takip edilmiştir    

* `gps_readings = {'value1':url}`                           Value 1 url adresimizdir 
* `request_headers = {'Content-Type': 'application/json'}`  HTTP isteği sırasında kullanılacak başlık bilgilerini tanımlar 
* `request = urequests.post(`                               HTTP POST isteği göndermek için kullanılır
* `'https://maker.ifttt.com/trigger/Event Name/with/key/API KEY',` IFTTT sisteminden aldığımız Event name ve API key bu kod içerisine yerleştirilir
* `json=gps_readings,`                                    gps_readings değişkeninin JSON (JavaScript Object Notation) formatına dönüştürülmesini sağlar ve oluşturulan JSON verisini json adında bir değişkene atar.
* `headers=request_headers)`                            HTTP isteği sırasında isteğe özel başlık bilgilerini belirtmek için kullanılan bir parametredir.
* `print("mesaj gönderildi")`

##  GPS ile konum tespiti 
* `def getGPS(gpsModule):`                                       Sonradan çağırabilmek için GPS fonksiyonu oluşturulmaktadır

* `global statusGPS, counterGPS`                                 Değişkenler global olarak tanımlandı

* `timeout = utime.time() + 8`                                   8 saniye ekleyerek zaman aşımı süresini belirler

* `start_time = utime.time()`    

* `while counterGPS <=  20:`                                   GPS 20 adımın sonunda bulunamazsa sistem konum olmadan düşme bildirimi gönderecek 
                                   
* `counterGPS = counterGPS + 1 `                            Bağlantı denetleme sayacı 1 arttırılır
* `if gpsModule.any():`                                     GPS den gelen verilerin kontrolü sağlanır
* `line = gpsModule.readline()`                             GPS modülünden bir satır veriyi okur ve line adlı bir değişkene atar. 
* `parts = line.split(b',')`                                Bu satır, line değişkenindeki veriyi virgül karakterine göre ayırır ve parts adlı bir liste oluşturur.
* `statusGPS = False`                                    Bu değişken, GPS modülünün durumunu temsil eder ve başlangıçta False olarak ayarlanır.
* `if len(parts) == 15 and parts[0] == b'$GPGGA':`       parts listesinin uzunluğunun 15 olduğunu ve parts listesinin ilk öğesinin b'$GPGGA' olduğunu kontrol eder.
* `fix = parts[6]`                                   parts[6] öğesi, GPS verilerindeki düzeltme durumunu temsil eder. 
* `if fix == b'0':`                                  Eğer düzeltme durumu "0" ise (yani düzeltilmiş konum bilgisi yoksa), 
* `continue`                                     döngünün bir sonraki adıma atlamasını sağlar
* `latitude = convertToDegree(parts[2], parts[3])`   Bu satırlar, GPS modülünden alınan enlem 
* `longitude = convertToDegree(parts[4], parts[5])`  boylam verilerini derece cinsinden temsil eden latitude ve longitude değişkenlerine dönüştürür.
* `satellites = parts[7].decode()`                   GPS verilerindeki uydu sayısını (satellites) temsil eder
* `GPStime = parts[1][0:2].decode() + ":" + parts[1][2:4].decode() + ":" + parts[1][4:6].decode()`     GPS zamanını (GPStime) çıkarır             
* `x = [latitude,longitude] `                        enlem ve boylam verileri ile dizi oluşturulur
* `print(x)`                                         shell e veriler yazdırılır
* `return x`                                         x değişkenini döndür (enlem ve boylam)
* `if utime.time() - start_time > 1:`                                      GPS verilerini periyodik olarak okuyan  bir döngüyü 
* `start_time = utime.time()`                                          ve GPS verilerini işleyen bir fonksiyonu içerir.
* `gpsModule.write(b"$PMTK220,100*2F\r\n")  # Set update rate to 10Hz` GPS modülünün 10Hz (10 kez saniyede) güncellenmesini sağlar      
* `utime.sleep_ms(100)`       
* `if counterGPS >= 21:`                                               belirli bir aralıkta tekrarlanan işlemleri kontrol etmek için kullanılır.
* `counterGPS = 0`   

Bu fonksiyon, GPS verilerindeki derece cinsinden enlem ve boylam değerlerini dönüştürmek için kullanılır. raw_degrees ve direction parametreleri alır. Enlem veya boylamın ham değerini alır ve onu derece ve dakika birimi olarak ayrıştırır. Gerekli dönüşümleri yaparak sonuçları converted değişkenine atar. Eğer yön (kuzey veya doğu) güney veya batı ise, sonucu negatif yapar. Sonuç, ondalık noktadan sonra 6 basamağa formatlanır ve döndürülür.
         
* `def convertToDegree(raw_degrees, direction):`
* `raw_float = float(raw_degrees)`
* `degrees = int(raw_float / 100)`
* `minutes = (raw_float % 100) / 60.0`
* `converted = degrees + minutes`
*     
* `if direction == b'S' or direction == b'W':`
* `converted = -converted`    
* `converted = "{0:.6f}".format(converted)`
* `return converted`

##  Düşme Tespiti

* `while True:`
*     
*    
* `accel = motion.read_accel_data() # [ms^-2]`
* `aX = accel["x"]`                                Kütüphaneden x açısı çekilir
* `aY = accel["y"]`                                Kütüphaneden y açısı çekilir
* `aZ = accel["z"]`                                Kütüphaneden z açısı çekilir  
* `gyro = motion.read_gyro_data()   # [deg/s]`
* `gX = gyro["x"]`                                Kütüphaneden x eksenindeki gyro çekilir
* `gY = gyro["y"]`                                Kütüphaneden y eksenindeki gyro çekilir
* `gZ = gyro["z"]`                                Kütüphaneden z eksenindeki gyro çekilir
* `Amp=motion.read_accel_abs(False)`              ivmeölçerden anlık ivme değerini Amp değişkenine okur ve ekrana yazdırır.
* `print(Amp)`
* `if Amp <= 4 Amp=motion.read_accel_abs(False)`   Amp değerinin 4'ten küçük veya eşit olduğunu kontrol eder. Eğer bu koşul sağlanıyorsa, ivmeölçerden tekrar ivme değeri okunur ve ekrana yazdırılır.  
* `print(Amp)`
* `if Amp <= 4 and not trigger2:`          Bu satırlar, Amp değerinin 4'ten küçük veya eşit olduğunu ve trigger2 değişkeninin False olduğunu kontrol eder
* `trigger1 = True`                        Eğer bu koşullar sağlanıyorsa, trigger1 değişkenine True değeri atanır 
* `print("TRIGGER 1 AKTİF")`               TRIGGER 1 AKTİF" yazısı ekrana yazdırılır.

* `if trigger1:`
* `trigger1count += 1`                   trigger1 değişkeninin True olduğunu kontrol eder. Eğer bu koşul sağlanıyorsa, trigger1count değişkenini bir birim artırır.
* `if Amp >= 12:`                        Amp değerinin 12'den büyük veya eşit olduğunu kontrol eder. 
* `trigger2 = True`                      Eğer bu koşul sağlanıyorsa, trigger2 değişkenine True değeri atanır 
* `trigger1 = False`                     trigger1 değişkenine False değeri atanır
* `trigger1count = 0`                    
* `print("TRIGGER 2 AKTİF")`
* `if trigger2:`
* `trigger2count += 1`       
* `ozge = motion.read_gyro_data()`
* `angleChange=sqrt(ozge['x']**2+ozge['y']**2+ozge['z']**2)`    Açı değişimi yeniden hesaplanır
* `if 30 <= angleChange <= 400:`                                Açı değişimi belirtilen aralıktamı diye kontrol edilir
* `trigger3 = True`                                             Aralıkta ise trigger 3 açılır
* `trigger2 = False`                                            trigger2 kapatılır
* `trigger2count = 0`
* `print(angleChange)`
* `print("TRIGGER 3 AKTİF")`
* `if trigger3:`
* `trigger3count += 1`
* `if trigger3count >= 10:`                                    Trigger 3 sayacının ondan büyük olup olmadığını kontrol eder                         
* `ozge = motion.read_gyro_data()`
* `angleChange=sqrt(ozge['x']**2+ozge['y']**2+ozge['z']**2)`     Yeniden bir açı değişimi hesaplar
* `print(angleChange)`
* `if 0 <= angleChange <= 11:`                                   Açı değişimi belirtilen aralıkta mı kontrol eder
* `fall = True`                                                  Aralıkta ise düşme gerçekleşmiş olarak kabul eder
* `trigger3 = False`
* `trigger3count = 0`
* `print(angleChange)`
* `else:`                                                      Değilse trigger 3 kapanır
* `trigger3 = False`
* `trigger3count = 0`
* `print("TRIGGER 3 KAPATILDI")`
* `if fall:`
* `print("DUSME GERCEKLESTI")`
* `fall = False`        
* `fallGPS = getGPS(gpsModule)`                             Düşme gerçekleştiğinde GPS fonksiyonu çağrılır
* `print(fallGPS)`
* `url = "https://www.google.com/maps/search/?api=1&query=" + str(fallGPS[0]) + '+' + str(fallGPS[1])`  The latitude and longitude data received from the  GPS are in an array
* `mesaj_gonder()`                            0 enlem 1 boylamdı burada google maps linkine enlem ve boylam verileri eklendi
* `statusGPS = True`
* `if trigger2count >= 6:`
* `trigger2 = False`
* `trigger2count = 0`
* `if trigger1count >= 6:`
* `trigger1 = False`
*  `trigger1count = 0`  
* `sleep_ms(100)`

Download the main project code and libraries from the [code](https://github.com/ozgepek/IoT-ve-GPS-destekli-Dusme-Tespit-ve-Bildirim-Sistemi)
 section.