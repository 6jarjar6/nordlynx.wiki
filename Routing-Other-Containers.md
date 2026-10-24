# Routing Other Containers

Route a second container through the NordLynx tunnel by sharing the NordLynx container's network namespace. The second container inherits the tunnel's network stack and sends all traffic through the WireGuard interface.

## Pattern

Place the second container on the NordLynx container's network. Use `network_mode: service:<nordlynx>`.

```yaml
services:
  nordlynx:
    image: ghcr.io/6jarjar6/nordlynx
    hostname: nordlynx
    container_name: nordlynx
    restart: unless-stopped
    cap_add:
      - NET_ADMIN
    environment:
      - PRIVATE_KEY=xxxxxxxxx
      - TZ=America/New_York
    ports:
      - "3000:3000"

  firefox:
    image: lscr.io/linuxserver/firefox
    container_name: firefox
    restart: unless-stopped
    depends_on:
      - nordlynx
    network_mode: service:nordlynx
    volumes:
      - /path/to/config:/config
    environment:
      - PUID=1000
      - PGID=1000
      - TZ=America/New_York
```

## Rules

- Forward ports on the NordLynx container, not on the second container. Ports declared on the second container are unreachable because it shares the network namespace.
- Start the second container after the NordLynx container. `depends_on` guarantees order.
- `hostname` and `ports` on the second container are ignored under `network_mode`. Remove them to avoid confusion.

## Why this works

The NordLynx container programs a firewall that drops everything except what is allowed. When a second container joins its network namespace, its traffic enters the same firewall. Non-whitelisted traffic is forced onto the WireGuard interface. The second container sees the tunnel as its own network.

## Verify

```bash
docker exec firefox wget -qO- https://api.ipify.org
```

The returned IP is the NordVPN server address.

## Sources

- [5] https://docs.docker.com/compose
