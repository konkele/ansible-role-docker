# Ansible Role: Docker

The **docker** role installs and configures Docker Engine on Debian and Ubuntu systems.

It configures Docker's official package repository, installs the Docker Engine and related tooling, and ensures the Docker service is enabled and running.

---

## Features

- Configure Docker's official package repository
- Install Docker Engine
- Install Docker CLI
- Install containerd
- Install Docker Buildx
- Install Docker Compose plugin
- Install Python Docker bindings
- Enable and start Docker service
- Support Debian and Ubuntu

### Optional Backups

- Install and configure Restic
- Create scheduled backups of Docker application data
- Optional container shutdown during backups
- Configure snapshot retention and repository pruning

---

## Requirements

- Debian or Ubuntu
- Ansible 2.16 or later
- Internet access to Docker package repositories

---

## Variables

### Prerequisites

```yaml
docker_prerequisites:
  - ca-certificates
  - python3-debian
  - python3-pip
  - python3-jsondiff
```

### Docker Packages

```yaml
docker_packages:
  - docker-ce
  - docker-ce-cli
  - containerd.io
  - docker-buildx-plugin
  - docker-compose-plugin
  - python3-docker
  - restic
```

### Service Configuration

```yaml
docker_service_enabled: true
docker_service_state: started
```

### Backup Configuration

```yaml
docker_backup_enabled: false

docker_backup_paths:
  - /opt/applications

docker_backup_repository_base: /mnt/archive/restic

docker_backup_password: ""

docker_backup_stop_containers: true

docker_backup_keep_daily: 14
docker_backup_keep_weekly: 8
docker_backup_keep_monthly: 12
```

See `defaults/main.yml` for the complete backup configuration.

---

## Tags

| Tag | Description |
|-------|-------------|
| `docker_repository` | Configure Docker package repositories |
| `docker_install` | Install Docker packages |
| `docker_service` | Manage Docker service |
| `docker_backup` | Configure Restic backups |

---

## Example Playbook

### Docker Only

```yaml
---
- name: Configure Docker hosts
  hosts: docker
  become: true

  roles:
    - role: konkele.docker
```

### Docker with Backups

```yaml
---
- name: Configure Docker hosts
  hosts: docker
  become: true

  vars:
    docker_backup_enabled: true
    docker_backup_password: "{{ vault_restic_password }}"

  roles:
    - role: konkele.docker
```

---

## License

MIT
