## 1. Can I use VxM with a single GPU?

No. VxM architecture relies strictly on VFIO Passthrough, which demands exclusive hardware access. You need one GPU for the Host (Nitrux) and a secondary GPU for the Guest. Attempting to unbind your primary boot GPU while the session is active is not supported.

## 2. Does VxM support NVIDIA Optimus or "Hybrid Graphics" laptops?

Yes, but with restrictions. If your laptop has a muxless design (dGPU frames routed through iGPU), dynamic unbinding is unstable. VxM detects isMobileGpu and will likely enforce "Static Binding" (binding the GPU to vfio-pci at boot) to ensure stability.

## 3. Why is my RAM usage so high when the VM is off?

If the VM crashed cleanly, hugepages might still be reserved. VxM attempts to restore original hugepage counts, but you can force a reset by rebooting or manually clearing `/sys/kernel/mm/hugepages`.

## 4. How do I release my mouse/keyboard from the VM?

Double-tap the Left Ctrl and Right Ctrl keys simultaneously. VxM uses QEMU's input-linux with the grab_toggle=ctrl-ctrl argument to instantly switch control between Host and Guest.

## 6. Can I use Looking Glass?

Yes. VxM automatically creates the shared memory file with a default size of 128 MB (sufficient for 4K resolutions). You just need to run the Looking Glass client on the host.

## 7. Where is the virtual disk located?

By default, the main disk is at `~/VxM/images/guest.img`. The directory structure is created automatically during the first run.

## 8. Does Windows 11 work?

Yes. VxM automatically initializes a software TPM (swtpm) on a UNIX socket and configures QEMU with the necessary OVMF Secure Boot firmware found on your system.

## 9. How do I install network/storage drivers during Windows installation?

VxM mounts the `virtio-win.iso` automatically. You must load the drivers from this ISO during the Windows setup process to see the virtual disk and network adapter.