# Kea DHCPv4 and Stork

## Run Kea

Replace `ghcr.io/owner/repo` with the lowercase path of this repository on GHCR. Run these examples in the same shell on a Linux Docker host. If the images are private, sign in to GHCR with a credential that has `read:packages`.

```sh
IMAGE_ROOT=ghcr.io/owner/repo
docker run -d --name kea --network host \
  -v kea-socket:/run/kea \
  -v kea-leases:/var/lib/kea \
  "$IMAGE_ROOT/kea:latest"
```

The bundled config has no listening interfaces, subnets, or pools. To use your own config, add `--mount "type=bind,src=$PWD/kea/kea-dhcp4.conf,dst=/etc/kea/kea-dhcp4.conf,readonly"` before the image name (adjust the source to your file). Keep the control socket at `/run/kea/kea-dhcp4.sock` and the lease file under `/var/lib/kea`. Only enable DHCP on networks you are authorized to serve, after checking for existing DHCP servers.

## Run Stork with the Kea agent

Start Kea first. Have a running PostgreSQL database reachable from the Stork container. The example expects a database and login role both named `stork`, with the role able to initialize and migrate the schema. Replace `db.example.net` with the database host and export the role's password as `STORK_DATABASE_PASSWORD` before running the example.

```sh
: "${STORK_DATABASE_PASSWORD:?Export STORK_DATABASE_PASSWORD first}"
docker network create stork-net
docker run -d --name stork --network stork-net \
  -p 127.0.0.1:8080:8080 \
  -e STORK_DATABASE_HOST=db.example.net \
  -e STORK_DATABASE_NAME=stork \
  -e STORK_DATABASE_USER_NAME=stork \
  -e STORK_DATABASE_PASSWORD \
  "$IMAGE_ROOT/stork:latest"
docker run -d --name stork-agent --network stork-net --pid container:kea \
  -e STORK_AGENT_SERVER_URL=http://stork:8080 \
  -e STORK_AGENT_HOST=stork-agent \
  -v kea-socket:/run/kea:ro \
  -v kea-leases:/var/lib/kea:ro \
  -v stork-agent-data:/var/lib/stork-agent \
  "$IMAGE_ROOT/kea:latest" stork-agent --listen-stork-only
```

If Kea uses a custom config, add the same read-only bind mount to the agent command before the image name. Recreate the agent whenever you replace the Kea container, because the agent shares its PID namespace.

Open <http://127.0.0.1:8080>, sign in with `admin` / `admin`, and change the password immediately. Under **Services → Machines → Unauthorized**, verify the request is from `stork-agent:8080` and compare its token with `docker exec stork-agent cat /var/lib/stork-agent/token.txt`. Keep the token private. Select **Action → Authorize**, then check **Services → Kea Daemons** for Kea DHCPv4.
