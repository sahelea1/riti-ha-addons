# Riti Home Assistant Add-ons

> One repository, all of Riti's Home Assistant add-ons.

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
[![Home Assistant Add-on](https://img.shields.io/badge/Home%20Assistant-Add--on-41BDF5?logo=home-assistant&logoColor=white)](https://www.home-assistant.io/addons/)
[![GitHub last commit](https://img.shields.io/github/last-commit/sahelea1/riti-ha-addons)](https://github.com/sahelea1/riti-ha-addons/commits)
[![GitHub stars](https://img.shields.io/github/stars/sahelea1/riti-ha-addons?style=flat)](https://github.com/sahelea1/riti-ha-addons/stargazers)

This is a single Home Assistant add-on repository that hosts all of [Riti](https://riti.dev)'s
Home Assistant add-ons. Add this one repository URL to your Supervisor and every add-on below
becomes available in your Add-on Store, with updates delivered the same way as any other add-on.

## Add this repository

[![Add repository to your Home Assistant instance.](https://my.home-assistant.io/badges/supervisor_add_addon_repository.svg)](https://my.home-assistant.io/redirect/supervisor_add_addon_repository/?repository_url=https://github.com/sahelea1/riti-ha-addons)

Click the button above to add this repository to your Home Assistant instance in one step.

Or add it manually:

1. Open **Settings → Add-ons** (on newer installs: **Settings → Apps**).
2. Open the **Add-on Store**.
3. Click the **⋮** menu in the top-right corner → **Repositories**.
4. Paste the repository URL and click **Add**:
   ```
   https://github.com/sahelea1/riti-ha-addons
   ```
5. Close the dialog. The add-ons below now appear in the store, ready to install.

## Add-ons

| Add-on | Slug | Version | Description |
| --- | --- | --- | --- |
| Riti Git Sync | `gitlab_config_sync` | 1.3.0 | Continuously back up your Home Assistant configuration to a private GitLab repository and restore it from a branch when something goes wrong. |
| Signalbot | `signalbot` | 1.2.0 | Self-contained Signal bridge for Home Assistant: bundles signal-cli-rest-api and a setup UI for QR device-linking and chat-partner management. |
| ha-opencode-addon | `opencode` | 1.15.0 | OpenCode web UI with config safety guardian for Home Assistant. |
| RitiBackup | `ritibackup` | 1.2.0 | Home Assistant backups to WebDAV, S3, and Backblaze B2 (use one or many), with optional on-device ChaCha20-Poly1305 encryption, an automatic every-N-days schedule, per-backend smart retention, and one-click restore. |

After adding the repository, open any add-on and click **Install**. Each add-on has its own
documentation tab inside Home Assistant.

## Integrations (HACS)

Some of Riti's projects ship a custom integration as well as (or instead of) an add-on. HACS only
allows one integration per repository, so each integration lives in its own repository. Add them to
HACS as custom repositories using the buttons below.

| Integration | Repository | Add to HACS |
| --- | --- | --- |
| Riti Tuya Fingerbot | `ha-tuya-fingerbot` | [![Open in HACS](https://img.shields.io/badge/HACS-Add-41BDF5?logo=home-assistant&logoColor=white)](https://my.home-assistant.io/redirect/hacs_repository/?owner=sahelea1&repository=ha-tuya-fingerbot&category=integration) |
| Signalbot | `ha-hacs-integration-signalbot` | [![Open in HACS](https://img.shields.io/badge/HACS-Add-41BDF5?logo=home-assistant&logoColor=white)](https://my.home-assistant.io/redirect/hacs_repository/?owner=sahelea1&repository=ha-hacs-integration-signalbot&category=integration) |
| Tasmota REST | `ha-tasmota-rest` | [![Open in HACS](https://img.shields.io/badge/HACS-Add-41BDF5?logo=home-assistant&logoColor=white)](https://my.home-assistant.io/redirect/hacs_repository/?owner=sahelea1&repository=ha-tasmota-rest&category=integration) |
| B2 Backup | `hacs-b2-backup` | [![Open in HACS](https://img.shields.io/badge/HACS-Add-41BDF5?logo=home-assistant&logoColor=white)](https://my.home-assistant.io/redirect/hacs_repository/?owner=sahelea1&repository=hacs-b2-backup&category=integration) |

To add an integration manually, open **HACS → ⋮ → Custom repositories**, paste the repository URL,
choose the **Integration** category, and click **Add**.

## License

Released under the [MIT License](LICENSE). © 2026 Riti (riti.dev).
