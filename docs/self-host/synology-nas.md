# Self-host guide: a Synology NAS (and other NAS)

Written for a Synology with Container Manager (DSM 7.2 or later). The same steps work on a QNAP
(Container Station) or a TerraMaster, with the NAS's own Docker UI in place of Synology's; the notes at the
end cover the differences.

Tested shape: a Synology DS923+ (x86-64) on DSM 7.2. ARM-based Synology models (the `aarch64` ones) work
too, since the image is built for `linux/amd64` and `linux/arm64`, but they are slower.

## 1. The machine

- **Architecture:** Intel/AMD models (`x86_64`) or ARM models (`aarch64`). Check in DSM: Control Panel →
  Info Center, or over SSH with `uname -m`.
- **RAM:** 4 GB or more if you want to use the browser; 2 GB runs the assistant itself.
- **Disk:** a shared folder on your volume with a few GB free for the image and the data.
- **DSM:** 7.2 or later (Container Manager replaced the old "Docker" package).

## 2. Install Container Manager

Package Center → search **Container Manager** → Install. Then enable SSH if you want the commands below:
Control Panel → Terminal & SNMP → Enable SSH service.

Log in over SSH as an admin user and use `sudo` (the `docker` commands need root or the `docker` group):

```sh
ssh admin@your-nas
sudo docker version
```

## 3. Keep the data on a shared folder, not a Docker volume

On a NAS you want `/data` on a real shared folder (so it is in your NAS backups and snapshots), not in
Docker's hidden volume. Make a folder in File Station, say `/volume1/docker/krewbot/data`, and run the
container with:

```sh
-v /volume1/docker/krewbot/data:/data
```

The server checks that `/data` is a mount and warns if it isn't; a bind-mounted shared folder counts as one.

## 4. The secret key

Same as anywhere: save it in your password manager and pass it every start.

```sh
sudo mkdir -p /volume1/docker/krewbot
sudo sh -c 'umask 077; printf "KREWBOT_SECRET_KEY=%s\n" "$(openssl rand -hex 32)" > /volume1/docker/krewbot/krewbot.env'
sudo cat /volume1/docker/krewbot/krewbot.env   # copy it into your password manager, then keep the file private
```

The key encrypts `/data/secrets.json` (model tokens, mail and vault passwords). Without it the server
makes its own key inside `/data`, and a backup of the folder would expose the secrets.

## 5. Run it

From SSH:

```sh
sudo docker pull ghcr.io/krewbot-organization/krewbot:edge          # docker login ghcr.io first while it's private
sudo docker run -d --name krewbot --restart unless-stopped \
  -v /volume1/docker/krewbot/data:/data \
  --env-file /volume1/docker/krewbot/krewbot.env \
  ghcr.io/krewbot-organization/krewbot:edge
sudo docker logs -f krewbot
```

Or in Container Manager: **Image** → pull `ghcr.io/krewbot-organization/krewbot:edge`, then
**Container** → Create → pick the image, add the folder bind `/volume1/docker/krewbot/data` → `/data`, add
the environment variable `KREWBOT_SECRET_KEY` (from the file), and set the container to restart
automatically.

Don't publish any port. Devices reach it over Tailscale or on your home network.

## 6. Pair your iPhone or Mac

The NAS is on your home network, so a phone on the same Wi-Fi can pair directly. Away from home you need
Tailscale (install the Tailscale app on the phone and put the NAS on the tailnet):

```sh
# optional: join the tailnet with an auth key from the Tailscale admin console
sudo docker run ... -e TS_AUTHKEY=tskey-auth-... ...
# or turn Tailscale on in settings.json and sign in through the link in the log
sudo docker exec -it krewbot vi /data/settings.json   # "tailscale": {"enabled": true}
sudo docker restart krewbot && sudo docker logs -f krewbot
```

In the Tailscale admin console (DNS page), turn on MagicDNS and HTTPS certificates.

Then:

```sh
sudo docker exec -it krewbot krewbot pair
```

Scan the QR with the KrewBot iPhone app, or paste the link on a Mac. The first device sets it up
(model, name); later `krewbot pair` adds more.

## 7. Finish setup

On the app, or from the terminal:

```sh
sudo docker exec -i krewbot krewbot secret set model-token
sudo docker exec krewbot krewbot finish-setup
sudo docker exec krewbot krewbot status
```

## 8. Backing up

Your NAS already backs up shared folders. The only thing outside it is the **secret key**: keep it in
your password manager. To back up `/data` by hand (Hyper Backup, snapshots, or a copy):

```sh
sudo docker stop krewbot
sudo tar czf /volume1/docker/krewbot/krewbot-data-$(date +%F).tar.gz -C /volume1/docker/krewbot/data .
sudo docker start krewbot
```

Stop the container first so the SQLite database is copied cleanly. Restore by untarring into the same
folder and starting with the same `KREWBOT_SECRET_KEY`.

## 9. Updating

```sh
sudo docker pull ghcr.io/krewbot-organization/krewbot:edge
sudo docker stop krewbot && sudo docker rm krewbot
sudo docker run -d --name krewbot --restart unless-stopped \
  -v /volume1/docker/krewbot/data:/data \
  --env-file /volume1/docker/krewbot/krewbot.env \
  ghcr.io/krewbot-organization/krewbot:edge
```

In Container Manager: pull the new image, stop and delete the container (keep the folder), and create it
again with the same folder and variable. The data stays; the server migrates its database on start.

## Things that tripped me up

- **A Docker volume instead of a shared folder.** It works, but the data is then hidden where your NAS
  backups don't reach it. Bind it to a shared folder.
- **`sudo`.** Container Manager runs Docker as root; over SSH, `docker` without `sudo` says permission
  denied unless your user is in the `docker` group.
- **The FUSE binaries in the image.** The image has `fuse3` and `gocryptfs`, but they are only used by
  KrewBot's hosted cloud setup (volume encryption and cloud storage). A self-hosted NAS container never
  uses them, so a NAS without `/dev/fuse` passed in is fine.
- **ARM models are slow.** The image pulls and the browser are much slower on an ARM Synology than on an
  x86 one. Chatting is fine; the browser is not great.
- **Don't expose it.** No published ports: the assistant is not meant to face the internet.

## Other NAS

- **QNAP:** install **Container Station** from the App Center, enable SSH, and the same `docker` commands
  work (as `admin` with `sudo`). Keep `/data` on a shared folder (`/share/CACHEDEV1_DATA/...`). QNAP's
  Docker version is sometimes old; a recent Container Station from the App Center is fine.
- **TrueNAS SCALE:** use the Apps/Docker UI or `docker` over SSH; `/mnt/<pool>/apps/krewbot/data` for
  `/data`. x86-64 only there.
- **Unraid:** there is a Docker UI; map `/mnt/user/appdata/krewbot/data` to `/data` and add the
  `KREWBOT_SECRET_KEY` variable.
