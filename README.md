# Debian IaC Hardening Baseline

Builds a hardened Debian VM on Proxmox with code: Terraform creates the VM and Ansible applies a security baseline, so the same secure server can be rebuilt the same way every time.

A learning project in a segmented home lab. It is a work in progress and shows how I think and build step by step. See Status for what is done.

## Status

- [x] Terraform clones a Debian 13 cloud image template into a VM
- [x] Cloud-init sets a static IPv4 address and creates a user named `ansible` with an SSH key and no password
- [x] Ansible inventory and config
- [ ] Ansible role that hardens the VM
- [ ] Checks that verify the hardening

## Design choices

- **No passwords.** The `ansible` user only accepts its SSH key, and the key itself has a passphrase.
- **Secrets stay out of Git.** The Proxmox endpoint and API token are not in the repo. They are set as environment variables (`TF_VAR_proxmox_endpoint`, `TF_VAR_proxmox_api_token`), and `.gitignore` blocks state files and other tfvars files.
- **Static MAC address.** A locally administered address based on the VM id, so the VM keeps the same address when it is rebuilt.
- **Visible IP and MAC addresses.** They are in `terraform.tfvars` on purpose, because this is an isolated lab and it makes the setup easier to follow. In a real environment they would be kept in a file that is not committed, or fetched from a secrets manager.

## Requirements

- Proxmox VE with a Debian 13 cloud image template (VM id 9000)
- Terraform ~> 1.16 and the `bpg/proxmox` provider ~> 0.115
- Ansible

## Usage

Set the Proxmox connection and build the VM:

```
export TF_VAR_proxmox_endpoint="https://<proxmox-host>:8006/"
export TF_VAR_proxmox_api_token="<token-id>=<secret>"
cd terraform
terraform init
terraform apply
```

Check that Ansible can reach the VM:

```
ansible all -m ping
```
