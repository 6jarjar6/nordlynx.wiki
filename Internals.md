# Internals

This page walks through the container's lifecycle: the bootstrap scripts, the WireGuard service, the healthcheck, and the DNS fix.

## Bootstrap sequence

The LinuxServer base image runs `cont-init.d` scripts in lexicographic order before starting services. Each script performs a narrow job.

| Step | Details |
|:------|:-------|
| 1 · `00-firewall` | Sets the iptables and ip6tables policies to `DROP` on `INPUT`, `OUTPUT`, and `FORWARD`. |
| 2 · `10-validate` | Checks the WireGuard module, `iptables-nft`, the `ip6tables-nft` kill switch, and the presence of a key. Stops on any failure. |
| 3 · `20-inet` | Opens the host subnet, sets conntrack and loopback rules, masquerades outbound traffic, and confirms internet access. Applies the same rules to IPv6. |
| 4 · `30-route` | Adds routes for `NET_LOCAL` ranges and permits traffic to them. |
| 5 · `40-allowlist` | Adds iptables rules for `ALLOW_LIST` domains. |
| 6 · `50-net6-local` | Adds routes and ip6tables rules for `NET6_LOCAL` IPv6 ranges. Mirrors `30-route`. |

The firewall drops everything first. Subsequent scripts open only what is needed. This ordering guarantees that the tunnel is mandatory.

## Validation

`10-validate` performs four checks:
1. It creates a throwaway WireGuard interface. If this fails, the module is missing.
2. It runs `iptables-nft -L`. If this fails, `NET_RAW` is missing.
3. It runs `ip6tables-nft -L`. If this fails and IPv6 is present in the container, it stops. If IPv6 is absent, it warns and continues.
4. It requires `PRIVATE_KEY` or `PRIVATE_KEY_FILE`.

On any failure, the container prints a hint and sleeps. It does not start the service.

## Networking

`20-inet` does the following:
- On the first interface with an IP address, flushes the existing firewall rules (both IPv4 and IPv6).
- Opens all interfaces that have an IP address, in both directions.
- Accepts established and related traffic.
- Accepts loopback traffic.
- Accepts outgoing traffic on the `wg+` interface and masquerades it.
- Waits until `api.nordvpn.com` resolves. An unresolvable hostname means the host has no DNS, so it retries on `NO_CONNECTION_RETRY` intervals.

It programs the same rules for IPv6 with `ip6tables-nft`. The only deviation: it does not allow generic IPv6 DNS on the physical interface. Because `AllowedIPs` is IPv4-only, there is no IPv6 route into the tunnel, so IPv6 DNS leaks in cleartext. It allows the IPv6 WireGuard handshake port on the physical interface only when `END_POINT` is an IPv6 address, and constrains it to that address.

`30-route` and `40-allowlist` open the direct-path exceptions described in [LAN and Allow Lists](LAN-And-Allow-Lists).

## The WireGuard service

The service is a `longrun` service. The `run` script starts it and the `finish` script shuts it down.

Startup (`run`):
1. If `PUBLIC_KEY` or `END_POINT` is empty, query the NordVPN API for a recommended server.
2. Write `wg0.conf` with the interface and peer settings.
3. Bring up the interface with `wg-quick up wg0` (retrying on `NO_CONNECTION_RETRY` intervals if it fails).
4. Write `/etc/resolv.conf` directly from the `DNS` variable.
5. Enter the post-connect watchdog loop.

Shutdown (`finish`):
1. Print the connection summary.
2. Tear down the interface with `wg-quick down wg0`.
3. Remove `wg0.conf`.

## The post-connect watchdog

A `wg-quick up` that succeeds at startup does not guarantee the tunnel stays alive. If the peer dies (server restart, host reboot, WAN fault), the tunnel goes dark silently. The default-deny policy still protects, but the `ESTABLISHED,RELATED` output window stays open: established connections can keep riding `eth0`. The watchdog supervises the latest handshake and resurrects the tunnel when it goes stale.

Tunables (all in `run`):

| Variable | Details |
|:---------|:-------|
| `dead_seconds` | Default `120` · ~4.8× the 25s `PersistentKeepAlive`. A handshake older than this (or never occurred) marks the tunnel dead. |
| `check_interval` | Default `15` · Seconds between supervision reads. Steady-state is pure monitoring. |
| `cooldown` | Default `60` · Minimum gap between forced re-establishments (anti-flap). |
| `grace_dead_seconds` | Default `120` · Grace window after each (re-)establishment before the dead check arms. |

The grace window exists because a fresh interface is still pending its first handshake (the first `PersistentKeepAlive` fires at +25s). Judging deadness before that would false-positive a healthy, pending tunnel and reset it in a kick loop. The grace window resets only when `wg-quick up` actually succeeds; a failed bring-up leaves the dead check armed so the fault is rediscovered promptly instead of being shielded for another grace window.

When the dead check trips (age > `dead_seconds`, cooldown elapsed):
1. `conntrack -F` — flush all established state so the `ESTABLISHED,RELATED` rule matches nothing and the default-deny policy closes the leak (fail-closed).
2. `wg-quick down wg0` then `wg-quick up wg0` — tear down and re-establish. `wg-quick up` fails if the interface already exists (the common case), so the interface is brought down first.

If `RECONNECT` is set, the watchdog additionally hands off to the supervisor after `RECONNECT` seconds (it restarts the service and reselects the server).

## Healthcheck

The Dockerfile defines a healthcheck that calls the shared helper `/etc/lib/wg_age.sh`:

```
v="$(/etc/lib/wg_age.sh 2>/dev/null)"; [ -n "$v" ] && [ "$v" -le 120 ] || exit 1
```

It prints the age in seconds of the oldest peer's latest handshake and fails the check if it exceeds 120 seconds, or if the helper prints nothing (interface gone, no peers, or `never` — both fail closed, as they should). This is the same parser the watchdog uses, so the healthcheck and the watchdog agree on deadness.

## Shared age helper

`/etc/lib/wg_age.sh` is the single source of truth for handshake age, used by both the watchdog and the healthcheck. `wg` reports `latest-handshakes` differently depending on the `wireguard-tools` version:

- Older tools: a human-readable duration such as `1 hour ago` or `never`.
- Newer tools (`1.0.20260223+`): the raw epoch seconds of the last handshake (`0` when never).

The helper understands both: a 10+ digit token (or a bare number with no unit) is taken as an epoch (`age = now - epoch`, clamped ≥0; `0` means never); anything else is converted from the human duration by summing number/unit pairs. It takes the **oldest** peer (a conservative choice: one fresh handshake must not mask a stale peer). On any failure — missing interface, no peers, no output — it prints nothing, and the caller treats that as dead.

## DNS fix

The container bypasses `wg-quick`'s built-in DNS handling. Newer Alpine `resolvconf` rejects the Docker-managed `/etc/resolv.conf` with a signature mismatch. Because `wg-quick` runs under `set -e`, that failure tears the interface down.

The fix:
- The `DNS` variable is not written into `wg0.conf`.
- After `wg-quick up wg0`, the container writes `/etc/resolv.conf` directly from the `DNS` variable.
- The `src_valid_mark` sysctl line in `wg-quick` is commented out with a `sed` patch in the Dockerfile.

This decouples DNS from the interface bring-up and keeps the tunnel stable across Alpine versions.

## The base image

The image is built on the LinuxServer Alpine base image. The base image provides `with-contenv`, the `cont-init.d` and `services.d` runner, and the `PUID`/`PGID`/`TZ` conventions. The Dockerfile adds `bash`, `wireguard-tools`, `curl`, `jq`, `iptables`, `ip6tables`, and `conntrack-tools` (for the watchdog's `conntrack -F` fail-closed flush), upgrades the packages, and applies a `sed` patch to `wg-quick`.

## Sources

- [4] https://sleeplessbeastie.eu/2019/02/18/how-to-use-public-nordvpn-api/
