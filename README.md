# Homelab

A Docker Compose project for running a DNS filter on a Linux host. The current [Compose file](infrastructure/compose.yaml) defines AdGuard Home. Caddy and Homepage are planned.

**Status** · The Compose configuration has been validated locally. Deployment and DNS resolution on the target host have not been verified.

## Review before deployment

| Host port | Purpose | Access to allow |
| --- | --- | --- |
| 53/udp and 53/tcp | DNS queries | Trusted clients only |
| 3000/tcp | Initial setup | Administrator during setup |

Set `HOST_IP` to the server's LAN IPv4 address in `infrastructure/.env`. The address in `.env.example` is illustrative. All three ports bind to the selected address. [Binding a port](https://docs.docker.com/engine/network/port-publishing/) does not restrict which clients may connect. Check firewall rules and keep the setup wizard off the public internet.

The stack has no reverse proxy yet. Plan how to reach the admin interface after setup before removing the temporary port. Leave the router's DNS settings unchanged until a single client can resolve names through the new service and you have tested a fallback.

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

If a test client loses DNS resolution, restore its previous DNS settings before stopping the service. If the router distributes the new DNS address, restore its previous settings and renew client leases first. Keep both data directories for recovery.

See the [AdGuard Home Docker guide](https://github.com/AdguardTeam/AdGuardHome/wiki/Docker) for the upstream setup procedure.
