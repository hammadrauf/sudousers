# Ansible Role: SudoUsers

This role creates user accounts from a list and configures sudo privileges on Debian-based and RHEL-based systems. It can grant users `NOPASSWD` sudo access.

## Requirements

- A Debian-based or RHEL-based virtual machine or physical server.
- Ansible with sudo permissions on the target host.
- Python 3 installed on the target host.
- The `sudo` package installed on the target host.

## Role Variables

For the complete list of variables, see [`defaults/main.yml`](./defaults/main.yml).

### Example: Superuser and Restricted User

```yaml
su_users:
  - username: "{{ su_vault_vmuser1 }}"
    password: "{{ su_vault_vmpwd1 }}"
    is_super_user: true
    sudo_rules: []
  - username: "{{ su_vault_vmuser2 }}"
    password: "{{ su_vault_vmpwd2 }}"
    is_super_user: false
    sudo_rules:
      - "ALL=(ALL)   NOPASSWD: /usr/bin/su - {{ su_vault_vmuser1 }}"
      - "ALL=(root)   NOPASSWD: /bin/su - {{ su_vault_vmuser1 }}"
```

The first user is a superuser and can use sudo. The second user is restricted to the commands in `sudo_rules`. For example, the rules above allow the second user to switch to the first user:

```bash
sudo su - user1id
```

### Example: Restricted Sudo

```yaml
su_users:
  - username: "{{ su_vault_vmuser1 }}"
    password: "{{ su_vault_vmpwd1 }}"
    is_super_user: true
    sudo_rules: []
  - username: "{{ su_vault_vmuser2 }}"
    password: "{{ su_vault_vmpwd2 }}"
    is_super_user: false
    sudo_rules:
      - "ALL=(root)   NOPASSWD: /usr/bin/systemctl reload httpd"
      - "ALL=(root)   NOPASSWD: /usr/bin/systemctl restart httpd"
      - "ALL=(root)   NOPASSWD: /usr/bin/systemctl status httpd"
      - "ALL=(root)   NOPASSWD: /usr/bin/systemctl reload apache2"
      - "ALL=(root)   NOPASSWD: /usr/bin/systemctl restart apache2"
      - "ALL=(root)   NOPASSWD: /usr/bin/systemctl status apache2"
      - "ALL=(root)   NOPASSWD: /usr/sbin/apachectl configtest"
      - "ALL=(root)   NOPASSWD: /usr/bin/apachectl *"
      - "ALL=(root)   NOPASSWD: /usr/sbin/a2enmod *"
```

### Secrets

Store usernames and passwords in a secrets file, encrypt it with Ansible Vault, and do not commit the unencrypted file to source control. Passwords should be hashed.

```yaml
su_vault_vmuser1: user01
su_vault_vmpwd1: user01-password-hashed
su_vault_vmuser2: user02
su_vault_vmpwd2: user02-password-hashed
```

## Dependencies

None.

## Example Playbook

```yaml
- hosts: servers
  roles:
    - role: hammadrauf.sudousers
```

## Testing with Molecule

Launch Podman instances outside of Molecule/Ansible with the following commands:

```bash
podman run -d --name debian12 --hostname debian12 -it docker.io/hammadrauf/dockerdeb12:latest sleep infinity & wait
podman run -d --name fedora40 --hostname fedora44 -it docker.io/hammadrauf/fedora44:latest
podman run -d --name ubuntu --hostname ubuntu -it docker.io/hammadrauf/ubuntunoble:latest sleep infinity & wait
```

## Set Up the Role Development Environment

Use the following `pipx` commands to set up the role development environment. First, make sure `pipx` is available. These commands are for Debian/Ubuntu:

[What is Pipx?](./Pipx.md)

```bash
sudo apt update
sudo apt install -y pipx podman
pipx ensurepath
```

To avoid `ansible-core` version mismatches between system (`apt`) packages and `pipx` virtual environments, remove conflicting system Ansible and lint packages before installing through `pipx`:

```bash
sudo apt remove --purge -y ansible ansible-core ansible-lint molecule yamllint || true
pipx install --include-deps ansible-lint
pipx inject --include-apps ansible-lint molecule yamllint
```

Verify that the CLI tools are available and check their versions:

```bash
ansible --version
ansible-lint --version
yamllint --version
molecule --version
```

## Linux User Password Hashing

### Ubuntu / Debian

```bash
sudo apt update
sudo apt install whois
mkpasswd --method="sha-512" --salt="Thisisarandomsaltingstring"
```

Enter the password when prompted. Example output:

```text
$6$ieMLxPFShvi6rao9$XEAU9ZDvnPtL.sDuSdRi6M79sgD9254b/0wZvftBNvMOjj3pHJBCIe04x2M.JA7gZ7MwpBWat1t4WQDFziZPw1
```

### CentOS / Fedora

```bash
sudo dnf install expect
mkpasswd --method="sha-512" --salt="Thisisarandomsaltingstring"
```

Enter the password when prompted. Example output:

```text
$6$ieMLxPFShvi6rao9$XEAU9ZDvnPtL.sDuSdRi6M79sgD9254b/0wZvftBNvMOjj3pHJBCIe04x2M.JA7gZ7MwpBWat1t4WQDFziZPw1
```

## License

MIT

## Author

This role was created on May 10, 2024 by [Hammad Rauf](https://www.linkedin.com/in/hammadrauf/).
