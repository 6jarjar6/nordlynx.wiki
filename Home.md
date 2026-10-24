# NordLynx

NordLynx is a Docker image that routes a host's traffic through a NordVPN WireGuard server. It wraps the WireGuard protocol[1] in the NordVPN NordLynx protocol[2] and runs it as a long-lived container.

This image is a fork of [bubuntux/nordlynx](https://github.com/bubuntux/nordlynx)[7], maintained by 6jarjar6. It is built on the [LinuxServer Alpine base image](https://github.com/linuxserver/docker-baseimage-alpine) and publishes multi-arch images (amd64, arm64) to [DockerHub](https://hub.docker.com/r/6jarjar6/nordlynx) and [GHCR](https://github.com/6jarjar6/nordlynx/pkgs/container/nordlynx).

## Contents

- [Quick Start](Quick-Start) — minimal setup, from zero to a routed connection
- [Getting Your Private Key](Getting-Your-Private-Key) — how to obtain `PRIVATE_KEY`
- [Configuration](Configuration) — every environment variable, with defaults
- [Routing Other Containers](Routing-Other-Containers) — send a second container through the tunnel
- [LAN and Allow Lists](LAN-And-Allow-Lists) — keep your local network reachable, keep chosen domains on the direct path
- [Troubleshooting](Troubleshooting) — common failures and fixes
- [Internals](Internals) — how the container bootstraps and maintains the tunnel
- [Security](Security) — the CVE gate and how to read it
- [Contributing](Contributing) — how the fork is maintained

## Minimal setup

```yaml
services:
  nordlynx:
    image: ghcr.io/6jarjar6/nordlynx
    cap_add:
      - NET_ADMIN
    environment:
      - PRIVATE_KEY=xxxxxxxxx
```

Get `PRIVATE_KEY` from [Getting Your Private Key](Getting-Your-Private-Key). Start the container, then check the tunnel:

```bash
docker logs -f nordlynx
```

The log ends with `Connected!`. Every handshake within the last 120 seconds keeps the container healthy.

## How it works

The container drops all traffic by default, then forwards only what is allowed. Everything that is not whitelisted goes through the WireGuard tunnel. This is enforced by an iptables policy of `DROP` and the container's bootstrap scripts. See [Internals](Internals) for the full sequence.

## Sources

[1] https://nordvpn.com/blog/nordlynx-protocol-wireguard — NordLynx protocol blog
[2] https://www.wireguard.com — WireGuard project
[7] https://github.com/bubuntux/nordlynx — Upstream nordlynx
