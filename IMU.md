# Introduction
IMU documentation goes here.
# Setup Notes
Instructions for setting up with circuit python are located below.
1. [Circuit Python Setup](https://learn.adafruit.com/adafruit-bno055-absolute-orientation-sensor/python-circuitpython)

## Install adafruit circuit python
`sudo pip3 install adafruit-circuitpython-bno055`

## Example program to run (pulled from adafruit's website):
```python
    import board
    import busio
    import adafruit_bno055
    i2c = busio.I2C(board.SCL, board.SDA)
    sensor = adafruit_bno055.BNO055(i2c)
    print('Temperature: {} degrees C'.format(sensor.temperature))
    print('Accelerometer: (m/s^2): {}'.format(sensor.acceleration))
    print('Magnetometer (microteslas): {}'.format(sensor.magnetic))
    print('Gyroscope (deg/sec): {}'.format(sensor.gyro))
    print('Euler angle: {}'.format(sensor.euler))
    print('Quaternion: {}'.format(sensor.quaternion))
    print('Linear acceleration (m/s^2): {}'.format(sensor.linear_acceleration))
    print('Gravity (m/s^2): {}'.format(sensor.gravity))
```
# References
[Adafruit 9-DOF Absolute Orientation IMU Fusion Breakout – BNO055](https://www.adafruit.com/product/2472?gclid=CjwKCAjwldHsBRAoEiwAd0JybUjsOiDnBxB9iZ4e-Qh6fZuGRtwyITV67MrHd8xyJel31RfhDPS5qhoCvvIQAvD_BwE)