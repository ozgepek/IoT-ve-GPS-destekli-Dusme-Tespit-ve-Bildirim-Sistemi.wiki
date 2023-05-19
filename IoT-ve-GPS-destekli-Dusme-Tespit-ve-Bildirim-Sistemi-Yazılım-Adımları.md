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
wlan = network.WLAN(network.STA_IF)
wlan.active(True)                                 
wlan.connect("wifi adı","wifi şifresi")           Bağlantı için gerekli olan wifi adı ve şifresi girilir
time.sleep(5)
print(wlan.isconnected())                         İnternet bağlantısı gerçekleştiğinde seri porta True mesajı gönderir

