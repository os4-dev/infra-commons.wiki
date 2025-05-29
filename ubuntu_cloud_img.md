[[Читати українською (View Ukrainian Version)|ubuntu_cloud_img (UA)]]

[[НОВА АНГЛІЙСЬКА ВЕРСІЯ ДОКУМЕНТАЦІЇ ДЛЯ ФАЙЛУ ubuntu_cloud_img.sh.md]]
---
[[Читати українською (View Ukrainian Version)|ubuntu_cloud_img.sh-ua]]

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
    * Standard Unix utilities: `grep`, `sed`, `awk`, `cloud-localds` (from `cloud-image-utils` package for user-data ISO generation).
* **Internet Connection:** Required to download Ubuntu cloud images.
* **Proxmox VE Configuration:**
    * At least one storage pool capable of storing VM images and ISOs. The script attempts to autodetect suitable storage or allows specification via command-line options.
    * A network bridge configured (e.g., `vmbr0`) for the temporary VM to access the network if needed for cloud-init setup requiring network access (though default setup is minimal).

## 3. Architecture and Components

The script performs the following main steps:

1.  **Argument Parsing & Validation:**
    * Parses command-line options (e.g., Ubuntu codename, VMID, storage, template name, cores, memory).
    * Sets default values if options are not provided.
    * Validates input parameters.
2.  **Environment Check:**
    * Verifies that essential Proxmox VE commands (`qm`, `pvesh`) are available.
    * Checks if an existing template with the same name already exists and handles it based on the `--force-cleanup-template` flag.
3.  **Image Download & Verification (Function: `download_image`):**
    * Constructs the URL for the specified Ubuntu cloud image (e.g., `noble-server-cloudimg-amd64.img`).
    * Downloads the SHA256SUMS file and the image.
    * Verifies the checksum of the downloaded image.
    * Keeps or removes the downloaded image based on the `--keep-image` flag.
4.  **Temporary VM Creation (Function: `create_temp_vm`):**
    * Checks if a VM with the specified `TEMP_VM_ID` already exists. If `FLAG_FORCE_CLEANUP_VM` is true, it attempts to stop and destroy it.
    * Creates a new temporary VM using `qm create`. Basic parameters like name, CPU type (`host`), and ballooning are set. An EFI disk is created if `FLAG_USE_EFI` is true.
5.  **Disk Import (Function: `import_vm_disk`):**
    * Imports the downloaded cloud image to the specified Proxmox storage using `qm importdisk`. The disk is attached as `scsi0` (or `virtio0` if EFI is not used) and made bootable.
6.  **VM Configuration (Function: `configure_vm_settings`):**
    * Sets various VM options:
        * Boot order to the imported disk.
        * Adds a Cloud-Init CD-ROM drive (`ide2`).
        * Adds a serial console (`serial0`).
        * Sets memory, cores, network interface (typically `virtio` on `vmbr0`).
        * Sets BIOS (SeaBIOS or OVMF based on `FLAG_USE_EFI`).
        * Adds TPM state device if `FLAG_USE_TPM` is true.
        * Configures QEMU Guest Agent if `FLAG_QEMU_AGENT` is true.
7.  **VM Setup (Automated or Manual):**
    * **Automated (Function: `automate_vm_setup_with_userdata` via `--auto-vm-setup`):**
        * Creates a minimal `user-data.yml` and `meta-data.yml` for cloud-init.
        * Generates a `cloud-init.iso` using `cloud-localds`.
        * Attaches this ISO to the temporary VM.
        * Starts the VM, waits for it to shut down (signaling cloud-init completion or a timeout).
        * Detaches the cloud-init ISO and removes it.
    * **Manual (Function: `prompt_for_manual_steps`):**
        * If `--auto-vm-setup` is not used, the script starts the VM and prompts the user to perform manual setup (e.g., installing software, running updates) via the Proxmox console. The user must shut down the VM from within the OS when done.
8.  **Conversion to Template (Function: `convert_vm_to_template`):**
    * Once the VM is shut down and prepared, it's converted into a Proxmox VE template using `qm template`.
    * Tags are added to the template (e.g., `ubuntu`, `cloud-init`, `infra-commons`).
    * A description (notes) is set for the template, including script origin and creation date.
9.  **Cleanup (Function: `cleanup_temporary_files`):**
    * Removes the downloaded cloud image file unless `--keep-image` was specified.
    * Removes the cloud-init ISO if it was generated.

The `main()` function orchestrates these steps. Logging functions (`log_info`, `log_warn`, `log_error`, `log_success`) provide progress and status messages.

**External Commands Used:**
`qm`, `pvesh`, `wget`, `sha256sum`, `grep`, `sed`, `awk`, `basename`, `dirname`, `tput`, `date`, `cloud-localds`, `rm`, `cat`, `head`, `mktemp`, `find`.

## 4. Usage - Command-line Options

__bash
Usage: ./scripts/proxmox-helpers/ubuntu_cloud_img.sh [OPTIONS]

Options:
  -h, --help                             Show this help message and exit.
  -c, --codename CODENAME                Ubuntu codename (e.g., noble, jammy, focal). Default: noble.
  -v, --vmid VMID                        VM ID for the template. Default: Autodetect next free ID.
  -s, --storage STORAGE_ID               Proxmox storage ID for the template. Default: Autodetect.
  -n, --template-name TEMPLATE_NAME      Name for the Proxmox template. Default: ubuntu-{CODENAME}-cloudinit.
  --cores CORES                          Number of cores for the VM. Default: 2.
  --memory MEMORY_MB                     Memory for the VM in MB. Default: 2048.
  --disk-size DISK_SIZE_GB               Disk size for the VM's primary disk in GB. Default: 10.
  --bridge BRIDGE                        Network bridge for the VM (e.g., vmbr0). Default: vmbr0.
  --vlan VLAN_TAG                        VLAN tag for the VM network interface. Default: None.
  --ciuser CI_USER                       Cloud-init username. Default: ubuntu.
  --cipassword CI_PASSWORD               Cloud-init password for the user. Default: Randomly generated.
  --cisshkeys SSH_KEY_STRING             Cloud-init public SSH keys (string). Default: None.
  --cisshkeysfile SSH_KEY_FILE           Cloud-init public SSH keys (path to file). Default: None.
  --timezone TIMEZONE                    Timezone for the VM. Default: Etc/UTC.
  -i, --interactive                      Run in interactive mode (prompts for manual VM setup).
  --auto-vm-setup                        Perform automatic VM setup using basic cloud-init (resize fs, set hostname).
                                         If not set, interactive mode is implied unless all required parameters are provided.
  --cloud-init-network-config FILE       Path to a cloud-init network configuration file (v1 or v2).
  --cloud-init-user-data FILE            Path to a cloud-init user-data file.
  --cloud-init-meta-data FILE            Path to a cloud-init meta-data file.
  --add-tag TAG                          Additional tag to add to the template. Can be used multiple times.
  --description DESC                     Custom description (notes) for the template.
  --force-cleanup-vm                     Force cleanup of an existing VM with TEMP_VM_ID if it exists.
  --force-cleanup-template               Force cleanup (delete) of an existing template with the same name before creating a new one.
  --keep-image                           Keep the downloaded cloud image file after script completion.
  --image-url URL                        Full URL to the cloud image. Overrides codename-based URL generation.
  --image-dir DIR                        Directory to store downloaded images. Default: /var/tmp.
  --skip-sha-check                       Skip SHA256 checksum verification (NOT RECOMMENDED).
  --use-efi                              Use EFI/OVMF instead of SeaBIOS. Creates an EFI disk.
  --use-tpm                              Add a TPM 2.0 device to the VM.
  --qemu-agent                           Enable QEMU Guest Agent.
  --cpu-type CPU_TYPE                    CPU type for the VM (e.g., host, kvm64). Default: host.
  --dry-run                              Print commands that would be executed, but do not execute them.
bash__

## 5. Examples

1.  **Interactive mode (will prompt for all settings, including manual VM configuration):**
    __bash
    sudo bash ./scripts/proxmox-helpers/ubuntu_cloud_img.sh -i
    bash__

2.  **Non-interactive mode with minimal parameters, specific VMID, custom template name, and basic auto VM setup:**
    __bash
    sudo bash ./scripts/proxmox-helpers/ubuntu_cloud_img.sh --codename noble --vmid 9100 --template-name noble-server-base --auto-vm-setup
    bash__

3.  **Create a template, specifying storage, more cores/memory, keeping the downloaded image, and using EFI:**
    __bash
    sudo bash ./scripts/proxmox-helpers/ubuntu_cloud_img.sh --codename jammy --storage local-zfs --cores 4 --memory 4096 --keep-image --use-efi
    bash__

4.  **Force cleanup of an old temporary VM (if it exists with the determined temporary ID) and an existing template with the same name, then create a new template:**
    __bash
    sudo bash ./scripts/proxmox-helpers/ubuntu_cloud_img.sh --codename focal --template-name focal-base --force-cleanup-vm --force-cleanup-template
    bash__

5.  **Provide custom cloud-init user-data and set a specific timezone:**
    __bash
    # Example user-data.yaml:
    # packages:
    #  - nginx
    # runcmd:
    #  - systemctl enable --now nginx

    # cat > my-userdata.yaml <<EOL
    # #cloud-config
    # packages:
    #  - neofetch
    # EOL
    # sudo bash ./scripts/proxmox-helpers/ubuntu_cloud_img.sh --codename noble --cloud-init-user-data ./my-userdata.yaml --timezone Europe/Kyiv --auto-vm-setup
    bash__
    *(Ensure `my-userdata.yaml` exists or adjust the command accordingly)*

## 6. Verification

After the script successfully completes:

1.  **Check Proxmox VE Web UI:**
    * The new template (e.g., `ubuntu-noble-cloudinit` or your custom name) should appear under the specified storage, marked with a template icon.
    * Verify its configuration (cores, memory, disk size, EFI/TPM settings if specified), tags (e.g., `ubuntu`, `cloud-init`, `infra-commons`), and notes (description including script origin).
2.  **Deploy a new VM from the template:**
    * Clone the template to a new VM.
    * Configure cloud-init parameters during cloning (user, password, SSH keys, network).
    * Start the new VM.
    * Cloud-init should configure it (e.g., set up networking, resize filesystem, create user, install packages if specified in user-data).
    * Attempt to log in (e.g., via SSH if you configured an SSH key, or via Proxmox console with the specified cloud-init user/password).
    * Check `/etc/motd` or other markers if you customized the template to include them.
    * Verify timezone, installed packages, or any other custom configurations made.

## 7. Original Script

This script is part of the `infra-commons` collection and is maintained within that repository. It might draw inspiration from various publicly available scripts and Proxmox VE documentation best practices but is developed as an original utility for this project.

---
[[КІНЕЦЬ АНГЛІЙСЬКОЇ ВЕРСІЇ ДОКУМЕНТАЦІЇ]]
---

