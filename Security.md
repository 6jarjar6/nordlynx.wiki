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
