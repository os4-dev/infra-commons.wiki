[[Читати українською (View Ukrainian Version)|mikrotik routeros (UA)]]

## 1. Purpose

This script automates the creation of a Mikrotik RouterOS CHR (Cloud Hosted Router) Virtual Machine (VM) on a Proxmox VE host. It handles downloading the official CHR image, creating and configuring the VM, importing the disk, and setting basic parameters. The resulting VM is ready for initial RouterOS configuration.

The script is part of the "Proxmox OS4DEV Scripts" collection within the `infra-commons` repository. It aims to provide a consistent and repeatable way to deploy Mikrotik CHR instances, adapting logic from an original script by tteck (community-scripts/ProxmoxVE) and enhancing it with features like language selection for interactive prompts, flexible image sourcing, and optional persistent image caching.

## 2. Prerequisites

* **Execution Environment:** This script is intended to be run directly on a Proxmox VE host.
* **Operating System (Host):** Proxmox VE (version 8.1 or later, as verified by the script).
* **Shell:** `bash`.
* **Permissions:** Root privileges are typically required for `qm` and `pvesm` commands.
* **Required Utilities on Proxmox VE Host:**
    * `qm`: Proxmox VE VM management tool.
    * `pvesm`: Proxmox VE storage management tool.
    * `pvesh`: Proxmox VE API shell tool (used for auto-detecting next VMID).
    * `curl`: For downloading the CHR image.
    * `gunzip`: For decompressing the CHR image archive.
    * `tput`: For colored terminal output.
    * `whiptail`: For interactive dialogs (required if running in interactive mode, i.e., with `-i` or no arguments).
    * Standard Unix utilities: `awk`, `grep`, `sed`, `od`, `tr`, `cut`, `head`, `mktemp`, `basename`.
* **Internet Connection:** Required on the Proxmox VE host to download Mikrotik CHR images from the specified URL (defaults to Mikrotik's official download site).
* **Proxmox VE Setup:**
    * At least one storage pool configured to store "Disk image" content (e.g., `local-lvm`, `zfspool`, `dir` type with 'images' content). This will be used for the VM's disk.
    * (Optional, for persistent image caching) A storage pool of type `dir` or `nfs` with "ISO image" (`iso`) or "VZDump backup file" (`vztmpl`) content type enabled, if using the `--image-storage` option.
    * A working network bridge (e.g., `vmbr0`).

## 3. Architecture and Components

The `mikrotik-routeros.sh` script is a Bash script organized into multiple functions to manage different stages of the VM creation process. It leverages Proxmox VE's command-line tools (`qm`, `pvesm`, `pvesh`).

* **Overall Logic Flow (following `main()` function):**
    1.  **Initialization & Argument Parsing (`parse_arguments`):**
        * Sets shell options (`set -e -u -o pipefail`) for robust error handling.
        * Defines global default variables (VM parameters, CHR version, image URLs, script language, etc.).
        * Initializes working variables.
        * Sets up `trap` commands for cleanup (`cleanup_temp_dir`) and error handling (`error_exit`).
        * Processes command-line options, allowing overrides for default settings.
        * Sets `INTERACTIVE_MODE` if no arguments are given or if `-i` is specified.
    2.  **Settings Finalization (`finalize_settings`):**
        * Sets the `SCRIPT_LANG` (defaults to `en`).
        * Defines localized strings for `whiptail` prompts.
        * For each VM parameter:
            * If in interactive mode and the parameter is not set, prompts the user using `whiptail`.
            * Otherwise, if the parameter is still empty, assigns a default value.
        * Constructs the final `IMAGE_URL` based on `CHR_VERSION` and `IMAGE_BASE_URL`.
        * Validates that `--storage` (for VM disk) is provided in non-interactive mode.
        * Logs the final configuration.
    3.  **Requirements Check (`check_requirements`):**
        * Verifies that all necessary command-line utilities are installed.
        * Checks if the Proxmox VE version meets the minimum requirement (8.1+).
    4.  **VM Disk Storage Pool Selection/Validation (`get_storage_pool`):**
        * If `PROXMOX_STORAGE` (for the VM disk) was not set interactively, prompts the user or validates the provided argument.
    5.  **Temporary Directory Creation & Image Storage Path Determination (`main` & `get_iso_storage_for_images`):**
        * A base temporary directory (`TEMP_DIR`) is created via `mktemp -d`.
        * `get_iso_storage_for_images()`: Determines `IMAGE_STORAGE_PATH`. If `--image-storage` points to a valid `dir`/`nfs` storage with `iso`/`vztmpl` content, an `os4dev_images` subdirectory on that storage is used. Otherwise, `$TEMP_DIR` is used.
    6.  **Image Download & Extraction (`download_and_extract_image`):**
        * Handles `--force-download` flag by removing existing local images.
        * Checks for existing CHR images (`.img` or `.img.zip`) at `$IMAGE_STORAGE_PATH`.
        * Downloads the `.img.zip` archive if necessary from `$IMAGE_URL` to `$IMAGE_STORAGE_PATH`.
        * Extracts the `.img` file into `$IMAGE_STORAGE_PATH`.
        * The `.img.zip` archive is kept if on persistent storage (and not `$TEMP_DIR`), otherwise removed.
        * Sets `$FINAL_IMAGE_PATH_ON_STORAGE` (path to the `.img` file).
    7.  **VM Creation & Configuration (`create_and_configure_vm`):**
        * Creates the VM using `qm create`.
        * Imports the CHR disk image from `$FINAL_IMAGE_PATH_ON_STORAGE` to `$PROXMOX_STORAGE` using `qm importdisk`.
        * Attaches the disk as `scsi0` and sets it as the boot device using `qm set`.
        * Sets a localized VM description using `qm set`.
    8.  **VM Start (Conditional):**
        * If `$START_VM` is "yes", starts the VM using `qm start`.
    9.  **Final Messages & Cleanup:**
        * Prints success messages and default RouterOS CHR credentials.
        * The `trap` on `EXIT` ensures `cleanup_temp_dir()` is called.

* **Key Internal Functions:**
    * `log_info()`, `log_success()`, `log_warn()`, `log_error()`: For console logging.
    * `show_help()`: Displays usage information.
    * `generate_mac()`: Creates a random MAC address.
    * `get_valid_nextid()`: Finds the next available VMID.
    * And others as detailed in the script for specific tasks.

## 4. Usage - Command-line Options

```bash
sudo bash ./scripts/proxmox-helpers/mikrotik-routeros.sh [OPTIONS]
```

* `-h, --help`: Show this help message and exit.
* `-i, --interactive`: Force interactive mode using `whiptail` (prompts for all settings).
* `--lang LANG_CODE`: Set script language for interactive prompts ('en' or 'uk', default: `en`).
* `--chr-version VERSION`: CHR version to download (e.g., `7.15.3`, default: `7.15.3`). This forms the download URL.
* `--image-base-url URL_BASE`: Base URL for Mikrotik CHR images (default: `https://download.mikrotik.com/routeros`). Used with `--chr-version`.
* `--vmid ID`: Set Virtual Machine ID (default: auto-generated starting with `91XX`).
* `--hn, --hostname NAME`: Set VM hostname (default: `mikrotik-chr-<vmid>`).
* `--cores COUNT`: Allocate CPU cores (default: `1`).
* `--ram MB`: Allocate RAM in MB (default: `256`).
* `--bridge BRIDGE`: Set network bridge (default: `vmbr0`).
* `--mac HWADDR`: Set MAC address (default: auto-generated).
* `--vlan TAG`: Set VLAN tag (default: none).
* `--mtu SIZE`: Set interface MTU size (default: system default).
* `--storage STORAGE_ID`: Proxmox storage ID for the VM disk (REQUIRED for non-interactive mode).
* `--image-storage STORAGE_ID`: Proxmox storage ID for storing downloaded CHR images (optional, see note below).
* `--force-download`: Force download of the CHR image even if it already exists locally.
* `--start`: Start VM after creation (default: `no`).
* `--add-tags TAGS`: Comma-separated list of additional tags for the VM.

**Note on `--image-storage`:**
If `--image-storage` is provided and points to a `dir` or `nfs` type storage with `iso` or `vztmpl` content, the downloaded CHR image (`.img` and `.zip`) will be stored in an `os4dev_images` subdirectory on that storage and reused on subsequent runs (unless `--force-download` is specified). Otherwise, a temporary system directory will be used, and images will not be kept.

## 5. Examples

1.  **Simple interactive mode (prompts for settings, English if `whiptail` is available):**
    ```bash
    sudo bash ./scripts/proxmox-helpers/mikrotik-routeros.sh -i
    ```
2.  **Simple interactive mode in Ukrainian:**
    ```bash
    sudo bash ./scripts/proxmox-helpers/mikrotik-routeros.sh -i --lang uk
    ```

3.  **Non-interactive mode with minimal required parameters (uses defaults for others):**
    ```bash
    sudo bash ./scripts/proxmox-helpers/mikrotik-routeros.sh --storage local-lvm
    ```

4.  **Non-interactive mode with many parameters specified:**
    ```bash
    sudo bash ./scripts/proxmox-helpers/mikrotik-routeros.sh \
      --vmid 777 \
      --hostname my-mikrotik-gw \
      --chr-version 7.15.1 \
      --cores 2 \
      --ram 512 \
      --bridge vmbr1 \
      --vlan 100 \
      --storage tank-lvm \
      --image-storage nas-iso-storage \
      --add-tags gateway,firewall,networking \
      --start
    ```

5.  **Force re-download of the image to a persistent image storage:**
    ```bash
    sudo bash ./scripts/proxmox-helpers/mikrotik-routeros.sh  \
      --storage local-lvm \
      --image-storage nas-iso-storage \
      --force-download \
      --chr-version 7.15.3
    ```

## 6. Verification

After the script successfully completes:

1.  **Check Proxmox VE Web UI:**
    * The new Mikrotik CHR VM should appear with the specified ID and name.
    * Verify its configuration (cores, memory, disk, network), tags, and description. The description should mention "Proxmox OS4DEV Scripts".
2.  **Start the VM (if not started automatically):**
    * Access the VM console.
    * Log in using default credentials: username `admin`, no password.
    * Immediately set a strong password.
    * Configure RouterOS as needed.
3.  **Check Image Storage (if `--image-storage` was used):**
    * Navigate to the path of your image storage on the Proxmox host.
    * Verify that the `os4dev_images` subdirectory exists.
    * Inside, you should find the downloaded CHR image archive (e.g., `chr-7.15.3.img.zip`) and the extracted image (e.g., `chr-7.15.3.img`).

## 7. Original Script

This script is an adaptation of the Mikrotik RouterOS CHR script from the tteck Proxmox VE Helper-Scripts.
* **Original Source:** [https://github.com/community-scripts/ProxmoxVE/blob/main/vm/mikrotik-routeros.sh](https://github.com/community-scripts/ProxmoxVE/blob/main/vm/mikrotik-routeros.sh)
* **Original License:** MIT License.

The original script may contain features such as usage statistics reporting, which have been removed in this adapted version to maintain focus and control within the `infra-commons` project.