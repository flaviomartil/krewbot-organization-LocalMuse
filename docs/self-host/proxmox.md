# Self-host guide: Proxmox (or any home server)

Written for a home server running Proxmox VE, with KrewBot in a Debian VM inside it. The same VM steps
work on any hypervisor (TrueNAS, Unraid's VM manager, a mini PC with plain Debian); Proxmox is just the
most common. If you run Docker directly on the host instead of in a VM, skip to step 3 and use the host's
`/opt/krewbot`.

Tested shape: Proxmox VE 8, a Debian 12 VM, 4 vCPU, 4 GB RAM, 32 GB disk, x86-64.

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

## 4. The data and the secret key

```sh
sudo mkdir -p /opt/krewbot/data
sudo sh -c 'umask 077; printf "KREWBOT_SECRET_KEY=%s\n" "$(openssl rand -hex 32)" > /opt/krewbot/krewbot.env'
sudo cat /opt/krewbot/krewbot.env   # save it in your password manager
```

Bind-mount `/opt/krewbot/data` as `/data` (a real folder, so your Proxmox backup of the VM captures it),
and keep the key out of the VM disk if you can: put it in your password manager and pass it each start.

## 5. Run it

```sh
docker pull ghcr.io/krewbot-organization/krewbot:edge     # docker login ghcr.io first while it's private
docker run -d --name krewbot --restart unless-stopped \
  -v /opt/krewbot/data:/data \
  --env-file /opt/krewbot/krewbot.env \
  ghcr.io/krewbot-organization/krewbot:edge
docker logs -f krewbot
```

No published ports.

## 6. Pair your iPhone or Mac

At home, on the same network, the phone pairs directly. Away from home, Tailscale:

```sh
docker run ... -e TS_AUTHKEY=tskey-auth-... ...   # on the first run
# or:
docker exec -it krewbot vi /data/settings.json    # "tailscale": {"enabled": true}
docker restart krewbot && docker logs -f krewbot
```

MagicDNS and HTTPS certificates on in the Tailscale admin console (DNS page); the Tailscale app on the
iPhone, same account.

```sh
docker exec -it krewbot krewbot pair
```

Scan the QR with the KrewBot iPhone app, or paste the link on a Mac.

## 7. Finish setup

```sh
docker exec -i krewbot krewbot secret set model-token
docker exec krewbot krewbot finish-setup
docker exec krewbot krewbot status
```

## 8. Backing up

You get two layers: the VM's own backup (Proxmox → Datacenter → Backup, or snapshots) covers
`/opt/krewbot/data`, and you can also copy just the data:

```sh
docker stop krewbot
tar czf /opt/krewbot/krewbot-data-$(date +%F).tar.gz -C /opt/krewbot/data .
docker start krewbot
```

The **secret key** is not in the VM if you kept it only in your password manager. Keep it there. A VM
backup plus the key restores everything; a backup without the key cannot read the secrets.

## 9. Updating

```sh
docker pull ghcr.io/krewbot-organization/krewbot:edge
docker stop krewbot && docker rm krewbot
docker run -d --name krewbot --restart unless-stopped \
  -v /opt/krewbot/data:/data --env-file /opt/krewbot/krewbot.env \
  ghcr.io/krewbot-organization/krewbot:edge
```

Or snapshot the VM first, then update inside it, so you can roll back.

## Things that tripped me up

- **Running it in an LXC.** Docker in an unprivileged LXC hits permission and mount errors. Use a VM.
- **Bridge networking.** The VM needs an address on your LAN (`vmbr0`, DHCP or static) so your phone can
  reach it at home and Tailscale can join.
- **VM backups and the key.** If the key is only inside the VM, a stolen VM backup has both the data and
  the key. Keeping the key outside the VM (password manager, or a separate file) is the point of the
  encryption.
- **RAM for the browser.** 2 GB is fine for chat; the Chromium browser on a virtual screen wants more.
- **Don't publish ports.** Use Tailscale.

## On the Proxmox host directly

You can also run Docker on the Proxmox host itself (it's Debian underneath), with `/data` at
`/opt/krewbot/data` on the host's storage. It's simpler, but mixing Docker with Proxmox on the host is
something Proxmox users usually avoid, and a reboot of the host restarts the container (`--restart
unless-stopped` handles that). The VM is the tidier setup.
