# Kea DHCPv4 and Stork

## Run Kea

```sh
# supply ./kea-dhcp4.conf.
docker run -d --name kea --network host \
  --mount "type=bind,src=./kea-dhcp4.conf,dst=/etc/kea/kea-dhcp4.conf,readonly" \
  -v kea-socket:/run/kea \
  -v kea-leases:/var/lib/kea \
  ghcr.io/yxli001/stork-and-kea/kea:latest
```

## Run Stork with the Kea agent

```sh
docker network create stork-net

docker run -d --name stork --network stork-net \
  -p 127.0.0.1:8080:8080 \
  -e STORK_DATABASE_HOST=db.example.net \
  -e STORK_DATABASE_PASSWORD='<postgres-password>' \
  ghcr.io/yxli001/stork-and-kea/stork:latest

docker run -d --name stork-agent --network stork-net --pid container:kea \
  -e STORK_AGENT_SERVER_URL=http://stork:8080 \
  -e STORK_AGENT_HOST=stork-agent \
  --mount "type=bind,src=$PWD/kea-dhcp4.conf,dst=/etc/kea/kea-dhcp4.conf,readonly" \
  -v kea-socket:/run/kea:ro \
  -v kea-leases:/var/lib/kea:ro \
  -v stork-agent-data:/var/lib/stork-agent \
  ghcr.io/yxli001/stork-and-kea/kea:latest stork-agent --listen-stork-only
```
