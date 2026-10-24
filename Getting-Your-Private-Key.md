# Getting Your Private Key

`PRIVATE_KEY` identifies the WireGuard client to the NordVPN server. Generate it from a NordVPN access token. The `bubuntux/nordvpn` container automates the extraction.

## 1. Generate an access token

1. Log in to [nordvpn.com](https://nordvpn.com).
2. Click **NordVPN** on the left.
3. Under **Manual setup**, click **Set up NordVPN manually**. Complete the verification.
4. In the **Access token** box, click **Generate new token**.
5. Choose **Set to expire in 30 days** and click **Generate token**.
6. Click **Copy** to copy the token.

## 2. Run the extraction container

```bash
docker run --rm --cap-add=NET_ADMIN -e TOKEN=[[TOKEN]] ghcr.io/bubuntux/nordvpn:get_private_key
```

Replace `[[TOKEN]]` with the token you copied. The container connects to a NordVPN server and prints the key:

```
IP: 10.5.0.2/32
Private Key: xxxxxxxxxxxxxx
```

Copy everything after `Private Key: ` (including the space) to the end of the line. That value is `PRIVATE_KEY`.

## Alternatives

- **Docker secret.** Store the key in a file and reference it with `PRIVATE_KEY_FILE`. The container reads the first line of the file.

  ```yaml
  services:
    nordlynx:
      image: ghcr.io/6jarjar6/nordlynx
      cap_add:
        - NET_ADMIN
      environment:
        - PRIVATE_KEY_FILE=/run/secrets/privatekey
      secrets:
        - privatekey
  secrets:
    privatekey:
      file: ./privatekey.txt
  ```

  `privatekey.txt` contains the key on its first line.

- **Manual extraction.** If you prefer not to run the helper container, follow the OpenWRT instructions[6]. They walk through creating the key without a NordVPN subscription UI.

## Sources

[6] https://forums.opensuse.org/t/instruction-config-nordvpn-wireguard-nordlynx-on-openwrt/89976 — OpenWRT NordLynx instructions
