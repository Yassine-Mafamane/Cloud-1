# Cloud-1

Cloud-1 automates the deployment of my [Inception](https://github.com/Yassine-Mafamane/Inception) project on one or multiple Ubuntu servers using Ansible.

The goal is to make the Inception infrastructure reproducible, portable and fully automated.

The deployed stack includes:

- Nginx
- WordPress + PHP-FPM
- MariaDB
- Redis
- HashiCorp Vault
- Vault bootstrapper

Each service runs in its own Docker container and the stack is managed with Docker Compose.

---

## Project structure

```text
.
├── application/
├── inventories/
│   └── development/
│       ├── hosts.yml
│       ├── group_vars/
│       └── host_vars/
├── playbooks/
│   ├── bootstrap.yml
│   ├── deploy.yml
│   └── reset.yml
├── roles/
├── requirements.yml
├── ansible.cfg
└── Vagrantfile
```

---

## Requirements

Install:

- Ansible
- Vagrant
- VirtualBox
- SSH

Install the required Ansible collections:

```bash
ansible-galaxy collection install -r requirements.yml
```

---

## 1. Create the SSH key

```bash
ssh-keygen -t ed25519 -f ~/.ssh/cloud1
```

This creates:

```text
~/.ssh/cloud1
~/.ssh/cloud1.pub
```

---

## 2. Create and encrypt the secrets

Create the environment file from the example:

```bash
cp application/secrets/.env.sample application/secrets/.env
```

Edit it and add your own values:

```bash
nano application/secrets/.env
```

Encrypt it with Ansible Vault:

```bash
ansible-vault encrypt \
    application/secrets/.env \
    --output application/secrets/.env.vault
```

Then remove the plaintext file:

```bash
rm application/secrets/.env
```

Never commit plaintext secrets or the Vault password.

---

## 3. Configure the inventory

Example:

```yaml
# inventories/development/hosts.yml

all:
  children:
    development:
      hosts:
        ymafaman-a:
          ansible_host: 192.168.56.10

        ymafaman-b:
          ansible_host: 192.168.56.11
```

Shared variables go in:

```text
inventories/development/group_vars/all.yml
```

Host-specific variables go in:

```text
inventories/development/host_vars/
```

Example:

```yaml
# inventories/development/host_vars/ymafaman-a.yml

domain_name: ymafaman-a.42.fr
title: ymafaman-a
```

Each domain should point to its corresponding server.

---

## 4. Start the Vagrant machines

Start all machines:

```bash
vagrant up
```

Or start only one:

```bash
vagrant up ymafaman-a
```

---

## 5. Bootstrap the servers

For all servers:

```bash
ansible-playbook \
    -i inventories/development/hosts.yml \
    playbooks/bootstrap.yml
```

For one server:

```bash
ansible-playbook \
    -i inventories/development/hosts.yml \
    playbooks/bootstrap.yml \
    --limit ymafaman-a
```

---

## 6. Deploy

For all servers:

```bash
ansible-playbook \
    -i inventories/development/hosts.yml \
    playbooks/deploy.yml \
    --ask-vault-pass
```

For one server:

```bash
ansible-playbook \
    -i inventories/development/hosts.yml \
    playbooks/deploy.yml \
    --limit ymafaman-a \
    --ask-vault-pass
```

## Local domain names

When testing with Vagrant, the configured domain names can be mapped directly to the local VMs through `/etc/hosts`.

If you have sudo permissions, add:

```bash
echo "192.168.56.10 ymafaman-a.42.fr" | sudo tee -a /etc/hosts
echo "192.168.56.11 ymafaman-b.42.fr" | sudo tee -a /etc/hosts
```

This local mapping overrides DNS resolution for these domains on the control machine.


After deployment, the sites should be available through their configured domains:

```text
https://ymafaman-a.42.fr
https://ymafaman-b.42.fr
```

---

## Reset

To remove the deployed application and persistent data:

```bash
ansible-playbook \
    -i inventories/development/hosts.yml \
    playbooks/reset.yml
```

For one server:

```bash
ansible-playbook \
    -i inventories/development/hosts.yml \
    playbooks/reset.yml \
    --limit ymafaman-a
```

> `reset.yml` is destructive and removes persistent application data.

---

## Testing

### Idempotency

Run the bootstrap and deploy playbooks twice.

The second run should finish with:

```text
changed=0
failed=0
```

### Reboot

Reboot the server:

```bash
sudo reboot
```

The website should come back automatically without rerunning Ansible, and the WordPress data should still exist.

### Multiple servers

Run the bootstrap and deploy playbooks without `--limit`.

Both servers should be deployed in parallel and use their own values from `host_vars`.

### Network security

Run from outside the server:

```bash
nmap -Pn -p 22,80,443,3306,6379,8200 <SERVER_IP>
```

Expected:

```text
22/tcp   open
443/tcp  open

3306/tcp filtered
6379/tcp filtered
8200/tcp filtered
```

For a complete scan:

```bash
sudo nmap -sS -Pn -p- <SERVER_IP>
```

Only the intentionally exposed ports should be open.

