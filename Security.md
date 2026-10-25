# Security

The build pipeline scans every image for CVEs before publication. The gate blocks the build on `HIGH` and `CRITICAL` findings.

## The gate

The CI workflow runs Trivy against the published image after the push. The parameters are:

- `severity: HIGH,CRITICAL`
- `exit-code: 1` — the build fails when the gate trips.
- `ignore-unfixed: true` — unfixed CVEs are excluded.

The output is emitted as SARIF and uploaded to GitHub Code Scanning.

## Why `ignore-unfixed`

Alpine packages sometimes lag behind upstream CVE disclosures. A CVE that has no packaged fix in the current Alpine release blocks the build permanently. `ignore-unfixed` exempts those. The gate still trips on every `HIGH` and `CRITICAL` finding that has a fix available.

## The `apk upgrade` line

The Dockerfile runs `apk upgrade` after installing packages. This pulls the latest Alpine point releases and closes transient CVEs between base-image rebuilds. A real example: `brotli-libs 1.2.0-r1` triggered `CVE-2026-111497` (an out-of-bounds write in the Brotli decoder). `apk upgrade` moved it to `1.2.1-r0` and cleared the gate.

## Reading the results

Results land in the repository's Security tab.

- **Alerts** — individual findings with the CVE ID, affected package, fix version, and a deep link.
- **Runs / History** — every scan run. A zero-finding run shows here but creates no alert.

View: `https://github.com/6jarjar6/nordlynx/security/summary`

## Permissions

The workflow token is scoped to least privilege:

- `contents: read`
- `packages: write`
- `security-events: write`

This closes the CodeQL alert for a missing explicit permissions block.

## Dependencies

Renovate watches the base image and the action digests. It proposes updates and the pipeline runs them. Automerge is enabled for safe updates.

## Fail-closed IPv6 kill switch

The container's firewall policy is `DROP` for both IPv4 and IPv6. If `ip6tables` cannot run, the IPv6 policy is silently ineffective, and no IPv6 traffic is blocked. The container therefore treats this as a fatal condition.

At startup, `10-validate` runs `ip6tables-nft -L`. If it fails, the container detects whether IPv6 is present:

- **Strong signal** — any non-loopback IPv6 address in `/proc/net/if_inet6`.
- **Weak signal** — the kernel exposes the IPv6 subsystem (`/proc/sys/net/ipv6`) and it is not globally disabled (`net.ipv6.conf.all.disable_ipv6 != 1`).

If either signal is present, the container stops and prints a diagnosis. If IPv6 is absent, it warns and continues. The gate is fail-closed: it refuses to run with an exposed IPv6 stack and no IPv6 firewall.

Two ways to satisfy it:
- Grant `NET_ADMIN` so `ip6tables` can run.
- Disable IPv6 in the container, e.g. `--sysctl net.ipv6.conf.all.disable_ipv6=1`.

A point-in-time default-route check is insufficient, so the gate does not rely on one. Router advertisements or a late network attach can install IPv6 routes after startup, and on-link, ULA, and link-local peers can reach the container without any default route. The address-or-stack detection catches those.
