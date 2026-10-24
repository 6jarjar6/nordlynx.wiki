# Contributing

This fork is maintained by 6jarjar6. Changes follow the GitHub flow: feature branch, pull request, CI gate, squash merge.

## The flow

1. Create a feature branch.
2. Push the branch.
3. Open a pull request.
4. Let CI run.
5. Merge on green.

## The CI gate

The pipeline runs on `main`, `develop`, `feature/*`, `release/*`, and `renovate/*` branches. It does the following:

- Builds the image for `linux/amd64` and `linux/arm64`.
- Publishes to DockerHub and GHCR.
- Runs the Trivy gate.
- Uploads the SARIF to Code Scanning.

A build fails if the Trivy gate trips. The gate logic is documented in [Security](Security).

## Release cadence

Every build publishes the `:branch` tag. In addition, on the first of the month and on pushes to `main`, the pipeline also publishes `:latest` and a date tag (`YYYY-MM-DD`). The `:latest` tag therefore reflects the newest image tagged on those occasions. Date-tagged images are immutable snapshots.

## Base image

The image is built on the LinuxServer Alpine base image. Renovate bumps the base image when a new point release ships. The `apk upgrade` line keeps the image aligned with the latest Alpine point releases between base-image rebuilds.

## Style

- Keep the Dockerfile minimal. Add packages only when required.
- Keep the scripts under `cont-init.d` ordered and narrowly scoped.
- Test changes with a local build and a dummy endpoint before opening a pull request.
- Do not introduce dependencies on `resolvconf`. The DNS handling is written directly to keep the tunnel stable across Alpine versions.

## References

- [Upstream project](https://github.com/bubuntux/nordlynx)[7]
- [WireGuard](https://www.wireguard.com)[2]

## Sources

- [2] https://www.wireguard.com
- [7] https://github.com/bubuntux/nordlynx
