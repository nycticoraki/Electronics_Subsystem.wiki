# Networking

### Using an SSH tunnel
add description on how to access the webapp when ssh'ing into the pi

### Running the Flask WebApp
`flask run --host=0.0.0.0`

### Methods
1. Have the client send a GET request for a specific sensor and its respective data. Package the data into JSON format and return it to the client.
2. If using a HTTP request is too slow for this, have a websocket on a different port for each client that requests sensor data.

### Possible Issues
1. If Flask uses multithreading for handling multiple users, there could be an issue with concurrent read/write operations on the GPIO pins
2. Spamming the connection with HTTP GET requests for getting real time data could cause issues. Manage this by adding a small delay between each request on either the client or server side. (Possibly limit the amount of users?)
