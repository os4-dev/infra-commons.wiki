[[Читати українською (View Ukrainian Version)|create_proxmox_ubuntu_template.sh (UA)]]

## 1. Purpose

This script automates the creation of Ubuntu cloud-init enabled KVM templates on a Proxmox VE host. It handles the entire lifecycle from downloading an official Ubuntu cloud image to configuring a temporary Virtual Machine (VM), preparing it, and converting it into a reusable Proxmox VE template. The resulting template is suitable for rapid deployment of new VMs managed via cloud-init.

The script aims to provide a consistent and repeatable way to generate base templates, marking them with origin information from the `infra-commons` repository.

## 2. Prerequisites

* **Execution Environment:** This script is intended to be run directly on a Proxmox VE host.
* **Operating System (Host):** Proxmox VE (Debian-based).
* **Shell:** `bash`.
* **Permissions:** Root privileges (`sudo` is not explicitly used as `qm` and `pvesh` usually require root or appropriate group membership, which is assumed if running directly on PVE host). If run as a non-root user, that user must have permissions to execute `qm`, `pvesh`, and other system commands.
* **Required Utilities on Proxmox VE Host:**
    * `qm`: Proxmox VE VM management tool.
    * `pvesh`: Proxmox VE API shell tool.
    * `wget`: For downloading cloud images.
    * `jq`: For parsing JSON output from `pvesh` (used for storage detection and template checks).
    * `tput`: For colored terminal output.
    * Standard Unix utilities: `grep`, `sed`, `awk`, `cut`, `head`, `mktemp`, `sha256sum`, `date`, `hostname`, `whoami`.
* **Internet Connection:** Required on the Proxmox VE host to download Ubuntu cloud images and their checksum files.
* **Proxmox VE Setup:**
    * At least one storage of type `dir` configured to store "ISO image" content (for downloading the cloud image).
    * At least one storage configured to store "Disk image" content (for the VM's disk and the final template). This can be the same as the ISO storage if it supports both content types (e.g., a `dir` type storage).
    * A working network bridge (e.g., `vmbr0`).
* **(Optional) SSH Key:** If using manual setup and intending to SSH into the temporary VM for configuration, an SSH key pair is useful.

## 3. Architecture and Components

The `create_proxmox_ubuntu_template.sh` script is a comprehensive Bash script structured into multiple functions, each responsible for a specific stage of the template creation process. It relies heavily on Proxmox VE's command-line tools (`qm`, `pvesh`).

* **Overall Logic Flow:**
    1.  **Initialization:**
        * Sets shell options (`set -e -u -o pipefail`) for robust error handling.
        * Defines global default variables for Ubuntu version, architecture, image URLs, Proxmox settings, VM resources, naming conventions, tags, and script markers.
        * Initializes working variables that will be populated by arguments or auto-detection.
        * Sets up a `trap` to clean up temporary files (like user-data YAML) on script exit.
    2.  **Argument Parsing:**
        * Processes command-line arguments (e.g., `--codename`, `--arch`, `--storage`, `--vmid`, `--template-name`, `--cores`, `--memory`, `--disk-size`, `--bridge`, `--add-tags`, `--auto-vm-setup`, `--force-cleanup-vm`, `--keep-image`, `--lang`).
        * Updates working variables based on provided arguments, overriding defaults.
    3.  **Derived Variable Setup:**
        * Calls `set_ubuntu_image_details()` to determine `IMAGE_PATH_SEGMENT` and `IMAGE_FILENAME` based on `UBUNTU_CODENAME` and `UBUNTU_ARCH`.
        * Determines `DOWNLOAD_DIR` (either user-specified, auto-detected via `get_iso_storage_info()`, or default).
        * Determines `PROXMOX_STORAGE_ACTUAL` (either user-specified, or if the auto-detected ISO storage also supports "images" via `check_storage_content_type()`, or default).
        * Constructs `IMAGE_URL` and `LOCAL_IMAGE_PATH`.
        * Sets `FINAL_TEMPLATE_NAME` and `PROXMOX_NODE` (uses `hostname -f` if not specified).
        * Auto-generates `TEMP_VM_ID` if not specified, trying to find the next available ID in a high range (e.g., 9000+).
    4.  **Main Execution (`main()` function):**
        * Logs the determined configuration.
        * **Step 0: Environment Checks:**
            * `check_environment()`: Verifies that all required command-line utilities are installed.
            * `check_existing_template()`: Checks if a template with `FINAL_TEMPLATE_NAME` already exists on any node in the cluster; exits if found.
        * **Step 1: Image Download & Verification (`download_image()`):**
            * Ensures `DOWNLOAD_DIR` exists (creates it if necessary).
            * Downloads the Ubuntu cloud image using `wget` if not already present.
            * Downloads the `SHA256SUMS` file for the image.
            * Verifies the SHA256 checksum of the downloaded image; exits on mismatch after prompting to delete the corrupted file.
        * **Step 2 & 2.1: Temporary VM Creation (`create_temp_vm()`):**
            * Checks if a VM (not a template) with `TEMP_VM_ID` exists.
            * If it exists and `--force-cleanup-vm` is set, checks for `SCRIPT_MARKER` in its description. If marker is present, stops and destroys the existing VM. Otherwise, exits with an error.
            * If `--force-cleanup-vm` is not set and VM exists, exits with an error.
            * Creates a new KVM guest using `qm create` with specified resources, UEFI BIOS (`--bios ovmf`), VirtIO SCSI controller, and QEMU Guest Agent enabled.
            * Adds `SCRIPT_MARKER`, intended template name, and timestamp to the VM's description using `qm set --description`.
            * Adds an EFI disk to the VM using `qm set --efidisk0`.
        * **Step 3: Disk Import (`import_vm_disk()`):**
            * Imports the downloaded cloud image to the `PROXMOX_STORAGE_ACTUAL` for the `TEMP_VM_ID` using `qm importdisk`.
        * **Step 4: VM Configuration (`configure_vm_settings()`):**
            * Attaches the imported disk as `scsi0` using `qm set --scsi0`.
            * Resizes the `scsi0` disk to `VM_DISK_SIZE` using `qm resize`.
            * Adds a CloudInit drive (`ide2`) using `qm set --ide2`.
            * Sets the boot order to `scsi0` using `qm set --boot order=scsi0`.
            * Configures a serial console (`serial0`) using `qm set --serial0 socket --vga serial0`.
        * **Step 5: VM Guest Preparation (Conditional):**
            * If `--auto-vm-setup` is true: Calls `automate_vm_setup_with_userdata()`. This function:
                * Creates a temporary `user-data.yaml` file.
                * The user-data includes: package updates, `qemu-guest-agent` installation, creation of `/etc/motd` with template origin info, system cleanup commands (SSH host keys, machine-ID, cloud-init logs, history), and a final `poweroff` command.
                * Attaches this user-data to the VM using `qm set --cicustom`.
                * Starts the VM using `qm start`.
                * Waits for the VM to automatically shut down by polling `qm status`, with a timeout.
            * Else (manual mode): Calls `prompt_for_manual_steps()`. This function:
                * Displays detailed instructions (in selected language) for the user to manually start the VM, log in, and execute a series of commands (agent install, updates, cleanup, `dpkg-reconfigure console-setup`, MOTD creation).
                * Waits for the user to press Enter after manually shutting down the VM.
        * **Step 6: Template Conversion (`convert_vm_to_template()`):**
            * Verifies the VM is stopped.
            * Converts the VM to a template using `qm template`.
            * Sets the final template name using `qm set --name`.
            * Constructs and applies tags (base tags, Ubuntu codename, additional user tags) using `qm set --tags`.
            * Constructs and applies a detailed final description (notes) to the template using `qm set --description`, including OS version, script marker, Git repo URL, and creation date.
        * **Step 7: Cleanup (`cleanup_temporary_files()`):**
            * If `--keep-image` is not set, prompts the user (in selected language) whether to delete the downloaded cloud image file (`.img`).
            * Deletes the image file if confirmed.
            * Reminds that temporary user-data files are cleaned by the `trap`.
        * **Completion:** Prints a final success message.

* **Key Internal Functions (beyond main steps):**
    * `log_info()`, `log_success()`, `log_warn()`, `log_error()`: For console logging.
    * `show_help()`: Displays usage information.
    * `get_iso_storage_info()`: Auto-detects a suitable Proxmox storage of type `dir` with `iso` content.
    * `check_storage_content_type()`: Checks if a given Proxmox storage supports a specific content type (e.g., "images").
    * `set_ubuntu_image_details()`: Determines image path segment and filename pattern based on Ubuntu codename and architecture using a `case` statement.
    * `check_existing_template()`: Verifies if a template with the target name already exists in the Proxmox cluster.
    * `cleanup_on_exit()`: (Trap function) Removes temporary user-data files.

* **External Commands Used Extensively:**
    * `qm`: Core Proxmox VE tool for VM creation, configuration, status, import, and templating.
    * `pvesh`: For querying Proxmox VE API, primarily used here for storage and resource information.
    * `wget`: For downloading images and checksum files.
    * `sha256sum`: For verifying image integrity.
    * `jq`: For parsing JSON output from `pvesh`.
    * Standard Linux utilities: `tput`, `grep`, `sed`, `awk`, `cut`, `head`, `mktemp`, `date`, `hostname`, `mkdir`, `mv`, `rm`.

## 4. Usage - Command-line Options

_bash
bash ./create_proxmox_ubuntu_template.sh [OPTIONS]
bash_

**General Options:**
* `-h, --help`: Show help message and exit.
* `-c, --codename CODENAME`: **(Required)** Ubuntu version codename (e.g., `noble`, `jammy`, `focal`).
* `-a, --arch ARCH`: Architecture (default: `amd64`). Examples: `amd64`, `arm64`.
* `-l, --lang LANG_CODE`: Language for script messages ('en' or 'uk', default: `en`).

**Proxmox & VM Configuration Options:**
* `-s, --storage STORAGE_ID`: Proxmox storage ID for the VM disk/template (default: auto-detects suitable ISO storage if it also supports images, fallback: `local-lvm`).
* `-n, --node NODE_NAME`: Proxmox node name (default: current hostname via `hostname -f`).
* `-i, --vmid ID`: VM ID for the temporary VM (default: auto-generated, e.g., 9001 or highest_existing_vmid + 1).
* `-t, --template-name NAME`: Name for the final Proxmox template (default: `ubuntu-<codename>-cloudinit`).
* `--cores CORES`: Number of CPU cores for the VM (default: `2`).
* `--memory MEMORY_MB`: RAM for the VM in MB (default: `2048`).
* `--disk-size DISK_SIZE_G`: Disk size for the VM's main disk (e.g., `32G`, default: `32G`).
* `--bridge BRIDGE`: Network bridge for the VM (default: `vmbr0`).
* `--add-tags TAGS`: Comma-separated list of additional tags for the template (default base tags: `cloudinit,automated-template`, plus the `<codename>`).

**Image & Download Options:**
* `--image-base-url URL`: Base URL for cloud images (default: `https://cloud-images.ubuntu.com`).
* `--download-dir DIR`: Directory on Proxmox host to download cloud images to (default: auto-detects ISO storage path, fallback: `/var/lib/vz/template/iso`).

**Automation & Cleanup Options:**
* `--auto-vm-setup`: Attempt to fully automate VM guest preparation using cloud-init user-data.
* `--force-cleanup-vm`: If a non-template VM with the target `TEMP_VM_ID` exists AND has the script's marker in its description, delete it before creating the new one. **USE WITH CAUTION!**
* `--keep-image`: Do not prompt to delete the downloaded cloud image file after completion.
* `--ssh-key-file FILE_PATH`: Path to SSH public key file (default: `~/.ssh/id_ed25519.pub`). (Note: This key is NOT automatically injected into the template by default with this script; its primary use would be for manual SSH access if needed, or if extended for SSH-based automation).

## 5. Examples

1.  **Create a template for Ubuntu 22.04 (jammy) with default settings, prompting for manual guest setup:**
    _bash
    bash ./create_proxmox_ubuntu_template.sh --codename jammy
    bash_

2.  **Create an Ubuntu 24.04 (noble) template, fully automated, specifying VMID and template name:**
    _bash
    bash ./create_proxmox_ubuntu_template.sh --codename noble --vmid 9100 --template-name noble-server-base --auto-vm-setup
    bash_

3.  **Create a template, specifying storage, more cores/memory, and keeping the downloaded image:**
    _bash
    bash ./create_proxmox_ubuntu_template.sh --codename jammy --storage local-zfs --cores 4 --memory 4096 --keep-image
    bash_

4.  **Force cleanup of an old temporary VM (ID 9050) if it was created by this script, then create a new template:**
    _bash
    bash ./create_proxmox_ubuntu_template.sh --codename focal --vmid 9050 --force-cleanup-vm
    bash_

## 6. Verification

After the script successfully completes:

1.  **Check Proxmox VE Web UI:**
    * The new template (e.g., `ubuntu-noble-cloudinit`) should appear under the specified storage, marked with a template icon.
    * Verify its configuration (cores, memory, disk size), tags, and notes (description).
2.  **Deploy a new VM from the template:**
    * Clone the template to a new VM.
    * Start the new VM. Cloud-init should configure it (e.g., set up networking, resize filesystem).
    * Attempt to log in (e.g., via SSH if you configured an SSH key through cloud-init during deployment, or via Proxmox console).
    * Check `/etc/motd` inside the deployed VM for the script's origin marker.
3.  **Check for leftover image file:** If you did not use `--keep-image` and confirmed deletion, the `.img` file should be removed from the download directory.