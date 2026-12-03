# MyOS 2027

**An AI-native, automation-first bootable Linux operating system — with built-in local AI, immutable `bootc` updates, Kubernetes + WireGuard mesh, and native Windows app execution.**

Free, source included, from **[Ask2App](https://ask2app.com)**.

[![Request on Ask2App](https://img.shields.io/badge/Ask2App-Request%20MyOS%202027-0ea5e9?style=for-the-badge)](https://ask2app.com)
[![Watch 4K Demo Reel](https://img.shields.io/badge/YouTube-4K%20Demo%20Reel-ef4444?style=for-the-badge&logo=youtube)](https://youtu.be/PnzTK9EVNY4)
[![Architecture](https://img.shields.io/badge/Arch-x86__64%20%26%20ARM64-38bdf8?style=for-the-badge)](https://ask2app.com/showcase)
[![Base](https://img.shields.io/badge/Base-AlmaLinux%2010%20bootc-0f172a?style=for-the-badge)](https://ask2app.com)

---

## Live in VMware Workstation (4K Demo Reel)

> Watch the 4K live VMware Workstation walkthrough on YouTube: **[MyOS 2027 — Live in VMware Workstation (4K Demo Reel)](https://youtu.be/PnzTK9EVNY4)**

MyOS 2027 boots directly into a unified **AG-UI & Automation Shell** (`http://localhost:5080`) with instant autologin, hardware detection, and local AI ready out of the box.

![MyOS 2027 AG-UI & Automation Shell](docs/screenshots/agui-shell.png)

### Real-Time SSE Agent Console
Run built-in system diagnostics or stream responses directly from local **Ollama** models over the AG-UI Server-Sent Events protocol:

![MyOS 2027 Live Agent Probe](docs/screenshots/agui-probe.png)

---

## Core Architecture

| Layer | Included Stack | Purpose |
| :--- | :--- | :--- |
| **Immutable OS Base** | AlmaLinux 10 `bootc`, GNOME Wayland, Xwayland | Atomic OS updates, instant autologin, universal portrait/landscape panel detection |
| **Developer Runtimes** | .NET 10 & .NET 11 SDKs, Python 3.12, Node.js 22, PowerShell 7 | Build and run modern cloud, web, and automation workloads natively |
| **Local AI & GPUs** | Ollama (`0.40+`), Mesa/DRI, Open-Source CDI (`amdgpu`, `nvidia`, `vmwgfx`) | Zero-cloud local inference with automatic GPU & display initialization |
| **Cluster & Mesh** | Podman 6, K3s (`v1.37+`), WireGuard | Single-command edge cluster and encrypted peer-to-peer container networking |
| **Automation & IoT Bus** | NATS JetStream, Mosquitto MQTT, BlueZ | Event-driven messaging, telemetry, and hardware/beacon integration |
| **Windows Subsystem** | Wine-Staging 11.22 WoW64, Wine-Mono, Wine-Gecko, VB6 Runtime | Run 64-bit & 32-bit Windows apps (Delphi VCL, WinForms, VB6) directly on Linux |
| **Security & Governance** | LockBox-Compatible HITL, Immutable `bootc`, WireGuard | Human-in-the-loop approval gates, audit trails, and encrypted mesh networking |

---

## Security, LockBox Compatibility & Custom POP Configurations

- **LockBox Compatible & Secure**: Designed for **LockBox** human-in-the-loop (HITL) approval gates, tool-interrupt governance, and auditable agent execution — combined with an immutable `bootc` root filesystem, SELinux enforcement, and encrypted WireGuard mesh networking.
- **Custom Configurations with POP**: Tailor your OS build cleanly with **POP** custom configurations — define pre-baked models, runtime profiles, network/cluster policies, and domain-specific apps when requesting your build through Ask2App.

---

## Unified Control (`myosctl`) & Native Windows App Execution

Check every runtime, cluster node, GPU adapter, and Windows subsystem status from a single command (`myosctl status` & `myosctl win status`):

![MyOS 2027 Terminal Status](docs/screenshots/terminal-status.png)

Launch compiled **Delphi VCL**, **WinForms**, and legacy **Win32/Win64** executables directly on Linux — complete with Drive I/O (`C:\`, `D:\`, `Z:\`), PipeWire audio, and COM/serial port mapping:

![MyOS 2027 Delphi VCL Application](docs/screenshots/delphi-vcl.png)

---

## Get MyOS 2027

1. Open **[Ask2App](https://ask2app.com)** or the **[Ask2App Showcase](https://ask2app.com/showcase)** and request **MyOS 2027**.
2. Download the generated build package (bootable `.raw` USB/disk image, `.iso`, `.qcow2`, or container build scripts).
3. Flash to a USB drive or boot directly in **VMware Workstation**, **Hyper-V**, or **QEMU**.

## Honest Notes

- Local AI inference benefits from **8 GB+ RAM** (especially when running inside a VM alongside GNOME and K3s).
- GPU acceleration uses open-source Mesa/DRI and CDI device passthrough where supported by the host hardware or hypervisor.
- Windows application compatibility uses Wine-Staging WoW64 (`win64` + `win32`) with pre-baked prefix templates for fast startup.

---

Part of **[Ask2App](https://ask2app.com)**: [github.com/Ask2App](https://github.com/Ask2App)
