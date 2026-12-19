## 1. The VM does not start

Open the VM's launch log from its context menu or run `vxm log --vm <UUID>` to inspect the reported error. Check the VM's launch requirements and confirm that its firmware, installation image, disk space, and selected device configuration are available.

For GPU passthrough, confirm that static binding is active after reboot, the selected GPU is available, and IOMMU is enabled. The VM information and GPU binding status can help identify which requirement is unmet.

## 2. The graphical manager reports that GPU binding needs a reboot

Static binding changes take effect at boot. Use the Reboot action shown in the GPU passthrough settings, or reboot the host after enabling or disabling binding. Return to the settings and check the reported state after the host starts. If activation failed, check that the boot configuration contains the requested setting and enable binding again.

## 3. The standard-display console is blank or unavailable

Wait for the guest to finish booting and initialize its display driver. If the guest is running but the console remains blank, reconnect to the console and review the VM launch log. For accelerated VirtIO graphics, verify that the selected rendering GPU is accessible; otherwise, turn off virtual 3D acceleration in the VM settings.

GPU-passthrough VMs display on the monitor connected to the assigned physical GPU and do not provide a SPICE display console.

## 4. I get an IOMMU or VFIO error

Check that IOMMU is enabled in system firmware, the selected GPU is bound to `vfio-pci`, and its IOMMU group can be isolated. Devices grouped with the GPU may also need to be assigned. Confirm that the host's primary GPU was not selected.

## 5. The monitor shows a black screen after a passthrough VM starts

If DDC/CI input switching is configured, VxM may have switched the monitor to the guest GPU's input. Confirm that the monitor is connected to the assigned GPU and select the correct input using the monitor controls. The guest may also need time to boot and load its display driver.

## 6. The GPU is not available after a VM stops

Some GPUs do not reset reliably after guest shutdown or restart. Shut down the VM and check that the device has returned to a usable state. If it has not, reboot the host before starting the VM again.

## 7. The guest has no network or does not see its virtual disk

Check the VM's network mode and selected adapter in its settings. During OS installation, load a driver for the configured storage controller or network adapter if the guest does not include one. For Windows x86-64 guests, use the VirtIO driver ISO when the VM is configured with VirtIO devices.

## 8. File transfer or clipboard sharing is unavailable

These features require a standard-display VM and compatible SPICE guest tools. Confirm that clipboard sharing or file transfer is enabled in Host Integration settings and that the guest agent is running.
