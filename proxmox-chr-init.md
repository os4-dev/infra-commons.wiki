[[Читати українською|proxmox-chr-init-ua]]

# Proxmox CHR First Boot Network Initialization (`proxmox-chr-init.rsc`)

## 1. Purpose

This script is designed to run on the **first boot** of a MikroTik Cloud Hosted Router (CHR) instance that has been cloned from a template in a Proxmox VE environment.

It solves a common networking problem: when a Proxmox VM is cloned, it receives a new, unique MAC address. RouterOS detects this as new hardware and creates a new default interface (e.g., `ether2`), leaving the original interface configuration from the template (`ether1`) inactive and breaking network connectivity.

This script automates the process of identifying the actual physical interface, renaming it to a predictable name, and correctly assigning its management IP address. This ensures the CHR instance is accessible on the network immediately after deployment without manual intervention.

## 2. Prerequisites

Before using this script, ensure your environment meets the following criteria:

1.  **Proxmox VE Host**: The script is intended for CHR VMs running on Proxmox.
2.  **CHR Template**: You must have a base MikroTik CHR template VM configured.
3.  **Single Network Interface**: The source CHR template must be configured with a **single network interface**.
4.  **Isolated Management Network**: For security, this single interface should be connected to an isolated, internal-only Proxmox bridge during the initial setup.
5.  **Pre-configured IP Address**: The template should already have the desired management IP address configured in `/ip address`, even if it's not bound to the correct interface. The script will find this IP and re-assign it.

## 3. Architecture and Components

The script's logic is self-contained and executed in a specific sequence upon the first system boot:

1.  **Identify Interface**: It finds the first available ethernet interface, which is assumed to be the only physical NIC attached to the VM.
2.  **Rename Interface**: It renames this interface to a user-defined name (e.g., `ether1-mgmt`) for predictability.
3.  **Bind IP Address**: It finds the pre-existing IP address entry and assigns it to the newly renamed interface.
4.  **Self-Cleanup**: To ensure the system remains clean and the script doesn't run on subsequent boots, it performs two cleanup actions:
    * It removes the `/system scheduler` task that triggered it.
    * It removes itself from `/system script`.
5.  **Reboot**: After a brief delay to ensure all operations are committed, the script reboots the router to apply all changes cleanly.

## 4. Usage - Configuration and Deployment

Follow these steps to integrate the script into your CHR template.

### Step 1: Customize Script Parameters

You must edit the script and replace the placeholder values in the "USER-DEFINED PARAMETERS" section.

```text
# The desired static IP address and subnet for the management interface.
# This IP entry MUST already exist in the template's /ip address list.
# Example: "192.168.88.1/24"
:local mgmtIP "CHANGE_ME_IP_ADDRESS/SUBNET";

# The descriptive name you want to assign to the management interface.
# Example: "ether1-mgmt" or "WAN"
:local mgmtInterfaceName "CHANGE_ME_INTERFACE_NAME";
```

### Step 2: Add Script and Scheduler to CHR

Log into your CHR template via the terminal and run the following command block. This will create the script entry named `first-boot-setup` and a scheduler task named `run-init-script` that executes it once on the next startup.

```text
/system script add name="first-boot-setup" owner=admin policy=read,write,reboot,test source={
# === CHR Minimalist First Boot Interface Setup ===
:log info "--- Starting First Boot Interface Setup Script ---";

# ==========================================================================
# USER-DEFINED PARAMETERS
# ==========================================================================
:local mgmtIP "192.168.88.1/24";
:local mgmtInterfaceName "ether1-mgmt";

# ==========================================================================
:local firstEthId [/interface ethernet find];
:local firstEthName [/interface ethernet get $firstEthId name];

:if ([:len $firstEthId] > 0) do={
    :log info "Found first ethernet interface: '$firstEthName'. Reconfiguring for management...";
    /interface set $firstEthId name=$mgmtInterfaceName;
    /ip address set [find address=$mgmtIP] interface=$mgmtInterfaceName;
    :log info "Successfully bound IP $mgmtIP to interface '$mgmtInterfaceName'.";
} else {
    :log error "No ethernet interface found! Manual configuration required.";
}

:log info "Initial configuration complete. Proceeding with cleanup and reboot.";
/system scheduler remove [find name="run-init-script"];
:log info "Startup scheduler task 'run-init-script' has been removed.";
/system script remove [find name=$name];
:log info "Self-destruct complete: Script '$name' has been removed.";
:delay 2s;
:log info "Initiating reboot in 3.. 2.. 1..";
/system reboot;
}

/system scheduler add name="run-init-script" on-event="/system script run first-boot-setup" start-time=startup
```

After running this, you can shut down the VM and convert it into a Proxmox template.

## 5. Example Configuration

Here is an example of a properly filled-out parameter section:

```text
# The desired static IP address and subnet for the management interface.
# Example: "192.168.88.1/24"
:local mgmtIP "10.100.0.2/24";

# The descriptive name you want to assign to the management interface.
# Example: "ether1-mgmt" or "WAN"
:local mgmtInterfaceName "ether1-mgmt";
```

## 6. Verification

After you clone the template and boot the new CHR instance, wait for it to reboot a second time. Then, verify the following:

1.  **Log In**: Access the router via WinBox or SSH using the IP you defined (e.g., `10.100.0.2`).
2.  **Check Interface**: Run `/interface print`. The primary ethernet interface should have the name you assigned (e.g., `ether1-mgmt`).
3.  **Check IP Address**: Run `/ip address print`. The management IP should be active and correctly bound to that interface.
4.  **Check for Cleanup**:
    * Confirm that the script is gone by running `/system script print`. The `first-boot-setup` script should not be in the list.
    * Confirm the scheduler is gone by running `/system scheduler print`. The `run-init-script` task should not be in the list.

## 7. License

This script is licensed under the Apache License, Version 2.0.
