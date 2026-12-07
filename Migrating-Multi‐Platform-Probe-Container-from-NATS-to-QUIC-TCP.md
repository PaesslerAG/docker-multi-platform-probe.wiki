Version `4.3.0` is a **breaking change**.

- Remote Probe to PRTG Core communication switched from **NATS** (port `23561`) to **QUIC / TCP+TLS** (port `23563`).
- Container volumes changed from `/config` to:
  - `/etc/paessler/mpprobe`
  - `/var/lib/paessler/mpprobe`

## Prerequisites

- **PRTG 26.4.126 or later**
  - If you are on an earlier PRTG version and do not want to upgrade yet, pin your image to the version you are currently using. For example, `paessler/multi-platform-probe:v3.11.0`.
- Port **`23563/UDP`** (QUIC) or **`23563/TCP`** (TLS fallback) must be reachable from the container to the PRTG core server system.
- Valid TLS certificate on PRTG with the PRTG core server address in its SAN (or verify thumbprint during provisioning).

## Steps

### 1. Configure PRTG

1. Go to **Setup** | **System Administration** | **Probes**.
2. Set **Probe Connection IP Addresses** to all addresses or an address reachable by the container.
3. Restart the PRTG core server.

### 2. Provision the 4.3.0 probe

Replace the legacy `/config` mount with the two volumes. Run `wizard` if you want to change the configuration interactively. Alternatively, use `provision` to configure non-interactively.

#### Interactive configuration

**Docker:**
```sh
docker run -it --rm \
  -v prtg-probe-config:/etc/paessler/mpprobe \
  -v prtg-probe-identity:/var/lib/paessler/mpprobe \
  paessler/multi-platform-probe:latest \
  wizard
```

**Docker Compose** (with the updated [`docker-compose.yml`](https://github.com/PaesslerAG/docker-multi-platform-probe/blob/main/docker-compose.yml)):
```sh
docker compose run --rm admin wizard
```

#### Non-interactive configuration

Replace `wizard` with `provision --address <PRTG host>`.

**Docker:**
```sh
docker run --rm \
  -v prtg-probe-config:/etc/paessler/mpprobe \
  -v prtg-probe-identity:/var/lib/paessler/mpprobe \
  paessler/multi-platform-probe:latest \
  provision --address <PRTG host>
```

**Docker Compose:**
```sh
docker compose run --rm admin provision --address <PRTG host>
```

Copy the printed **access token**.

### 3. Add the access token in the PRTG UI

Go to **Setup** | **System Administration** | **Probes** | **Multi-Platform Probes** | **Access Tokens**, paste the token, and save.

### 4. Start the container

**Docker:**
```sh
docker run -d --name prtg-probe --restart unless-stopped \
  -v "$(pwd)/scripts:/opt/paessler/share/scripts:ro" \
  -v prtg-probe-config:/etc/paessler/mpprobe:ro \
  -v prtg-probe-identity:/var/lib/paessler/mpprobe:ro \
  --cap-add NET_RAW \
  paessler/multi-platform-probe:latest
```

**Docker Compose:**
```sh
docker compose up -d
```

## References

- [Manual: Update from 3.11 and earlier](https://www.paessler.com/manuals/prtg-multi-platform-probe/update-a-multi-platform-probe#migrate)
- [KB: Transfer multi-platform probes from NATS to QUIC](https://helpdesk.paessler.com/en/support/solutions/articles/76000088970-how-can-i-transfer-my-multi-platform-probes-from-nats-to-quic-)
- [KB: Multi-platform probe compatibility](https://helpdesk.paessler.com/en/support/solutions/articles/76000084909)
- [README — Setup & Customization](https://github.com/PaesslerAG/docker-multi-platform-probe#how-to-use-the-multi-platform-probe-container)
- [Blog: QUIC Migration (PRTG 126 & 128)](https://blog.paessler.com/multi-platform-probe-quic-migration-prtg-128)
