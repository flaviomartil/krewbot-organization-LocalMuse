# Self-host guide: a Raspberry Pi (and other ARM boards)

Yes, on a 64-bit system (the image ships `linux/arm64`). The image is built for `linux/arm64` as well as `linux/amd64`
(`.github/workflows/image.yml`). A Raspberry Pi 4 or 5 with a 64-bit OS is the comfortable case; the
older 32-bit-only boards (Pi 2, Pi 3 on a 32-bit OS, Zero) are **not** supported, because the image is
64-bit only.

Requirements it is written for: a Raspberry Pi 5, 8 GB, Raspberry Pi OS **64-bit** (Bookworm), booting
from an SSD. This guide is **not** claimed as run end-to-end on a Pi by the author — the maintainer-verified
run behind these fixes was x86-64 Ubuntu (see `linux-vps.md`) — so treat timings below as estimates, not
measurements. If you run it on a Pi, please report what worked and what didn't.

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
sudo chmod 700 /opt/krewbot   # only root can open this folder (see the warning below)
sudo sh -c 'umask 077; printf "KREWBOT_SECRET_KEY=%s\n" "$(openssl rand -hex 32)" > /opt/krewbot/krewbot.env'
sudo cat /opt/krewbot/krewbot.env   # save it in your password manager
```

> **Keep the folder root-only.** `/opt/krewbot` must stay `chmod 700`: the container's user number may
> match an account on your host, which could then read the database under `/opt/krewbot/data`. Root-only
> stops that. For the same reason only root can read `krewbot.env` — so the `docker run` and `tar`
> commands below need `sudo`.

> **No egress firewall.** A container you run yourself has no outgoing firewall (`container/README.md`):
> the agent's commands reach whatever the container can, including `169.254.169.254` (cloud metadata) and
> your private network (`10.0.0.0/8`, `172.16.0.0/12`, `192.168.0.0/16`). Run it on a home network with
> nothing you wouldn't let the agent reach, or behind a firewall that blocks those.

> **Env-file values show in `docker inspect`** and are stored in the container's config, so a full
> VM/image backup that includes the container config includes the key. Don't share `docker inspect` output.

Put `/data` on the SSD, in a folder you back up, rather than a Docker volume (still inside the root-only
`/opt/krewbot`):

```sh
sudo mkdir -p /opt/krewbot/data
```

## 4. Run it

The image is still private, so `docker pull ghcr.io/krewbot-organization/krewbot:edge` fails unless you
`docker login ghcr.io` first with a token that has `read:packages`. Without access, build it
(`linux-vps.md`: ~5 minutes/9 GB on a 4-vCPU x86 VPS; on a Pi expect considerably longer, and leave
several GB free):

```sh
sudo docker build -f container/Dockerfile -t krewbot .   # from the repo root; slower on ARM than on a VPS
```

Put `TS_AUTHKEY` in the env file **before the first run**, then start (note the `sudo`s: only root can
read `/opt/krewbot/krewbot.env`, and Docker's CLI reads `--env-file`):

```sh
sudo sh -c 'printf "TS_AUTHKEY=tskey-auth-...\n" >> /opt/krewbot/krewbot.env'
sudo docker run -d --name krewbot --restart unless-stopped \
  -v /opt/krewbot/data:/data \
  --env-file /opt/krewbot/krewbot.env \
  krewbot
sudo docker logs -f krewbot
```

(If you pulled the private image, use its `ghcr.io/...` name instead of `krewbot`.)

No ports published; devices connect over Tailscale or the home network.

## 5. Pair your iPhone or Mac

**No pairing code is made without Tailscale, at home or not** — same network is not enough, and until the
Pi is on a tailnet the log shows no QR. Put `TS_AUTHKEY` in `krewbot.env` before the first `docker run`
(above); the server does not currently print a login link (#171), the image has no `vi`, and copying
`settings.json` out and back with `docker cp` stops the server from starting — don't edit settings that way.

Turn on MagicDNS and HTTPS certificates in the Tailscale admin console (DNS page). Install the Tailscale
app on the iPhone and sign in to the same account.

```sh
sudo docker exec -it krewbot krewbot pair
```

Scan the QR with the KrewBot iPhone app, or paste the link on a Mac. Redacted example once Tailscale is
up (see `linux-vps.md` for the full transcript): `On your tailnet as <redacted>.ts.net.`, then the QR and
`krewbot://pair?<redacted>`, then `✓ <device> paired.`

## 6. Finish setup

```sh
docker exec -it krewbot krewbot secret set model-token   # -it: hidden prompt, no echo (plain -i echoes and waits for Ctrl-D)
docker exec krewbot krewbot finish-setup
docker exec krewbot krewbot status
```

## 7. Backing up

```sh
sudo docker stop krewbot
sudo sh -c 'umask 077; tar czf /opt/krewbot/krewbot-data-$(date +%F).tar.gz -C /opt/krewbot/data .'
sudo docker start krewbot
```

Both need `sudo`: only root can read the data folder under the `chmod 700 /opt/krewbot`, and `umask 077`
keeps the backup (your database and chats) unreadable by other users.

Keep the key separate (password manager). Restore by untarring into `/opt/krewbot/data` and starting with
the same `KREWBOT_SECRET_KEY`.

## 8. Updating

```sh
sudo docker build -f container/Dockerfile -t krewbot .   # or sudo docker pull …:edge if you have access to the private image
sudo docker stop krewbot && sudo docker rm krewbot
sudo docker run -d --name krewbot --restart unless-stopped \
  -v /opt/krewbot/data:/data --env-file /opt/krewbot/krewbot.env \
  krewbot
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
- **`docker run --env-file …` says permission denied.** Only root can read `/opt/krewbot/krewbot.env`
  (the folder is `chmod 700` on purpose), so run it — and the `tar` backup — with `sudo`.
- **No QR in the log.** No pairing code is made without Tailscale, even on the home Wi-Fi. `TS_AUTHKEY`
  goes in the env file before the first run; editing `settings.json` with `vi`/`docker cp` is not a path
  (no editor in the image; `docker cp` back stops the server starting).

## Other ARM boards

Anything with a 64-bit Linux distro and Docker works the same way (Orange Pi 5, Radxa Rock, a Jetson
running Ubuntu 22.04 ARM64). The only requirement is `aarch64` and a kernel recent enough for Docker.
