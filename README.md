# IMPaCT Beacon v2 Network with Docker

This repository serves for deploying both Frontend and Backend with Docker.

## Deploy

Download the code from this [repository](https://github.com/elixir-europe/beacon-network-docker.git),

```
git clone -b impact2-omop https://github.com/elixir-europe/beacon-network-docker.git
cd beacon-network-docker
```

Run [docker compose](https://docs.docker.com/compose/) to build and start the containers:

``` 
 docker compose up -d
```
 
Congrats! You have created Beacon Network FrontEnd in [http://localhost:8080/](http://localhost:8080/) and 
the backend in [http://localhost:8080/beacon-network/v2.0.0/](http://localhost:8080/beacon-network/v2.0.0/).

## Add/Remove Beacons from the network

The [docker-compose.yaml](./docker-compose.yaml) recipe defines `BEACON_NETWORK_CONFIG_DIR=/config` environment variable that
points the Beacon Network server to the ./config directory as a source for its configuration files.

The file [beacon-network.json](./config/beacon-network.json) contains a list of IMPaCT Data 2 OMOP Beacons included into the network.

```
[
  "https://beacon-omop.clinic.cat/api",
  "https://beacon.idisba.cloud/api"
]
```
**N.B.** Because of strict security these endpoints wont be accessible outside the allowed (IMPaCT Data 2) Beacon Network.

Beacon Network server detects changes on this configuration files, so there is no need to restart the server to apply the changes.
To remove the Beacon, you just need to remove the URL from the `beacon-network.json` file.

For detailed Beacon Network Backend configuration instructions, please refer to the [beacon-network-backend](https://github.com/elixir-europe/beacon-network-backend) documentation

## Configure Beacon Network UI

The [beacon-ui-config.json](./config/beacon-ui-config.json) file is the main Beacon Network Frontend configuration file.
It includes many configuration parameters and should be updated according concrete deployment.
For instance, the deployment is usually found behind a reverse proxy, so the correct domain name should be provided.

