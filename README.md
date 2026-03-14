# Nexus Artifactory Deployment with Ansible

This repository contains Ansible playbooks to deploy Nexus Artifactory on a DigitalOcean Droplet.

## Overview

The playbooks automate the installation and configuration of Nexus Artifactory, enabling you to quickly set up a private artifact repository.

## Features

- Provision a DigitalOcean Droplet
- Install Java (required by Nexus)
- Download and install Nexus Artifactory
- Configure Nexus as a system service
- Open necessary firewall ports

## Usage

1. **Clone the repository:**
    ```bash
    git clone <repo-url>
    cd nexus
    ```

2. **Configure your inventory and variables:**
    - Edit `hosts` file with your Droplet IP.
    - Update variables in `group_vars` or `vars.yml` as needed.

3. **Run the playbook:**
    ```bash
    ansible-playbook deploy-nexus.yml -i hosts
    ```

## Files

- `deploy-nexus.yml`: Main playbook for deployment.
- `roles/nexus/`: Role containing tasks, handlers, and templates for Nexus setup.
- `hosts`: Inventory file.

## Access

After deployment, Nexus will be available at `http://<droplet-ip>:8081`.

## Requirements

- Ansible 2.9+
- SSH access to the Droplet
- DigitalOcean API token (if provisioning Droplets)

## License

MIT
