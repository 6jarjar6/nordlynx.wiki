# Quick Start

This page takes a host from zero to a routed WireGuard connection. It assumes Docker is installed and the host has internet access.

## 1. Obtain the private key

Follow [Getting Your Private Key](Getting-Your-Private-Key). Save the printed key as `PRIVATE_KEY`.

## 2. Write the compose file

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
```

Notes:

- `NET_ADMIN` is required. Without it the container cannot program the firewall.
- `TZ` is optional. It comes from the LinuxServer base image and defaults to `UTC`.
- If the host kernel is missing the WireGuard module, add `SYS_MODULE` and bind-mount `/lib/modules`. See [Internals](Internals) for the detection step.

## 3. Start and verify

```bash
docker compose up -d
docker logs -f nordlynx
```

Expected log sequence:

```
Finding the best server...
Server: ...
Connecting...
DNS configured: ...
Connected! (ᵔᵕᵔ)/
```

Set `COUNTRY_CODE` and the log also shows a `NOTE:` (it is accepted for compatibility, but the recommendation API is geo-personalized and does not honor country filtering). Set `RECONNECT` and the log shows `Reconnecting in ...` before cycling.

If the log shows `Missing PRIVATE_KEY`, the container is waiting. Stop it, fix the key, and start it again.

Confirm the tunnel is up:

```bash
docker exec nordlynx wg show wg0
```

The output lists `wg0` with the server's endpoint and its last handshake timestamp. A handshake within the last 120 seconds means the container is healthy.

## 4. Point the host at the tunnel

By default the container listens for the host's own subnet. To route the host's traffic through the tunnel, expose the host's network range:

```yaml
    environment:
      - PRIVATE_KEY=xxxxxxxxx
      - NET_LOCAL=192.168.0.0/16
```

See [LAN and Allow Lists](LAN-And-Allow-Lists) for the exact behavior.

## 5. Confirm the path

```bash
curl -s https://api.ipify.org
```

The returned IP is the NordVPN server address, not the host ISP address.

## Sources

- [5] https://docs.docker.com/compose
