# Script: install_infra_utils.sh

[[Читати українською (View Ukrainian Version)|install_infra_utils.sh (UA)]]

## 1. Purpose

This script installs a collection of auxiliary utilities useful for general infrastructure work on Debian/Ubuntu-based systems. These utilities can help with tasks such as file downloading, JSON processing, VM image manipulation, password generation, detecting virtualization environments, and optionally, interacting with Proxmox VE API via Python.

---

## 2. Prerequisites

* **Operating System:** Debian or Ubuntu-based Linux distribution.
* **Shell:** `bash`.
* **Permissions:** Root privileges (`sudo`) are required for package installation if the script is not run as root. The script attempts to use `sudo` automatically if needed.
* **Internet connection:** Required for downloading package lists and software packages.
* **Core utilities:** `dpkg`, `apt`, `command`, `grep`, `tput` are expected to be present.

---

## 3. Architecture and Components

The `install_infra_utils.sh` script is structured with several internal functions to handle different aspects of the installation process and provides command-line options for customization.

* **Overall Logic Flow:**
    1.  **Initialization:** Sets up shell options (`set -e -u -o pipefail`), defines color variables for output, and initializes flags for optional actions (e.g., `flag_skip_ssh_keygen`, `flag_install_python`).
    2.  **Argument Parsing (`main()` function):**
        * Processes command-line arguments like `-h` (help), `-l` (list utilities), `--no-ssh-keygen`, `--install-python`, `--install-sshpass`.
        * Sets a `SHOULD_PERFORM_INSTALL` flag to `false` if only help or list is requested, to bypass actual installation steps.
    3.  **Execution (if `SHOULD_PERFORM_INSTALL` is true):**
        * **Sudo Check (`check_sudo()`):** Determines if `sudo` is needed and sets `SUDO_CMD` variable.
        * **Package List Update (`update_package_lists()`):** Runs `apt update -qq`.
        * **Core Utilities Installation (`install_core_utils()`):**
            * Installs `wget`, `curl`, `jq`, `virt-what`, `pwgen`.
            * Conditionally handles `qemu-utils`:
                * Calls `is_proxmox_host()` to check if running on a Proxmox VE host.
                * If on Proxmox: Skips installing `qemu-utils` (as `qemu-img` is usually part of Proxmox packages) and logs a check for `qemu-img`.
                * If not on Proxmox: Proceeds to install `qemu-utils`.
        * **Optional SSHPass Installation (`install_sshpass_utility()`):** Installs `sshpass` if `--install-sshpass` flag is used.
        * **Optional SSH Key Setup (`setup_ssh_keys()`):**
            * Checks for existing `~/.ssh/id_ed25519` or `~/.ssh/id_rsa` keys.
            * If no keys are found and `--no-ssh-keygen` is not used, prompts the user to generate a new ED25519 key.
        * **Optional Python Tools Installation (`install_python_for_proxmox()`):**
            * Installs `python3` and `python3-pip`.
            * If `pip3` is available, installs the `proxmoxer` Python library (if `--install-python` flag is used).
    4.  **Completion:** Prints a summary message.
    5.  **Error Handling:** Uses `set -e` to exit on error. Logging functions distinguish between info, success, warning, and error messages.
    6.  **Trap for Cleanup:** A `trap cleanup_on_exit EXIT INT TERM HUP` is set to remove any temporary files (e.g., `/tmp/template-userdata-*.yaml`, though this specific temp file is more relevant to `create_proxmox_ubuntu_template.sh`, the trap is a good general practice if temp files were used).

* **Key Internal Functions:**
    * `log_info()`, `log_success()`, `log_warn()`, `log_error()`: For colored console output.
    * `list_utils()`: Displays a list of utilities the script can install.
    * `show_help()`: Displays the script's usage instructions and options.
    * `check_sudo()`: Checks if `sudo` is needed and sets `SUDO_CMD`.
    * `update_package_lists()`: Runs `apt update`.
    * `install_package()`: A generic function to check if a package is installed and install it if not.
    * `is_proxmox_host()`: Detects if the script is running on a Proxmox VE host by checking for `pveversion` command or `/etc/pve` directory.
    * `install_core_utils()`: Installs a basic set of utilities, with special handling for `qemu-utils` on Proxmox hosts.
    * `install_sshpass_utility()`: Installs `sshpass`.
    * `setup_ssh_keys()`: Manages SSH key checking and generation.
    * `install_python_for_proxmox()`: Installs Python 3, pip, and the `proxmoxer` library.
    * `main()`: Orchestrates the argument parsing and calls other functions based on the provided flags.
    * `cleanup_on_exit()`: (Added via trap) Intended for cleaning up temporary files upon script exit.

* **External Commands Used:**
    * `tput`: For terminal control (colors, bold text) with fallbacks.
    * `basename`: In `show_help()`.
    * `dpkg`, `apt`, `apt-get`: For package management.
    * `command -v`: To check for command existence.
    * `grep`: Used in `install_python_for_proxmox()` to check `pip3 list`.
    * `awk`, `sort`, `tail`: Used in other scripts (like `create_proxmox_ubuntu_template.sh`) for VMID generation, but not directly prominent in this script's core installation logic.
    * `mkdir`, `chmod`, `ssh-keygen`: For SSH key generation.
    * `pip3`: For Python package installation.
    * `pveversion` (in `is_proxmox_host()`): To detect Proxmox VE.
    * `hostname`, `date`, `whoami`: For default SSH key comment.
    * `rm` (implicitly by `cleanup_on_exit` trap for temp files if any were created by this script specifically).

---

## 4. Usage - Command-line Options

_bash
bash ./install_infra_utils.sh [OPTIONS]
bash_
*(Note: `sudo` might be invoked internally by the script if run as a non-root user for package installations.)*

* **(no options):** Installs core utilities (`wget`, `curl`, `jq`, `virt-what`, `pwgen`; checks/skips `qemu-utils` based on host type) and performs the SSH key check/generation prompt.
* `-h, --help`: Displays the help message and exits.
* `-l, --list-utils`: Lists all utilities that can be installed by this script and exits.
* `--no-ssh-keygen`: Skips the SSH key generation/check step.
* `--install-python`: Installs Python3, pip, and the 'proxmoxer' Python library.
* `--install-sshpass`: Installs 'sshpass' (USE WITH CAUTION, as it can expose passwords).

---

## 5. Examples

1.  **Install core utilities and check/generate SSH key:**
    _bash
    bash ./install_infra_utils.sh
    bash_

2.  **List available utilities that can be installed:**
    _bash
    bash ./install_infra_utils.sh --list-utils
    bash_

3.  **Install core utilities and Python tools, but skip SSH key check:**
    _bash
    bash ./install_infra_utils.sh --install-python --no-ssh-keygen
    bash_

4.  **Install everything including `sshpass` (use cautiously):**
    _bash
    bash ./install_infra_utils.sh --install-python --install-sshpass
    bash_

---

## 6. Verification

After running the script with desired options, you can verify installations with commands like:

* `wget --version`
* `curl --version`
* `jq --version`
* `qemu-img --version` (if `qemu-utils` was installed or if on Proxmox where it's pre-installed)
* `virt-what --version`
* `pwgen --help`
* `python3 --version` (if `--install-python` was used)
* `pip3 --version` (if `--install-python` was used)
* `pip3 show proxmoxer` (if `--install-python` was used)
* `sshpass -V` (if `--install-sshpass` was used)
* Check for SSH keys in `~/.ssh/` (e.g., `ls -la ~/.ssh/id_ed25519*`).

