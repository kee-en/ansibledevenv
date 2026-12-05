# Ansible Development Environment

This repository contains Ansible playbooks for setting up PHP and database development environments on Debian/Ubuntu systems.

## Playbooks

- `setup_env.yml` provisions Apache, PHP, MariaDB, PostgreSQL, development packages, and Miniconda.
- `lamp_setup.yml` provides a local Apache/PHP/MariaDB LAMP stack setup.

## Prerequisites

- Ansible installed on the control machine
- SSH access to remote hosts or local administrator access
- A Debian/Ubuntu target
- `sudo` privileges on the target

Install Ansible with Python:

```bash
python3 -m pip install --user ansible
```

## Remote environment setup

Create an inventory file named `inventory.ini`:

```ini
[target_server]
server.example.com ansible_user=ubuntu
```

Run the full development environment playbook:

```bash
ansible-playbook -i inventory.ini setup_env.yml --ask-become-pass
```

## Local LAMP setup

Run the LAMP playbook on the local machine:

```bash
ansible-playbook lamp_setup.yml --ask-become-pass
```

The playbook installs Apache, PHP, and MariaDB, enables Apache's rewrite module, and starts and enables all services.

## Miniconda

`setup_env.yml` installs Miniconda under `/opt/miniconda3`. Activate it after installation:

```bash
source /opt/miniconda3/bin/activate
```

## Check mode

Preview the tasks without changing the target:

```bash
ansible-playbook -i inventory.ini setup_env.yml --check --ask-become-pass
```
