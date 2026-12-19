## 1. Can I use VxM with a single GPU?

Yes. Create a VM with **Standard display** to use virtual graphics on a single-GPU system. GPU passthrough is optional and requires a dedicated secondary GPU. The host's primary GPU is unavailable for passthrough in the graphical manager.

## 2. How do I create and run a virtual machine?

Launch `vxm-gui`, choose **New Virtual Machine**, select an installation image, and configure the guest. Use **Standard display** for a virtual display, or choose **GPU passthrough** if the host meets its requirements. Creating a VM and starting it are separate actions. The `vxm` CLI can also manage VMs; run `vxm` without arguments for its current command list.

## 3. Why is my RAM usage high after a VM stops?

VxM may reserve hugepages for a running VM when enough pages are available, and attempts to restore the previous allocation when the VM exits. If a forced termination or host failure leaves memory reserved, rebooting the host clears the stale VM allocation.

## 4. How do I release keyboard and mouse input?

In the SPICE console, use **Release Keyboard Focus** from the Keyboard menu. When using evdev input passthrough, press Right Ctrl followed by Left Ctrl to release the captured input.

## 5. Can I use Looking Glass?

Yes. VxM can provide IVSHMEM for Looking Glass when it is enabled in the VM configuration. The default shared-memory allocation is 128 MB. Run the Looking Glass client in the guest and host, following the Looking Glass setup instructions for your guest operating system.

## 6. Where are the virtual disks stored?

A VM created through the library stores its files in `~/VxM/machines/<UUID>/`; the primary disk is `guest.img` inside that directory. The legacy/default VM uses `~/VxM/images/guest.img`. You can export a VM to a portable directory from the GUI or with `vxm export`.

## 7. Does Windows 11 work?

VxM supports UEFI firmware and a software TPM for guests that need TPM 2.0. Secure Boot can be configured in the VM's settings. Windows installation may also require drivers for the selected virtual storage or network devices.

## 8. How do I install storage or network drivers during Windows setup?

If Windows Setup does not include a driver for the virtual disk or network adapter, load the matching driver during setup. VxM can provide the VirtIO driver ISO for x86-64 guests; the selected device model determines which drivers the guest needs.

## 9. Can I transfer files between the host and guest?

For standard-display VMs, enable file transfer or shared folders in the VM's Host Integration settings. File transfer uses the SPICE guest agent, so the guest needs compatible SPICE guest tools. You can also send files by dropping them into the console when transfer is available.

## 10. How do I import, export, or back up a VM?

Use the library's Import and Export actions, or the `vxm import` and `vxm export` commands. VxM can import a disk image or an exported VxM directory. Snapshots save a VM state for later restoration; export a VM directory when you need a portable copy.

## 11. How do I reset VxM?

The `vxm reset` command removes VxM's stored files and configuration, including VM disks. Back up or export any VMs you want to keep before using it.

## 12. Do NVIDIA drivers work in a Windows guest?

NVIDIA drivers can be installed in Windows. Using a physical NVIDIA GPU in the guest requires GPU passthrough and the associated hardware requirements.
