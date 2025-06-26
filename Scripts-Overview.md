[[Читати українською (View Ukrainian Version)|Scripts Overview (UA)]]

The `scripts/` directory in the [infra-commons repository](https://github.com/os4-dev/infra-commons/tree/main/scripts) contains a collection of Bash scripts designed to automate common infrastructure setup, tool installation, and management tasks.

Below is a list of available scripts. Click on a script name to view its detailed documentation, including purpose, prerequisites, architecture, usage, and examples.

## Installation Scripts

* **[[install_iac_tools.sh]]**: Main orchestration script for installing a suite of Infrastructure as Code (IaC) tools like Ansible and OpenTofu, along with their dependencies and optional development tools.
* **[[install_ansible.sh]]**: Handles the specific steps for installing Ansible. (Typically called by `install_iac_tools.sh`)
* **[[install_opentofu.sh]]**: Handles the specific steps for installing OpenTofu. (Typically called by `install_iac_tools.sh`)
* **[[install_dev_tools.sh]]**: Installs common development tools useful when working with infrastructure code (e.g., `shellcheck`). (Typically called by `install_iac_tools.sh`)
* **[[install_infra_utils.sh]]**: Installs auxiliary utilities for general infrastructure work (e.g., `jq`, `qemu-utils`, `pwgen`, SSH key setup).

## Proxmox Helper Scripts (Template/VM Creation)

* **[[ubuntu_cloud_img.sh|ubuntu_cloud_img]]**: Automates the creation of an Ubuntu cloud-init KVM template on Proxmox VE, from image download to template finalization.
* **[[mikrotik-routeros.sh|mikrotik-routeros]]**: Automates the creation of a Mikrotik RouterOS CHR Virtual Machine on Proxmox VE.

## RouterOS Scripts

* **[[proxmox-chr-init.rsc|proxmox-chr-init]]**: Handles the initial network configuration for a MikroTik CHR cloned from a Proxmox template, ensuring network connectivity on first boot.

*(This list will be updated as new scripts are added.)*
