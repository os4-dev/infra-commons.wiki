[[Читати українською (View Ukrainian Version)|ubuntu_cloud_img (UA)]]

## Purpose

This script is a powerful tool for creating fully automated Ubuntu Server virtual machine templates for Proxmox VE. It utilizes official Ubuntu cloud images (cloud-init ready) and transforms them into turnkey, clone-ready templates.

The primary goal is to implement an "Infrastructure as Code" approach, enabling the creation of identical, updated, and configured base images for subsequent use with tools like Ansible and OpenTofu.

## Key Features

* **Interactive Mode:** For easy setup during manual execution, the script provides a step-by-step wizard based on `whiptail` to help configure all parameters.
* **"Smart" Image Management:**
    * The script automatically checks for a newer version of the image on the official Ubuntu server.
    * Downloads occur only if the local version is outdated or missing.
    * Local images are versioned by their creation date on the server (timestamp), allowing for a version history and the use of any specific version.
    * The `--force-download` flag is supported for a mandatory update.
* **Flexible Storage Management:**
    * Allows specifying separate Proxmox storages for:
        * VM Disks (where the template will reside).
        * Snippets (for temporary cloud-init files).
        * Images (where downloaded `.img` files are stored).
    * In interactive mode, it displays a selection menu with only the storages that support the required content type.
* **SDN Support:** The script automatically detects and allows the selection of not only standard Linux bridges (`vmbrX`) but also virtual networks created via Proxmox SDN.
* **Full Setup Automation:**
    * Creates the specified administrative user with SSH key access.
    * Performs a full system update (`apt update && apt upgrade`).
    * Installs and enables the `qemu-guest-agent` for better integration with Proxmox.
    * Conducts a complete system cleanup (removes `ssh_host_keys`, `machine-id`, and cloud-init logs).
    * Automatically shuts down the VM upon completion.
* **Template Customization:**
    * Automatically generates a versioned template name (based on the image date).
    * Adds information to the template's description (Notes) about which image file it was created from.
    * Allows adding custom tags via the `--tags` parameter for convenient filtering in Proxmox.

## Command-line Parameters

| Parameter | Description |
| :--- | :--- |
| `-h`, `--help` | Show this help message and exit. |
| `-i`, `--interactive` | Run the script in interactive mode with dialog boxes. |
| `-c`, `--codename` | Ubuntu codename to use/download (e.g., `noble`). |
| `-s`, `--storage` | Storage ID for the final VM template disk. |
| `--snippets-storage` | Storage ID for temporary cloud-init snippets. Defaults to the same as the disk storage. |
| `--images-storage` | Storage ID for downloaded images (`.img`). Defaults to auto-detection. |
| `--bridge` | Network bridge (`vmbrX`) or SDN VNet for the VM. |
| `--user` | Name of the administrative user to be created in the template. |
| `--ssh-key-file` | Path to the public SSH key file to be added for the user. |
| `--vmid` | ID for the temporary VM. Defaults to auto-generation. |
| `--template-name` | Base name for the final template (a version will be appended). |
| `--tags` | Comma-separated list of custom tags (e.g., "web,nginx,prod"). |
| `--force-download` | Force download of the latest image version, ignoring local copies. |

## Usage Examples

### 1. Interactive Mode (recommended for the first run):
```bash
sudo bash ./ubuntu_cloud_img.sh -i
```
The script will sequentially ask for all necessary parameters through a series of dialog boxes, showing lists of available storages and networks.

### 2. Automatic Mode with Minimal Parameters:
```bash
sudo bash ./ubuntu_cloud_img.sh -c noble -s local-lvm --bridge vmbr0
```
Creates a template for Ubuntu 24.04 (`noble`), using the `local-lvm` storage for the disk and the `vmbr0` bridge. All other parameters (user, VMID, template name) will use their default values.

### 3. Fully Customized Launch:
```bash
sudo bash ./ubuntu_cloud_img.sh \
  -c jammy \
  --vmid 9010 \
  --template-name ubuntu-2204-webserver \
  --user webadmin \
  --ssh-key-file /home/user/.ssh/web.pub \
  -s ceph-storage \
  --snippets-storage local \
  --images-storage nas-images \
  --bridge vnet-production \
  --tags "webserver,nginx,production"
```
Creates a highly customized template for Ubuntu 22.04 with a specific VMID, name, user, SSH key, separate storages, and custom tags.

## Workflow

The script performs the following steps:
1.  **Initialization and Configuration:** Gathers and validates all parameters.
2.  **Image Selection/Download:** Uses "smart" logic to determine the image source.
3.  **Temporary VM Creation:** Creates an empty VM with basic settings.
4.  **Disk Import and Configuration:** Imports the image in `qcow2` format and robustly resizes it.
5.  **Cloud-Init Launch and Configuration:** Starts the VM, which automatically configures, updates, and shuts itself down.
6.  **Waiting and Cleanup:** The script waits for the VM to shut down, then removes all temporary artifacts (snippets, `cicustom`, `ide2`).
7.  **Conversion to Template:** Sets the final versioned name, description, tags, and converts the VM into a template.
