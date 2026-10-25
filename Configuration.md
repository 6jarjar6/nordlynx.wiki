# Configuration

Every variable is read by a specific script in the container. The table is verified against the shipped scripts, not the README. Variables marked "alias" are fallbacks honored when the primary variable is empty.

## Identity

| Variable | Details |
|:-------|:-------|
| `PRIVATE_KEY` | Default: required · read in `wireguard/run` · The WireGuard client key. Either this or `PRIVATE_KEY_FILE` is required. |
| `PRIVATE_KEY_FILE` | Default: required · read in `wireguard/run` · Path to a file holding the key. The container reads its first line. |

If neither is set, the validation step stops the container and prints `Missing PRIVATE_KEY`.

## Server selection

| Variable | Details |
|:-------|:-------|
| `PUBLIC_KEY` | Default: auto-selected · read in `wireguard/run` · Peer public key. If empty, the container picks it from the NordVPN recommendation API. |
| `END_POINT` | Default: auto-selected · read in `wireguard/run` · Server address and port. If empty, the container derives it from the API. |
| `LIMIT` | Default: `1` · read in `wireguard/run` · Number of servers to request from the recommendation API. |
| `OFFSET` | Default: `0` · read in `wireguard/run` · Index into the recommendation API list to select from. |
| `QUERY` | Default: unset · read in `wireguard/run` · Appended to the recommendation API URL. |

Auto-selection happens when `PUBLIC_KEY` or `END_POINT` is empty. The container queries the NordVPN API[4] for a `wireguard_udp` server and picks the top recommendation.

## Interface

| Variable | Details |
|:-------|:-------|
| `LISTEN_PORT` | Default: `51820` · read in `wireguard/run` · UDP port for the WireGuard interface. |
| `ADDRESS` | Default: `10.5.0.2/32` · read in `wireguard/run` · Address assigned to the `wg0` interface. |
| `TABLE` | Default: unset · read in `wireguard/run` · Routing table. `off` disables routes. `auto` uses the default table. |
| `ALLOWED_IPS` | Default: `0.0.0.0/0` · read in `wireguard/run` · Prefixes that route through the peer. `0.0.0.0/0` sends all traffic. |
| `PERSISTENT_KEEP_ALIVE` | Default: `25` · read in `wireguard/run` · Seconds between keep-alive packets. |

## Network

| Variable | Details |
|:-------|:-------|
| `INTERFACE` | Default: `eth0` · read in `cont-init/20-inet`, `cont-init/30-route`, `cont-init/40-allowlist`, `cont-init/50-net6-local` · The container's external interface. |
| `NO_CONNECTION_RETRY` | Default: `5` · read in `cont-init/20-inet` · Seconds between retries when the host has no internet. |
| `NET_LOCAL` | Default: unset · read in `cont-init/30-route` · CIDR ranges to keep on the direct path. Accepts comma or space separators. |
| `NETWORK` | Default: unset · read in `cont-init/30-route` · Alias for `NET_LOCAL`. Honored when `NET_LOCAL` is empty. |
| `NET6_LOCAL` | Default: unset · read in `cont-init/50-net6-local` · IPv6 CIDR ranges to keep on the direct path. Accepts comma or space separators. Mirrors `NET_LOCAL`. |
| `ALLOW_LIST` | Default: unset · read in `cont-init/40-allowlist` · Domains to keep on the direct path. Accepts comma or space separators. |
| `WHITELIST` | Default: unset · read in `cont-init/40-allowlist` · Alias for `ALLOW_LIST`. Honored when `ALLOW_LIST` is empty. |

## Runtime

| Variable | Details |
|:-------|:-------|
| `DNS` | Default: `103.86.96.100,103.86.99.100` · read in `wireguard/run` · Comma-separated DNS servers. Written to `/etc/resolv.conf` directly. |
| `RECONNECT` | Default: `infinity` · read in `wireguard/run` · Seconds before the tunnel re-establishes. If set, the container cycles the connection. |
| `TZ` | Default: `UTC` · read in base image · Timezone. Set by the LinuxServer base image. |

## Hooks

| Variable | Details |
|:-------|:-------|
| `PRE_UP` | Default: unset · read in `wireguard/run` · Commands run before the interface comes up. |
| `POST_UP` | Default: unset · read in `wireguard/run` · Commands run after the interface comes up. |
| `PRE_DOWN` | Default: unset · read in `wireguard/run` · Commands run before the interface comes down. |
| `POST_DOWN` | Default: unset · read in `wireguard/run` · Commands run after the interface comes down. |

These are inserted into the `wg0` config as-is. The string `%i` expands to the interface name.

## Sources

[4] https://sleeplessbeastie.eu/2019/02/18/how-to-use-public-nordvpn-api — Public NordVPN API
