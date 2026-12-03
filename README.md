# MyOS 2027

**An AI-native, automation-first bootable Linux operating system.** Free, source included, from [Ask2App](https://ask2app.com).

## What it does

- **AG-UI & Automation Shell**: Boots straight into a unified web and desktop control center (`localhost:5080`) powered by a .NET 11 host with real-time Server-Sent Events (SSE) agent streaming.
- **Local AI Built In**: Runs Ollama natively with local model support alongside .NET 10 & 11 SDKs, Python 3.12, and Node.js 22.
- **Immutable Container & Cluster Stack**: Built on AlmaLinux `bootc` with Podman, K3s, WireGuard mesh networking, NATS JetStream, and Mosquitto MQTT.
- **Windows Application Subsystem**: Runs 64-bit and 32-bit Windows applications (including Delphi VCL, WinForms via Wine-Mono, and VB6 runtimes) directly on Linux using Wine-Staging WoW64, with Drive I/O and COM/serial hardware mapping.
- **Universal Display & Hardware Support**: Automatic portrait-to-landscape panel detection, instant GDM autologin, and unified `myosctl` CLI management.

## Get it

1. Open **[Ask2App](https://ask2app.com)** or the **[Ask2App Showcase](https://ask2app.com/showcase)** and request **MyOS 2027**.
2. Download the generated build package (bootable `.raw` USB/disk image, `.iso`, `.qcow2`, or container build scripts).
3. Flash to a USB drive or boot directly in VMware Workstation, Hyper-V, or QEMU.

## Honest notes

- Running local AI models requires sufficient RAM (8 GB+ recommended for VM or bare-metal deployment).
- GPU acceleration uses open-source Mesa/DRI and CDI device passthrough where supported by the host hardware or hypervisor.

Part of **[Ask2App](https://ask2app.com)**: [github.com/Ask2App](https://github.com/Ask2App).
