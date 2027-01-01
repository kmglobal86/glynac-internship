# Ubuntu Security Patching with Ansible

## 1. Overview

This project automates Ubuntu 24.04 LTS package patching on authorized Linux servers using Ansible.

The automation validates the target operating system and system readiness, refreshes APT metadata, applies security updates or a full package upgrade, supports optional minimum-version hotfix packages, evaluates reboot requirements, verifies the result, and generates timestamped execution reports.

The project demonstrates remote Linux administration, configuration management, security patch automation, rolling deployment controls, execution validation, failure handling, and evidence-based reporting.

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

The Ansible controller connects to managed Ubuntu servers through SSH and executes the patching workflow remotely with privilege escalation.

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

- Ubuntu 24.04 LTS (Noble)
- SSH server enabled
- A reachable SSH connection
- A user account with sudo privileges
- APT package manager
- `fuser` utility available at `/usr/bin/fuser` (provided by `psmisc`)

### Lab Environment

VirtualBox provides the Ubuntu managed target for this project. The automation is not limited to VirtualBox and can be adapted for authorized remote Ubuntu servers.

## 5. Controller Setup

Run the following commands inside the WSL Ubuntu terminal.

### Create and activate a Python virtual environment

```bash
python3 -m venv ~/.venvs/glynac-ansible
source ~/.venvs/glynac-ansible/bin/activate
```

### Install pinned project dependencies

```bash
pip install --upgrade pip
pip install -r requirements.txt
```

The `requirements.txt` file pins the project tools:

| Dependency | Pinned version |
|---|---|
| ansible-core | 2.21.7 |
| ansible-lint | 26.11.1 |
| yamllint | 1.38.0 |

### Verify installed tools

```bash
ansible --version
ansible-lint --version
yamllint --version
```

### Collection dependency policy

The playbook uses only `ansible.builtin` modules. These modules are included with Ansible Core, so no additional Ansible Galaxy collection installation is required.

## 6. Inventory Configuration

The inventory defines the managed Ubuntu hosts and their connection settings.

The project includes:

- `inventory/hosts.ini.example` - example inventory configuration.
- `inventory/hosts.ini` - local environment-specific inventory.

Example inventory:

```ini
[ubuntu_targets]
glynac-vm ansible_host=YOUR_HOST ansible_port=YOUR_SSH_PORT ansible_user=YOUR_USER ansible_ssh_private_key_file=YOUR_PRIVATE_KEY_PATH

[ubuntu_targets:vars]
ansible_connection=ssh
```

Replace the example values with the actual SSH connection details of the authorized target server.

The actual `inventory/hosts.ini` is environment-specific and must not be committed to the public repository.

### Test connectivity

```bash
ansible ubuntu_targets -m ping
```

A successful response should contain:

```text
SUCCESS
"ping": "pong"
```

### Select a specific host or group

The playbook targets `all` hosts from the selected inventory by default. Use Ansible's `--limit` (or `-l`) option to restrict execution without editing the playbook or inventory.

Run against one host:

```bash
ansible-playbook playbooks/security-patching.yml -l glynac-vm -K
```

Run against a host group:

```bash
ansible-playbook playbooks/security-patching.yml -l ubuntu_targets -K
```

Preview the selected hosts before execution:

```bash
ansible-playbook playbooks/security-patching.yml -l ubuntu_targets --list-hosts
```

For another inventory file or environment:

```bash
ansible-playbook -i inventory/staging.ini playbooks/security-patching.yml -l staging -K
```

The alternative inventory and host group must exist and contain valid connection settings.

## 7. Configuration

Project variables are maintained in `vars/main.yml`.

| Variable | Default | Description |
|---|---|---|
| `required_ubuntu_release` | `noble` | Required Ubuntu release codename |
| `min_root_free_mb` | `2048` | Minimum required root filesystem free space in MB |
| `security_apt_release` | `noble-security` | Security update repository |
| `full_upgrade` | `false` | Controls security-only or full upgrade mode |
| `hotfix_packages` | `[]` | Optional packages for targeted minimum-version installation |
| `reboot_if_required` | `false` | Enables automatic reboot when required |
| `reboot_timeout` | `900` | Maximum reboot wait time |
| `reboot_connect_timeout` | `10` | SSH connection timeout after reboot |
| `reboot_post_delay` | `30` | Delay after the target becomes available |
| `patch_serial` | `1` | Number of hosts patched at a time |
| `patch_max_fail_percentage` | `0` | Allowed failure percentage per batch |
| `evidence_directory` | `../evidence/reports` | Controller-side report destination |

### Default patching policy

- Security-only patching is enabled by default.
- Full package upgrade is disabled by default.
- Automatic reboot is disabled by default.
- Optional hotfix package installation is disabled by default.
- Hosts are patched one at a time by default.
- Zero percent batch failure is allowed by default.

**Why security-only is the default**

Security-only patching limits routine changes to security-related package updates instead of upgrading every available package. This reduces unnecessary changes, limits compatibility and regression risks, and keeps the maintenance scope focused on security remediation.

Full package upgrades remain available as an explicit operational choice when broader maintenance is planned and reviewed.

**Why automatic reboot is disabled by default**

A reboot can interrupt running applications, active user sessions, and production services. An unexpected restart can cause downtime or disrupt business operations.

Therefore, the playbook does not reboot a host automatically unless an administrator explicitly enables `reboot_if_required=true`. This allows the operator to review the maintenance window and operational impact before authorizing a restart.

These settings can be overridden through Ansible extra variables.

### Optional hotfix package example

A hotfix entry defines a package name and its required minimum version.

Example:

```yaml
hotfix_packages:
  - name: curl
    min_version: "8.5.0-2ubuntu10.18"
  - name: libcurl4t64
    min_version: "8.5.0-2ubuntu10.18"
```

Run the playbook with the hotfix configuration supplied as extra variables:

```bash
ansible-playbook playbooks/security-patching.yml \
  -K \
  -e '{"hotfix_packages":[{"name":"curl","min_version":"8.5.0-2ubuntu10.18"},{"name":"libcurl4t64","min_version":"8.5.0-2ubuntu10.18"}]}'
```

Hotfix behavior:

1. Validates the package name and minimum version.
2. Checks the currently installed package version.
3. Skips installation if the installed version already meets the minimum.
4. Simulates installation from the configured security repository.
5. Validates that the available candidate meets the minimum version.
6. Installs the exact validated candidate version.
7. Verifies the installed version after installation.

The example uses versions exercised in the lab hotfix test. Confirm that the required versions remain available in the configured repository before using this example on another target.

Hotfix planning occurs after the main security/full-upgrade tasks. Therefore, a hotfix planning failure does not guarantee that earlier package operations have been rolled back.

### Rolling deployment configuration

The playbook supports Ansible rolling execution through:

- `patch_serial`: number of hosts processed in each batch.
- `patch_max_fail_percentage`: maximum permitted failure percentage for a batch.

Default configuration:

```yaml
patch_serial: 1
patch_max_fail_percentage: 0
```

Example: process two hosts per batch and allow zero percent failures:

```bash
ansible-playbook playbooks/security-patching.yml \
  -K \
  -e "patch_serial=2 patch_max_fail_percentage=0"
```

For production use, select batch size and failure tolerance according to the environment and recovery requirements.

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
ansible ubuntu_targets -m ping
```

These checks validate YAML formatting, playbook syntax, Ansible best practices, and SSH connectivity before execution.

## 9. Pre-Execution Checks

The playbook performs target readiness checks before package changes.

### Operating system validation

- Reads `VERSION_CODENAME` from `/etc/os-release`.
- Requires the `noble` codename (Ubuntu 24.04).
- Stops execution with an explicit error if the target does not meet the requirement.

### Root filesystem validation

- Checks available space on `/`.
- Requires at least `min_root_free_mb` MB.
- Default minimum: 2048 MB.
- Stops execution when available space is below the configured threshold.

Override the threshold if appropriate:

```bash
ansible-playbook playbooks/security-patching.yml \
  -K \
  -e "min_root_free_mb=3072"
```

### APT and DPKG lock validation

The playbook verifies that `/usr/bin/fuser` is available before checking these lock files:

- `/var/lib/dpkg/lock-frontend`
- `/var/lib/dpkg/lock`
- `/var/lib/apt/lists/lock`
- `/var/cache/apt/archives/lock`

If `fuser` is missing, the playbook stops and instructs the operator to install `psmisc`.

If an active process holds a checked lock, the playbook stops before package changes and identifies the affected lock.

Resolve the active package-management process safely before retrying. Do not manually delete lock files while package management may be running.

## 10. Execution

The playbook supports security-only patching and full package upgrades.

Privilege escalation is required for package management operations. The `-K` option prompts for the managed target's sudo password when necessary.

### 10.1 Security-only dry run

```bash
ansible-playbook playbooks/security-patching.yml --check --diff -K -e "full_upgrade=false"
```

### 10.2 Security-only execution

```bash
ansible-playbook playbooks/security-patching.yml -K -e "full_upgrade=false"
```

### 10.3 Full-upgrade dry run

```bash
ansible-playbook playbooks/security-patching.yml --check --diff -K -e "full_upgrade=true"
```

### 10.4 Full-upgrade execution

```bash
ansible-playbook playbooks/security-patching.yml -K -e "full_upgrade=true"
```

### 10.5 Reboot execution when required

Automatic reboot is disabled by default.

To enable it:

```bash
ansible-playbook playbooks/security-patching.yml \
  -K \
  -e "reboot_if_required=true"
```

The host is rebooted only when both conditions are satisfied:

1. `/var/run/reboot-required` exists on the target.
2. `reboot_if_required` is set to `true`.

The playbook waits for the host to return and performs a post-reboot connection test. If reboot is required but automatic reboot is disabled, the playbook reports the pending reboot instead.

### 10.6 Combine execution options

Example: target one host, perform security-only patching, and enable reboot if required.

```bash
ansible-playbook playbooks/security-patching.yml \
  -l glynac-vm \
  -K \
  -e "full_upgrade=false reboot_if_required=true"
```

### Execution modes

| Mode | Behaviour |
|---|---|
| Security-only | Applies selected security updates |
| Full upgrade | Applies available package upgrades |
| Check mode | Simulates supported changes without applying package changes |
| Diff mode | Displays supported configuration differences |
| Automatic reboot | Reboots only when required and explicitly enabled |

Check mode is a simulation and does not replace a real execution. Some operations and validation paths may behave differently in check mode.

## 11. Verification

After patching, the project performs post-execution validation.

The workflow includes:

- Checking the target's availability.
- Verifying package state.
- Checking remaining security update candidates.
- Checking whether a reboot is required.
- Recording package version changes.
- Generating a timestamped execution report.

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

### Verify idempotency

Run the playbook again after a successful patching execution:

```bash
ansible-playbook playbooks/security-patching.yml -K -e "full_upgrade=true"
```

A system with no additional applicable changes should not require further package changes. Review the Ansible recap and generated report.

The playbook also fails its post-patching assertion if security update candidates remain.

## 12. Evidence Management and Reporting

Execution evidence is maintained under the project `evidence/` directory.

### Reports

`evidence/reports/`

Contains timestamped reports generated by the playbook on the Ansible controller.

The configured default is:

```yaml
evidence_directory: "../evidence/reports"
```

The path is resolved relative to the playbook directory. For the default project layout, reports are saved under:

```text
01-ansible-ubuntu-security-patching/evidence/reports/
```

### Report fields

Each host report includes:

| Field | Description |
|---|---|
| Timestamp | Execution report timestamp |
| Host | Inventory hostname |
| OS | Ubuntu distribution version |
| Codename | Ubuntu release codename |
| Update mode | Security-only or full upgrade |
| Packages upgraded | Detected package version changes |
| Reboot required | Whether a reboot marker was detected |
| Reboot performed | Whether automatic reboot was performed |
| Reboot pending | Whether a required reboot remains pending |
| Remaining security updates | Security update candidates still detected |

Package version changes are recorded in the form:

```text
package-name: old-version -> new-version
```

### Run outputs

`evidence/run-outputs/`

Contains saved command outputs for important execution and verification stages, including:

| Test | Evidence |
|---|---|
| Security-only execution | `security-only-real-run.txt` |
| Security-only before/after state | `security-only-before-state.txt`, `security-only-after-state.txt` |
| Hotfix execution | `hotfix-curl-real-run.txt` |
| Hotfix before/after state | `hotfix-before-curl.txt`, `hotfix-after-curl.txt` |
| Reboot execution | `reboot-controlled-real-run.txt` |
| Reboot marker and verification | `reboot-test-marker-created.txt`, `reboot-before-state.txt`, `reboot-after-state.txt` |
| APT lock failure | `apt-lock-confirmation.txt`, `apt-lock-failure-test.txt` |
| APT lock recovery | `apt-lock-cleanup.txt`, `apt-lock-recovery-real-run.txt` |

### Screenshots

`evidence/screenshots/`

Contains selected screenshots demonstrating important project milestones.

Evidence supports execution review, troubleshooting, and project verification. Saved execution logs, package-state records, and reports provide the primary evidence for the tested scenarios.

## 13. Safety and Secret Management

- Execute patching only on authorized systems.
- Validate the target operating system before applying updates.
- Check available disk space before patching.
- Check for APT and DPKG lock conflicts.
- Use security-only patching as the default policy.
- Review full-upgrade changes before execution.
- Keep automatic reboot disabled unless explicitly approved.
- Use rolling execution controls for multi-host environments.
- Maintain suitable backups or VM snapshots before significant upgrades.

### Inventory protection

The actual `inventory/hosts.ini` is environment-specific and is ignored by Git.

Use `inventory/hosts.ini.example` as a template and maintain real connection settings locally.

### Credential protection

- Never commit SSH private keys, passwords, API tokens, or other credentials.
- Do not store plaintext passwords in inventory or playbook variables.
- Use SSH keys for authentication where possible.
- Keep private keys outside the public repository and restrict their filesystem permissions.
- Use Ansible Vault for sensitive variables when encrypted credential storage is required.
- Review Git status and staged files before committing.

The `.gitignore` file excludes common secret and credential patterns, including local inventory, environment files, vault files, and private key files. `.gitignore` is a safeguard, not a substitute for reviewing repository contents and history.

## 14. Rollback and Recovery

APT package downgrades are not guaranteed. The previous package version must still be available from a configured repository or a trusted package source.

For recovery, use a verified VM snapshot or system backup where available.

### Example: restore previously installed package versions

During the lab hotfix preparation, `curl` and `libcurl4t64` were downgraded to their earlier package versions on the test clone. The hotfix test subsequently upgraded them again.

The following command restores those earlier versions:

```bash
sudo apt-get install --allow-downgrades \
  curl=8.5.0-2ubuntu10 \
  libcurl4t64=8.5.0-2ubuntu10
```

This is a real package rollback command based on the versions used in the lab, not a placeholder.

Before executing a rollback, verify package availability:

```bash
apt-cache policy curl libcurl4t64
```

Simulate the transaction first:

```bash
sudo apt-get -s install --allow-downgrades \
  curl=8.5.0-2ubuntu10 \
  libcurl4t64=8.5.0-2ubuntu10
```

Only proceed if the required versions are available and the proposed dependency changes are acceptable.

**Rollback limitations**

- APT cannot restore a previous version if it is no longer available from a configured repository or trusted package source.
- Downgrades can introduce dependency or compatibility issues.
- Restoring package versions does not necessarily restore configuration files, application data, or database state.
- A package downgrade is not equivalent to a complete system rollback.

### Recovery considerations

- Review package and service impact.
- Confirm the recovery point is valid.
- Assess application compatibility.
- Verify system and service health after recovery.
- Prefer a verified snapshot or backup when package downgrade is unsuitable.

A successful patching run does not replace a tested backup and recovery strategy.

## 15. Execution Results

The following results were verified in the project lab using Ubuntu 24.04 LTS VirtualBox environments.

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

### Real security-only patching test

A real security-only execution was performed against the Ubuntu 24.04 lab clone after preparing known older package versions.

The run updated two packages:

| Package | Previous version | Updated version |
|---|---|---|
| curl | 8.5.0-2ubuntu10 | 8.5.0-2ubuntu10.18 |
| libcurl4t64 | 8.5.0-2ubuntu10 | 8.5.0-2ubuntu10.18 |

Verification:

- Two package version changes were detected.
- No remaining security update candidates were reported.
- No reboot was required.
- Ansible completed with zero failed or unreachable hosts.

Evidence:

- `evidence/run-outputs/security-only-real-run.txt`
- `evidence/run-outputs/security-only-before-state.txt`
- `evidence/run-outputs/security-only-after-state.txt`
- `evidence/reports/glynac-test-20270101T184654850831-patch-report.txt`

### Hotfix test

A real hotfix execution was performed against the lab clone.

The test verified the configured minimum versions for:

| Package | Required minimum | Verified installed version |
|---|---|---|
| curl | 8.5.0-2ubuntu10.18 | 8.5.0-2ubuntu10.18 |
| libcurl4t64 | 8.5.0-2ubuntu10.18 | 8.5.0-2ubuntu10.18 |

The execution summary reported four package changes in total. The before/after records confirm the two configured hotfix package versions.

Evidence:

- `evidence/run-outputs/hotfix-curl-real-run.txt`
- `evidence/run-outputs/hotfix-before-curl.txt`
- `evidence/run-outputs/hotfix-after-curl.txt`
- `evidence/reports/glynac-test-20270101T172731851007-patch-report.txt`

### Conditional reboot test

The reboot workflow was tested against the lab clone with:

```bash
ansible-playbook playbooks/security-patching.yml \
  -l glynac-test \
  -K \
  -e "reboot_if_required=true"
```

A controlled `/var/run/reboot-required` marker was created on the clone to exercise the reboot condition.

Results:

| Verification | Result |
|---|---|
| Reboot required | Yes |
| Reboot performed | Yes |
| Reboot pending | No |
| Ansible failed hosts | 0 |
| Post-reboot connectivity | Passed |

The host returned after reboot and passed the post-reboot connectivity verification.

This was a controlled reboot workflow test using a manually created marker. It was not a reboot triggered by an actual package update.

Evidence:

- `evidence/run-outputs/reboot-test-marker-created.txt`
- `evidence/run-outputs/reboot-controlled-real-run.txt`
- `evidence/run-outputs/reboot-before-state.txt`
- `evidence/run-outputs/reboot-after-state.txt`
- `evidence/reports/glynac-test-20270101T174912732189-patch-report.txt`

### APT lock failure and recovery test

A controlled APT lock was created on the lab clone using a temporary process.

The playbook detected the active lock and stopped before package changes.

Failure result:

| Verification | Result |
|---|---|
| Lock detected | `/var/lib/dpkg/lock-frontend` |
| Playbook failed as expected | Yes |
| Package changes during failure | 0 |
| Failed hosts | 1 |

After the lock-holding process was stopped, the lock was verified as released. A subsequent recovery execution completed successfully.

Recovery result:

| Verification | Result |
|---|---|
| APT lock released | Yes |
| Recovery execution | Successful |
| Failed hosts | 0 |
| Unreachable hosts | 0 |

Evidence:

- `evidence/run-outputs/apt-lock-confirmation.txt`
- `evidence/run-outputs/apt-lock-failure-test.txt`
- `evidence/run-outputs/apt-lock-cleanup.txt`
- `evidence/run-outputs/apt-lock-recovery-real-run.txt`
- `evidence/reports/glynac-test-20270101T182154603867-patch-report.txt`

### Overall execution status

The following scenarios have been exercised in the lab:

| Scenario | Result |
|---|---|
| Security-only dry run | Completed |
| Full package upgrade | Completed |
| Second run / idempotency | Completed |
| Real security-only run with package updates | Completed |
| Minimum-version hotfix | Completed |
| Conditional reboot workflow | Completed |
| APT lock failure handling | Completed |
| APT lock recovery | Completed |
| Post-patching verification and reporting | Completed |

Multi-host rolling failure behavior and production-scale recovery have not been claimed as tested.

## 16. Completion Criteria

The project considers the core workflow validated when:

- The controller can connect to the managed Ubuntu target.
- YAML and playbook syntax checks pass.
- Ansible lint validation passes.
- The playbook completes without unexpected execution errors.
- Package state is verified after execution.
- Remaining security updates are checked.
- Reboot status is checked.
- A timestamped execution report is generated.
- Security-only patching is verified with a real package update.
- Hotfix installation is verified against configured minimum versions.
- Conditional reboot behavior is verified.
- APT lock failure handling and recovery are verified.
- Evidence is retained for important execution stages.

Live patching is not considered complete until the playbook has successfully run against the target and post-patching verification and evidence have been reviewed.

---

**Project:** Ubuntu Security Patching with Ansible
**Platform:** Ubuntu 24.04 LTS
**Automation:** Ansible
**Controller:** Ubuntu on WSL2
**Lab Target:** VirtualBox Ubuntu VM