# Script: install_opentofu.sh

[[Читати українською (View Ukrainian Version)|install_opentofu.sh (UA)]]

## 1. Purpose

This script automates the installation of OpenTofu, an open-source fork of Terraform, on Debian/Ubuntu-based systems. It follows the official OpenTofu installation guide, which involves adding the OpenTofu package repository, importing GPG keys, and installing the `tofu` package. This script is typically invoked by the main `install_iac_tools.sh` script.

## 2. Prerequisites

* **Operating System:** Debian or Ubuntu-based Linux distribution.
* **Shell:** `bash`.
* **Permissions:** Root privileges (`sudo`) are required for creating directories in `/etc/apt/keyrings`, adding repository files, and installing packages.
* **Internet connection:** Required to download GPG keys and packages.
* **Core utilities:** `curl`, `gpg`, `tee`, `chmod`, `rm`, `apt-get`. These are usually installed by `install_iac_tools.sh`'s `prepare_system` function before this script is called.

## 3. Architecture and Components

The `install_opentofu.sh` script performs a sequence of steps to correctly set up the system for OpenTofu installation from its official package repository.

* **Overall Logic Flow:**
    1.  **Error Handling Setup:** Implements a `trap` to catch errors and provide contextual information (line number, failing command). Uses `set -e` to exit immediately on any error.
    2.  **Keyring Directory Creation:**
        * Defines the keyring directory path (`/etc/apt/keyrings`).
        * Ensures this directory exists with appropriate permissions (`0755`) using `install -m 0755 -d`.
    3.  **GPG Key Installation:**
        * Defines paths for two GPG key files (`opentofu.gpg` and `opentofu-repo.gpg`) within the keyring directory.
        * Removes any pre-existing key files at these paths to prevent conflicts.
        * Downloads the primary OpenTofu GPG key (`https://get.opentofu.org/opentofu.gpg`) using `curl` and saves it directly.
        * Downloads the secondary (repository) GPG key (`https://packages.opentofu.org/opentofu/tofu/gpgkey`) using `curl`, de-armors it using `gpg --dearmor`, and saves it.
        * Verifies that both key files were created.
        * Sets read permissions (`a+r`) for all users on both key files.
    4.  **Repository File Creation:**
        * Defines the path for the OpenTofu repository sources file (`/etc/apt/sources.list.d/opentofu.list`).
        * Removes any pre-existing repository file at this path.
        * Creates the new repository file with `deb` and `deb-src` lines, pointing to `packages.opentofu.org` and signed by both GPG keys.
        * Verifies that the repository information was successfully added to the file.
        * Sets read permissions (`a+r`) for all users on the repository file.
    5.  **Package Installation:**
        * Updates the `apt` package list using `apt-get update` (this is crucial after adding a new repository).
        * Installs the `tofu` package using `apt-get install -y tofu`.
    6.  **Completion:** Prints a success message and removes the error trap before exiting.

* **Key Variables:**
    * `KEYRING_DIR`: Path to the APT keyrings directory.
    * `KEY_1_PATH`, `KEY_2_PATH`: Paths to the individual GPG key files.
    * `REPO_FILE`: Path to the OpenTofu sources list file.

* **External Commands Used:**
    * `install`: To create directories with specific permissions.
    * `curl`: To download GPG keys.
    * `tee`: To write downloaded key content to a file (and `/dev/null`).
    * `gpg`: To de-armor GPG keys.
    * `rm`: To remove old key or repository files.
    * `chmod`: To set file permissions.
    * `grep`: To verify repository file content.
    * `apt-get update`: To refresh package lists.
    * `apt-get install`: To install the `tofu` package.

## 4. Usage - Command-line Options

This script is not intended to be run directly by the user. It is called by `install_iac_tools.sh` and does not expect any command-line arguments.

```bash
sudo bash ./install_opentofu.sh
```

## 5. Examples

As this script is meant to be called by `install_iac_tools.sh`, a direct execution example is primarily for internal testing or manual installation if `install_iac_tools.sh` is not used:

```bash
# Example: Manually installing OpenTofu
sudo bash ./install_opentofu.sh
```

---

## 6. Verification

After this script is successfully executed (usually as part of `install_iac_tools.sh`), OpenTofu should be installed. Verification is typically done after `install_iac_tools.sh` completes:

```bash
tofu --version
```

This should display the installed OpenTofu version.