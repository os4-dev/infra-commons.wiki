# Script: install_iac_tools.sh

[[Читати українською (View Ukrainian Version)|install_iac_tools.sh (UA)]]

## 1. Purpose
This script orchestrates the installation of essential Infrastructure as Code (IaC) tools, primarily Ansible and OpenTofu, on Debian/Ubuntu-based systems. It also handles the installation of their dependencies and can optionally install common development tools.

## 2. Prerequisites
* OS: Debian or Ubuntu-based Linux distribution.
* Shell: `bash`.
* Permissions: Root privileges (`sudo`) are required for package installation.
* Internet connection: For downloading packages and GPG keys.
* Core utilities: `lsb_release`, `curl`, `gpg`, `wget` (the script attempts to install these if missing as part of `prepare_system` function, but having them beforehand is good).

## 3. Architecture and Components
The `install_iac_tools.sh` script is the main entry point and acts as an orchestrator.

* **Overall Logic:**
    1.  Parses command-line options (`--dev`, `--dev-only`, `--help`).
    2.  Verifies root privileges.
    3.  If not in `--dev-only` mode:
        * Calls `prepare_system()`: Updates package lists and installs essential dependencies (`wget`, `curl`, `gpg`, `lsb_release`, `apt-transport-https`, `ca-certificates`).
        * Determines the appropriate PPA codename for Ansible based on the OS.
        * Executes `scripts/install_ansible.sh`, passing the codename.
        * Executes `scripts/install_opentofu.sh`.
    4.  If `--dev` or `--dev-only` flag is specified:
        * Executes `scripts/install_dev_tools.sh` (which installs tools like `shellcheck`).
    5.  Prints a summary of installed components.

* **Key Internal Functions (Conceptual):**
    * `parse_arguments()`: Handles command-line flags.
    * `check_root()`: Ensures script is run with sudo.
    * `prepare_system()`: Prepares the system by updating and installing core dependencies.
    * `install_ansible()` (logic block): Determines OS details and calls the dedicated `install_ansible.sh` script.
    * `install_opentofu()` (logic block): Calls the dedicated `install_opentofu.sh` script.

* **Interaction with other scripts:**
    * `scripts/install_ansible.sh`: Invoked to handle the specifics of Ansible installation.
    * `scripts/install_opentofu.sh`: Invoked to handle the specifics of OpenTofu installation.
    * `scripts/install_dev_tools.sh`: Invoked if development tools are requested.

* **External Commands Used:**
    * `apt-get` / `apt`: For package management.
    * `lsb_release`: To determine OS distribution and version.
    * `wget`, `curl`, `gpg`: For downloading keys and packages.
    * `chmod`: To set script permissions.
    * `bash`: To execute sub-scripts.

## 4. Usage - Command-line Options
```bash
sudo bash ./install_iac_tools.sh [OPTIONS]
```

* (no options): Installs standard IaC tools (Ansible, OpenTofu) and essential dependencies.
* `--dev`: Installs standard IaC tools AND common development tools (e.g., shellcheck).
* `-h`, `--help`: Displays the help message and exits.

## 5. Examples

Install only IaC tools (Ansible, OpenTofu):
```bash
sudo bash ./install_iac_tools.sh
```

Install IaC tools AND Development tools:
```bash
sudo bash ./install_iac_tools.sh --dev
```
Install ONLY Development tools:
```bash
sudo bash ./install_iac_tools.sh --dev-only
```
## 6. Verification

After running the script, you can verify the installations using:
```bash
ansible --version
tofu --version
shellcheck --version (if installed with --dev or --dev-only)
```

## 7. Ukrainian Version / Українська версія
[[install_iac_tools.sh-UA|install_iac_tools.sh]]