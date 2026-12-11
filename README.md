# IMPaCT Beacon v2 Network with Docker

This repository serves for deploying just the Backend with Docker.

## Deploy the backend

Download the code from this [repository](https://github.com/elixir-europe/beacon-network-docker.git),

```
git clone -b impact https://github.com/elixir-europe/beacon-network-docker.git
cd beacon-network-docker
```

Run [docker compose](https://docs.docker.com/compose/) to build and start the containers:

``` 
 docker compose up -d --build
```
 
Congrats! You have created Beacon Network Backend in [http://localhost:8091/beacon-network/v2.0.0/](http://localhost:8091/beacon-network/v2.0.0/).

## Add/Remove Beacons from the network

The [docker-compose.yaml](./docker-compose.yaml) recipe defines `BEACON_NETWORK_CONFIG_DIR=/wildfly/BEACON-INF` environment variable that
points the Beacon Network server to the ./config directory as a source for its configuration files.

The file [beacon-network.json](./wildfly/BEACON-INF/beacon-network.json) contains a list of IMPaCT Data 2 Beacons included into the network.

```
[
  "https://csvs.clinbioinfosspa.es/beacon/v2/api",
  "https://impact-beacon.nasertic.es/api",
  "https://playground.rd-connect.eu/beacon2/api",
  "https://impact-beaconped.nasertic.es/api",
  "https://remote.iislafe.san.gva.es/api",
  "https://bioinfo.cnic.es/chipdb/api",
  "https://beacon2.iisbiobizkaia.eus/api",
  "https://af-ega-beacon-demo.ega-archive.org/api",
  "https://beacon-omop.clinic.cat/api",
  "https://beacon.idisba.cloud/api"
]
```
**N.B.** Because of strict security, some of these endpoints wont be accessible outside the allowed (IMPaCT Data 2) Beacon Network.

Beacon Network server detects changes on this configuration files, so there is no need to restart the server to apply the changes.
To remove the Beacon, you just need to remove the URL from the `beacon-network.json` file.

For detailed Beacon Network Backend configuration instructions, please refer to the [beacon-network-backend](https://github.com/elixir-europe/beacon-network-backend) documentation

## Deploy the frontend

Follow the instructions from this [README](https://github.com/EGA-archive/beacon-template-ui/blob/impact-network-ui/README.md)
