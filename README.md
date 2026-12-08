# Ansible Homelab Infrastructure Template

[![Lint](https://github.com/KrzysztofKaletkaDev/ansible-homelab-template/actions/workflows/lint.yml/badge.svg)](https://github.com/KrzysztofKaletkaDev/ansible-homelab-template/actions/workflows/lint.yml)

A production-grade, declarative **Infrastructure as Code (IaC)** template for automating core homelab services on Enterprise Linux (AlmaLinux / RHEL 9).

This project demonstrates an automated deployment of a containerized infrastructure stack featuring an internal DNS resolver with ad-blocking, a custom-compiled Caddy reverse proxy with automated Let's Encrypt TLS certificates via the Cloudflare DNS-01 challenge, a self-hosted password manager (Vaultwarden), a service dashboard (Homepage), a LAN-only live camera wall (go2rtc), and strict security isolation via Ansible Vault.

---

## 🏗 System Architecture

```mermaid
graph TD
    Client[LAN Clients / Devices] -->|DNS Queries :53| Blocky[Blocky DNS Resolver]
    Client -->|HTTPS :443 / HTTP :80| Caddy[Caddy Reverse Proxy]

    subgraph core_node ["Core Node (AlmaLinux 9 / Docker Engine)"]
        CloudflareTunnel[Cloudflare Tunnel Client / cloudflared] -->|https://caddy:443 SNI via originServerName, caddy-ingress network| Caddy
        Blocky -->|Custom DNS Rewrites| Caddy
        Caddy -->|file_server /srv/portfolio| Portfolio[Static portfolio site]
        Caddy -->|Ingress Response| Homepage[Homepage Gateway]
        Caddy -->|Ingress Response| Vaultwarden[Vaultwarden Password Manager]
        Caddy -->|Ingress Response| Grafana[Grafana Dashboards]
        Caddy -->|file_server /srv/kamery| CameraWall[Camera wall page]
        Caddy -->|/api/ws + player JS only, caddy-ingress network| Go2rtc[go2rtc live view]

        subgraph monitoring ["Monitoring Stack (compose network)"]
            Prometheus[Prometheus] -->|scrape| NodeExporter[node_exporter]
            Prometheus -->|scrape| Cadvisor[cAdvisor]
        end
        Grafana -->|query| Prometheus
        Prometheus -->|scrape :4000 on host| Blocky
    end

    Caddy -->|HTTPS Reverse Proxy| QNAP[QNAP Storage NAS]
    Client -->|WebRTC :8555/udp| Go2rtc
    Go2rtc -->|RTSP pull, view only| Cameras[IP Cameras]
    QNAP -->|QVR records directly| Cameras

    Cloudflare[Cloudflare DNS API] <-->|ACME DNS-01 Challenge| Caddy
```

---

## 🚀 Key Features & Architectural Design

- **Infrastructure as Code (IaC):** Idempotent Ansible playbooks with modular, custom-crafted roles (`chrony`, `docker`, `blocky`, `portfolio`, `camera_wall`, `caddy`, `monitoring`, `vaultwarden`, `homepage`, `go2rtc`, `cloudflared`).
- **Multi-Stage Container Compilation:** Custom-built Caddy Docker image using `xcaddy` to embed the Cloudflare DNS module for automated wildcard SSL certificate issuance (`*.domain.com`).
- **Automated ACME DNS-01 Challenge:** Automated SSL/TLS issuance without exposing HTTP ports to the public Internet.
- **Ad-Blocking & Privacy DNS:** Containerized Blocky DNS resolver with local DNS rewrites (`customDNS`) and external blocklists.
- **Self-Hosted Password Manager:** Vaultwarden (Bitwarden-compatible server) deployed behind Caddy, with no ports published directly — reachable only through the reverse proxy's internal Docker network.
- **Unified Service Dashboard:** Homepage, auto-discovering running containers via the Docker socket (read-only) and surfacing host resource stats.
- **Monitoring & Observability as Code:** Prometheus, Grafana, node_exporter and cAdvisor deployed behind Caddy. Grafana dashboards (datasources, providers, JSON panels) are provisioned entirely as code from Jinja2 templates with `allowUiUpdates: false` — not clicked together in the UI — and Prometheus collects host metrics, container metrics, and Blocky's own DNS metrics.
- **LAN-only Live Camera Wall:** go2rtc restreams the IP cameras for viewing only (recording stays on the NAS, pulling from the cameras directly) and a static grid page is served by Caddy at `kamery.<domain>` behind `basic_auth` (optionally skipped for a pinned kiosk address, [ADR-0012](docs/adr/0012-camera-wall-login-exception-by-client-address.md)). Caddy forwards an allowlist of paths to go2rtc — `/api/ws` and the two player scripts — because the rest of the go2rtc API exposes camera passwords and live config editing. One camera list in `group_vars` drives both the go2rtc config (with credentials) and the public `cameras.json` (labels and stream names only). No tunnel ingress: the view is reachable from the LAN only. See [ADR-0011](docs/adr/0011-live-camera-view-via-go2rtc.md).
- **Zero-Trust Ingress via Cloudflare Tunnel:** A locally-managed `cloudflared` tunnel (`config.yml` provisioned as code) exposes the domain to the Internet without opening a single inbound port on the host — no firewalld changes, outbound-only connection to Cloudflare's edge.
- **Enterprise DevSecOps Practices:** Strict separation of environment logic, topology, and encrypted secrets using Ansible Vault. Sensitive data is sanitized from version control via `.gitignore` patterns.
- **System Integration:** Automated configuration of system services (`systemd`), group privileges, and dynamic package repository resolution on Enterprise Linux.
- **Reliable Host Clock:** The `chrony` role runs first and lets chrony step the clock whenever it is more than 1 s off (`makestep 1 -1`), not only right after boot, so a suspended and resumed VM cannot stay hours behind and break TOTP in Vaultwarden or ACME in Caddy. Only that line and `rtcsync` are managed; the rest of the distribution's `chrony.conf` is left as shipped. See [ADR-0014](docs/adr/0014-chrony-step-clock-at-any-time.md).

---

## 📊 Monitoring & Observability

Metrics are collected by Prometheus and visualised in Grafana, with all dashboards provisioned as code (`allowUiUpdates: false` — the JSON definitions in this repo are the single source of truth).

### Host metrics (node_exporter)

![Grafana node_exporter dashboard showing CPU, memory, filesystem and load](docs/images/grafana-node-exporter-dashboard.png)

### Per-container metrics (cAdvisor)

![Grafana cAdvisor dashboard showing CPU, memory and network per container](docs/images/grafana-cadvisor-dashboard.png)

### Service dashboard (Homepage)

![Homepage dashboard with service status indicators](docs/images/homepage-dashboard.png)

---

## 📂 Repository Layout

```text
.
├── ansible.cfg                 # Global Ansible execution & privilege escalation settings
├── site.yml                    # Main infrastructure orchestration playbook
├── Vagrantfile                 # Disposable AlmaLinux 9 VM for testing site.yml before production
├── .gitignore                  # DevSecOps protection rules preventing secret leaks
├── .github/
│   └── workflows/
│       └── lint.yml            # CI: ansible-lint, yamllint, ansible-playbook --syntax-check on every PR
├── .pre-commit-config.yaml     # Local pre-commit hooks (ansible-lint + yamllint)
├── .ansible-lint                # ansible-lint rules/configuration
├── .yamllint                    # yamllint rules/configuration
├── requirements-dev.txt        # Python dev dependencies (ansible-lint, yamllint, ...)
├── collections/
│   └── requirements.yml        # Required Ansible Galaxy collections
├── docs/
│   ├── images/                 # Screenshots referenced from this README
│   └── adr/                    # Architecture Decision Records (MADR-lite)
├── inventory/
│   └── hosts.yml.example       # Node topology & IP mapping template
├── group_vars/
│   ├── all/
│   │   └── vars.yml.example    # Global infrastructure variables template
│   └── core_nodes/
│       └── vault.yml.example   # Encrypted secrets template (Ansible Vault)
└── roles/
    ├── chrony/                 # Time sync: chrony steps the clock at any offset > 1 s (ADR-0014)
    ├── docker/                 # Official Docker CE Engine & Compose Plugin installation
    ├── blocky/                 # Blocky DNS Resolver container deployment & configuration
    ├── portfolio/              # Clones the static kaletkadev.com site for Caddy's file_server
    │   └── molecule/            # Molecule test scenario for this role
    ├── camera_wall/            # Static camera grid page (index.html + cameras.json) for Caddy's file_server
    ├── caddy/                  # Custom Caddy Reverse Proxy deployment & xcaddy build
    ├── monitoring/              # Prometheus, node_exporter, cAdvisor & Grafana (dashboards as code)
    ├── vaultwarden/            # Vaultwarden (Bitwarden-compatible) password manager deployment
    ├── homepage/               # Homepage service dashboard deployment & configuration
    ├── go2rtc/                 # go2rtc live-view restreamer for the IP cameras (view only, no recording)
    └── cloudflared/            # Zero-trust ingress via a locally-managed Cloudflare Tunnel
```

---

## 🛠 Deployment & Usage

### 1. Prerequisites

- **Control Node:** Linux workstation with `ansible-core` (2.15+) installed.
- **Target Host:** Machine running AlmaLinux 9 (or RHEL/Rocky Linux 9) with SSH access and sudo privileges.
- **Testing Environment (recommended):** Vagrant with a libvirt/KVM or VirtualBox provider. The included `Vagrantfile` spins up a disposable AlmaLinux 9 VM and runs the full `site.yml` playbook against it (`vagrant up` / `vagrant provision`), so role changes — especially anything touching `become: yes`, firewalld, or Docker image builds — can be validated before ever touching a production host.

### 2. Parameterization

Clone the repository and prepare your local configuration files from the provided templates:

```bash
git clone https://github.com/KrzysztofKaletkaDev/ansible-homelab-template.git
cd ansible-homelab-template

# Copy environment templates
cp inventory/hosts.yml.example inventory/hosts.yml
cp group_vars/all/vars.yml.example group_vars/all/vars.yml
cp group_vars/core_nodes/vault.yml.example group_vars/core_nodes/vault.yml
```

- Fill in target IP addresses in `inventory/hosts.yml`.
- Define your system username, domain, and internal network targets in `group_vars/all/vars.yml`.
- Put your Cloudflare API token in `group_vars/core_nodes/vault.yml` and encrypt it:

```bash
ansible-vault encrypt group_vars/core_nodes/vault.yml
```

#### Camera wall (`go2rtc` + `camera_wall`)

- In `group_vars/all/vars.yml`, define `go2rtc_cameras` — one entry per camera (`id`, `label`, `host`, `sub_path`, optional `main_path`, `credentials`, `transcode`, `mode`, `fit`; see the comments in `vars.yml.example`). Optionally override `go2rtc_dir`, `go2rtc_version`, `camera_wall_dir`, `camera_wall_subdomain` and `camera_wall_user`. Copying `vars.yml.example` again does not update an existing `vars.yml` — add the new keys by hand.
- In `group_vars/core_nodes/vault.yml`, add `vault_go2rtc_credentials` — a map keyed by each camera's `credentials` value, with `user` and `password`. Quote every value. Special characters are fine (the role percent-encodes them), and an empty `user: ""` is valid for password-only accounts.
- Also in `vault.yml`, add `vault_camera_wall_password_hash` — the bcrypt hash for the page's `basic_auth` login (user `camera_wall_user`, `kamery` by default). Generate it with Caddy itself:

```bash
# on the host, once Caddy is running
docker exec -it caddy caddy hash-password
# or anywhere with Docker
docker run --rm -it caddy:2.11-alpine caddy hash-password
```

Paste the printed `$2a$...` string as the value. The Caddyfile embeds it, which is why the rendered `Caddyfile` is written with mode `0600`.

- Optionally, list a wall kiosk's address in `camera_wall_trusted_ips` (e.g. `["10.0.0.69"]`) to let it skip the login — only the login: the path allowlist and the final 403 still apply. The address must be pinned by a DHCP reservation, and it must be a LAN client address, never a Docker one; the `caddy` role refuses Docker gateways and `172.16.0.0/12`. See [ADR-0012](docs/adr/0012-camera-wall-login-exception-by-client-address.md).

The page is LAN-only: Blocky resolves `kamery.<domain>` to the host and there is deliberately no Cloudflare Tunnel ingress for it. Cameras that need WebRTC (`mode: webrtc`) also need UDP `8555` to reach the host from the viewing clients' network segment — a router rule that lives outside this repo.

### 3. One-time Cloudflare Tunnel bootstrap

The `cloudflared` role deploys a **locally-managed** tunnel — it provisions the runtime and `config.yml` as code, but it does not create the tunnel itself. Before the first `site.yml` run, authenticate and create the tunnel manually from the `cloudflared` CLI on your workstation:

```bash
cloudflared tunnel login
cloudflared tunnel create <tunnel-name>
cloudflared tunnel route dns <tunnel-name> <domain_name>
cloudflared tunnel route dns <tunnel-name> www.<domain_name>
```

Both DNS records are required: the apex serves the static site and `www` is a permanent redirect to it. Without the second record, `www` has no route into the tunnel and returns an error on a fresh deployment.

Take the tunnel ID and the generated credentials JSON from this step and put them into `group_vars/core_nodes/vault.yml` as `vault_cloudflared_tunnel_id` and `vault_cloudflared_credentials_json` before encrypting the file. Without this manual step, a fresh clone of this repository has nothing for the `cloudflared` role to point at and the playbook run for that role will fail.

### 4. Deploy

Apply the full infrastructure deployment:

```bash
ansible-playbook -i inventory/hosts.yml site.yml --ask-vault-pass
```

### 5. Continuous Integration

Every push and pull request triggers the [Lint workflow](.github/workflows/lint.yml): `ansible-lint`, `yamllint`, and an `ansible-playbook --syntax-check` run against `site.yml` with the example inventory/vars templates copied into place. This catches malformed roles and broken syntax before a change ever reaches a Vagrant VM or production host.

The same workflow also runs a `molecule test` scenario for the `portfolio` role — it's the only role that can be verified in a plain container: it doesn't depend on `community.docker.docker_compose_v2` (which needs a Docker daemon inside the test container) or on firewalld/D-Bus like the roles that manage the host firewall.

---

## 🔒 Security Principles Applied

- **Zero Secret Leakage:** `.gitignore` enforces strictly parameterized `.example` templates while excluding production variables and state files.
- **Least Privilege Enforcement:** Service configuration files generated on target nodes strictly enforce system permissions (`0644` for files, `0755` for directories, `0600` for any generated file embedding a Vault secret — e.g. Caddy's `docker-compose.yml` with the Cloudflare API token, the monitoring stack's `docker-compose.yml` with the Grafana admin password, Caddy's `Caddyfile` with the camera wall `basic_auth` hash, and go2rtc's `go2rtc.yaml` with the camera credentials).
- **Minimized Host Exposure:** None of the monitoring containers (Prometheus, node_exporter, cAdvisor, Grafana) publish ports directly to the host — Grafana is reachable exclusively through Caddy over the internal `caddy-ingress` Docker network, the same isolation model used for Vaultwarden. Blocky is the exception: it must answer DNS on the host's network, so the `blocky` role publishes `53/tcp`, `53/udp`, and its Prometheus metrics endpoint `4000/tcp`, opening all three in `firewalld` for the local network. This is accepted as a homelab-scoped trade-off, not hidden — a stricter setup would scope those firewalld rules to a rich rule restricted to the LAN source subnet instead of the whole zone. go2rtc publishes only `8555/udp` (WebRTC media); its API (`1984`) and built-in RTSP server (`8554`) stay on the internal Docker network, and Caddy forwards only the paths the player needs.
- **Encrypted State:** All API tokens and credentials stored within the repository structure are encrypted using AES-256 via Ansible Vault.

---

## 👨‍💻 Author

**Krzysztof** — Systems Administrator / Infrastructure Engineer

Focusing on Linux Systems Administration, Cloud Architectures, and Infrastructure Automation.
