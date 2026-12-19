VxM supports both standard virtual machines and GPU passthrough. The hardware requirements below apply to passthrough unless stated otherwise.

## Hardware Constraints

### 1. GPU Passthrough Requires a Dedicated GPU

A standard-display VM can run on a single-GPU host. GPU passthrough requires a secondary GPU that can be dedicated to the guest; the host's primary GPU must remain available to Nitrux. The graphical manager does not offer the primary host GPU as a passthrough device.

The GPU and its associated functions, such as audio, must be available to VFIO. Static GPU binding reserves selected devices during boot and requires a host reboot to apply or remove. Check the binding state in VxM before starting a passthrough VM.

### 2. IOMMU Groups and Firmware

GPU passthrough requires IOMMU support (Intel VT-d or AMD-Vi) enabled in the system firmware. The GPU's IOMMU group must be suitable for isolation. If the group contains devices that cannot also be assigned to the guest, passthrough may fail or affect the host.

VxM uses guest UEFI firmware. Secure Boot is a configurable guest setting; it does not replace the host IOMMU requirement for GPU passthrough.

### 3. GPU Reset Compatibility

Some graphics cards do not reliably reset after a guest shuts down or restarts. This behavior varies by model and firmware. A card that does not reset correctly may need a host reboot before it can be assigned again.

### 4. Laptop and Mobile GPUs

Muxless laptops, where the dGPU routes through the iGPU, can be difficult to use for passthrough. The result depends on the laptop's firmware, device routing, and IOMMU groups. A MUX switch may provide a more independent GPU path, but does not guarantee passthrough compatibility.

## Software and Environment

### 1. Built for Nitrux

VxM is developed for Nitrux and depends on its supported packages and system configuration. Other Linux distributions are not a supported target and may require different setup.

### 2. Monitor DDC/CI Support

Optional monitor input switching uses DDC/CI and VCP code `0x60` (Input Source). Monitor support and accepted input values vary. If the monitor does not support the required command, switch inputs using its on-screen controls.

### 3. Guest Architecture and Graphics

VxM supports x86-64 and ARM64 guests. When the guest architecture differs from the host, QEMU uses software emulation, which is slower than hardware virtualization. GPU passthrough is available for supported x86-64 host and guest configurations; ARM64 guests use a standard virtual display.

Guest operating systems need drivers for the virtual hardware presented to them. Some installation media may not include the required storage, network, display, or SPICE guest drivers.

### 4. Guest OS and Anti-Cheat Compatibility

VxM provides UEFI firmware and TPM support for modern guest operating systems, but it cannot guarantee compatibility with every OS, driver, or application. Some anti-cheat systems may detect a virtual machine and refuse to run.
