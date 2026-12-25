# Homelab

The [Compose file](infrastructure/compose.yaml) runs AdGuard Home for DNS filtering and NGINX for HTTP on a Linux host. Both services share the `infra` network.

**Status** · DNS resolution and filtering have been verified with AdGuard Home. The updated Compose configuration passed local validation. NGINX deployment and HTTP access on the target host are still unverified.

## Review before deployment

| Host port | Purpose | Access to allow |
| --- | --- | --- |
| 53/udp and 53/tcp | DNS queries | Trusted clients only |
| 80/tcp | NGINX default HTTP site | Trusted clients only |
| 3000/tcp by default | AdGuard Home setup and administration | Administrator only |

Set `HOST_IP` to the server's LAN IPv4 address in `infrastructure/.env`. The address in `.env.example` is illustrative. All published ports bind to the selected address. [Binding a port](https://docs.docker.com/engine/network/port-publishing/) does not restrict which clients may connect. Check firewall rules and keep the admin interface off the public internet.

## First HTTP check

After starting NGINX, open `http://<HOST_IP>/` from a trusted LAN client. Expect the NGINX welcome page. The image uses its default configuration, so HTTP requests do not yet reach AdGuard Home.

Keep the direct admin port (`ADGUARD_SETUP_PORT`, default `3000`) published until you have verified access through a reverse proxy. The AdGuard Home web interface must listen on port 3000 inside the container for this mapping to work.

## Validate the configuration

Run from the repository root with Docker Compose v2 installed.

```sh
docker compose --env-file infrastructure/.env.example -f infrastructure/compose.yaml config --quiet
```

This checks the Compose model without starting a container. It does not check the host's available ports, file permissions or DNS responses.

## Persistent data

Both paths below are relative to the Compose file. They are excluded from Git.

| Host path | Container path | Contents |
| --- | --- | --- |
| `./adguard/conf` | `/opt/adguardhome/conf` | Application settings |
| `./adguard/work` | `/opt/adguardhome/work` | Runtime data, including query history when enabled |

Keep backups of these directories private. Docker log rotation applies to container output. Configure DNS query retention separately in AdGuard Home.

## Rollback

If the HTTP check fails, stop only the `nginx` service. Leave AdGuard Home running so clients can continue resolving DNS names.

If a test client loses DNS resolution, restore its previous DNS settings before stopping the service. If the router distributes the new DNS address, restore its previous settings and renew client leases first. Keep both data directories for recovery.

See the [AdGuard Home Docker guide](https://github.com/AdguardTeam/AdGuardHome/wiki/Docker) for the upstream setup procedure.
