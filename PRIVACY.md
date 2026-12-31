# Privacy Policy — Semaphore (Community) for TerraMaster TOS 7

Last updated: 2026-12-31
Publisher: LFY (community packaging, unofficial)
Contact: 2160763843a@gmail.com
Upstream project: https://github.com/semaphoreui/semaphore (MIT License)

This package is an unofficial community packaging of the open-source
Semaphore UI for Ansible/Terraform. It runs entirely on your own
TerraMaster NAS. The publisher (LFY) does not operate any server for this
app and does not collect, receive, or have access to any of your data.

## What data the app stores, and where

- Projects, task templates, run history, inventory and encrypted key-store
  credentials are stored in an embedded SQLite database in the app's data
  directory on your NAS: `DockerAppData/lfy-semaphore/data`.
- The initial random admin password is stored in
  `DockerAppData/lfy-semaphore/data/.initial-admin-password` (mode 0600)
  until you change it and delete the file. Encryption keys generated on
  first start live in `data/config/config.json`; back it up together with
  the database.

## Retention period

Data is retained only on your NAS, for as long as you keep the app and its
data directory. There is no cloud copy held by the publisher. Deleting the
app together with its data directory permanently deletes all stored data.

## Third-party API usage (disclosure)

The app itself makes no third-party API calls and has no telemetry. When
you run tasks, Ansible/Terraform will connect to the hosts and services
you configure in your projects; that is entirely under your control.

## Your rights

You can access, correct, export or delete all data at any time directly on
your NAS (web UI, or by deleting `DockerAppData/lfy-semaphore/data`).
For questions about this packaging, contact 2160763843a@gmail.com.

## Security

The app runs as a non-root user (1001:1001). The web UI is served over
plain HTTP on your LAN; do not expose it to the public internet without a
HTTPS reverse proxy.
