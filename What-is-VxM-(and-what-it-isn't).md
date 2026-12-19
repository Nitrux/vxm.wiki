# Overview

**VxM** is a virtual machine manager for **Nitrux**. Its graphical library and command-line interface can create, configure, start, and manage virtual machines. A guest can use a standard virtual display, or use a dedicated GPU through VFIO PCI passthrough when the host has suitable hardware.

Standard virtual machines can run on a single-GPU system. GPU passthrough is an optional mode that assigns a secondary GPU to a guest through IOMMU isolation. QEMU runs as the unprivileged user for normal operation; passthrough requires privileged hardware preparation.

```mermaid
graph TD
    subgraph Host ["Host: Nitrux"]
        User["User"]
        VxM["VxM GUI or CLI"]
        QEMU["QEMU / KVM"]
        HostGPU["Host GPU"]
    end

    subgraph Guest ["Virtual machine"]
        OS["Guest OS"]
        VirtualDisplay["Standard virtual display"]
        GuestGPU["Optional dedicated GPU"]
    end

    User --> VxM
    VxM -->|Manage VM| QEMU
    QEMU --> OS
    OS --> VirtualDisplay
    HostGPU -.->|Optional accelerated rendering| VirtualDisplay
    QEMU -.->|VFIO passthrough| GuestGPU
    OS -.-> GuestGPU
```

## 1. Key Features

VxM manages virtual machines through a library and CLI, with optional hardware passthrough for systems configured for it.

- **Virtual machine library**: Create and configure guests, search the library, inspect VM information, and start or stop guests.
- **Standard display and GPU passthrough**: Use a virtual display on single-GPU systems, or assign a dedicated secondary GPU to an x86-64 guest on supported hardware.
- **VM operations**: Import disk images or VxM exports, clone and export VMs, manage disks and installation media, and create, restore, or delete snapshots.
- **SPICE console**: View and control standard-display guests, including fullscreen, keyboard capture, display previews, and guest power controls.
- **Host integration**: Configure clipboard sharing, file transfer, shared folders, USB redirection, and network port forwarding.
- **Guest architectures**: Create x86-64 and ARM64 VMs. Running a guest architecture different from the host uses software emulation.
- **Firmware and TPM**: Configure UEFI firmware and Secure Boot, and use a managed software TPM.
- **GPU binding**: Configure persistent GPU binding and check whether it is active, pending a reboot, or failed to activate.
- **Passthrough integrations**: Supports evdev input arbitration, optional DDC/CI monitor input switching, hugepages, and IVSHMEM for Looking Glass.

## 2. What is VxM?

- **A desktop VM manager**: VxM covers common VM creation, configuration, console, and storage workflows through a graphical application and CLI.
- **A hardware orchestrator**: It can prepare and assign PCI devices to a VM when using GPU passthrough.
- **Built for Nitrux**: The project targets Nitrux and its packaged software and system configuration.
- **A way to run another OS without rebooting**: Use a standard virtual display for general VM workloads, or configure GPU passthrough for a guest that needs direct access to a dedicated graphics card.

## 3. What VxM isn't?

- **Not a single-GPU passthrough tool**: VxM's standard virtual display works with one GPU, but GPU passthrough requires a dedicated secondary GPU. Assigning the GPU that drives the host session can interrupt the host display.
- **Not a container or a live USB creator**: VxM creates and runs virtual machines with QEMU.
- **Not a cross-distribution support promise**: VxM is developed for Nitrux. Other distributions may require different packages and configuration and are not a supported target.
- **Not proprietary software**: VxM is open source and licensed under BSD-3-Clause.
