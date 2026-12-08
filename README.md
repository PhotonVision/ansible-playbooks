# Running these scripts

1. Install ansible. I did this via pip
2. Install via `ansible-galaxy collection install community.docker`
2. Copy your ssh key to the maven servers. Right now, mcm001 is hard-coded in inventory.ini
3. Run: `ansible-playbook -i inventory.ini playbook.yaml -K`

Old vps:
148.135.85.134

New vps:
172.245.224.28 (Debian 13 trixie)

# Apt repositories

apt-key is removed in Debian 13, so each third-party repo has its own keyring
and a `signed-by` option in its source:

- Caddy: `/usr/share/keyrings/caddy-stable-archive-keyring.gpg`, `/etc/apt/sources.list.d/caddy-stable.list`
- Docker: `/etc/apt/keyrings/docker.gpg`, `/etc/apt/sources.list.d/docker.list` (Debian repo, suite from `ansible_distribution_release`)
