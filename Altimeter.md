# Introduction
Altimeter documentation goes here.

# Setup Notes
1. sudo apt-get install -y python-smbus
2. sudo apt-get install -y i2c-tools
3. sudo raspi-config
```python
import smbus
import time
bus = smbus.SMBus(0)
address = 0x60

def bearing255():
        bear = bus.read_byte_data(address, 1)
        return bear

def bearing3599():
        bear1 = bus.read_byte_data(address, 2)
        bear2 = bus.read_byte_data(address, 3)
        bear = (bear1 << 8) + bear2
        bear = bear/10.0
        return bear

while True:
        bearing = bearing3599()     #this returns the value to 1 decimal place in degrees. 
        bear255 = bearing255()      #this returns the value as a byte between 0 and 255. 
        print bearing
        print bear255
        time.sleep(1)
```

# References
1. [DataSheet](https://cdn-shop.adafruit.com/datasheets/1893_datasheet.pdf)
1. [MPL3115A2 - I2C Barometric Pressure/Altitude/Temperature Sensor](https://www.adafruit.com/product/1893)
1. [Configuring I2C | Adafruit](https://learn.adafruit.com/adafruits-raspberry-pi-lesson-4-gpio-setup/configuring-i2c)
1. [Pi Code | Adafruit](https://learn.adafruit.com/adafruits-raspberry-pi-lesson-4-gpio-setup/adafruit-pi-code)
1. [CircuitPython](https://learn.adafruit.com/using-mpl3115a2-with-circuitpython/circuitpython)
1. [Using MPL3115A2 with CircuitPython](https://learn.adafruit.com/using-mpl3115a2-with-circuitpython/overview)