While we designed VxM to automate much of the VFIO process, specific hardware and software constraints still apply. Please review these limitations before using the tool.

## Hardware Constraints

### 1. Dual GPUs are Mandatory

VxM **strictly requires** two separate graphics processing units.

Typically, an iGPU (Intel/AMD) for the Host (Nitrux) and a discrete dGPU (NVIDIA/AMD) for the Guest.

VxM uses **VFIO Passthrough** to give the guest exclusive access to the secondary card. It does **not** support "Single GPU Passthrough" (unbinding the boot GPU while the host is running), as this kills the host's graphical session.

### 2. IOMMU Groups and UEFI Firmware

The motherboard and CPU must support IOMMU (Intel VT-d or AMD-Vi), and users must enable this feature in their UEFI firmware.

The secondary GPU must be in its own isolated IOMMU group. If the motherboard groups the GPU with other critical devices (like the SATA or USB controller), VxM cannot safely pass it through without also passing those devices (which usually crashes the host).

### 3. "Stubborn" Hardware (AMD Reset Bug)

Some older AMD Radeon cards (e.g., Polaris/Vega architectures) suffer from the "Reset Bug," where the GPU refuses to re-initialize after the VM reboots once.

VxM includes logic to detect GPUs that require a ROM patch, but it does not guarantee success across vendor implementations.

### 4. Laptop/Mobile GPUs

Muxless laptops, where the dGPU routes through the iGPU (NVIDIA Optimus/AMD Switchable Graphics), are difficult to support. VxM will attempt to seize the dGPU for the VM, but depending on the firmware (see [2. IOMMU Groups and UEFI Firmware](https://github.com/Nitrux/vxm/wiki/Limitations/_edit#2-iommu-groups-and-uefi-firmware)), it may not work.

Laptops that do have a MUX switch (where the dGPU is independent of the iGPU) are fully supported.

## Software and Environment

### 1. Built for Nitrux

VxM is a **specialized orchestrator for Nitrux**. It relies on Nitrux-specific paths, the immutable overlay system, the distribution's security model, and the distribution's packaged software. 

> [!WARNING]
> VxM is intended to work exclusively in Nitrux OS, using VxM in other distributions is not supported. Please do not open issues regarding this use case; they will be closed.

### 2. Monitor DDC/CI Support

The automated input switching feature relies on the DDC/CI protocol and VCP Code `0x60` (Input Source).

* Not all monitors support DDC/CI, and some manufacturers lock this feature.
* If your monitor does not support this, you will have to switch inputs via the monitor's OSD manually.

### 3. Guest OS Support

Linux (x86-64), Android (x86-64), and BSD (x86-64) distributions will work out of the box. VxM also includes features to effectively virtualize Windows 10/11.

macOS (x86-64) is currently unsupported (but may work in the future). 

However, OSes that do not support UEFI booting are out of scope and are fully unsupported.

### 4. Anti-Cheat Compatibility

While VxM provides a near-native environment, some aggressive anti-cheat systems (e.g., Valorant's Vanguard and BattlEye) _may detect the hypervisor signature_ (even with hidden KVM state) and refuse to run, resulting in a cat-and-mouse game that VxM can't officially guarantee to support.