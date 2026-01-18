## 1. My monitor switches to a black screen when the VM starts.

Likely, the DDC/CI automation is working correctly, but the Guest OS hasn't yet initialized the display driver. VxM sends VCP code 0x60 (Input Source) to your monitor immediately upon VM launch. Give Windows a moment to boot.

## 2. I get an "IOMMU Group" error.

Your secondary GPU is not isolated. It shares an IOMMU group with other devices (like a USB controller or a network card). You cannot pass through the GPU without passing through everything in that group. You may need to change PCIe slots or enable "ACS Override" in your kernel parameters (not handled by VxM).

## 3. How do I completely reset VxM?

You can run the reset command or manually delete the ~/VxM directory. Note that `vxm reset` removes all disks, ISOs, and configuration files. It does not revert kernel-level static bindings.