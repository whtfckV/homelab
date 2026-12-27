# Homelab

The [Compose file](infrastructure/compose.yaml) runs AdGuard Home for DNS filtering and NGINX for HTTP on a Linux host. Both services share the `infra` network.

**Status** · DNS resolution and filtering have been verified. After removing the port 3000 mapping, a LAN client could still open the panel through NGINX and could no longer reach it directly on port 3000.

## Review before deployment

NGINX also joins the external `reverse_proxy` network. If it does not exist on the target Docker host, create it once before starting the stack with `docker network create reverse_proxy`. Compose leaves this network in place when the stack is removed. AdGuard Home stays on `infra` only.

| Host port | Purpose | Access to allow |
| --- | --- | --- |
| 53/udp and 53/tcp | DNS queries | Trusted clients only |
| 80/tcp | AdGuard Home administration through NGINX | Administrator only |

Set `HOST_IP` to the server's LAN IPv4 address in `infrastructure/.env`. The address in `.env.example` is illustrative. All published ports bind to the selected address. [Binding a port](https://docs.docker.com/engine/network/port-publishing/) does not restrict which clients may connect. Check firewall rules and keep the admin interface off the public internet.

## Check the reverse proxy

The stack assumes an existing AdGuard Home installation with the web interface listening on port 3000 inside the container. Start AdGuard Home before NGINX. Point the local DNS record for `adguard.home.arpa` at `HOST_IP`.

From a trusted LAN client, check that `http://adguard.home.arpa/` opens the panel, `http://<HOST_IP>/` returns 404 and `http://<HOST_IP>:3000/` is unreachable. HTTP is unencrypted. Restrict access to a trusted network.

NGINX uses Docker's embedded DNS server to track changes to the IPv4 address of `adguard`. The resolver caches answers for 10 seconds. After a container IP change, requests may fail until NGINX refreshes the address. Automatic recovery after an IP change still needs verification on the host.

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

If the HTTP check fails, keep AdGuard Home running while checking DNS and NGINX. To restore direct admin access, restore the previous port mapping and recreate only AdGuard Home. Expect a brief DNS interruption. Restrict the restored port to administrators.

If a test client loses DNS resolution, restore its previous DNS settings before stopping the service. If the router distributes the new DNS address, restore its previous settings and renew client leases first. Keep both data directories for recovery.

See the [AdGuard Home Docker guide](https://github.com/AdguardTeam/AdGuardHome/wiki/Docker) for the upstream setup procedure.
