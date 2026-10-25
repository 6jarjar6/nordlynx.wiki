# Troubleshooting

Each symptom lists the cause, the log line that reveals it, and the fix.

## The WireGuard module is not active

Log: `The wireguard module is not active, try ...`

Cause: The host kernel lacks the WireGuard module. The container probes for it and stops if it is missing.

Fix:
- Add `SYS_MODULE` and mount the host kernel modules.
  ```yaml
  cap_add:
    - NET_ADMIN
    - SYS_MODULE
  volumes:
    - /lib/modules:/lib/modules
  ```
- Or install the module on the host. See the WireGuard install guide[8].

## iptables-nft is not functional

Log: `iptables-nft is not functional. Ensure your container config adds --cap-add=NET_RAW`

Cause: The container lacks the capability to run `iptables-nft`.

Fix: Add `NET_RAW` to the capabilities.
```yaml
cap_add:
  - NET_ADMIN
  - NET_RAW
```

## ip6tables-nft is not functional (IPv6 kill switch tripped)

Log: `ERROR: ip6tables-nft is not functional while IPv6 is present in the container. Refusing to start without an IPv6 kill switch.`

Cause: The container cannot run `ip6tables`, but IPv6 is present. The IPv6 `DROP` policy is ineffective, so the container refuses to start. This is the fail-closed gate.

Fix: Grant `NET_ADMIN` so `ip6tables` can run, or disable IPv6 in the container.
```yaml
cap_add:
  - NET_ADMIN
```
or
```yaml
sysctls:
  - net.ipv6.conf.all.disable_ipv6=1
```

See [Security — Fail-closed IPv6 kill switch](Security).

## Missing PRIVATE_KEY

Log: `Missing PRIVATE_KEY, and, PRIVATE_KEY_FILE, try ...`

Cause: Neither `PRIVATE_KEY` nor `PRIVATE_KEY_FILE` is set.

Fix: Provide the key. See [Getting Your Private Key](Getting-Your-Private-Key). Restart the container after the change.

## No interface network detected

Log: `No interface network detected`

Cause: The container did not find an IP address on the expected interface. The default is `eth0`.

Fix: Set `INTERFACE` to the actual interface name.
```yaml
environment:
  - INTERFACE=eth1
```

## Seems like we have no internet connection

Log: `Seems like we have no internet connection. Retrying in 5 seconds...`

Cause: The host cannot reach the NordVPN API. The container retries on `NO_CONNECTION_RETRY` intervals.

Fix: Restore the host's internet connection. Increase `NO_CONNECTION_RETRY` if the connection is slow.

## The container is unhealthy

Symptom: `docker ps` shows the container restarting. The healthcheck fails.

Cause: The last WireGuard handshake is older than 120 seconds. The healthcheck in the Dockerfile compares the handshake age against that threshold.

Fix:
- Check the tunnel.
  ```bash
  docker exec nordlynx wg show wg0
  ```
- If the handshake is stale, set `RECONNECT` to cycle the tunnel.
  ```yaml
  environment:
    - RECONNECT=300
  ```

## DNS does not resolve

Symptom: Name resolution fails inside the tunnel.

Cause: The `DNS` variable is unset or points to an unreachable server. The container writes the DNS servers directly to `/etc/resolv.conf`.

Fix: Set `DNS` to the NordVPN DNS servers.
```yaml
environment:
  - DNS=103.86.96.100,103.86.99.100
```

## Devices on the host LAN cannot route through the container

Symptom: Ping or curl from the host's LAN fails. The tunnel is up.

Cause: The host's subnet is not visible from inside the container. The `DROP` policy blocks it because `NET_LOCAL` is not set.

Fix: Declare the host's range.
```yaml
environment:
  - NET_LOCAL=192.168.0.0/16
```

See [LAN and Allow Lists](LAN-And-Allow-Lists).

## Sources

[8] https://www.wireguard.com/install — WireGuard install
