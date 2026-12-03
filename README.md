# Ansible Playbooks

A learning and practice repository for automating Linux server configuration with Ansible.

The project is organized around a shared inventory, a main playbook, reusable task files, and centralized variables. The intended target environments are Debian, Ubuntu, CentOS, and Rocky Linux.

## Repository structure

```text
.
├── inventory.yml
├── playbook.yml
├── vars/
│   └── all.yml
└── tasks/
    ├── prerequisites.yml
    ├── docker.yml
    ├── monitoring.yml
    └── development.yml
```

## Inventory

The inventory groups hosts by environment:

- `production`
- `development`
- `staging`

These environments contain role-based groups such as web servers, API servers, databases, proxies, and monitoring servers.

The addresses in `inventory.yml` are lab/example addresses. Replace them with the addresses and SSH settings for your own environment before running the playbook. Set the appropriate SSH user through inventory variables or Ansible configuration.

Inspect the inventory:

```bash
ansible-inventory -i inventory.yml --graph
ansible-inventory -i inventory.yml --list
```

## Requirements

- Ansible installed on the control node.
- SSH connectivity from the control node to the managed hosts.
- A working SSH user and authentication method for each host.
- Privilege escalation permissions where tasks require `become: true`.
- The Docker collection for the container tasks:

```bash
ansible-galaxy collection install community.docker
```

## Validate and run

Check that Ansible can parse the inventory:

```bash
ansible-inventory -i inventory.yml --graph
```

Test connectivity to all hosts in the `linux_servers` group:

```bash
ansible linux_servers -i inventory.yml -m ansible.builtin.ping
```

Check playbook syntax:

```bash
ansible-playbook -i inventory.yml playbook.yml --syntax-check
```

Run against the full target group:

```bash
ansible-playbook -i inventory.yml playbook.yml
```

Preview intended changes where supported by the modules:

```bash
ansible-playbook -i inventory.yml playbook.yml --check --diff
```

To target a subset of hosts, use Ansible patterns, for example:

```bash
ansible-playbook -i inventory.yml playbook.yml --limit production
ansible-playbook -i inventory.yml playbook.yml --limit production_webservers
```

## Current implementation status

This repository is a work in progress. The current task files are an initial learning scaffold, not a production-ready deployment:

- `prerequisites.yml` updates package metadata and installs basic prerequisite packages.
- `docker.yml` currently starts and enables the Docker service; it does **not** yet configure Docker repositories or install Docker Engine.
- `monitoring.yml` defines Node Exporter and cAdvisor containers using `community.docker.docker_container`. Review the host-network and port settings before running; Node Exporter currently combines host networking with a port mapping.
- `development.yml` installs Git and Java and checks the Java version. Maven and Tomcat installation are not implemented yet.
- `vars/all.yml` contains version and port variables for the planned components; not every variable is consumed by the current tasks yet.

Review and adapt the playbooks for the exact Linux distribution versions in your lab before execution. In particular, package names, repository setup, and service behavior can differ between Debian-family and Red Hat-family distributions.

## Disclaimer

This repository is intended for learning and lab practice. Do not run it against production systems without completing the missing installation steps, validating compatibility, and reviewing security and operational requirements.
