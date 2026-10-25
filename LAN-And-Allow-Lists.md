# LAN and Allow Lists

The NordLynx container sets a `DROP` policy on all traffic. By default, nothing reaches the host. Two mechanisms reopen the path: local network ranges and domain allow lists.

## Local network ranges

`NET_LOCAL` (or its alias `NETWORK`) declares CIDR ranges to keep on the direct path. The container adds a route for each range and programs iptables rules to accept traffic to and from it.

```yaml
environment:
  - PRIVATE_KEY=xxxxx
  - NET_LOCAL=192.168.0.0/16
```

Separators: comma or space. Each range is processed individually.

Behavior:
- The container inserts a route for the range through the host gateway.
- It accepts inbound and outbound traffic to the range.
- Return traffic from devices on that range is permitted.

Without `NET_LOCAL`, devices on the host's LAN cannot send traffic through the container. The host's subnet is not visible from inside the container, so the `DROP` policy blocks it. Setting `NET_LOCAL` is typically required for any host-side use.

## IPv6 local network ranges

`NET6_LOCAL` mirrors `NET_LOCAL` for IPv6. It declares IPv6 CIDR ranges to keep on the direct path. The container adds a route for each range through the default IPv6 gateway and programs `ip6tables` rules to accept traffic to and from it.

```yaml
environment:
  - PRIVATE_KEY=xxxxx
  - NET6_LOCAL=fe00::/64
```

Separators: comma or space. Each range is processed individually.

Behavior:
- The container inserts a route for the range through the default IPv6 gateway.
- It accepts inbound, outbound, and forward traffic to the range.
- Return traffic from devices on that range is permitted.

The route is skipped if the container has no default IPv6 gateway (nothing to route through). The rules are programmed regardless.

## Domain allow lists

`ALLOW_LIST` (or its alias `WHITELIST`) declares domains to keep on the direct path. The container strips the scheme and path from each entry and adds an iptables rule to accept traffic to the resulting hostname.

```yaml
environment:
  - PRIVATE_KEY=xxxxx
  - ALLOW_LIST=rarbg.to,yts.mx
```

Separators: comma or space. Entries can be full URLs or bare hostnames.

Behavior:
- The container extracts the hostname from each entry.
- It accepts outbound traffic to that hostname on the interface named by `INTERFACE` (default `eth0`).
- Traffic stays on the direct path and does not traverse the tunnel.

## Interaction

Both mechanisms operate on the same `DROP` policy. They are additive. A range in `NET_LOCAL` and a domain in `ALLOW_LIST` can both be active at once. Everything else that is not explicitly permitted goes through the tunnel.

## Verify

```bash
# From the host, ping a device in the LAN range
ping 192.168.1.10

# From the host, check an allowed domain
curl -s https://yts.mx
```

Traffic to the range or the domain succeeds. Traffic to anything else returns the NordVPN server address.
