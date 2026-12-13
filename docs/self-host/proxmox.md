# Self-host guide: Proxmox (or any home server)

Written for a home server running Proxmox VE, with KrewBot in a Debian VM inside it. The same VM steps
work on any hypervisor (TrueNAS, Unraid's VM manager, a mini PC with plain Debian); Proxmox is just the
most common. If you run Docker directly on the host instead of in a VM, skip to step 3 and use the host's
`/opt/krewbot`.

Written for: Proxmox VE 8, a Debian 12 VM, 4 vCPU, 4 GB RAM, 32 GB disk, x86-64. This guide is **not**
claimed as run end-to-end on Proxmox by the author — the maintainer-verified run behind these fixes was
x86-64 Ubuntu (see `linux-vps.md`) — so if you run it in a VM, please report what worked and what didn't.

## 1. The machine

- **Hypervisor:** Proxmox VE 8.x on an x86-64 host.
- **VM, not an LXC container.** KrewBot's image wants a normal kernel with Docker inside. An unprivileged
  LXC fights Docker's namespaces and mounts; a VM just works. (If you insist on an LXC, it must be
  privileged with `nesting=1` and `keyctl=1`, and it's more fragile.)
- **VM size:** 2 vCPU / 2 GB runs the assistant; give it 4 vCPU / 4 GB if you'll use the browser a lot.
  32 GB disk is plenty.
- **Architecture:** x86-64 host, so `linux/amd64`; the same VM on an ARM host would pull `linux/arm64`.

## 2. Make the VM

In the Proxmox UI: **Create VM** → ISO image: a Debian 12 netinst ISO (downloaded to your `local:iso`
storage) → 2-4 vCPU → 2-4 GB RAM → 32 GB disk → network in the default `vmbr0` bridge. Install Debian
(no desktop), set a user with sudo, and enable SSH.

Log in:

```sh
ssh you@the-vm-ip
```

## 3. Install Docker

```sh
sudo apt-get update
sudo apt-get install -y ca-certificates curl git
sudo install -m 0755 -d /etc/apt/keyrings
sudo curl -fsSL https://download.docker.com/linux/debian/gpg -o /etc/apt/keyrings/docker.asc
sudo chmod a+r /etc/apt/keyrings/docker.asc
echo "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.asc] https://download.docker.com/linux/debian $(. /etc/os-release && echo "$VERSION_CODENAME") stable" |
  sudo tee /etc/apt/sources.list.d/docker.list > /dev/null
sudo apt-get update
sudo apt-get install -y docker-ce docker-ce-cli containerd.io docker-compose-plugin
sudo usermod -aG docker "$USER"   # log out and back in
docker run --rm hello-world
```

(This VM is Debian, so `linux/debian` above is right. On an Ubuntu VM use `linux/ubuntu` instead —
the `debian` URL 404s there and breaks later `apt-get update` runs; see `linux-vps.md`.)

## 4. The data and the secret key

```sh
sudo mkdir -p /opt/krewbot/data
sudo chmod 700 /opt/krewbot   # only root can open this folder (see below)
sudo sh -c 'umask 077; printf "KREWBOT_SECRET_KEY=%s\n" "$(openssl rand -hex 32)" > /opt/krewbot/krewbot.env'
sudo cat /opt/krewbot/krewbot.env   # save it in your password manager
```

Bind-mount `/opt/krewbot/data` as `/data` (a real folder, so your Proxmox backup of the VM captures it).

> **Keep the folder root-only, and mind what `--env-file` does to VM backups.** `/opt/krewbot` stays
> `chmod 700`: the container's user number may match an account on the VM/host, which could then read the
> database under `/opt/krewbot/data`. Only root can read `krewbot.env`, so the `docker run --env-file`
> and `tar` commands below need `sudo`. Also: `--env-file` values show in `docker inspect` and Docker
> stores them in the container's config — so a **full VM backup includes the key** (`KREWBOT_SECRET_KEY`
> and any `TS_AUTHKEY`) even though the key file itself is separate. Treat VM backups as secret material;
> keeping the key *also* in your password manager is what lets you restore, not what keeps a stolen VM
> backup safe.

> **No egress firewall.** A container you run yourself has no outgoing firewall (`container/README.md`):
> the agent's commands reach whatever the container can, including `169.254.169.254` (cloud metadata) and
> your private network (`10.0.0.0/8`, `172.16.0.0/12`, `192.168.0.0/16`). On a home LAN keep that in mind
> for what the agent could reach, or block those with your firewall.

## 5. Run it

The image is still private, so the pull fails unless you `docker login ghcr.io` first with a token that
has `read:packages`. Without access, build it (the maintainer-verified Ubuntu run: ~5 minutes and 9 GB
of disk on 4 vCPUs; see `linux-vps.md`):

```sh
sudo docker build -f container/Dockerfile -t krewbot .   # from the repo root
sudo sh -c 'printf "TS_AUTHKEY=tskey-auth-...\n" >> /opt/krewbot/krewbot.env'   # before the first run
sudo docker run -d --name krewbot --restart unless-stopped \
  -v /opt/krewbot/data:/data \
  --env-file /opt/krewbot/krewbot.env \
  krewbot
sudo docker logs -f krewbot
```

(If you pulled the private image, use its `ghcr.io/...` name instead of `krewbot`.)

No published ports.

## 6. Pair your iPhone or Mac

**No pairing code is made without Tailscale, at home or not** — being on the same LAN is not enough, and
until the VM is on a tailnet the log shows no QR. Put `TS_AUTHKEY` in `krewbot.env` before the first
`docker run` (above). Don't edit `settings.json` inside the image instead: it has no `vi`, copying it out
and back with `docker cp` stops the server from starting, and the server does not currently print a
Tailscale login link (#171).

MagicDNS and HTTPS certificates on in the Tailscale admin console (DNS page); the Tailscale app on the
iPhone, same account.

```sh
docker exec -it krewbot krewbot pair
```

Scan the QR with the KrewBot iPhone app, or paste the link on a Mac. Redacted example once Tailscale is
up (full transcript in `linux-vps.md`): `On your tailnet as <redacted>.ts.net.`, then the QR and
`krewbot://pair?<redacted>`, then `✓ <device> paired.`

## 7. Finish setup

```sh
docker exec -it krewbot krewbot secret set model-token   # -it: hidden prompt, no echo
docker exec krewbot krewbot finish-setup
docker exec krewbot krewbot status
```

## 8. Backing up

You get two layers: the VM's own backup (Proxmox → Datacenter → Backup, or snapshots) covers
`/opt/krewbot/data`, and you can also copy just the data:

```sh
sudo docker stop krewbot
sudo sh -c 'umask 077; tar czf /opt/krewbot/krewbot-data-$(date +%F).tar.gz -C /opt/krewbot/data .'
sudo docker start krewbot
```

`sudo` on both: only root can read the data under `chmod 700 /opt/krewbot`, and `umask 077` keeps the
backup unreadable by other users. Keep the **secret key** in your password manager too — but note the
warning in step 4: a full VM backup may already contain it via the container config (`--env-file` values
show in `docker inspect` and are stored there). A `tar` backup of just `/opt/krewbot/data` does not
contain the key; a VM backup taken with `--env-file` in use effectively does.

## 9. Updating

```sh
sudo docker build -f container/Dockerfile -t krewbot .   # or sudo docker pull …:edge if you have access to the private image
sudo docker stop krewbot && sudo docker rm krewbot
sudo docker run -d --name krewbot --restart unless-stopped \
  -v /opt/krewbot/data:/data --env-file /opt/krewbot/krewbot.env \
  krewbot
```

Or snapshot the VM first, then update inside it, so you can roll back.

## Things that tripped me up

- **Running it in an LXC.** Docker in an unprivileged LXC hits permission and mount errors. Use a VM.
- **Bridge networking.** The VM needs an address on your LAN (`vmbr0`, DHCP or static) so your phone can
  reach it at home and Tailscale can join.
- **VM backups and the key.** `--env-file` values show in `docker inspect` and are stored in the
  container's config, so a full VM backup includes `KREWBOT_SECRET_KEY`/`TS_AUTHKEY` — a stolen VM backup
  then has both the data and the key. Treat VM backups as secret; a `tar` of just the data folder (above)
  does not contain the key, which is why it also belongs in your password manager.
- **`Permission denied` on `--env-file` / `tar`.** Only root can read under `chmod 700 /opt/krewbot`, so
  those commands need `sudo`.
- **No QR in the log.** No pairing code without Tailscale, even at home. `TS_AUTHKEY` before the first
  run; the image has no `vi` and `docker cp` of `settings.json` breaks startup.
- **RAM for the browser.** 2 GB is fine for chat; the Chromium browser on a virtual screen wants more.
- **Don't publish ports.** Use Tailscale.

## On the Proxmox host directly

You can also run Docker on the Proxmox host itself (it's Debian underneath), with `/data` at
`/opt/krewbot/data` on the host's storage. It's simpler, but mixing Docker with Proxmox on the host is
something Proxmox users usually avoid, and a reboot of the host restarts the container (`--restart
unless-stopped` handles that). The VM is the tidier setup.
