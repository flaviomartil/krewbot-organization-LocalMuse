# Self-host guide: a Linux VPS

Written for an always-on Linux server you rent (Hetzner, DigitalOcean, Vultr, a small Linode, and so on).
It runs KrewBot in Docker and ends with your iPhone (or Mac) paired.

Tested shape: a fresh Debian 12 or Ubuntu 24.04 install, 2 vCPU and 2 GB of RAM or more, x86-64 or ARM
(the image is built for `linux/amd64` and `linux/arm64`).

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
# Debian / Ubuntu, from Docker's own repo (the distro's docker.io is often too old)
sudo apt-get update
sudo apt-get install -y ca-certificates curl git
sudo install -m 0755 -d /etc/apt/keyrings
sudo curl -fsSL https://download.docker.com/linux/debian/gpg -o /etc/apt/keyrings/docker.asc   # .../linux/ubuntu/gpg on Ubuntu
sudo chmod a+r /etc/apt/keyrings/docker.asc
echo "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.asc] https://download.docker.com/linux/debian $(. /etc/os-release && echo "$VERSION_CODENAME") stable" |
  sudo tee /etc/apt/sources.list.d/docker.list > /dev/null
sudo apt-get update
sudo apt-get install -y docker-ce docker-ce-cli containerd.io docker-compose-plugin
sudo systemctl enable --now docker
sudo usermod -aG docker "$USER"   # log out and back in for it to take effect
```

Then `docker run --rm hello-world` should print its message.

## 3. Get the image

The published image:

```sh
docker pull ghcr.io/krewbot-organization/krewbot:edge
```

While the image is private, `docker login ghcr.io` first with a GitHub username and a classic token
that has `read:packages` (`container/README.md`).

Or build it yourself from the source (the tags say `edge` for the newest main; use a release tag like
`1.2.21` if you want a fixed version):

```sh
git clone https://github.com/krewbot-organization/localmuse.git ~/localmuse-src
cd ~/localmuse-src
docker build -f container/Dockerfile -t krewbot .
```

The build takes a while (Chromium, the engines) and wants a few GB of free disk.

## 4. Keep `/data` and the secret key safe

Everything lives in the `/data` volume: the database, chats, memory, settings, and the encrypted
secrets. Two things to protect:

1. **The volume** (`/data`): your assistant's data.
2. **`KREWBOT_SECRET_KEY`**: the key the secrets file is encrypted with. A copy of the volume alone
   cannot read the model tokens, mail passwords or vault tokens without it.

Make the key once, save it in your password manager, and pass it with an env file rather than on the
command line (so it doesn't end up in your shell history or `docker inspect` in plain sight):

```sh
mkdir -p ~/.config/krewbot
umask 077
# A 32-byte random key, hex.
printf 'KREWBOT_SECRET_KEY=%s\n' "$(openssl rand -hex 32)" > ~/.config/krewbot/krewbot.env
cat ~/.config/krewbot/krewbot.env   # copy the value into your password manager now
```

If you start without one, the server generates `/data/secret.key` on the first start and warns in the
log. That works, but then the key lives inside the very volume you are backing up, which defeats the
point of encrypting. Pass your own.

## 5. Run it

```sh
docker run -d --name krewbot --restart unless-stopped \
  -v krewbot:/data \
  --env-file ~/.config/krewbot/krewbot.env \
  ghcr.io/krewbot-organization/krewbot:edge
docker logs -f krewbot
```

(If you built it yourself, use `krewbot` instead of the `ghcr.io/...` name.)

No port is published. The server only accepts device connections on private-range addresses and over
Tailscale, and Docker's own NAT would otherwise let a published port face the internet
(`network.lanBind` defaults to `private`). You don't need to open anything in the firewall for KrewBot
to reach your tailnet or the internet, only for inbound connections, which go over Tailscale.

`docker logs -f` shows, in order: the assistant's name, a Tailscale line (a login link if Tailscale is on
and not signed in yet), and the pairing QR and `krewbot://pair...` link once a device can be reached.

Press Ctrl-C to stop following (the container keeps running).

## 6. Pair your iPhone or Mac

First, reachability. A Docker server is **not** on the KrewBot relay, so away from home your phone
reaches it over Tailscale (or at home on the same network):

1. Install the Tailscale app on your iPhone and sign in.
2. Put the server on the same tailnet. Either pass an auth key on the first run:

   ```sh
   docker run ... -e TS_AUTHKEY=tskey-auth-... ...
   ```

   or turn it on in `settings.json` and sign in through the link in the log:

   ```sh
   docker exec -it krewbot vi /data/settings.json   # set "tailscale": {"enabled": true}, save
   docker restart krewbot && docker logs -f krewbot # open the login link it prints
   ```

   In the Tailscale admin console (DNS page), turn on **MagicDNS** and **HTTPS certificates**: the
   iPhone needs the machine's `*.ts.net` name with a real certificate.

Then make a pairing code:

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
docker exec -i krewbot krewbot secret set model-token   # paste the token at the hidden prompt
docker exec krewbot krewbot finish-setup                 # writes the greeting, proves the model works
docker exec krewbot krewbot status                       # every line ok except the relay line, which is expected
```

## 8. Backing up

Stop the container first (SQLite likes it), then copy the volume and keep the key with it (in separate
places: the volume in your backup, the key in your password manager).

```sh
docker stop krewbot
docker run --rm -v krewbot:/data -v "$HOME:/backup" debian:bookworm-slim \
  tar czf /backup/krewbot-data-$(date +%F).tar.gz -C /data .
docker start krewbot
```

Restoring: `docker volume create krewbot`, untar into it the same way, then start with the **same**
`KREWBOT_SECRET_KEY`. With a different key the secrets can't be decrypted (the log says so).

## 9. Updating

Pull the new image and recreate the container with the same volume and key:

```sh
docker pull ghcr.io/krewbot-organization/krewbot:edge
docker stop krewbot && docker rm krewbot
docker run -d --name krewbot --restart unless-stopped \
  -v krewbot:/data --env-file ~/.config/krewbot/krewbot.env \
  ghcr.io/krewbot-organization/krewbot:edge
```

The data stays in the volume, and the server migrates its database on start. Back up first (step 8) if
it's a version you care about. If you build from source, `git pull` and `docker build` again first.

## Things that tripped me up

- **Forgetting `KREWBOT_SECRET_KEY` on a restart.** Without it the server uses the generated
  `/data/secret.key`; if you later pass a different key, the secrets can't be read. Always pass the
  same one.
- **Expecting the relay.** The log's relay line is not `ok` on a self-hosted server, by design. That is
  not an error; pairing away from home goes over Tailscale.
- **Pairing before Tailscale is up.** `krewbot pair` refuses ("A pairing code would only work on the home
  network") until the server is on a tailnet. Sign in first, then pair.
- **The browser on a small VPS.** 2 GB is fine for chatting; heavy browser use wants 4 GB.
- **Firewall.** Don't publish port 47111 to the internet. You don't need it: connections are over
  Tailscale or the private network.
