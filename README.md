# Ansible Role: Buildbot

An Ansible role for automated installation and configuration of [Buildbot](https://buildbot.net/) on Debian-based and Red Hat Enterprise Linux-compatible systems.

The role deploys Buildbot Master and Worker, configures PostgreSQL as the database backend, and optionally sets up Nginx as a reverse proxy for the Buildbot web interface.

## Features

- Supports Ubuntu 24.04, Debian 12, and Rocky Linux 9.
- Installs Buildbot in an isolated Python virtual environment.
- Configures Buildbot Master and Worker.
- Supports PostgreSQL as the database backend.
- Supports externally managed PostgreSQL instances.
- Configures PostgreSQL SCRAM-SHA-256 authentication on Rocky Linux.
- Installs Waterfall, Console, and Grid web interface plugins.
- Configures Nginx as a reverse proxy.
- Supports optional SSL configuration for Nginx.
- Configures SELinux for Nginx reverse proxy connections on Rocky Linux.
- Creates and manages systemd services for Buildbot Master and Worker.
- Supports UFW on Debian-based systems.
- Supports firewalld on Rocky Linux.
- Uses Ansible handlers to restart services when configuration changes.

## Supported Platforms

| Operating System | Version | CI Status |
|---|---|---|
| Ubuntu | 24.04 | Tested |
| Debian | 12 | Tested |
| Rocky Linux | 9 | Tested |

The role uses the `Debian` and `RedHat` Ansible OS families to select platform-specific packages and configuration.

AlmaLinux 9 and RHEL 9 are not currently included in the CI matrix and have not been independently tested.

## Requirements

- Ansible 2.15 or newer.
- Python 3 on the target host.
- SSH access with privilege escalation (`become: true`).
- Root or sudo privileges on the target host.

### Required Ansible Collections

The role uses the following collections:

```bash
ansible-galaxy collection install \
  community.general \
  community.postgresql \
  ansible.posix
```

## Installation

Clone the repository into your Ansible roles directory:

```bash
git clone https://github.com/YOUR_USERNAME/ansible-role-buildbot.git
```

Alternatively, after publication to Ansible Galaxy:

```bash
ansible-galaxy role install YOUR_NAMESPACE.buildbot
```

Replace `YOUR_USERNAME` and `YOUR_NAMESPACE` with your GitHub username and Ansible Galaxy namespace.

## Role Variables

The following variables are defined in `defaults/main.yml`.

### Installation Options

| Variable | Default | Description |
|---|---|---|
| `buildbot_install_master` | `true` | Install and configure Buildbot Master |
| `buildbot_install_worker` | `true` | Install and configure Buildbot Worker |
| `buildbot_install_postgresql` | `true` | Install and configure local PostgreSQL |
| `buildbot_install_nginx` | `true` | Install and configure Nginx |

### Buildbot Configuration

| Variable | Default | Description |
|---|---|---|
| `buildbot_version` | `"4.3.0"` | Buildbot version |
| `buildbot_user` | `buildbot` | System user |
| `buildbot_group` | `buildbot` | System group |
| `buildbot_home` | `/var/lib/buildbot` | Buildbot home directory |
| `buildbot_master_dir` | `/var/lib/buildbot/master` | Master working directory |
| `buildbot_worker_dir` | `/var/lib/buildbot/worker` | Worker working directory |
| `buildbot_venv` | `/opt/buildbot/venv` | Python virtual environment |

### Network Configuration

| Variable | Default | Description |
|---|---|---|
| `buildbot_master_host` | `127.0.0.1` | Master address used by the Worker |
| `buildbot_master_pb_port` | `9989` | Master PB port |
| `buildbot_master_web_port` | `8010` | Buildbot web interface port |
| `buildbot_worker_name` | `worker01` | Worker name |

### Worker Credentials

| Variable | Default | Description |
|---|---|---|
| `buildbot_worker_password` | `""` | Worker authentication password |

The worker password must be configured when Worker installation is enabled.

### PostgreSQL Configuration

| Variable | Default | Description |
|---|---|---|
| `buildbot_db_name` | `buildbot` | Database name |
| `buildbot_db_user` | `buildbot` | Database user |
| `buildbot_db_password` | `""` | Database password |
| `buildbot_db_host` | `127.0.0.1` | Database host |
| `buildbot_db_port` | `5432` | Database port |
| `buildbot_db_url` | `""` | Optional full database URL override |

When PostgreSQL installation is enabled, the role installs and configures a local PostgreSQL instance.

On Rocky Linux, the role initializes the PostgreSQL database cluster and configures SCRAM-SHA-256 password authentication for local TCP connections.

For an externally managed PostgreSQL instance, disable local PostgreSQL installation and provide a complete connection URL:

```yaml
buildbot_install_postgresql: false
buildbot_db_url: "postgresql+psycopg2://buildbot:password@db.example.com:5432/buildbot"
```

The database URL takes precedence over the automatically generated connection URL.

### Nginx Configuration

| Variable | Default | Description |
|---|---|---|
| `buildbot_nginx_server_name` | `"_"` | Nginx server name |
| `buildbot_nginx_listen_port` | `80` | Nginx listening port |
| `buildbot_nginx_enable_ssl` | `false` | Enable SSL configuration |
| `buildbot_nginx_ssl_certificate` | `""` | SSL certificate path |
| `buildbot_nginx_ssl_certificate_key` | `""` | SSL private key path |

When SSL is enabled, both certificate paths must be provided.

On Rocky Linux, configure a real hostname using `buildbot_nginx_server_name`. The default `_` value is not accepted by the Rocky Linux Nginx configuration check.

Nginx configuration locations:

| Platform | Configuration Path |
|---|---|
| Ubuntu / Debian | `/etc/nginx/sites-available/buildbot` |
| Rocky Linux | `/etc/nginx/conf.d/buildbot.conf` |

### Builder Configuration

| Variable | Default | Description |
|---|---|---|
| `buildbot_builder_name` | `runtests` | Builder name |
| `buildbot_builder_workdir` | `build` | Builder working directory |
| `buildbot_builder_command` | `echo 'Configure your build steps in master.cfg'` | Demonstration build command |

### Firewall Configuration

| Variable | Default | Description |
|---|---|---|
| `buildbot_manage_firewall` | `false` | Enable firewall management |

Firewall management is disabled by default.

When enabled, the role uses:

| Platform | Firewall |
|---|---|
| Ubuntu / Debian | UFW |
| Rocky Linux | firewalld |

The role allows traffic on the configured Nginx listening port and additionally opens port 443 when SSL is enabled.

## Example Playbook

Create a playbook named `site.yml`:

```yaml
---
- name: Deploy Buildbot
  hosts: buildbot
  become: true

  roles:
    - halif.buildbot
```

Example inventory:

```ini
[buildbot]
buildbot-server ansible_host=192.168.1.100
```

## Example Variables

Store sensitive credentials in Ansible Vault rather than committing passwords to version control.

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

buildbot_manage_firewall: true
```

Encrypt the variables file:

```bash
ansible-vault encrypt group_vars/buildbot.yml
```

Run the playbook:

```bash
ansible-playbook \
  -i inventory.ini \
  site.yml \
  --ask-vault-pass
```

## Services

The role creates and manages the following services:

| Service | Description |
|---|---|
| `buildbot-master` | Buildbot Master |
| `buildbot-worker` | Buildbot Worker |
| `postgresql` | PostgreSQL database |
| `nginx` | Reverse proxy |
| `firewalld` | Firewall on Rocky Linux, when enabled |

Check service status:

```bash
systemctl status buildbot-master
systemctl status buildbot-worker
systemctl status postgresql
systemctl status nginx
```

## Testing

The role uses Molecule for integration testing and Ansible Lint and Yamllint for code quality checks.

### Supported Test Platforms

- Ubuntu 24.04
- Debian 12
- Rocky Linux 9

### Run Lint Checks

```bash
ansible-lint -c .config/ansible-lint.yml .
yamllint -c .config/yamllint.yml .
```

### Run Molecule Tests

```bash
molecule test -s default
```

Molecule runs the complete test lifecycle:

1. Create the test environment.
2. Apply the Ansible role (converge).
3. Verify idempotency.
4. Run verification tests.
5. Destroy the test environment.

### Continuous Integration

GitHub Actions automatically runs lint checks and Molecule tests.

The CI matrix tests all supported operating systems independently:

- Ubuntu 24.04
- Debian 12
- Rocky Linux 9

Each platform runs the same Molecule scenario using its corresponding Docker image.

## License

MIT

## Author

Halif.