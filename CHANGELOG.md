# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/).

## [Unreleased]

## [2026-11-29]

### Added
- Hardening suggestions in both deployment guides
- Optional internal CA support in the GitLab Runner setup script (`CA_CERT_SOURCE`), with fingerprint confirmation when falling back to fetching the certificate
- Dependabot updates for GitHub Actions
- CodeQL analysis for GitHub Actions workflows

### Changed
- Marked the GitLab CE and GitLab Runner configurations as templates
- Added a note on backing up `gitlab-secrets.json` separately

### Fixed
- GitLab CE image version in `DEPLOY.md` now matches `docker-compose.yml`
- Removed an incorrect note about a bundled runner in the GitLab CE project
- CodeQL workflow had no languages configured

## [2026-05-09]

### Added
- Dependabot configuration for automated dependency updates (Docker Compose)

### Changed
- License changed from MIT to Apache License 2.0 for explicit patent protection and clearer contribution terms

## [2026-04-08]

> Originally released under MIT License, now covered by Apache License 2.0.

### Added
- Self-hosted GitLab CE deployment configuration (Docker Compose + setup script)
- Self-hosted GitLab Runner deployment configuration (Docker Compose + setup script)
- Deployment guides (`DEPLOY.md`) for both GitLab CE and GitLab Runner

### Changed
- Updated `.gitignore` with project-specific exclusions
- Refined GitLab CE and Runner configurations after initial setup
- Updated README with latest upload note for GitLab configs

## [2026-03-15]

> Originally released under MIT License, now covered by Apache License 2.0.

### Added
- Initial project commit
- README with full infrastructure overview (Proxmox cluster, pfSense, ZFS, Docker, Kubernetes, Wazuh, and more)
- `.gitignore`
