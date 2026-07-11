# NGINX Proxy Manager
A self-hosted reverse proxy manager with a clean web UI. Handles SSL termination, proxy routing, access control, and Let's Encrypt certificate management — all without touching config files manually. Built on top of Nginx, managed through a GUI running on port 81.
Runs as a Docker container on a Proxmox LXC. All traffic to your internal services (Home Assistant, Immich, etc.) routes through NPM which handles HTTPS and forwards to the correct internal IP and port.

## Installation
Step 1 — Create a VM/Container/LXC
Step 2 — Update System and Install Docker
```
apt update && apt upgrade -y
```

### Install dependencies
```
apt install -y ca-certificates gnupg lsb-release wget
```

### Add Docker GPG key
```
wget -O /etc/apt/keyrings/docker.asc \
  https://download.docker.com/linux/ubuntu/gpg

chmod a+r /etc/apt/keyrings/docker.asc
```

### Add Docker repo
```
echo \
  "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.asc] \
  https://download.docker.com/linux/ubuntu \
  $(. /etc/os-release && echo "$VERSION_CODENAME") stable" | \
  tee /etc/apt/sources.list.d/docker.list > /dev/null
```

### Install Docker
```
apt update
apt install -y docker-ce docker-ce-cli containerd.io docker-compose-plugin
```

### Verify
```
docker --version
docker compose version
```

If apt update fails with 404 errors (old Ubuntu release), fix the repos first:
```
shellsed -i 's|http://archive.ubuntu.com/ubuntu|http://old-releases.ubuntu.com/ubuntu|g' /etc/apt/sources.list
sed -i 's|http://security.ubuntu.com/ubuntu|http://old-releases.ubuntu.com/ubuntu|g' /etc/apt/sources.list
apt update && apt upgrade -y
```

Step 3 — Create Working Directory
```
mkdir -p /opt/nginx-proxy-manager
cd /opt/nginx-proxy-manager
nano docker-compose.yml
```

Step 4 — Docker Compose File
```
name: nginx-proxy-manager
services:
  nginx-proxy-manager:
    image: jc21/nginx-proxy-manager:latest
    container_name: nginx-proxy-manager
    restart: always
    ports:
      - '80:80'
      - '443:443'
      - '81:81'
    volumes:
      - ./data:/data
      - ./letsencrypt:/etc/letsencrypt
```
Port          Purpose
80         HTTP inbound
443        HTTPS inbound
81         NPM web admin UI

Step 5 — Start the Container
```
docker compose up -d

# Verify it's running
docker ps
```

Step 6 — First Login
Browse to `http://YOUR-CONTAINER-IP:81`


## Wipe and Start Fresh
If you need to reset NPM completely and start from scratch:
```
cd /opt/nginx-proxy-manager
docker compose down
rm -rf ./data ./letsencrypt
docker compose up -d
```
This wipes all proxy hosts, certificates, access lists, and settings. Start completely clean.


## Proxy Hosts
Routes an external domain name to an internal IP and port.
`Hosts → Proxy Hosts → Add Proxy Host`
### Details Tab:

| Field                 | Value                                        |
|-----------------------|----------------------------------------------|
| Domain Names          | service.yourdomain.com                       |
| Scheme                | http                                         |
| Forward Hostname/IP   | Internal IP (e.g. 10.0.0.92)                 |
| Forward Port          | Service port (e.g. 8123)                     |
| Cache Assets          | Off                                          |
| Block Common Exploits | On                                           |
| Websockets Support    | On (required for Home Assistant and similar) |

### SSL Tab (after cert is created — see SSL section below):
| Field           | Value            |
|-----------------|------------------|
| SSL Certificate | Select your cert |
| Force SSL       | On               |
| HTTP/2 Support  | On               |
| HSTS Enabled    | On               |


## Access Lists
Restricts which IPs can reach a proxy host. Used to lock internal services to LAN only so they are never reachable from the internet even if the domain resolves publicly.
`Access Lists → Add Access List`
### Details Tab:
| Field | Value    |
|-------|----------|
| Name  | LAN Only |

### Rules Tab
| Rule  | Value       |
|-------|-------------|
| Allow | 10.0.0.0/24 | # Or whatever your LAN IP Schema is. 192.168.X.X
| Deny  | all         |

After creating the list, apply it to a proxy host:
`Proxy Hosts → Edit Host → Details Tab → Access List → LAN Only`

## SSL Certificates
Uses Let's Encrypt DNS challenge via Cloudflare to issue a wildcard or specific subdomain certificate. Does not require port 80 to be open to the internet.
`Certificates → Add Certificate → Let's Encrypt`

| Field                   | Value                                      |
|-------------------------|--------------------------------------------|
| Domain Names            | service.yourdomain.com or *.yourdomain.com |
| Key Type                | ECDSA 256                                  |
| DNS Provider            | Cloudflare                                 |
| Credentials / API Token | Your Cloudflare API token                  |

Create it at `cloudflare.com → Profile → API Tokens → Create Token`


