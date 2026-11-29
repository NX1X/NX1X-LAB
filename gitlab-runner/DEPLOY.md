# GitLab Runner - Docker Compose Deployment Guide

> **Template.** This is a simplified configuration for bootstrapping a lab. It is not my current setup. See [Hardening Suggestions](#hardening-suggestions) for what I would change before using it for anything beyond a lab.

A standalone GitLab Runner using the Docker executor, deployed via Docker Compose. Connects to a self-hosted GitLab CE instance with a self-signed or internal-CA certificate.

## Prerequisites

- Linux host with Docker and Docker Compose installed
- A dedicated data directory (guide uses `/data`)
- Network access to your GitLab instance (HTTPS on port 443)
- Recommended: your internal CA certificate (PEM) on the runner host

## Quick Start

```bash
# 1. Copy files to the runner host
scp -r gitlab-runner/ user@<RUNNER_HOST_IP>:/tmp/gitlab-runner/

# 2. SSH in and run setup
ssh user@<RUNNER_HOST_IP>
sudo bash /tmp/gitlab-runner/setup.sh
```

The setup script:
- Creates directories on `/data`
- Moves Docker storage to `/data/docker`
- Adds GitLab hostname to `/etc/hosts`
- Sets up TLS trust for GitLab - using your CA certificate if provided, or fetching GitLab's certificate and asking you to confirm its fingerprint
- Starts the runner container

---

## Configuration

Edit these variables at the top of `setup.sh`:

| Variable | Description | Default |
|----------|-------------|---------|
| `RUNNER_IP` | This host's IP | `10.0.0.11` |
| `GITLAB_URL` | GitLab URL | `https://gitlab.example.lan` |
| `GITLAB_IP` | GitLab host IP | `10.0.0.10` |
| `GITLAB_HOST` | GitLab FQDN | `gitlab.example.lan` |
| `CA_CERT_SOURCE` | Path to your CA certificate (recommended) | empty (falls back to trust on first use) |
| `DEFAULT_JOB_IMAGE` | Default image for CI jobs | `docker:latest` - pin it in real use |

---

## Step 1: Register the Runner

After `setup.sh` completes:

1. In GitLab UI: **Admin -> CI/CD -> Runners -> New instance runner**
   - Tags: `docker`, `linux`
   - Check **Run untagged jobs**
   - Click **Create runner** -> copy the `glrt-` token

2. Register:

```bash
docker exec -it gitlab-runner gitlab-runner register \
  --url https://gitlab.example.lan \
  --token <glrt-TOKEN-FROM-UI> \
  --tls-ca-file /etc/gitlab-runner/certs/ca.crt \
  --executor docker \
  --docker-image docker:latest \
  --docker-extra-hosts 'gitlab.example.lan:<GITLAB_IP>'
```

3. Verify:

```bash
docker exec gitlab-runner gitlab-runner verify
```

4. Check in GitLab UI: **Admin -> CI/CD -> Runners** - runner should show as online (green).

---

## Step 2: DNS (optional)

If your network has internal DNS, add an entry for the runner host. Otherwise, the `setup.sh` script handles GitLab resolution via `/etc/hosts`.

---

## Step 3: Firewall Rules (if applicable)

The runner needs to reach GitLab. If they're on separate network segments:

| Source | Dest | Ports | Protocol | Purpose |
|--------|------|-------|----------|---------|
| Runner host | GitLab host | 443 | TCP | API + Git HTTPS |
| Runner host | GitLab host | 5050 | TCP | Container registry |

If CI jobs need to deploy to other hosts, add rules for those destinations as needed.

---

## Test the Runner

Create `.gitlab-ci.yml` in any project:

```yaml
stages:
  - test
  - build

test-runner:
  stage: test
  image: alpine:latest   # pin to a specific version or digest in real use
  script:
    - echo "Runner is working!"
    - hostname
    - whoami

# Note: Docker-in-Docker requires the runner to run in privileged mode
# (privileged = true in config.toml). See Hardening Suggestions below.
build-image:
  stage: build
  image: docker:latest   # pin to a specific version or digest in real use
  services:
    - docker:dind
  variables:
    DOCKER_TLS_CERTDIR: "/certs"
  script:
    - docker info
    - echo "Docker-in-Docker works!"
    # Uncomment to test registry push:
    # - echo $CI_REGISTRY_PASSWORD | docker login --username $CI_REGISTRY_USER --password-stdin $CI_REGISTRY
    # - docker build -t $CI_REGISTRY_IMAGE:latest .
    # - docker push $CI_REGISTRY_IMAGE:latest
```

Push and check the pipeline in GitLab UI -> CI/CD -> Pipelines.

---

## Troubleshooting

```bash
# Check runner status
docker exec gitlab-runner gitlab-runner verify
docker exec gitlab-runner gitlab-runner list

# View runner logs
docker logs gitlab-runner

# Re-register runner (if token expired)
docker exec gitlab-runner gitlab-runner unregister --all-runners
# Then re-run the register command from Step 1

# Restart runner
cd /opt/gitlab-runner && docker compose restart

# Check Docker storage usage
du -sh /data/docker/

# Certificate issues - re-run setup.sh, preferably with CA_CERT_SOURCE set
```

---

## Hardening Suggestions

What I would change before using this beyond a lab:

- **Use an internal CA** - set `CA_CERT_SOURCE` and distribute the CA certificate out of band, instead of trusting a certificate fetched over the network.
- **Pin every image** - replace `latest` with a specific version or digest, and let Dependabot or Renovate propose updates.
- **Avoid privileged Docker-in-Docker** - build images with rootless BuildKit, or isolate builds on a dedicated runner.
- **Protect secrets** - use protected runners so jobs with secrets run only on protected branches, and keep tokens in a secrets manager (for example, HashiCorp Vault).
- **Limit runner scope** - use project or group runners instead of instance-wide runners where possible.
- **Isolate the Docker daemon** - enable user namespace remapping (`userns-remap`) on the runner host.
