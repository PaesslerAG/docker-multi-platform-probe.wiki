Version `4.3.0` is a **breaking change**.

- Remote Probe to PRTG Core communication switched from **NATS** (port `23561`) to **QUIC / TCP+TLS** (port `23563`).
- Container volumes changed from `/config` to:
  - `/etc/paessler/mpprobe`
  - `/var/lib/paessler/mpprobe`

## Keep the probe ID

PRTG identifies a probe by its probe ID (a UUID).
Provision the new container with the probe ID of the existing probe.
PRTG then keeps the probe with its devices, sensors, and historic data, and you do not need to approve it again.

Without the existing probe ID, `provision` creates a new probe ID. PRTG then shows a new, empty probe that you must approve. The existing probe stays disconnected, and you have to recreate its devices and sensors on the new probe.

The old container stores the probe ID in `id.txt` in the folder that you mounted at `/config`. If you set the probe ID with `PRTGMPPROBE__ID` or with `id:` in `config.yml`, use that value instead.

Do not delete the existing probe in PRTG.

## Prerequisites

- **PRTG 26.4.126 or later**
  - If you are on an earlier PRTG version and do not want to upgrade yet, pin your image to the version you are currently using. For example, `paessler/multi-platform-probe:v3.11.0`.
- Port **`23563/UDP`** (QUIC) or **`23563/TCP`** (TLS fallback) must be reachable from the container to the PRTG core server system.
- A valid TLS certificate on PRTG with the PRTG core server address in its Subject Alternative Names (SAN). For other certificate setups, see [Customization](https://github.com/PaesslerAG/docker-multi-platform-probe#customization).

## Steps

### 1. Configure PRTG

1. Go to **Setup** | **System Administration** | **Probes**.
2. Set **Probe Connection IP Addresses** to all addresses or an address reachable by the container.
3. Restart the PRTG core server.

### 2. Note the probe ID and stop the old container

Show the probe ID of the existing probe:

```sh
cat ./config/id.txt
```

If you did not mount a folder at `/config`, read the probe ID from the old container:

```sh
docker cp <old container name>:/config/id.txt ./id.txt
cat ./id.txt
```

Stop the old container. Do not run the old and the new container at the same time.

**Docker:**
```sh
docker stop <old container name>
```

**Docker Compose:** Run `docker compose stop`. Keep a copy of your `docker-compose.yml`, then replace it with the updated [`docker-compose.yml`](https://github.com/PaesslerAG/docker-multi-platform-probe/blob/main/docker-compose.yml).

### 3. Provision the 4.3.0 probe

Replace the legacy `/config` mount with the two volumes. Pass the probe ID from step 2 with `--id`.

**Docker:**
```sh
docker run --rm \
  -v prtg-probe-config:/etc/paessler/mpprobe \
  -v prtg-probe-identity:/var/lib/paessler/mpprobe \
  paessler/multi-platform-probe:latest \
  provision --address <PRTG host> --id <probe ID>
```

**Docker Compose:**
```sh
docker compose run --rm admin provision --address <PRTG host> --id <probe ID>
```

For more options, see [Customization](https://github.com/PaesslerAG/docker-multi-platform-probe#customization).

Copy the printed **access token**.

### 4. Add the access token in the PRTG UI

Go to **Setup** | **System Administration** | **Probes** | **Multi-Platform Probes** | **Access Tokens**, paste the token, and save.

### 5. Start the container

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

The probe connects as the existing probe in PRTG.

### 6. Clean up

After the probe is connected and its sensors show data, remove the old container and the old configuration. The `config` folder contains the NATS credentials of the old probe.

**Docker:**
```sh
docker rm <old container name>
rm -r ./config
```

**Docker Compose:**
```sh
rm -r ./config
```

To go back to the old probe before the cleanup, stop the new container and start the old one again with `docker start <old container name>`. With Docker Compose, restore your copy of the old `docker-compose.yml`, set its image to the version you used before, for example `paessler/multi-platform-probe:v3.11.0`, and run `docker compose up -d`.

## References

- [Manual: Update from 3.11 and earlier](https://www.paessler.com/manuals/prtg-multi-platform-probe/update-a-multi-platform-probe#migrate)
- [KB: Transfer multi-platform probes from NATS to QUIC](https://helpdesk.paessler.com/en/support/solutions/articles/76000088970-how-can-i-transfer-my-multi-platform-probes-from-nats-to-quic-)
- [KB: Multi-platform probe compatibility](https://helpdesk.paessler.com/en/support/solutions/articles/76000084909)
- [README — Setup & Customization](https://github.com/PaesslerAG/docker-multi-platform-probe#how-to-use-the-multi-platform-probe-container)
- [Blog: QUIC Migration (PRTG 126 & 128)](https://blog.paessler.com/multi-platform-probe-quic-migration-prtg-128)
