# Installing openSUSE MicroOS on IncusOS with a Fuel-Ignition ISO

This guide walks through creating a virtual machine on an IncusOS server, booting the openSUSE MicroOS Self-Install ISO together with a generated `ignition.iso`, and cleaning up afterwards. It covers the IncusOS side only. It does not cover the MicroOS installer itself or the contents of the Ignition/Combustion configuration.

## Contents

- [Assumptions](#assumptions)
- [1. Set Variables](#1-set-variables)
- [2. Confirm Access and Look Up the Pool and Network](#2-confirm-access-and-look-up-the-pool-and-network)
- [3. Upload the ISOs](#3-upload-the-isos)
- [4. Create the VM](#4-create-the-vm)
- [5. Verify the VM Configuration](#5-verify-the-vm-configuration)
- [6. Start the VM and Connect with VGA](#6-start-the-vm-and-connect-with-vga)
- [7. Detach Both ISOs and Reboot](#7-detach-both-isos-and-reboot)
- [8. Find the VM's Address](#8-find-the-vms-address)
- [9. Delete the VM](#9-delete-the-vm)
- [Troubleshooting](#troubleshooting)

## Assumptions

- `ignition.iso` has been generated and saved to `~/Downloads`.
- `openSUSE-MicroOS.x86_64-ContainerHost-SelfInstall.iso` has been downloaded and saved to `~/Downloads`. The generic MicroOS installer does not trigger Ignition/Combustion; use the **Self-Install Container Host** image.
- The workstation has the Incus client installed and a working remote to the IncusOS server (TLS or OIDC).
- The workstation has a SPICE viewer (`remote-viewer`, provided by the `virt-viewer` package).

Every command below uses an explicit `remote:` prefix so that it is always clear which server is being changed.

## 1. Set Variables

Set these once in the terminal session you will use for the whole guide. Change the values to suit your environment.

```bash
REMOTE="incusos"          # Name of your Incus remote (see: incus remote list)
POOL="local"              # Storage pool for the ISOs and the VM disk (see step 2)
VM="microos-test"         # Name of the new VM
PARENT="eno1"             # Host bridge or NIC the VM attaches to (see step 2)
CPUS=2                    # vCPUs
MEMORY="4GiB"             # RAM
DISK="40GiB"              # Root disk size

INSTALLER_SRC="$HOME/Downloads/openSUSE-MicroOS.x86_64-ContainerHost-SelfInstall.iso"
IGNITION_SRC="$HOME/Downloads/ignition.iso"

INSTALLER_VOL="microos-selfinstall"   # Volume names used on the server
IGNITION_VOL="ignition.iso"
```

If you open a new terminal later, paste this block again.

## 2. Confirm Access and Look Up the Pool and Network

Confirm the remote works:

```bash
incus remote list
incus info "${REMOTE}:" | head -n 20
```

List the storage pools and choose the one for the ISOs and VM disk:

```bash
incus storage list "${REMOTE}:"
```

List the networks and choose the one that connects to your LAN:

```bash
incus network list "${REMOTE}:"
```

Set `POOL` and `PARENT` in step 1 to match. `PARENT` must be an interface or bridge that connects to your physical network if you want the VM reachable from the LAN. A NAT-only network such as `incusbr0` gives the VM a private address that the rest of your network cannot reach.

Check for existing volumes and instances with the same names:

```bash
incus storage volume list "${REMOTE}:${POOL}" type=custom
incus list "${REMOTE}:" "${VM}"
```

## 3. Upload the ISOs

Import each ISO as a custom storage volume of type `iso`. The transfer goes through the Incus API, so large files can take a while.

```bash
incus storage volume import "${REMOTE}:${POOL}" "${INSTALLER_SRC}" "${INSTALLER_VOL}" --type=iso
incus storage volume import "${REMOTE}:${POOL}" "${IGNITION_SRC}" "${IGNITION_VOL}" --type=iso
```

Confirm both volumes exist with `CONTENT-TYPE` set to `iso`:

```bash
incus storage volume list "${REMOTE}:${POOL}" type=custom
```

Uploaded ISOs are stored on the server and can be reused for any number of VMs. If you regenerate `ignition.iso` later, delete the old volume first (see [step 9](#9-delete-the-vm)) and import the new file under the same name.

## 4. Create the VM

This builds the VM without any profiles, so every setting is explicit.

### 4a. Create the Empty VM and Root Disk

```bash
incus init "${REMOTE}:${VM}" --empty --vm --no-profiles \
  -s "${POOL}" \
  -d root,size="${DISK}" \
  -c limits.cpu="${CPUS}" \
  -c limits.memory="${MEMORY}" \
  -c security.secureboot=false
```

- `--empty` creates a VM with no image. It boots from the ISO we attach.
- `--no-profiles` skips the `default` profile, so the VM has no NIC until we add one.
- `-s` creates the `root` disk in the chosen pool, and `-d root,size=...` sets its size. The root disk must be defined here: without it, `incus init` fails with `No root device could be found`. The Self-Install ISO writes MicroOS to this disk.
- `security.secureboot=false` disables Secure Boot, which is the configuration this guide was tested with.

### 4b. Add the Network Interface

Choose **one** option.

**Option A: Let Incus generate the MAC address**

```bash
incus config device add "${REMOTE}:${VM}" eth0 nic nictype=bridged parent="${PARENT}" name=eth0
```

**Option B: Specify the MAC address**

Use this when you want a fixed MAC, for example to create a DHCP reservation on your router before the first boot.

```bash
MAC="02:00:00:00:00:01"   # Replace with your own value

incus config device add "${REMOTE}:${VM}" eth0 nic nictype=bridged parent="${PARENT}" name=eth0 hwaddr="${MAC}"
```

MAC address rules:

- Six pairs of hex digits separated by colons.
- The second hex digit of the first pair must be `2`, `6`, `A` or `E` (a locally administered, unicast address). Addresses that Incus generates itself use its registered `10:66:6a` prefix, so do not copy that prefix for your own values.
- The address must be unique on your network.

### 4c. Attach the ISOs

The installer ISO gets `boot.priority=10` so the VM boots from it first. The ignition ISO is a plain second disk. Ignition finds it by its `ignition` volume label, which is set when the ISO is built.

```bash
incus config device add "${REMOTE}:${VM}" install disk pool="${POOL}" source="${INSTALLER_VOL}" boot.priority=10
incus config device add "${REMOTE}:${VM}" ignition disk pool="${POOL}" source="${IGNITION_VOL}"
```

## 5. Verify the VM Configuration

```bash
incus config show "${REMOTE}:${VM}" --expanded
```

Check that the output shows:

- `limits.cpu`, `limits.memory` and `security.secureboot: "false"` under `config`.
- Four devices under `devices`: `root`, `eth0`, `install` and `ignition`.
- `boot.priority: "10"` on the `install` device.
- If you used Option B, the correct `hwaddr` on `eth0`.

The VM should be `STOPPED`:

```bash
incus list "${REMOTE}:" "${VM}"
```

## 6. Start the VM and Connect with VGA

```bash
incus start "${REMOTE}:${VM}"
incus console "${REMOTE}:${VM}" --type=vga
```

The second command opens a local window using `remote-viewer`. If the command is not found, install `virt-viewer` using your distribution's package manager.

When the boot menu appears, use the arrow keys to select the **installation** entry and press **Enter** before the timeout expires. If you do nothing, the menu times out and boots from the empty disk, which ends at the UEFI shell. To try again, close the viewer and run:

```bash
incus restart "${REMOTE}:${VM}" --force
incus console "${REMOTE}:${VM}" --type=vga
```

Complete the installation in the console. The installer is not covered here. When it finishes, the VM may boot straight into the installed system, reboot, or power off by itself.

**The first boot of the installed system can start right away.** Keep both ISOs attached and do not stop the VM until that system shows its login prompt.

## 7. Detach Both ISOs and Reboot

Ignition and Combustion run on the first boot of the installed system and read their configuration from the `ignition` ISO. Interrupting that boot can leave the system unconfigured, and it does not run them again.

Before going further, get to the login prompt of the installed system:

- If the VM powered off, run `incus start "${REMOTE}:${VM}"` and reconnect with `incus console "${REMOTE}:${VM}" --type=vga`.
- If the installer menu appears again, **do not** select the installation entry. Let it time out so that the VM boots from the disk.

Once the login prompt has appeared and the configuration has been applied, shut the VM down, remove both ISOs, start it and reconnect:

```bash
incus stop "${REMOTE}:${VM}"
incus config device remove "${REMOTE}:${VM}" install
incus config device remove "${REMOTE}:${VM}" ignition
incus start "${REMOTE}:${VM}"
incus console "${REMOTE}:${VM}" --type=vga
```

`incus stop` asks the guest to shut down cleanly. If the VM does not stop after a few minutes, press **Ctrl+C** and run `incus stop "${REMOTE}:${VM}" --force`, which cuts the power.

Removing the installer ISO means it cannot be booted again. Removing the ignition ISO means the configuration, which may contain password hashes and SSH keys, is no longer attached to the VM. Both volumes remain on the server for reuse, and the ignition volume still holds those secrets. Delete it (see [step 9](#9-delete-the-vm)) if you will not reuse it.

Confirm that only the root disk and network interface remain:

```bash
incus config device list "${REMOTE}:${VM}"
```

## 8. Find the VM's Address

MicroOS does not run the Incus guest agent, so `incus list` does not show an IP address. Use one of these methods:

- Read the address from the console login screen (`incus console "${REMOTE}:${VM}" --type=vga`).
- Look for the VM's MAC address in your router's DHCP lease table.

Read the VM's MAC address:

```bash
incus config show "${REMOTE}:${VM}" --expanded | grep -i hwaddr
```

Then connect with SSH as the user defined in your Ignition configuration:

```bash
ssh <user>@<vm-address>
```

## 9. Delete the VM

Stop and delete the VM in one step:

```bash
incus delete "${REMOTE}:${VM}" --force
```

Confirm that it is gone:

```bash
incus list "${REMOTE}:" "${VM}"
```

Deleting the VM removes its root disk. The ISO volumes are custom volumes and remain in the pool, so the VM can be rebuilt from step 4.

To remove the ISOs from the server as well:

```bash
incus storage volume delete "${REMOTE}:${POOL}" "${INSTALLER_VOL}"
incus storage volume delete "${REMOTE}:${POOL}" "${IGNITION_VOL}"
```

A volume cannot be deleted while a VM still has it attached.

## Troubleshooting

| Symptom | Cause and fix |
| --- | --- |
| `incus list` shows nothing for the VM | Put a space after the remote: `incus list "${REMOTE}:" "${VM}"`. Without it, the remote and filter are read as one name. |
| `incus start` or `incus console` reports `unexpected "remote:"` | These commands do not take a space. Use `"${REMOTE}:${VM}"`. |
| VM boots to the UEFI shell or to an empty disk | The installer menu timed out. Restart the VM and choose the installation entry before the timeout. |
| Text console (`incus console` without `--type=vga`) goes blank | The installer does not send output to the serial port. Use `--type=vga`. |
| VM has no LAN address | The NIC is attached to a NAT network. Check that `PARENT` is a LAN-connected bridge or interface and that `nictype=bridged` is set. |
| Configuration was not applied on first boot | The `ignition` device was missing on the first boot, or the ISO volume label is not `ignition`. Rebuild the ISO, re-import it and reinstall. |
| `incus init` reports `No root device could be found` | `--no-profiles` leaves the VM with no root disk. Include `-s` and `-d root,size=...` as in step 4a. |
| `volume import` fails or is very slow | Check free space in the pool with `incus storage info "${REMOTE}:${POOL}"`. |
