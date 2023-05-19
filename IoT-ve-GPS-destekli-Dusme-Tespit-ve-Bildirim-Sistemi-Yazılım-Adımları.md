# Proje kütüphaneleri

* `from PiicoDev_MPU6050 import PiicoDev_MPU6050` MPU6050 için gerekli olan kütüphanedir
* `from PiicoDev_Unified import sleep_ms`         MPU6050 için gerekli olan kütüphanedir
* `import time`
* `import network`                                Wifi bağlantısı için gerekli olan kütüphanedir
* `import urequests`
* `from machine import Pin, UART`                 GPS UART bağlantısı için gerekli olan kütüphanedir
* `import utime`                                
* `from math import sqrt`                         Açı değişimini tespit edebilmek için kullanılan matematiksel fonksiyon için gerekli olan kütüphanedir

# Trigger ve counter ayarları
* `motion = PiicoDev_MPU6050()`
* `fall = False`
* `trigger1 = False`
* `trigger2 = False`
* `trigger3 = False`
* `trigger1count = 0`
* `trigger2count = 0`
* `trigger3count = 0`
* `angleChange = 0`
* `statusGPS = True`

* `gpsModule = UART(1, baudrate=9600, tx=Pin(4), rx=Pin(5))`   GPS in UART pinleri ve baudrate ayarı yapılır

* `TIMEOUT = False`
* `FIX_STATUS = False`
* `counterGPS = 0`

# İnternet bağlantısı
* `wlan = network.WLAN(network.STA_IF)`               WLAN modülünü İstasyon (Station) modunda çalışacak şekilde yapılandırır. cihazın bir kablosuz ağa (router'a) bağlanmasını sağlar.
* `wlan.active(True)`
* `wlan.connect("wifi adı","wifi şifresi")`           Bağlantı için gerekli olan wifi adı ve şifresi girilir
* `time.sleep(5)`
* `print(wlan.isconnected())`                         İnternet bağlantısı gerçekleştiğinde seri porta True mesajı gönderir

# IFTTT bağlantısı
* `url = "https://www.google.com/maps/search/?api=1&query=" `   Konum bilgisi e posta ya link şeklinde gönderilecektir google maps linki değişten olarak atandı
* `def mesaj_gonder():`                                         Mesaj gönder fonksiyonu oluşturuluyor
*     
*     `gps_readings = {'value1':url}`                           Value 1 url adresimizdir 

*     `request_headers = {'Content-Type': 'application/json'}`   Bu aşamada IFTTT sitesindeki yönlendirme takip edilmiştir
*     `request = urequests.post(`
*     `'https://maker.ifttt.com/trigger/Event Name/with/key/API KEY',` IFTTT sisteminden aldığımız Event name ve API key bu kod içerisine yerleştirilir
*     `json=gps_readings,`
*     `headers=request_headers)`
*     `print("mesaj gönderildi")`

# GPS ile konum tespiti 
* `def getGPS(gpsModule):`                                           Sonradan çağırabilmek için GPS fonksiyonu oluşturulmaktadır
*     `global statusGPS, counterGPS`                                 Değişkenler global olarak tanımlandı
*     `timeout = utime.time() + 8`                                   8 saniye ekleyerek zaman aşımı süresini belirler
*     `start_time = utime.time()`    
*     `while counterGPS <=  20:`                                     GPS 20 adımın sonunda bulunamazsa sistem konum olmadan düşme bildirimi gönderecek 
*         `counterGPS = counterGPS + 1 `               
*         `if gpsModule.any():`                                      GPS den gelen verilerin kontrolü sağlanır
*             `line = gpsModule.readline()`                          GPS modülünden bir satır veriyi okur ve line adlı bir değişkene atar. 
*             `parts = line.split(b',')`                             Bu satır, line değişkenindeki veriyi virgül karakterine göre ayırır ve parts adlı bir liste oluşturur.
*             `statusGPS = False`                                    Bu değişken, GPS modülünün durumunu temsil eder ve başlangıçta False olarak ayarlanır.
*             `if len(parts) == 15 and parts[0] == b'$GPGGA':`       parts listesinin uzunluğunun 15 olduğunu ve parts listesinin ilk öğesinin b'$GPGGA' olduğunu kontrol eder.
*                 `fix = parts[6]`                                   parts[6] öğesi, GPS verilerindeki düzeltme durumunu temsil eder. 
*                 `if fix == b'0':`                                  Eğer düzeltme durumu "0" ise (yani düzeltilmiş konum bilgisi yoksa), 
*                     `continue`                                     döngünün bir sonraki adıma atlamasını sağlar
*                 `latitude = convertToDegree(parts[2], parts[3])`   Bu satırlar, GPS modülünden alınan enlem 
*                 `longitude = convertToDegree(parts[4], parts[5])`  boylam verilerini derece cinsinden temsil eden latitude ve longitude değişkenlerine dönüştürür.
*                 `satellites = parts[7].decode()`                   GPS verilerindeki uydu sayısını (satellites) temsil eder
*                 `GPStime = parts[1][0:2].decode() + ":" + parts[1][2:4].decode() + ":" + parts[1][4:6].decode()`     GPS zamanını (GPStime) çıkarır             
*                 `x = [latitude,longitude] `                        enlem ve boylam verileri ile dizi oluşturulur
*                 `print(x)`                                         shell e veriler yazdırılır
*                 `return x`
*         `if utime.time() - start_time > 1:`                                      GPS verilerini periyodik olarak okuyan  bir döngüyü 
*             `start_time = utime.time()`                                          ve GPS verilerini işleyen bir fonksiyonu içerir.
*             `gpsModule.write(b"$PMTK220,100*2F\r\n")  # Set update rate to 10Hz` GPS modülünün 10Hz (10 kez saniyede) güncellenmesini sağlar      
*         `utime.sleep_ms(100)`       
*         `if counterGPS >= 21:`                                               belirli bir aralıkta tekrarlanan işlemleri kontrol etmek için kullanılır.
*             `counterGPS = 0`   
Bu fonksiyon, GPS verilerindeki derece cinsinden enlem ve boylam değerlerini dönüştürmek için kullanılır. raw_degrees ve direction parametreleri alır. Enlem veya boylamın ham değerini alır ve onu derece ve dakika birimi olarak ayrıştırır. Gerekli dönüşümleri yaparak sonuçları converted değişkenine atar. Eğer yön (kuzey veya doğu) güney veya batı ise, sonucu negatif yapar. Sonuç, ondalık noktadan sonra 6 basamağa formatlanır ve döndürülür.
         
* `def convertToDegree(raw_degrees, direction):`
*     `raw_float = float(raw_degrees)`
*     `degrees = int(raw_float / 100)`
*     `minutes = (raw_float % 100) / 60.0`
*     `converted = degrees + minutes`
*     
*     `if direction == b'S' or direction == b'W':`
*         `converted = -converted`
*     
*     `converted = "{0:.6f}".format(converted)`
*     `return converted`

# Düşme Tespiti

* `while True:`
*     
*    
*     `accel = motion.read_accel_data() # [ms^-2]`
*     `aX = accel["x"]`                                Kütüphaneden x açısı çekilir
*     `aY = accel["y"]`                                Kütüphaneden y açısı çekilir
*     `aZ = accel["z"]`                                Kütüphaneden z açısı çekilir
*     
*     `gyro = motion.read_gyro_data()   # [deg/s]`
*     `gX = gyro["x"]`                                Kütüphaneden x eksenindeki gyro çekilir
*     `gY = gyro["y"]`                                Kütüphaneden y eksenindeki gyro çekilir
*     `gZ = gyro["z"]`                                Kütüphaneden z eksenindeki gyro çekilir
* `Amp=motion.read_accel_abs(False)`
*     `print(Amp)`
*     `if Amp <= 4 Amp=motion.read_accel_abs(False)`
*     `print(Amp)`
*     `if Amp <= 4 and not trigger2:`
*         `trigger1 = True`
*         `print("TRIGGER 1 AKTİF")`

*     `if trigger1:`
*         `trigger1count += 1`
*         `if Amp >= 12:`
*             `trigger2 = True`
*             `trigger1 = False`
*             `trigger1count = 0`
*             `print("TRIGGER 2 AKTİF")`

*     `if trigger2:`
*         `trigger2count += 1`
*         `ozge = motion.read_gyro_data()`
*         `angleChange=sqrt(ozge['x']**2+ozge['y']**2+ozge['z']**2)`
*         `if 30 <= angleChange <= 400:`
*             `trigger3 = True`
*             `trigger2 = False`
*             `trigger2count = 0`
*             `print(angleChange)`
*             `print("TRIGGER 3 AKTİF")`

*     `if trigger3:`
*         `trigger3count += 1`
*         `if trigger3count >= 10:`
*             `ozge = motion.read_gyro_data()`
*             `angleChange=sqrt(ozge['x']**2+ozge['y']**2+ozge['z']**2)`
*          
*             `print(angleChange)`
*             `if 0 <= angleChange <= 11:`
*                 `fall = True`
*                 `trigger3 = False`
*                 `trigger3count = 0`
*                 `print(angleChange)`
*             `else:`
*                 `trigger3 = False`
*                 `trigger3count = 0`
*                 `print("TRIGGER 3 KAPATILDI")`

*     `if fall:`
*         `print("DUSME GERCEKLESTI")`
*         `fall = False`
*         
*         `fallGPS = getGPS(gpsModule)`
*         `print(fallGPS)`
*         `url = "https://www.google.com/maps/search/?api=1&query=" + str(fallGPS[0]) + '+' + str(fallGPS[1])`
*         `mesaj_gonder()`
*         `statusGPS = True`

*     `if trigger2count >= 6:`
*         `trigger2 = False`
*         `trigger2count = 0`
*         

*     `if trigger1count >= 6:`
*         `trigger1 = False`
*         `trigger1count = 0`
*         
*     
*     `sleep_ms(100)and not trigger2:`
*         `trigger1 = True`
*         `print("TRIGGER 1 AKTİF")`

*     `if trigger1:`
*         `trigger1count += 1`
*         `if Amp >= 12:`
*             `trigger2 = True`
*             `trigger1 = False`
*             `trigger1count = 0`
*             `print("TRIGGER 2 AKTİF")`

*     `if trigger2:`
*         `trigger2count += 1`
*         `ozge = motion.read_gyro_data()`
*         `angleChange=sqrt(ozge['x']**2+ozge['y']**2+ozge['z']**2)`
*         `if 30 <= angleChange <= 400:`
*             `trigger3 = True`
*             `trigger2 = False`
*             `trigger2count = 0`
*             `print(angleChange)`
*             `print("TRIGGER 3 AKTİF")`

*     `if trigger3:`
*         `trigger3count += 1`
*         `if trigger3count >= 10:`
*             `ozge = motion.read_gyro_data()`
*             `angleChange=sqrt(ozge['x']**2+ozge['y']**2+ozge['z']**2)`
*          
*             `print(angleChange)`
*             `if 0 <= angleChange <= 11:`
*                 `fall = True`
*                 `trigger3 = False`
*                 `trigger3count = 0`
*                 `print(angleChange)`
*             `else:`
*                 `trigger3 = False`
*                 `trigger3count = 0`
*                 `print("TRIGGER 3 KAPATILDI")`

*     `if fall:`
*         `print("DUSME GERCEKLESTI")`
*         `fall = False`
*         
*         `fallGPS = getGPS(gpsModule)`
*         `print(fallGPS)`
*         `url = "https://www.google.com/maps/search/?api=1&query=" + str(fallGPS[0]) + '+' + str(fallGPS[1])`
*         `mesaj_gonder()`
*         `statusGPS = True`

*     `if trigger2count >= 6:`
*         `trigger2 = False`
*         `trigger2count = 0`
*         

*     `if trigger1count >= 6:`
*         `trigger1 = False`
*         `trigger1count = 0`
*         
*     
*     `sleep_ms(100)`


    