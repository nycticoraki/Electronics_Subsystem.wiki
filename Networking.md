# Networking

### Using an SSH tunnel
 ssh -L 5000:IP:5000 USER@PI_IP

### Running the Flask WebApp
sudo python3 app.py

Access through localhost:5000 on the machine you are running it on

### Possible Issues
1. If Flask uses multithreading for handling multiple users, there could be an issue with concurrent read/write operations on the GPIO pins
2. Spamming the connection with HTTP GET requests for getting real time data could cause issues. Manage this by adding a small delay between each request on either the client or server side. (Possibly limit the amount of users?)
