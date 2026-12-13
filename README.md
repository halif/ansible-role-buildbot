# Ansible Role: Buildbot

Ansible role for installing and configuring [Buildbot](https://buildbot.net/) on Debian-based systems.

The role deploys Buildbot Master and Worker, configures PostgreSQL as the database backend, and optionally sets up Nginx as a reverse proxy for the Buildbot web interface.

## Features

- Supports **Ubuntu 24.04** and **Debian 12**.
- Installs Buildbot in an isolated Python virtual environment.
- Configures Buildbot Master and Worker.
- Supports PostgreSQL as the database backend.
- Configures the Buildbot web interface.
- Installs Waterfall, Console, and Grid web interface plugins.
- Configures Nginx as a reverse proxy.
- Supports optional SSL configuration for Nginx.
- Creates and manages systemd services for Buildbot Master and Worker.
- Supports optional UFW firewall rules.
- Uses Ansible handlers to restart services when configuration changes.

## Requirements

- Ansible 2.15 or newer.
- Ubuntu 24.04 or Debian 12.
- Python 3 and `venv` support on the target host.
- SSH access with privilege escalation (`become: true`).

If firewall management is enabled, the `community.general` collection is required:

```bash
ansible-galaxy collection install community.general
```

## Installation

Clone the repository into your Ansible roles directory:

```bash
git clone https://github.com/YOUR_USERNAME/ansible-role-buildbot.git
```

Or install the role from Ansible Galaxy after publication:

```bash
ansible-galaxy role install YOUR_USERNAME.buildbot
```

## Role Variables

The following variables are defined in `defaults/main.yml`.

### Installation options

| Variable | Default | Description |
|---|---|---|
| `buildbot_install_master` | `true` | Install and configure Buildbot Master |
| `buildbot_install_worker` | `true` | Install and configure Buildbot Worker |
| `buildbot_install_postgresql` | `true` | Install and configure PostgreSQL |
| `buildbot_install_nginx` | `true` | Install and configure Nginx |

### Buildbot configuration

| Variable | Default | Description |
|---|---|---|
| `buildbot_version` | `"4.3.0"` | Buildbot version |
| `buildbot_user` | `buildbot` | System user |
| `buildbot_group` | `buildbot` | System group |
| `buildbot_home` | `/var/lib/buildbot` | Buildbot home directory |
| `buildbot_master_dir` | `/var/lib/buildbot/master` | Master working directory |
| `buildbot_worker_dir` | `/var/lib/buildbot/worker` | Worker working directory |
| `buildbot_venv` | `/opt/buildbot/venv` | Python virtual environment |

### Network configuration

| Variable | Default | Description |
|---|---|---|
| `buildbot_master_host` | `127.0.0.1` | Buildbot Master address used by the Worker |
| `buildbot_master_pb_port` | `9989` | Master PB port |
| `buildbot_master_web_port` | `8010` | Buildbot web interface port |
| `buildbot_worker_name` | `worker01` | Worker name |

### Worker credentials

| Variable | Default | Description |
|---|---|---|
| `buildbot_worker_password` | `""` | Worker authentication password |

The worker password must be configured when Worker installation is enabled.

### PostgreSQL configuration

| Variable | Default | Description |
|---|---|---|
| `buildbot_db_name` | `buildbot` | Database name |
| `buildbot_db_user` | `buildbot` | Database user |
| `buildbot_db_password` | `""` | Database password |
| `buildbot_db_host` | `127.0.0.1` | Database host |
| `buildbot_db_port` | `5432` | Database port |
| `buildbot_db_url` | `""` | Optional full database URL override |

When PostgreSQL installation is enabled, the role configures the local database.

For an externally managed PostgreSQL instance, disable local PostgreSQL installation and provide `buildbot_db_url`.

### Nginx configuration

| Variable | Default | Description |
|---|---|---|
| `buildbot_nginx_server_name` | `"_"` | Nginx server name |
| `buildbot_nginx_listen_port` | `80` | Nginx listening port |
| `buildbot_nginx_enable_ssl` | `false` | Enable SSL configuration |
| `buildbot_nginx_ssl_certificate` | `""` | SSL certificate path |
| `buildbot_nginx_ssl_certificate_key` | `""` | SSL private key path |

When SSL is enabled, both certificate paths must be provided.

### Buildbot web interface

| Variable | Default | Description |
|---|---|---|
| `buildbot_admin_user` | `""` | Administrator username |
| `buildbot_admin_password` | `""` | Administrator password |
| `buildbot_admin_email` | `buildbot@localhost` | Administrator email |

### Builder configuration

| Variable | Default | Description |
|---|---|---|
| `buildbot_builder_name` | `runtests` | Builder name |
| `buildbot_builder_workdir` | `build` | Builder working directory |
| `buildbot_builder_command` | `echo 'Configure your build steps in master.cfg'` | Demonstration build command |
| `buildbot_worker_properties` | `{}` | Worker properties |

### Firewall

| Variable | Default | Description |
|---|---|---|
| `buildbot_manage_firewall` | `false` | Manage firewall rules using UFW |

When enabled, the role allows traffic on the configured Nginx listening port.

## Example Playbook

Create a playbook named `site.yml`:

```yaml
---
- name: Deploy Buildbot
  hosts: buildbot
  become: true

  roles:
    - ansible-role-buildbot
```

Example inventory:

```ini
[buildbot]
buildbot-server ansible_host=192.168.1.100
```

## Example Variables

Store sensitive values in Ansible Vault rather than committing passwords to version control.

Example `group_vars/buildbot.yml`:

```yaml
---
buildbot_version: "4.3.0"

buildbot_install_master: true
buildbot_install_worker: true
buildbot_install_postgresql: true
buildbot_install_nginx: true

buildbot_worker_password: "{{ vault_buildbot_worker_password }}"
buildbot_db_password: "{{ vault_buildbot_db_password }}"

buildbot_master_host: "127.0.0.1"
buildbot_master_pb_port: 9989
buildbot_master_web_port: 8010

buildbot_worker_name: worker01

buildbot_nginx_server_name: "buildbot.example.com"
buildbot_nginx_listen_port: 80
```

Run the playbook:

```bash
ansible-playbook -i inventory.ini site.yml --ask-vault-pass
```

## Services

The role creates the following systemd services:

| Service | Description |
|---|---|
| `buildbot-master` | Buildbot Master |
| `buildbot-worker` | Buildbot Worker |
| `postgresql` | PostgreSQL database |
| `nginx` | Reverse proxy |

Check service status:

```bash
systemctl status buildbot-master
systemctl status buildbot-worker
systemctl status postgresql
systemctl status nginx
```

## Testing

The role uses Molecule for integration testing and Ansible Lint and Yamllint for code quality checks.

Supported test platforms:

- Ubuntu 24.04
- Debian 12

Run lint checks:

```bash
ansible-lint
yamllint .
```

Run Molecule tests:

```bash
molecule test
```

The GitHub Actions pipeline runs lint checks and Molecule tests against both supported operating systems.

## License

MIT

## Author

Maintained by YOUR_NAME.