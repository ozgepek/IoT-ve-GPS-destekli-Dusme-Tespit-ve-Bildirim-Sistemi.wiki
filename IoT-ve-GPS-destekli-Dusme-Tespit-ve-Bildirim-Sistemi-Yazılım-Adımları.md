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
* `def getGPS(gpsModule):`
*     `global statusGPS, counterGPS`
*     
*     `timeout = utime.time() + 8`
*     `start_time = utime.time()`
*     
*     `while counterGPS <=  20:   `
*         
*         `counterGPS = counterGPS + 1 `
*         
*         `if gpsModule.any():`
*             `line = gpsModule.readline()`
*             `parts = line.split(b',')`
*             
*             `statusGPS = False`
*             
*             `if len(parts) == 15 and parts[0] == b'$GPGGA':`
*                 `fix = parts[6]`
*                 `if fix == b'0':`
*                     `continue`
*                 
*                 `latitude = convertToDegree(parts[2], parts[3])`
*                 `longitude = convertToDegree(parts[4], parts[5])`
*                 `satellites = parts[7].decode()`
*                 `GPStime = parts[1][0:2].decode() + ":" + parts[1][2:4].decode() + ":" + parts[1][4:6].decode()`
*                 
*                 `x = [latitude,longitude] `
*                 `print(x)`
*                 `return x`

*         
*         `if utime.time() - start_time > 1:`
*             `start_time = utime.time()`
*             `gpsModule.write(b"$PMTK220,100*2F\r\n")  # Set update rate to 10Hz`
*         
*         `utime.sleep_ms(100)`
*         
*         `if counterGPS >= 21:`
*             `counterGPS = 0`
*                 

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


    