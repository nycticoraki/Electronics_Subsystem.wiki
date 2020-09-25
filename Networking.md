# Networking

### Using an SSH tunnel
add description on how to access the webapp when ssh'ing into the pi

### Running the Flask WebApp
`flask run --host=0.0.0.0`

### Methods
1. Have the client send a GET request for a specific sensor and its respective data. Package it into json and return back to client.
2. If using a http request is too slow for this, have a websocket on a different port for each client that requests sensor data.
