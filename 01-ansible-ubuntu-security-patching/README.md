# Ubuntu Security Patching with Ansible

## 1. Overview

This project automates Ubuntu 24.04 LTS package patching on authorized Linux servers using Ansible.

The automation validates the target operating system and system readiness, refreshes APT metadata, applies security updates or a full package upgrade, verifies the result, and generates a timestamped execution report.

The project demonstrates remote Linux administration, configuration management, security patch automation, execution validation, and evidence-based reporting.

## 2. Architecture

| Component | Implementation |
|---|---|
| Ansible Controller | Ubuntu on WSL2 |
| Managed Target | Ubuntu 24.04 LTS |
| Lab Environment | VirtualBox Ubuntu VM |
| Connectivity | SSH |
| Automation | Ansible Core |
| Configuration | YAML |
| Package Manager | APT |
| Validation | Ansible Lint and Yamllint |
| Containerization | Not required |

The Ansible controller connects to the managed Ubuntu server through SSH and executes the patching workflow remotely with privilege escalation.

## 3. Project Structure

```text
01-ansible-ubuntu-security-patching/
|-- .gitignore
|-- ansible.cfg
|-- README.md
|-- requirements.txt
|-- inventory/
|   |-- hosts.ini
|   |-- hosts.ini.example
|-- playbooks/
|   |-- security-patching.yml
|-- vars/
|   |-- main.yml
|-- evidence/
    |-- reports/
    |-- run-outputs/
    |-- screenshots/
```

## 4. Requirements

### Controller

- Windows 10/11
- WSL2
- Ubuntu on WSL2
- Python 3
- Ansible Core
- Ansible Lint
- Yamllint
- SSH client

### Managed Target

- Ubuntu 24.04 LTS
- SSH server enabled
- A reachable SSH connection
- A user account with sudo privileges
- APT package manager

### Lab Environment

VirtualBox is used to provide the Ubuntu managed target for this project. The automation itself is not limited to VirtualBox and can be adapted for authorized remote Ubuntu servers.

## 5. Controller Setup

Run the following commands inside the WSL Ubuntu terminal.

### Create and activate a Python virtual environment

```bash
python3 -m venv ~/.venvs/glynac-ansible
source ~/.venvs/glynac-ansible/bin/activate
```

### Install project dependencies

```bash
pip install --upgrade pip
pip install -r requirements.txt
```

### Verify installed tools

```bash
ansible --version
ansible-lint --version
yamllint --version
```

## 6. Inventory Configuration

The inventory defines the managed Ubuntu hosts and their connection settings.

The project includes:

- `inventory/hosts.ini.example` â€” example inventory configuration.
- `inventory/hosts.ini` â€” local environment-specific inventory.

Example inventory:

```ini
[ubuntu_targets]
glynac-vm ansible_host=YOUR_HOST ansible_port=YOUR_SSH_PORT ansible_user=YOUR_USER ansible_ssh_private_key_file=YOUR_PRIVATE_KEY_PATH

[ubuntu_targets:vars]
ansible_connection=ssh
```

Replace the example values with the actual SSH connection details of the authorized target server.

The actual `inventory/hosts.ini` is environment-specific and should not be committed to the public repository.

### Test connectivity

```bash
ansible glynac-vm -m ping
```

A successful response should contain:

```text
SUCCESS
"ping": "pong"
```

## 7. Configuration

Project variables are maintained in `vars/main.yml`.

| Variable | Default | Description |
|---|---|---|
| `required_ubuntu_release` | `noble` | Required Ubuntu release |
| `min_root_free_mb` | `2048` | Minimum required root filesystem free space |
| `security_apt_release` | `noble-security` | Security update repository |
| `full_upgrade` | `false` | Controls security-only or full upgrade mode |
| `hotfix_packages` | `[]` | Optional packages for targeted hotfix installation |
| `reboot_if_required` | `false` | Enables automatic reboot when required |
| `reboot_timeout` | `900` | Maximum reboot wait time |
| `reboot_connect_timeout` | `10` | SSH connection timeout after reboot |
| `reboot_post_delay` | `30` | Delay after the target becomes available |
| `patch_serial` | `1` | Number of hosts patched at a time |
| `patch_max_fail_percentage` | `0` | Allowed failure percentage |
| `evidence_directory` | `../evidence/reports` | Controller-side report destination |

### Default patching policy

- Security-only patching is enabled by default.
- Full package upgrade is disabled by default.
- Automatic reboot is disabled by default.
- Optional hotfix package installation is disabled by default.
- Hosts are patched one at a time by default.

These settings can be overridden through Ansible extra variables when executing the playbook.

## 8. Validation and Quality Checks

Run the following commands from the project directory inside WSL Ubuntu.

### YAML validation

```bash
yamllint playbooks/security-patching.yml vars/main.yml
```

### Playbook syntax validation

```bash
ansible-playbook playbooks/security-patching.yml --syntax-check
```

### Ansible lint validation

```bash
ansible-lint playbooks/security-patching.yml
```

### Connectivity validation

```bash
ansible glynac-vm -m ping
```

These checks validate YAML formatting, playbook syntax, Ansible best practices, and SSH connectivity before execution.

## 9. Execution

The playbook supports security-only patching and full package upgrades.

Privilege escalation is required for package management operations. The `-K` option prompts for the managed target's sudo password when necessary.

### 9.1 Security-only dry run

```bash
ansible-playbook playbooks/security-patching.yml --check --diff -K -e "full_upgrade=false"
```

### 9.2 Security-only execution

```bash
ansible-playbook playbooks/security-patching.yml -K -e "full_upgrade=false"
```

### 9.3 Full-upgrade dry run

```bash
ansible-playbook playbooks/security-patching.yml --check --diff -K -e "full_upgrade=true"
```

### 9.4 Full-upgrade execution

```bash
ansible-playbook playbooks/security-patching.yml -K -e "full_upgrade=true"
```

### Execution modes

| Mode | Behaviour |
|---|---|
| Security-only | Applies available security updates |
| Full upgrade | Applies available package upgrades |
| Check mode | Predicts changes without applying package changes |
| Diff mode | Displays supported configuration differences |

Check mode is a simulation and does not replace a real execution.

## 10. Verification

After patching, the project performs post-execution validation.

The workflow includes:

- Checking the target's availability.
- Verifying package state.
- Checking remaining security update candidates.
- Checking whether a reboot is required.
- Recording package changes.
- Generating a timestamped execution report.

Additional manual verification commands:

### Check pending package upgrades

```bash
sudo apt-get -s dist-upgrade
```

### Check package database consistency

```bash
sudo dpkg --audit
```

### Check reboot requirement

```bash
if [ -f /var/run/reboot-required ]; then
    cat /var/run/reboot-required
else
    echo "No reboot required"
fi
```

## 11. Evidence Management

Execution evidence is maintained under the `evidence/` directory.

### Reports

`evidence/reports/`

Contains timestamped reports generated by the playbook.

### Run outputs

`evidence/run-outputs/`

Contains saved command outputs for important execution and verification stages.

### Screenshots

`evidence/screenshots/`

Contains selected screenshots demonstrating important project milestones.

Evidence is maintained to support execution review, troubleshooting, and project verification.

## 12. Safety Considerations

- Execute patching only on authorized systems.
- Validate the target operating system before applying updates.
- Check available disk space before patching.
- Check for APT and DPKG lock conflicts.
- Check for active package management processes.
- Use security-only patching as the default policy.
- Review full-upgrade changes before execution.
- Keep automatic reboot disabled unless explicitly required.
- Use rolling execution controls for multi-host environments.
- Maintain suitable backups or VM snapshots before significant upgrades.

## 13. Rollback and Recovery

APT package downgrades are not guaranteed.

For recovery, use a verified VM snapshot or system backup where available.

Before attempting manual recovery:

- Review package and service impact.
- Confirm the recovery point is valid.
- Assess application compatibility.
- Verify system and service health after recovery.

A successful patching run does not replace a tested backup and recovery strategy.

## 14. Execution Results

The following results were verified in the project lab.

### Quality validation

| Validation | Result |
|---|---|
| YAML lint | Passed |
| Playbook syntax check | Passed |
| Ansible lint | Passed |
| SSH connectivity | Passed |

### Full package upgrade

The full-upgrade execution completed successfully against the Ubuntu 24.04 LTS VirtualBox target.

| Verification | Result |
|---|---|
| Package upgrades | 45 packages upgraded |
| Newly installed packages | 0 |
| Removed packages | 0 |
| Failed hosts | 0 |
| Unreachable hosts | 0 |
| DPKG audit | Clean |
| Remaining package upgrades | None |
| Reboot required | No |

### Idempotency verification

The playbook was executed again after the full upgrade.

| Verification | Result |
|---|---|
| Package changes | 0 |
| Failed hosts | 0 |
| Unreachable hosts | 0 |
| Remaining security updates | None |

The second execution confirmed that no additional package changes were required.

### Execution status

The core patching workflow, full-upgrade execution, post-patching verification, and idempotency check completed successfully in the lab environment.

Optional hotfix installation, automatic reboot, and negative failure scenarios are configurable but are not claimed as tested in this execution.

## 15. Completion Criteria

The project considers the core workflow validated when:

- The controller can connect to the managed Ubuntu target.
- YAML and playbook syntax checks pass.
- Ansible lint validation passes.
- The playbook completes without execution errors.
- Package state is verified after execution.
- Remaining security updates are checked.
- Reboot status is checked.
- A timestamped execution report is generated.
- Evidence is retained for important execution stages.

Live patching is not considered complete until the playbook has successfully run against the target and post-patching verification and evidence have been reviewed.

---

**Project:** Ubuntu Security Patching with Ansible
**Platform:** Ubuntu 24.04 LTS
**Automation:** Ansible
**Controller:** Ubuntu on WSL2
**Lab Target:** VirtualBox Ubuntu VM