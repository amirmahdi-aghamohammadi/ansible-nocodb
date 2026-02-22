# NocoDB Ansible Deployment

**NocoDB Ansible Deployment** is a fully modular, secure, and idempotent Ansible project to deploy **NocoDB** (open-source Airtable alternative) using **Docker** and **Docker Compose** on Ubuntu servers.

It installs Docker + Compose, sets up a PostgreSQL database, configures NocoDB with environment variables (including optional S3 storage), and handles restarts/rebuilds when configuration changes.

![Ansible](https://img.shields.io/badge/ansible-8.x-blue)
![Docker](https://img.shields.io/badge/docker-ready-blue)
![NocoDB](https://img.shields.io/badge/nocodb-latest-green)
![PostgreSQL](https://img.shields.io/badge/postgres-15-orange)
![License](https://img.shields.io/badge/license-MIT-green)

## What You Can Do

- Install and configure Docker & Docker Compose automatically
- Deploy NocoDB + PostgreSQL in a secure, production-ready way
- Use encrypted secrets (Ansible Vault) for database credentials and S3 keys
- Automatically restart or rebuild containers when docker-compose.yml or variables change
- Easily scale to multiple servers using inventory groups
- Support S3-compatible storage for NocoDB attachments (ArvanCloud, MinIO, etc.)

## Setup

### 1. Clone the repository

```bash
git clone https://github.com/amirmahdi-aghamohammadi/ansible-nocodb.git
cd ansible-nocodb
```

### 2. Install dependencies

Create and activate a virtual environment (strongly recommended):

```bash
python3 -m venv venv-ansible
source venv-ansible/bin/activate
```

Install Python packages:

```bash
pip install --upgrade pip setuptools wheel
pip install -r requirements.txt
```

Install required Ansible collections:

```bash
ansible-galaxy collection install community.docker community.general --force
```

### 3. Configure inventory

Edit `inventory.ini` and add your target server(s):

```ini
[nocodb]
nocosrv ansible_host=IP ansible_user=ubuntu
```

### 4. Set public variables

Edit `group_vars/all.yml`

```yaml
nocodb_dir: /opt/nocodb
nocodb_port: 8080
nocodb_image: nocodb/nocodb:latest
postgres_image: postgres:15
rebuild_on_change: true
```

### 5. Create and encrypt secrets (Ansible Vault)

Create the encrypted secrets file:

```bash
ansible-vault create vault/secrets.yml
```

Enter a strong vault password when prompted, then add at least these values:

```yaml
nocodb_db_host: db
nocodb_db_port: 5432
nocodb_db_name: nocodb
nocodb_db_user: nocodb
nocodb_db_password: your_very_secure_password_here

# Optional – if you want S3 storage for attachments
nc_s3_bucket_name: your_bucket_name
nc_s3_endpoint: https://[S3_ENDPOINT]
nc_s3_access_key: your_access_key
nc_s3_access_secret: your_secret_key
```

**To edit secrets later:**

```bash
ansible-vault edit vault/secrets.yml
```

### 6. Run the deployment

Basic run:

```bash
ansible-playbook -i inventory.ini playbook.yml --ask-vault-pass
```

To force rebuild (when you changed docker-compose template or env vars):

```bash
ansible-playbook -i inventory.ini playbook.yml --ask-vault-pass --tags rebuild
```

## Features

- Secrets encrypted with Ansible Vault
- Automatic rebuild on configuration change
- PostgreSQL 15 (stable & compatible volume structure)
- Optional S3 storage support for attachments
- Clean & production-ready Docker Compose layout

