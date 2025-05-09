# Script: install_ansible.sh

[[Читати українською (View Ukrainian Version)|install_ansible.sh (UA)]]

## 1. Purpose

This script is specifically designed to install Ansible on Debian/Ubuntu-based systems. It handles the necessary steps to add the official Ansible PPA (Personal Package Archive), install the GPG key for the repository, and then install the `ansible` package. It is typically invoked by the main `install_iac_tools.sh` script.

## 2. Prerequisites

* **Operating System:** Debian or Ubuntu-based Linux distribution.
* **Shell:** `bash`.
* **Permissions:** Root privileges (`sudo`) are required for adding repositories, GPG keys, and installing packages.
* **Internet connection:** Required to download the GPG key and packages.
* **Core utilities:** `wget` (or `curl`), `gpg`, `apt-get`. These are usually installed by `install_iac_tools.sh`'s `prepare_system` function before this script is called.
* **Argument:** This script expects one argument: the Ubuntu PPA codename to be used (e.g., `jammy`, `focal`). This is determined and passed by the `install_iac_tools.sh` script.

## 3. Architecture and Components

The `install_ansible.sh` script performs a focused set of tasks to set up the Ansible PPA and install Ansible.

* **Overall Logic Flow:**
    1.  **Argument Check:** Verifies that the Ubuntu PPA codename (e.g., `jammy`) is provided as the first command-line argument. Exits if not provided.
    2.  **GPG Key Installation:**
        * Defines the URL for the Ansible PPA GPG key and the destination path (`/usr/share/keyrings/ansible-archive-keyring.gpg`).
        * Removes any existing key at the destination to avoid conflicts.
        * Downloads the GPG key using `wget` and de-armors it using `gpg`, saving it to the destination path.
        * Verifies key creation and sets appropriate file permissions (`644`).
    3.  **PPA Repository Addition:**
        * Defines the Ansible PPA repository line, incorporating the provided Ubuntu codename and the path to the GPG key for signing.
        * Writes this repository line to `/etc/apt/sources.list.d/ansible.list`.
        * Verifies that the repository line was successfully added.
    4.  **Ansible Package Installation:**
        * Installs the `ansible` package using `apt install -y ansible`. (Note: `apt update` is expected to have been run by the calling script, `install_iac_tools.sh`, prior to invoking this script).
    5.  **Error Handling:** The script uses `set -e` to exit immediately if any command fails.

* **Key Variables:**
    * `UBUNTU_CODENAME`: Stores the PPA codename passed as an argument.
    * `KEY_URL`: URL to the Ansible PPA GPG key.
    * `KEY_DEST`: Local path where the GPG key is stored.
    * `REPO_FILE`: Path to the Ansible PPA sources list file.
    * `REPO_LINE`: The formatted string for the PPA repository entry.

* **External Commands Used:**
    * `wget`: To download the GPG key.
    * `gpg`: To de-armor and process the GPG key.
    * `rm`: To remove old GPG keys.
    * `chmod`: To set permissions on the GPG key file.
    * `tee`: To write the repository line to the sources file.
    * `grep`: To verify the repository file content.
    * `apt install`: To install the `ansible` package.

## 4. Usage - Command-line Options

This script is not intended to be run directly by the user. It is called by `install_iac_tools.sh`.
It expects one argument:

```bash
sudo bash ./install_ansible.sh <ubuntu_ppa_codename>
```
   * <ubuntu_ppa_codename>: The codename of the Ubuntu PPA to use (e.g., jammy, focal, bionic). This is determined by install_iac_tools.sh based on the detected OS.

## 5. Examples
As this script is meant to be called by install_iac_tools.sh, a direct execution example is for internal testing/understanding:

```bash
# Example: Manually trying to set up Ansible for Ubuntu 22.04 "Jammy Jellyfish" PPA
sudo bash ./install_ansible.sh jammy
```

## 6. Verification
After this script is successfully executed (usually as part of install_iac_tools.sh), Ansible should be installed. Verification is typically done after install_iac_tools.sh completes:

```bash
ansible --version
```
ansible --version