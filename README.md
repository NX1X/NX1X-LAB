# NX1X LAB

![Active Since](https://img.shields.io/badge/Active%20Since-May%202023-blue?style=flat-square)
![Visitors](https://visitor-badge.laobi.icu/badge?page_id=NX1X.homelab)


## About This Project

I've always been a multi-disciplinary person - every layer of technology interests me, from bare metal to the application.

NX1X LAB started in May 2023 as a homelab, and since March 2025 it has grown into my R&D lab: a company-like infrastructure I planned and built from scratch. I started from power and the physical network, and moved up through virtualization, automation, security, and observability.

I run it with production rules - everything as code, every change through a merge request, and monitoring and backups from day one. It's where I try, test, break, and learn - and where I run AI-agent security research in an isolated environment.

I won't go into the full architecture here for privacy and security reasons. If you have questions or want to know more, feel free to reach out: [nx1xlab.dev/contact](https://nx1xlab.dev/contact/)

---

> Configs, internal details, and some tools are intentionally not published here for security and privacy reasons. The configurations in this repo are simplified templates, not my current setup.

> Latest upload: GitLab CE & GitLab Runner templates, with hardening suggestions.

---


## Design Principles

- **Everything as code** - infrastructure, configuration, and pipelines live in Git, and every change goes through a merge request
- **Security by design** - deny-by-default, least privilege, and no secrets in Git
- **Isolation** - several separate environments; the research zone is treated as hostile by design
- **Observability** - centralized logs, metrics, and alerts
- **Recoverability** - encrypted, verified backups

## Infrastructure

![Proxmox](https://img.shields.io/badge/Proxmox-E57000?style=flat-square&logo=proxmox&logoColor=white)
![Ubuntu](https://img.shields.io/badge/Ubuntu-E95420?style=flat-square&logo=ubuntu&logoColor=white)
![Debian](https://img.shields.io/badge/Debian-A81D33?style=flat-square&logo=debian&logoColor=white)
![ZFS](https://img.shields.io/badge/OpenZFS-F00000?style=flat-square&logo=openzfs&logoColor=white)

- **Virtualization** - Proxmox VE cluster
- **Networking** - pfSense firewall and VLAN-segmented zones
- **Storage** - ZFS
- **Remote access** - Zero trust

## Automation & CI/CD

![Terraform](https://img.shields.io/badge/Terraform-7B42BC?style=flat-square&logo=terraform&logoColor=white)
![Ansible](https://img.shields.io/badge/Ansible-EE0000?style=flat-square&logo=ansible&logoColor=white)
![GitLab](https://img.shields.io/badge/GitLab-FC6D26?style=flat-square&logo=gitlab&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)
![Kubernetes](https://img.shields.io/badge/Kubernetes-326CE5?style=flat-square&logo=kubernetes&logoColor=white)

- **Terraform** - Infrastructure as code
- **Ansible** - Configuration management
- **GitLab CE (self-hosted)** - Git, CI/CD, and container registry
- **Docker + Docker Compose** - Containerized services
- **Kubernetes** - Container orchestration with GitOps (ArgoCD)

## Security

![Vault](https://img.shields.io/badge/HashiCorp_Vault-FFEC6E?style=flat-square&logo=vault&logoColor=black)
![Wazuh](https://img.shields.io/badge/Wazuh-005571?style=flat-square&logoColor=white)
![pfSense](https://img.shields.io/badge/pfSense-212670?style=flat-square&logoColor=white)

- **HashiCorp Vault** - Secrets management and internal PKI
- **Wazuh** - SIEM
- **Security scanning** - Built into CI/CD

## Monitoring

![Prometheus](https://img.shields.io/badge/Prometheus-E6522C?style=flat-square&logo=prometheus&logoColor=white)
![Grafana](https://img.shields.io/badge/Grafana-F46800?style=flat-square&logo=grafana&logoColor=white)

- **Prometheus + Grafana** - Metrics and dashboards
- **Alerts** - Real-time alerts for infrastructure and security events

## AI-Agent Security Research

- An isolated environment for running AI agents and security tools - treated as hostile by design
- Sandboxed, disposable workloads
- AI coding agents help write IaC and docs - with no infrastructure access and human review on every change

## Self-hosted Apps

![Jellyfin](https://img.shields.io/badge/Jellyfin-00A4DC?style=flat-square&logo=jellyfin&logoColor=white)
![Immich](https://img.shields.io/badge/Immich-4250AF?style=flat-square&logo=immich&logoColor=white)

| App | Purpose |
|---|---|
| Jellyfin | Media streaming |
| Immich | Photo and video library |
| ARMA 3 server | Private game server |

## Tools I Built

| Tool | Description | Status |
|---|---|---|
| SwitchSentinel | Python CLI for automated switch configuration backups | Personal / Private |
| [pfSentinel](https://github.com/nx1x/pfSentinel) | Python CLI for pfSense management and automation | Open Source |
