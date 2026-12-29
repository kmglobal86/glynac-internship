# Ubuntu Security Patching with Ansible

## 1. Overview

This project automates security package patching on authorized Ubuntu 24.04 LTS servers using Ansible.

The playbook performs target validation, checks system readiness, identifies security updates, applies selected security patches, verifies the results, and generates an execution report.

## 2. Architecture

- Controller: WSL Ubuntu
- Managed target: Ubuntu 24.04 LTS
- Lab environment: VirtualBox Ubuntu VM
- Connection: SSH
- Automation: Ansible Core
- Containerization: Not required
- Patching scope: Ubuntu security updates

## 3. Project Structure

```text
01-ansible-ubuntu-security-patching/
├── .gitignore
├── ansible.cfg
├── README.md
├── requirements.txt
├── inventory/
│   ├── hosts.ini
│   └── hosts.ini.example
├── playbooks/
│   └── security-patching.yml
├── vars/
│   └── main.yml
└── evidence/
    ├── 01-environment/
    ├── 02-dry-run/
    ├── 03-real-run/
    ├── 04-verification/
    ├── 05-failure-test/
    ├── 06-lint/
    ├── reports/
    └── screenshots/
```

## 4. Requirements

### Controller

- Windows with WSL2
- Ubuntu distribution on WSL
- Python 3
- SSH client
- Ansible Core
- Ansible Lint
- Yamllint

### Managed Target

- Ubuntu 24.04 LTS
- SSH server
- Python 3
- A reachable SSH address
- Sudo privileges for the Ansible user

## 5. Controller Setup

Run these commands in the WSL Ubuntu terminal from the project root.

Create and activate a Python virtual environment:

```bash
python3 -m venv .venv
source .venv/bin/activate
```

Install project dependencies:

```bash
python -m pip install --upgrade pip
pip install -r requirements.txt
```

## 6. Inventory Configuration

Create the local inventory from the example:

```bash
cp inventory/hosts.ini.example inventory/hosts.ini
```

Edit `inventory/hosts.ini` and configure the target server's reachable SSH address, port, and username.

Example:

```ini
[ubuntu_targets]
ubuntu-server ansible_host=192.0.2.10 ansible_port=22 ansible_user=ubuntu

[ubuntu_targets:vars]
ansible_python_interpreter=/usr/bin/python3
```

The example IP address is a documentation placeholder. Replace it with the actual target address.

The local `inventory/hosts.ini` file is excluded from Git to avoid committing environment-specific connection details.

Verify SSH connectivity before running Ansible:

```bash
ansible all -m ping
```

## 7. Configuration

Review `vars/main.yml` before execution.

Important variables:

| Variable | Purpose |
|---|---|
| `required_ubuntu_release` | Required Ubuntu release |
| `min_root_free_mb` | Minimum required root filesystem free space |
| `security_apt_release` | APT security repository pocket |
| `hotfix_packages` | Optional packages with minimum required versions |
| `reboot_if_required` | Enables automatic reboot when required |
| `reboot_timeout` | Maximum reboot wait time |
| `patch_serial` | Number of hosts patched per batch |
| `patch_max_fail_percentage` | Maximum permitted failure percentage |
| `evidence_directory` | Location for generated execution reports |

Review all values and confirm they match the intended target environment.

## 8. Validation and Quality Checks

Run the following commands from the project root in WSL Ubuntu.

Check playbook syntax:

```bash
ansible-playbook playbooks/security-patching.yml --syntax-check
```

Run Ansible Lint:

```bash
ansible-lint playbooks/security-patching.yml
```

Run YAML lint:

```bash
yamllint .
```

Confirm inventory and SSH connectivity:

```bash
ansible-inventory --graph
ansible all -m ping
```

Resolve validation errors before proceeding.

## 9. Execution

### Dry Run

Review the proposed changes without applying package updates:

```bash
ansible-playbook playbooks/security-patching.yml --check --diff
```

Review the output before performing the actual patching operation.

### Real Execution

Run the patching playbook:

```bash
ansible-playbook playbooks/security-patching.yml
```

The playbook performs its configured prechecks, security patching, post-patching verification, and report generation.

Automatic reboot is disabled by default. Review the reboot policy before changing it.

## 10. Verification

After execution, verify:

- The playbook completed without failed or unreachable hosts.
- The target remains accessible over SSH.
- No applicable security updates remain.
- Package changes are correctly recorded.
- Reboot status is correctly reported.
- The generated report contains the expected execution details.

Review the generated report under:

```text
evidence/reports/
```

## 11. Evidence Management

Store project execution evidence in the corresponding directories:

| Directory | Evidence |
|---|---|
| `01-environment/` | Controller and target environment details |
| `02-dry-run/` | Dry-run output |
| `03-real-run/` | Actual patching execution |
| `04-verification/` | Post-patching verification |
| `05-failure-test/` | Failure handling test evidence |
| `06-lint/` | Syntax and lint validation |
| `reports/` | Generated patch reports |
| `screenshots/` | Relevant execution screenshots |

Only store genuine execution output and screenshots. Do not represent planned or unexecuted tests as completed.

## 12. Safety Considerations

- Run only against dedicated test systems or authorized servers.
- Verify the target identity and SSH connectivity before patching.
- Review the package changes before real execution.
- Keep automatic reboot disabled unless explicitly approved.
- Ensure sufficient disk space before patching.
- Protect SSH credentials and private keys.
- Do not commit local credentials or environment-specific inventory files.

## 13. Rollback and Recovery

APT package downgrades are not guaranteed.

For the VirtualBox lab environment, take a verified VM snapshot before patching when possible.

If recovery is required:

1. Stop further patching operations.
2. Review the generated report and execution logs.
3. Assess the impact of the package changes.
4. Restore the verified VM snapshot or system backup if necessary.
5. Verify SSH connectivity and system health after recovery.

For dedicated servers, use the organization's approved backup and recovery procedure.

## 14. Execution Status

A successful syntax check or dry run does not mean patching is complete.

The task is considered successfully executed only after:

- The real playbook run completes successfully.
- Post-patching verification passes.
- The target remains accessible.
- The execution report is reviewed.
- Required evidence is organized and reviewed.