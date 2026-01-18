# Ansible Automation Project

This project contains example Ansible playbooks for common system administration tasks, including file management, system updates, service configuration, and monitoring setup.

## Project Structure

```
├── ansible.cfg              # Main Ansible configuration
├── group_vars
│   └── all.yml              # Global variables
├── inventory
│   └── hosts.ini            # Example inventory file
└── playbooks
    ├── 01_copy_files.yml          # File and directory copying
    ├── 02_update_content.yml      # editing file content (lineinfile, etc.)
    ├── 03_tomcat_configuration.yml # Tomcat server.xml configuration
    ├── 04_ssl_renewal.yml         # SSL certificate renewal workflow
    ├── 05_linux_users.yml         # User and group management
    ├── 06_system_updates.yml      # System package updates (apt/yum)
    ├── 07_service_management.yml  # Service control (systemd)
    ├── 08_create_kvm.yml          # Creating KVM Virtual Machines
    ├── 09_install_exporters.yml   # Prometheus Node & MySQL Exporters
    ├── 10_docker_container.yml    # Docker & Container Management
    ├── 11_db_init.yml             # Database initialization (MySQL/MariaDB)
    ├── 12_security_hardening.yml  # SSH Hardening & Firewall (UFW/Firewalld)
    ├── 13_app_deployment.yml      # Git clone & Python Virtualenv setup
    ├── 14_backup_operations.yml   # Backup & Fetch from remote
    └── 15_cron_management.yml     # Cron job management
```

## Setup

1. **Install Ansible**: Ensure Ansible is installed on your control node.
   ```bash
   sudo apt install ansible  # Ubuntu/Debian
   sudo yum install ansible  # CentOS/RHEL
   ```

2. **Configure Inventory**: Edit `inventory/hosts.ini` to match your infrastructure.
   ```ini
   [webservers]
   192.168.1.10
   ```

3. **SSH Access**: Ensure you have passwordless SSH access to the managed nodes.
   ```bash
   ssh-copy-id user@192.168.1.10
   ```

## Usage

Run any playbook using the `ansible-playbook` command:

### 1. File Operations
Copies files to `/tmp/ansible_demo` and demonstrates `synchronize` module.
```bash
ansible-playbook playbooks/01_copy_files.yml
```

### 2. Update Content
Demonstrates modifying files using `lineinfile`, `blockinfile`, and `replace`.
```bash
ansible-playbook playbooks/02_update_content.yml
```

### 3. Tomcat Configuration
Updates `server.xml` ports and timeouts. **Note**: Requires Tomcat variables to be set in `group_vars/all.yml`.
```bash
ansible-playbook playbooks/03_tomcat_configuration.yml
```

### 4. SSL Renewal
Backs up old certs and installs new ones from a local directory.
```bash
ansible-playbook playbooks/04_ssl_renewal.yml
```

### 5. Linux Administration
Manages users, updates system packages, and controls services.
```bash
ansible-playbook playbooks/05_linux_users.yml
ansible-playbook playbooks/06_system_updates.yml
ansible-playbook playbooks/07_service_management.yml
```

### 6. KVM & Monitoring
Provisions VMs and installs Prometheus exporters.
```bash
ansible-playbook playbooks/08_create_kvm.yml
ansible-playbook playbooks/09_install_exporters.yml
```

### 7. Docker & Containers
Installs Docker, Docker Compose, and runs an Nginx container.
```bash
ansible-playbook playbooks/10_docker_container.yml
```

### 8. Database Initialization
Installs MariaDB, creates a database (`app_db`), and grants user permissions.
```bash
ansible-playbook playbooks/11_db_init.yml
```

### 9. Security Hardening
Disables SSH root login/password auth and configures Firewall (UFW/Firewalld).
```bash
ansible-playbook playbooks/12_security_hardening.yml
```

### 10. Application Deployment
Clones a repository from Git and sets up a Python virtual environment.
```bash
ansible-playbook playbooks/13_app_deployment.yml
```

### 11. Backups & Cron
**Backup**: Archives `/var/www/html` and fetches it to the control node.
**Cron**: Adds scheduled tasks for backups.
```bash
ansible-playbook playbooks/14_backup_operations.yml
ansible-playbook playbooks/15_cron_management.yml
```

## Variables

Adjust settings in `group_vars/all.yml` to customize paths, versions, and ports.

```yaml
tomcat_http_port: 8080
node_exporter_version: "1.7.0"
```
