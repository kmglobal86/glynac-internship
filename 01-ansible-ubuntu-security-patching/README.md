# Ubuntu Security Patching with Ansible

## Overview
Automates security patching for dedicated Ubuntu 24.04 LTS servers using Ansible.

## Architecture
- Controller: WSL Ubuntu
- Managed target: VirtualBox Ubuntu 24.04 LTS VM
- Connection: SSH
- Containerization: Not used

## Project Structure
- `ansible.cfg` - Ansible configuration
- `inventory/hosts.ini` - Managed server inventory
- `playbooks/security-patching.yml` - Main patching playbook
- `vars/main.yml` - Configurable patching variables
- `requirements.txt` - Python dependencies
- `reports/` - Execution evidence

## Requirements
- WSL Ubuntu
- Ansible Core
- Ansible Lint
- Yamllint
- Dedicated Ubuntu 24.04 LTS target
- SSH connectivity from controller to target

## Configuration
Update `inventory/hosts.ini` with the target VM's reachable SSH address and username.

Review `vars/main.yml` before execution:
- `reboot_if_required`: controls automatic reboot.
- `hotfix_packages`: optional package minimum versions.
- `patch_serial`: number of hosts patched per batch.
- `min_root_free_mb`: minimum required root filesystem space.

## Validation
Run syntax checks and lint before execution. Confirm SSH connectivity and target identity before patching.

## Execution
Run the playbook from the WSL controller only after the target inventory and SSH connection have been verified.

## Safety
- Targets must be dedicated test or authorized Ubuntu servers.
- The playbook must not target personal or production systems without authorization.
- Reboot is disabled by default.
- Review the generated report after execution.

## Rollback
APT package downgrades are not guaranteed. Use a verified VM snapshot or system backup for recovery. Review package and service impact before attempting manual rollback.

## Execution Status
Live patching is not considered complete until the playbook has successfully run against the target and post-patching verification and evidence have been reviewed.
