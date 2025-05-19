# Script: install_dev_tools.sh

[[install_dev_tools.sh-UA|Читати українською (View Ukrainian Version)]]

## 1. Purpose

This script is responsible for installing common development tools that are useful when working with infrastructure code, particularly shell scripts. Currently, its primary function is to install `shellcheck`, a static analysis tool for shell scripts. It is typically invoked by the main `install_iac_tools.sh` script when the `--dev` or `--dev-only` flags are used.

---

## 2. Prerequisites

* **Operating System:** Debian or Ubuntu-based Linux distribution (as it uses `apt-get`).
* **Shell:** `bash`.
* **Permissions:** Root privileges (`sudo`) are required for package installation. This script expects to be run by `install_iac_tools.sh`, which already ensures root privileges.
* **Internet connection:** Required for updating package lists and downloading the `shellcheck` package.
* **Core utilities:** `apt-get`.

---

## 3. Architecture and Components

The `install_dev_tools.sh` script is a straightforward utility with a focused task.

* **Overall Logic Flow:**
    1.  **Error Handling Setup:** Uses `set -e` to exit immediately if any command fails.
    2.  **Logging:** Prints informational messages using a `log()` function that includes a timestamp.
    3.  **Package List Update:** Executes `apt-get update` to ensure the local package index is fresh before attempting installation.
    4.  **Shellcheck Installation (`install_shellcheck()` function):**
        * Checks if the `shellcheck` command is already available using `command -v shellcheck`.
        * If `shellcheck` is not found, it installs the `shellcheck` package using `apt-get install -y shellcheck`.
        * Logs whether `shellcheck` was already installed or if it was newly installed.
    5.  **Completion:** Prints a final "Developer Tools Installation finished" message.

* **Key Internal Functions:**
    * `log()`: A simple function to prepend a timestamp and a `[DevTools]` prefix to messages.
    * `install_shellcheck()`: Encapsulates the logic for checking and installing `shellcheck`.

* **Interaction with Other Scripts:**
    * This script is designed to be called by `install_iac_tools.sh`. It does not call other scripts itself.

* **External Commands Used:**
    * `date`: Used by the `log()` function for timestamps.
    * `apt-get update`: To refresh package lists.
    * `apt-get install`: To install the `shellcheck` package.
    * `command -v`: To check if `shellcheck` is already installed and in the PATH.

---

## 4. Usage - Command-line Options

This script is not intended to be run directly by the user. It is called by `install_iac_tools.sh` when the `--dev` or `--dev-only` flags are specified. It does not accept any command-line arguments itself.

If, for some reason, it needed to be run manually (e.g., for testing), it would be:
_bash
sudo bash ./install_dev_tools.sh
bash_

---

## 5. Examples

Since this script is an auxiliary script, direct execution is not its primary use case. It's executed as part of `install_iac_tools.sh`:

* To install IaC tools and developer tools:
    _bash
    sudo bash ./install_iac_tools.sh --dev
    bash_

* To install only developer tools:
    _bash
    sudo bash ./install_iac_tools.sh --dev-only
    bash_

---

## 6. Verification

After this script is successfully executed (as part of `install_iac_tools.sh --dev` or `install_iac_tools.sh --dev-only`), `shellcheck` should be installed.

To verify:
_bash
shellcheck --version
bash_

This should display the installed version of `shellcheck`.

---