# Role Name
ssh-pre-config

This role configures SSH connectivity for containers or systems that require secure SSH access with certificate-based authentication. It generates SSH key pairs, sets up proper SSH configuration files, and integrates with HashiCorp Vault for certificate signing to enable secure SSH connections.

## Requirements
Before using this role, ensure the following prerequisites are met:

1. Ansible 2.1 or higher is installed
2. The `community.crypto` collection is available (install with: `ansible-galaxy collection install community.crypto`)
3. HashiCorp Vault CLI tools are installed and accessible (required for certificate signing)
4. The target system has appropriate permissions to create SSH keys in the specified location

## Role Variables
The following variables can be configured to customize SSH key generation and configuration:

- `ssh_key_path`: Path where SSH keys are stored (default: "~/.ssh/")
- `ssh_key_name`: Name of the primary SSH key (default: "id_rsa")
- `ssh_signed_cert_name`: Name of the signed certificate file (default: "signed-cert.pub")

These variables can be overridden in your playbook or inventory:

```yaml
vars:
  ssh_key_path: "/home/user/.ssh/"
  ssh_key_name: "my_key"
```

## Dependencies
* community.crypto collection (required for SSH key generation)
* HashiCorp Vault CLI tools (required for certificate signing via `vault write` command)

## Example Playbook
Include this role in your playbook to configure SSH connectivity:

```yaml
---
- hosts: servers
  become: yes
  roles:
    - ssh-pre-config
```

Advanced usage with custom variables:

```yaml
---
- hosts: servers
  become: yes
  vars:
    ssh_key_path: "/home/user/.ssh/"
    ssh_key_name: "my_rsa_key"
  roles:
    - ssh-pre-config
```

## License
MIT-0

## Author Information
This role was created for the CRDFY project to provide secure SSH configuration capabilities in containerized environments.
