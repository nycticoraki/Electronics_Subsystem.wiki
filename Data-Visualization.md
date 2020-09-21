# Introduction
This page discusses methods available for visualizing data from the IMU sensor.

# Options
1. Use SSH port forwarding with a python program serving a webapp for visualizing our data. This ensures that only people who can ssh into the pi can access the data from the sensors.
2. External webserver that can store previous sensor data and recordings from launches, and allows the simulation team to get data as soon as we connect the pi to wifi.
3. Use SSH port forwarding with a python program that uses the socket library to connect to another python program on the client side using matplotlib as to visualize data. This ensures that only people who can ssh into the pi can access the data from the sensors.


# References
(put external links here)
* https://matplotlib.org/
* https://matplotlib.org/3.3.1/api/_as_gen/matplotlib.animation.FuncAnimation.html
* https://rock-learning.github.io/pytransform3d/
* https://plotly.com/javascript/
* https://www.ssh.com/ssh/tunneling/example
* https://wiki.python.org/moin/TcpCommunication