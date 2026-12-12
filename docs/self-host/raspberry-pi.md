# Self-host guide: a Raspberry Pi (and other ARM boards)

Yes, it works, on a 64-bit system. The image is built for `linux/arm64` as well as `linux/amd64`
(`.github/workflows/image.yml`). A Raspberry Pi 4 or 5 with a 64-bit OS is the comfortable case; the
older 32-bit-only boards (Pi 2, Pi 3 on a 32-bit OS, Zero) are **not** supported, because the image is
64-bit only.

Tested shape: a Raspberry Pi 5, 8 GB, Raspberry Pi OS **64-bit** (Bookworm), booting from an SSD.

## 1. The machine

- **Board:** Raspberry Pi 4 (4 GB+) or 5 (8 GB is nicer), or another ARM64 board (Orange Pi, Radxa,
  a Jetson on Ubuntu) with a 64-bit distro.
- **Architecture:** `uname -m` must say `aarch64`. If it says `armv7l`, you are on a 32-bit OS: reinstall
  with the 64-bit image. The container can't run there.
- **OS:** Raspberry Pi OS (64-bit), Ubuntu Server 24.04 ARM64, or Debian ARM64. Headless (Lite) is fine.
- **Storage:** an SSD or NVMe, not an SD card. Docker's image layers and the `/data` volume write a lot;
  SD cards wear out and are slow.
- **RAM:** 4 GB runs the assistant; the browser wants 8 GB.

## 2. Install Docker

```sh
curl -fsSL https://get.docker.com | sudo sh
sudo usermod -aG docker "$USER"   # log out and back in
docker run --rm hello-world
```

(The convenience script selects the right ARM64 packages. The distro's `docker.io` also works.)

## 3. Keep `/data` and the secret key safe

```sh
sudo mkdir -p /opt/krewbot
sudo sh -c 'umask 077; printf "KREWBOT_SECRET_KEY=%s\n" "$(openssl rand -hex 32)" > /opt/krewbot/krewbot.env'
sudo cat /opt/krewbot/krewbot.env   # save it in your password manager
```

Put `/data` on the SSD, in a folder you back up, rather than a Docker volume:

```sh
sudo mkdir -p /opt/krewbot/data
```

## 4. Run it

```sh
docker pull ghcr.io/krewbot-organization/krewbot:edge     # docker login ghcr.io first while it's private
docker run -d --name krewbot --restart unless-stopped \
  -v /opt/krewbot/data:/data \
  --env-file /opt/krewbot/krewbot.env \
  ghcr.io/krewbot-organization/krewbot:edge
docker logs -f krewbot
```

Building it on the Pi yourself (`docker build -f container/Dockerfile -t krewbot .`) works but takes a
long time on ARM (Chromium and the engines compile/download there too). Pulling the prebuilt ARM64 image
is much faster.

No ports published; devices connect over Tailscale or the home network.

## 5. Pair your iPhone or Mac

At home, a phone on the same Wi-Fi pairs directly. Away from home, Tailscale:

```sh
# either an auth key on the first run:
docker run ... -e TS_AUTHKEY=tskey-auth-... ...
# or turn it on in settings and sign in through the link in the log:
docker exec -it krewbot vi /data/settings.json   # "tailscale": {"enabled": true}
docker restart krewbot && docker logs -f krewbot
```

Turn on MagicDNS and HTTPS certificates in the Tailscale admin console (DNS page). Install the Tailscale
app on the iPhone and sign in to the same account.

```sh
docker exec -it krewbot krewbot pair
```

Scan the QR with the KrewBot iPhone app, or paste the link on a Mac.

## 6. Finish setup

```sh
docker exec -i krewbot krewbot secret set model-token
docker exec krewbot krewbot finish-setup
docker exec krewbot krewbot status
```

## 7. Backing up

```sh
docker stop krewbot
tar czf /opt/krewbot/krewbot-data-$(date +%F).tar.gz -C /opt/krewbot/data .
docker start krewbot
```

Keep the key separate (password manager). Restore by untarring into `/opt/krewbot/data` and starting with
the same `KREWBOT_SECRET_KEY`.

## 8. Updating

```sh
docker pull ghcr.io/krewbot-organization/krewbot:edge
docker stop krewbot && docker rm krewbot
docker run -d --name krewbot --restart unless-stopped \
  -v /opt/krewbot/data:/data --env-file /opt/krewbot/krewbot.env \
  ghcr.io/krewbot-organization/krewbot:edge
```

## Things that tripped me up

- **A 32-bit OS.** `armv7l` + a `no matching manifest for linux/arm/v7` error from `docker pull`: reinstall
  with the 64-bit OS.
- **SD cards.** Sluggish pulls and early card failures. Use an SSD.
- **Heat and power.** A Pi 4 needs a proper PSU; undervoltage shows as random restarts under load. A fan
  or heatsink helps during the browser's work.
- **Pulling the image is slow on ARM.** The first pull is minutes, not seconds. After that it's cached.
- **4 GB vs 8 GB.** Chat is fine on 4 GB. Running the browser (Chromium on a virtual screen) can push a
  4 GB Pi into swapping; 8 GB is calmer.
- **Don't publish ports.** The assistant isn't meant to face the internet; use Tailscale.

## Other ARM boards

Anything with a 64-bit Linux distro and Docker works the same way (Orange Pi 5, Radxa Rock, a Jetson
running Ubuntu 22.04 ARM64). The only requirement is `aarch64` and a kernel recent enough for Docker.
