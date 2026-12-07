# azure-lamp-stack

Terraform and Ansible setup that creates an Ubuntu 24.04 VM in Azure and runs a LAMP stack on it with Docker Compose.

Elective course *Udvidet netværksteknologi*, IT-teknolog 3rd semester, Zealand (2026).

## What it does

- **Terraform** creates a resource group, virtual network, subnet, network security group, static public IP and a Linux VM in Sweden Central. SSH is key only. The NSG allows port 80 from anywhere and port 22 only from `admin_cidrs`.
- **cloud-init** installs Python so Ansible can connect, and disables password login and root login.
- **playbook.yml** installs Docker, clones this repository to `/opt/lamp_docker`, writes a `.env` file from the vaulted secrets and starts the stack with Docker Compose.
- **security.yml** installs and configures Fail2ban with an SSH jail, and Suricata (IDS) in af-packet mode on the VM's default network interface with rules from `suricata-update`. Alerts are written to `/var/log/suricata/eve.json`. Addresses that Fail2ban should never ban can be set in `fail2ban_ignoreip`.
- **monitoring.yml** installs Prometheus, node_exporter and Grafana, with Prometheus added as a Grafana data source. These ports are not opened in the NSG.

The stack itself is two containers: Apache with PHP 8.2 (`apache-php/Dockerfile`) and MariaDB 11. `src/index.php` is a small test page that stores and lists messages in the database.

## Structure

```
apache-php/Dockerfile      PHP 8.2 + Apache with mysqli and pdo_mysql
docker-compose.yml         web and db containers
src/index.php              test page
terraform/                 Azure infrastructure
  cloud-init.yaml
  ansible/
    inventory.ini.example
    playbook.yml           Docker + LAMP stack
    security.yml           Fail2ban + Suricata
    monitoring.yml         Prometheus + Grafana
    vars/secrets.yml       Ansible Vault (encrypted)
```

## Requirements

- Terraform >= 1.6
- Ansible with the `community.docker` collection
- Azure CLI, logged in with `az login`
- SSH key pair at `~/.ssh/id_ed25519`

## Run

```bash
cd terraform
terraform init
terraform apply -var 'admin_cidrs=["<your-public-ip>/32"]'
```

Copy the IP from the `public_ip` output into the inventory:

```bash
cd ansible
cp inventory.ini.example inventory.ini
ansible-playbook -i inventory.ini playbook.yml --ask-vault-pass
ansible-playbook -i inventory.ini security.yml -e 'fail2ban_ignoreip=<your-public-ip>'
ansible-playbook -i inventory.ini monitoring.yml
```

The site is then served on port 80 on the VM's public IP.

## Secrets

Database credentials are stored in `terraform/ansible/vars/secrets.yml`, encrypted with Ansible Vault. The playbook expects `mysql_root_password`, `mysql_database`, `mysql_user` and `mysql_password`. To use your own:

```bash
ansible-vault create terraform/ansible/vars/secrets.yml
```

`.env`, `inventory.ini`, Terraform state and `terraform.tfvars` are ignored by git.
