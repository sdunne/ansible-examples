# Satellite custom TLS certificate rotation

Automates the Red Hat Satellite 6.19 procedure "Renewing a custom SSL certificate on
Satellite Server" using the raw `satellite-installer` command, exactly as documented.

Scope: Satellite Server only (no Capsules), using a custom CA-signed certificate that
you have already obtained.

## What the playbook does
1. Reads the live cert on `https://<satellite>:443` and stops if it has more than
   `rotation_threshold_days` left (unless `sat_force_rotation=true`).
2. Checks the new cert on the controller: the Satellite FQDN is in the SAN, it is not
   expired, and it expires later than the current one.
3. Runs `satellite-maintain health check --label services-up`. Optionally takes a
   `satellite-maintain backup offline`.
4. Copies the cert, key and CA bundle to `/root/satellite_cert/`.
5. Runs `katello-certs-check` and fails with its output if anything is wrong.
6. Runs:
   ```
   satellite-installer \
     --certs-server-cert /root/satellite_cert/satellite_cert.pem \
     --certs-server-key /root/satellite_cert/satellite_cert_key.pem \
     --certs-server-ca-cert /root/satellite_cert/ca_cert_bundle.pem \
     --certs-update-server [--certs-update-server-ca]
   ```
7. Waits for `/api/ping`, confirms the served serial matches the new cert, and runs
   `satellite-maintain service status`.

## Prerequisites
- The new server cert (PEM), an **unencrypted** private key, and the CA bundle (root
  plus intermediates). Put them in one directory (default `files/`, or set
  `sat_cert_src_dir`, e.g. `-e sat_cert_src_dir=/path/to/certs`) with these names:
  - `satellite_cert.pem`
  - `satellite_cert_key.pem`
  - `ca_cert_bundle.pem`
- Encrypt the key at rest: `ansible-vault encrypt files/satellite_cert_key.pem`.
  The `copy` module decrypts it automatically when you supply the vault password.
- The `community.crypto` collection (in the EE, or via
  `ansible-galaxy collection install -r collections/requirements.yml`).
- Add the Satellite FQDN to `hosts` under `[satellite]`.
- Take a VM snapshot, or set `sat_run_backup=true`.

`*.pem`, `hosts`, `ansible.cfg` and `ansible-navigator.yml` are gitignored.

## Variables (`group_vars/satellite.yml`)
| Variable | Default | Purpose |
|---|---|---|
| `sat_fqdn` | `inventory_hostname` | FQDN the cert is issued for |
| `sat_cert_src_dir` | `files` | Controller directory with the new cert files |
| `rotation_threshold_days` | `30` | Rotate when fewer days remain |
| `sat_force_rotation` | `false` | Rotate regardless of expiry |
| `sat_ca_changed` | `false` | Adds `--certs-update-server-ca` |
| `sat_run_backup` | `false` | Offline backup first (stops services) |
| `sat_installer_timeout` | `2400` | Seconds to wait for installer/backup |

## Running
```
ansible-navigator run rotate_satellite_cert.yml --syntax-check
ansible-navigator run rotate_satellite_cert.yml --check --ask-vault-pass
ansible-navigator run rotate_satellite_cert.yml --ask-vault-pass -e sat_force_rotation=true
```
Check mode runs only the read-only checks (cert inspection, health check,
`katello-certs-check`). It does not run the backup or the installer.

## AAP 2.7
Create a job template that uses the inventory containing the `satellite` group, a Machine
credential with sudo, and a Vault credential for the key. Add a survey for
`sat_force_rotation` and `sat_ca_changed` if you want them set at launch.

## If the CA changed
Capsules and registered hosts must re-trust the new CA. Reinstall
`katello-ca-consumer-latest.noarch.rpm` on clients and regenerate the Capsule
certificates. That is out of scope for this playbook.
