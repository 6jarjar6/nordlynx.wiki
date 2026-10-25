# Configuration

Every variable is read by a specific script in the container. The table is verified against the shipped scripts, not the README. Variables marked "alias" are fallbacks honored when the primary variable is empty.

## Identity

| Variable | Default | Where read | Notes |
|---|---|---|---|
| `PRIVATE_KEY` | required | `wireguard/run` | The WireGuard client key. Either this or `PRIVATE_KEY_FILE` is required. |
| `PRIVATE_KEY_FILE` | required | `wireguard/run` | Path to a file holding the key. The container reads its first line. |

If neither is set, the validation step stops the container and prints `Missing PRIVATE_KEY`.

## Server selection

| Variable | Default | Where read | Notes |
|---|---|---|---|
| `PUBLIC_KEY` | auto-selected | `wireguard/run` | Peer public key. If empty, the container picks it from the NordVPN recommendation API. |
| `END_POINT` | auto-selected | `wireguard/run` | Server address and port. If empty, the container derives it from the API. |
| `COUNTRY_CODE` | unset | `wireguard/run` | Accepted for compatibility, but the recommendation API is geo-personalized (best server near you) and does not honor country filtering. Prints an informational note only. |
| `LIMIT` | `1` | `wireguard/run` | Number of servers to request from the recommendation API. |
| `OFFSET` | `0` | `wireguard/run` | Index into the recommendation API list to select from. |
| `QUERY` | unset | `wireguard/run` | Appended to the recommendation API URL. |

Auto-selection happens when `PUBLIC_KEY` or `END_POINT` is empty. The container queries the NordVPN API[4] for a `wireguard_udp` server and picks the top recommendation.

## Interface

| Variable | Default | Where read | Notes |
|---|---|---|---|
| `LISTEN_PORT` | `51820` | `wireguard/run` | UDP port for the WireGuard interface. |
| `ADDRESS` | `10.5.0.2/32` | `wireguard/run` | Address assigned to the `wg0` interface. |
| `TABLE` | unset | `wireguard/run` | Routing table. `off` disables routes. `auto` uses the default table. |
| `ALLOWED_IPS` | `0.0.0.0/0` | `wireguard/run` | Prefixes that route through the peer. `0.0.0.0/0` sends all traffic. |
| `PERSISTENT_KEEP_ALIVE` | `25` | `wireguard/run` | Seconds between keep-alive packets. |

## Network

| Variable | Default | Where read | Notes |
|---|---|---|---|
| `INTERFACE` | `eth0` | `cont-init/20-inet`, `cont-init/30-route`, `cont-init/40-allowlist`, `cont-init/50-net6-local` | The container's external interface. |
| `NO_CONNECTION_RETRY` | `5` | `cont-init/20-inet` | Seconds between retries when the host has no internet. |
| `NET_LOCAL` | unset | `cont-init/30-route` | CIDR ranges to keep on the direct path. Accepts comma or space separators. |
| `NETWORK` | unset | `cont-init/30-route` | Alias for `NET_LOCAL`. Honored when `NET_LOCAL` is empty. |
| `NET6_LOCAL` | unset | `cont-init/50-net6-local` | IPv6 CIDR ranges to keep on the direct path. Accepts comma or space separators. Mirrors `NET_LOCAL`. |
| `ALLOW_LIST` | unset | `cont-init/40-allowlist` | Domains to keep on the direct path. Accepts comma or space separators. |
| `WHITELIST` | unset | `cont-init/40-allowlist` | Alias for `ALLOW_LIST`. Honored when `ALLOW_LIST` is empty. |

## Runtime

| Variable | Default | Where read | Notes |
|---|---|---|---|
| `DNS` | `103.86.96.100,103.86.99.100` | `wireguard/run` | Comma-separated DNS servers. Written to `/etc/resolv.conf` directly. |
| `RECONNECT` | `infinity` | `wireguard/run` | Seconds before the tunnel re-establishes. If set, the container cycles the connection. |
| `TZ` | `UTC` | base image | Timezone. Set by the LinuxServer base image. |

## Hooks

| Variable | Default | Where read | Notes |
|---|---|---|---|
| `PRE_UP` | unset | `wireguard/run` | Commands run before the interface comes up. |
| `POST_UP` | unset | `wireguard/run` | Commands run after the interface comes up. |
| `PRE_DOWN` | unset | `wireguard/run` | Commands run before the interface comes down. |
| `POST_DOWN` | unset | `wireguard/run` | Commands run after the interface comes down. |

These are inserted into the `wg0` config as-is. The string `%i` expands to the interface name.

## Sources

[4] https://sleeplessbeastie.eu/2019/02/18/how-to-use-public-nordvpn-api — Public NordVPN API
