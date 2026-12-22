# Ansible I – Automated Two-Tier Web Platform

## Project Overview

This project automates a two-tier web platform using Ansible Core,
Docker, Nginx, Redis and Ansible Vault.

It demonstrates infrastructure automation, reusable roles,
inventory management, configuration templating, secure secrets
management, rolling deployment and load balancing.

## Architecture

| Node | Responsibility |
|---|---|
| web1 | Nginx web server |
| web2 | Nginx web server |
| db1 | Redis cache |
| lb1 | Nginx reverse proxy and load balancer |

## Technologies

- Ubuntu 24.04
- Ansible Core 2.18
- Python 3
- Docker
- Nginx
- Redis
- Jinja2
- Ansible Vault

## Implemented Features

1. Nested Ansible inventory and host/group variables.
2. Python bootstrap on managed nodes.
3. Baseline packages, users, groups and sudoers.
4. Ansible facts and variable precedence demonstrations.
5. Nginx web server configuration using Jinja2 templates.
6. Reusable common and webserver roles.
7. Redis installation and password authentication.
8. Encrypted Redis credentials using Ansible Vault.
9. Protected application environment files.
10. Centralized site.yml orchestration.
11. Ansible tags and sequential rolling deployment.
12. Configuration drift detection and correction.
13. Nginx load balancing across two web servers.
14. Idempotency and service connectivity verification.

## Project Structure

- inventory/ – hosts, group variables and host variables
- playbooks/ – bootstrap and verification playbooks
- roles/common/ – baseline configuration
- roles/webserver/ – Nginx web tier
- roles/redis/ – Redis cache
- roles/loadbalancer/ – Nginx load balancer
- site.yml – central orchestration playbook

## Deployment

Activate the Ansible virtual environment:

    source ~/ansible-lab/venv/bin/activate

Check inventory:

    ansible-inventory --graph

Check syntax:

    ansible-playbook site.yml --syntax-check

Deploy:

    ansible-playbook site.yml

Run selected components:

    ansible-playbook site.yml --tags common
    ansible-playbook site.yml --tags redis
    ansible-playbook site.yml --tags web
    ansible-playbook site.yml --tags loadbalancer

## Validation

Web server health endpoints:

    curl http://127.0.0.1:8081/health
    curl http://127.0.0.1:8082/health

Load balancer:

    curl http://127.0.0.1:8080/health

Redis authentication and connectivity:

    ansible-playbook playbooks/verify-redis.yml

## Security

- Redis credentials are stored in encrypted Ansible Vault data.
- The Vault password file is kept outside the repository.
- Application environment files use restricted permissions.
- Private SSH keys and local credential files must never be committed.
- The encrypted Vault file can be committed, but its password must remain private.

## Validation Results

The lab successfully demonstrated:

- Four managed nodes reachable through Ansible.
- Redis authentication from the database and web nodes.
- Both web servers serving their health endpoints.
- Load balancer forwarding requests to both web servers.
- Successful syntax validation.
- Idempotent configuration checks on all four nodes.

## Author

Shamim Fatima

## Project

Ansible I – Automating a Two-Tier Web Platform with Inventories,
Playbooks, Roles and Vault.
