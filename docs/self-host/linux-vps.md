# Self-host guide: a Linux VPS

Written for an always-on Linux server you rent (Hetzner, DigitalOcean, Vultr, a small Linode, and so on).
It runs KrewBot in Docker and ends with your iPhone (or Mac) paired.

Requirements: a fresh Debian 12 or Ubuntu 24.04 install, 2 vCPU and 2 GB of RAM or more, x86-64 or ARM
(the image is built for `linux/amd64` and `linux/arm64`). The steps below were corrected after a
maintainer followed an earlier version on a fresh Ubuntu 24.04 VPS (4 vCPUs): building from source
there took about 5 minutes and 9 GB of disk. No other machine is claimed as tested by the author.

## 1. The machine

- **OS:** Debian 12/13 or Ubuntu 22.04/24.04 (64-bit). Anything with Docker works, but these are what the
  commands below assume.
- **Architecture:** `uname -m` says `x86_64` or `aarch64`. Both are fine; the image has both.
- **Size:** start with 2 GB of RAM and 2 vCPU. The assistant itself is light, but the browser it drives
  (Chromium on a virtual screen) is the memory-hungry part. If you will use the browser a lot, take 4 GB.
- **Disk:** 20 GB is plenty. Most of it is the image (it carries Chromium, the engines and the models'
  libraries).

Log in over SSH as a user with `sudo` (or `root`), and keep the machine reachable with your keys.

## 2. Install Docker

```sh
# Debian / Ubuntu, from Docker's own repo (the distro's docker.io is often too old).
# The repo path must match the distro: linux/debian on Debian, linux/ubuntu on Ubuntu.
# The wrong one (debian on Ubuntu) returns 404 and breaks later apt-get update runs.
sudo apt-get update
sudo apt-get install -y ca-certificates curl git
sudo install -m 0755 -d /etc/apt/keyrings
sudo curl -fsSL "https://download.docker.com/linux/$(. /etc/os-release && echo "$ID")/gpg" -o /etc/apt/keyrings/docker.asc
sudo chmod a+r /etc/apt/keyrings/docker.asc
echo "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.asc] https://download.docker.com/linux/$(. /etc/os-release && echo "$ID") $(. /etc/os-release && echo "$VERSION_CODENAME") stable" |
  sudo tee /etc/apt/sources.list.d/docker.list > /dev/null
sudo apt-get update
sudo apt-get install -y docker-ce docker-ce-cli containerd.io docker-compose-plugin
sudo systemctl enable --now docker
sudo usermod -aG docker "$USER"   # log out and back in for it to take effect
```

Then `docker run --rm hello-world` should print its message.

## 3. Get the image

The image is still private, so `docker pull ghcr.io/krewbot-organization/krewbot:edge` fails for most
readers. Building from source is the path verified on Ubuntu 24.04: about 5 minutes and 9 GB of disk
on 4 vCPUs. Leave at least that much free disk for the build (on top of the running image).

```sh
git clone https://github.com/krewbot-organization/localmuse.git ~/localmuse-src
cd ~/localmuse-src
docker build -f container/Dockerfile -t krewbot .
```

If you do have access to the private image, log in first and pull instead of building
(`container/README.md`):

```sh
docker login ghcr.io   # GitHub username + classic token with read:packages
docker pull ghcr.io/krewbot-organization/krewbot:edge
```

Use the `ghcr.io/...` name below only if you pulled it; if you built it, use `krewbot`.

## 4. Keep `/data` and the secret key safe

Everything lives in the `/data` volume: the database, chats, memory, settings, and the encrypted
secrets. Two things to protect:

1. **The volume** (`/data`): your assistant's data.
2. **`KREWBOT_SECRET_KEY`**: the key the secrets file is encrypted with. A copy of the volume alone
   cannot read the model tokens, mail passwords or vault tokens without it.

Make the key once, save it in your password manager, and pass it with an env file rather than on the
command line (so it doesn't end up in your shell history):

```sh
mkdir -p ~/.config/krewbot
chmod 700 ~/.config/krewbot
umask 077
# A 32-byte random key, hex.
printf 'KREWBOT_SECRET_KEY=%s\n' "$(openssl rand -hex 32)" > ~/.config/krewbot/krewbot.env
cat ~/.config/krewbot/krewbot.env   # copy the value into your password manager now
```

Put `TS_AUTHKEY` in the same env file **before the first `docker run`** (section 5): a `tskey-auth-...`
from the Tailscale admin console. This matters now: no pairing code is made without Tailscale (section 6),
and the server does not currently print the Tailscale login link (the maintainers' bug, being fixed in
#171), so editing `settings.json` inside the image does not work — it has no editor, and copying
`settings.json` out and back with `docker cp` stops the server from starting. Do not use either.

> **Warning — `--env-file` values are not secret from Docker:** they show in `docker inspect`, and Docker
> also stores them in the container's config. So anyone who can run `docker inspect krewbot`, or who gets
> a full VM/container backup, gets `KREWBOT_SECRET_KEY` and `TS_AUTHKEY` too. Don't share `docker inspect`
> output, and treat VM backups as secret material if the container was created with `--env-file`.

If you start without one, the server generates `/data/secret.key` on the first start and warns in the
log. That works, but then the key lives inside the very volume you are backing up, which defeats the
point of encrypting. Pass your own.

## 5. Run it

```sh
echo 'TS_AUTHKEY=tskey-auth-...' >> ~/.config/krewbot/krewbot.env   # before the first run; see section 6
docker run -d --name krewbot --restart unless-stopped \
  -v krewbot:/data \
  --env-file ~/.config/krewbot/krewbot.env \
  krewbot
docker logs -f krewbot
```

(If you pulled the private image instead of building, use `ghcr.io/krewbot-organization/krewbot:edge`
in place of `krewbot`.)

No port is published. The server only accepts device connections on private-range addresses and over
Tailscale, and Docker's own NAT would otherwise let a published port face the internet
(`network.lanBind` defaults to `private`). You don't need to open anything in the firewall for KrewBot
to reach your tailnet or the internet, only for inbound connections, which go over Tailscale.

`docker logs -f` shows the assistant's name and, once Tailscale is up (with `TS_AUTHKEY` in the env file),
the pairing QR and `krewbot://pair...` link. Without Tailscale there is **no QR and no pairing code yet** —
not even at home (section 6). Press Ctrl-C to stop following (the container keeps running).

Redacted example, from the maintainer-verified Ubuntu 24.04 run (keys, links, QR and `.ts.net` names removed):

```text
$ docker run -d --name krewbot --restart unless-stopped -v krewbot:/data \
    --env-file ~/.config/krewbot/krewbot.env krewbot
<container-id>
$ docker logs -f krewbot
Your assistant is called <name>. To rename it: docker exec <container> krewbot name ...
On your tailnet as <redacted>.ts.net.
<QR code redacted>
Scan this with the KrewBot app on your iPhone, or open this link on your Mac ...
krewbot://pair?<redacted>
It works once, until <time>.
$ docker exec -it krewbot krewbot pair        # only if you need a fresh code
<QR code and krewbot://pair?<redacted> again>
✓ <device> paired.
$ docker exec krewbot krewbot status
ok    tailscale: running as <redacted>.ts.net
todo  relay: off (only the KrewBot Mac app's assistants use it), so devices reach it at home or over Tailscale
ok    paired devices: <device>
```

## 6. Pair your iPhone or Mac

First, reachability. A Docker server is **not** on the KrewBot relay, and **no pairing code is made
without Tailscale — at home or not**: until the server is on a tailnet the log shows no QR, and
`krewbot pair` refuses ("A pairing code would only work on the home network").

1. Install the Tailscale app on your iPhone and sign in.
2. Put the server on the same tailnet with `TS_AUTHKEY` in the env file **before the first `docker run`**
   (section 4/5). Don't try to edit `settings.json` inside the image: it has no `vi`, copying
   `settings.json` out and back with `docker cp` stops the server from starting, and the server does not
   currently print a Tailscale login link (#171). In the Tailscale admin console (DNS page), turn on
   **MagicDNS** and **HTTPS certificates**: the iPhone needs the machine's `*.ts.net` name with a real
   certificate.

Then make a pairing code (you get one in the log once Tailscale is up; run this for a fresh one):

```sh
docker exec -it krewbot krewbot pair
```

It prints a QR code and a `krewbot://pair...` link. Scan the QR with the KrewBot iPhone app
(App Store: "KrewBot Assistant"), or paste the link on a Mac that has the app. The first device to pair
sets the server up (it connects a model, names the assistant). At a terminal `krewbot pair` waits and
says `✓ {device} paired`; it refreshes the code a few times if it expires.

The first code the container prints in its log lasts 24 hours; a later `krewbot pair` makes a fresh one.

## 7. Finish setup

On the paired device, the app walks you through connecting a model (Claude, ChatGPT, an API key, or
OpenCode's free models) and naming the assistant. Or do it from the terminal:

```sh
docker exec -it krewbot krewbot secret set model-token   # -it, so the hidden prompt shows and the token isn't echoed
docker exec krewbot krewbot finish-setup                 # writes the greeting, proves the model works
docker exec krewbot krewbot status                       # every line ok except the relay line, which is expected
```

## 8. Backing up

Stop the container first (SQLite likes it), then copy the volume and keep the key with it (in separate
places: the volume in your backup, the key in your password manager).

```sh
docker stop krewbot
docker run --rm -v krewbot:/data -v "$HOME:/backup" debian:bookworm-slim \
  sh -c 'umask 077; tar czf /backup/krewbot-data-$(date +%F).tar.gz -C /data .'
docker start krewbot
```

The `umask 077` (inside the throwaway container, where `tar` runs) keeps the archive unreadable by other
users — a backup is your chats, memory and database.

Restoring: `docker volume create krewbot`, untar into it the same way, then start with the **same**
`KREWBOT_SECRET_KEY`. With a different key the secrets can't be decrypted (the log says so).

## 9. Updating

Rebuild (or, if you have access to the private image, pull) and recreate the container with the same
volume and env file — `TS_AUTHKEY` included, so Tailscale comes back up without a sign-in:

```sh
docker build -f container/Dockerfile -t krewbot .   # from the repo root, after git pull; or docker pull …:edge if you have access
docker stop krewbot && docker rm krewbot
docker run -d --name krewbot --restart unless-stopped \
  -v krewbot:/data --env-file ~/.config/krewbot/krewbot.env \
  krewbot
```

The data stays in the volume, and the server migrates its database on start. Back up first (step 8) if
it's a version you care about. If you build from source, `git pull` and `docker build` again first.

> **No egress firewall.** A container you run yourself has no outgoing firewall: the agent's commands
> reach whatever the container can, including your cloud's metadata address (`169.254.169.254`), which can
> hand out the host's cloud credentials, and your private network (`10.0.0.0/8`, `172.16.0.0/12`,
> `192.168.0.0/16`). Run it behind a firewall that blocks those, or on a host with no cloud credentials
> (no instance role or service account) and nothing on its network you wouldn't let the agent reach.
> (Promoted here from `container/README.md`.)
>
> **Env-file keys in backups/inspect.** `--env-file` values show in `docker inspect` and are stored in the
> container's config, so a full VM backup includes `KREWBOT_SECRET_KEY`/`TS_AUTHKEY`. Treat such backups
> as secret, and make data backups with `umask 077`.

## Things that tripped me up

- **Forgetting `KREWBOT_SECRET_KEY` on a restart.** Without it the server uses the generated
  `/data/secret.key`; if you later pass a different key, the secrets can't be read. Always pass the
  same one.
- **Expecting the relay.** The log's relay line is not `ok` on a self-hosted server, by design. That is
  not an error; pairing away from home goes over Tailscale.
- **Pairing before Tailscale is up.** No pairing code is made without Tailscale, at home or not, and the
  log shows no QR until then. Put `TS_AUTHKEY` in the env file before the first `docker run`: the server
  doesn't print a login link yet (#171), the image has no `vi`, and `docker cp`-ing `settings.json` out
  and back stops the server from starting.
- **`docker exec -i … secret set`.** Without a TTY there is no hidden prompt: the token echoes and it waits
  for Ctrl-D. Use `docker exec -it … secret set`.
- **Following the `debian` Docker repo on Ubuntu.** It 404s. Use `linux/ubuntu` there, `linux/debian` on
  Debian (section 2 picks it from `/etc/os-release`).
- **The browser on a small VPS.** 2 GB is fine for chatting; heavy browser use wants 4 GB.
- **Firewall.** Don't publish port 47111 to the internet. You don't need it: connections are over
  Tailscale or the private network.
