<p align="center">
  <img src="https://raw.githubusercontent.com/project-trames/.github/main/assets/trames-banner.svg" alt="Trames — A portable userspace Linux runtime with pluggable execution engines." width="100%">
</p>

<p align="center">
  <a href="#the-project">The Project</a> ·
  <a href="#products">Products</a> ·
  <a href="#shared-components--standalone-libraries">Shared &amp; Crates</a> ·
  <a href="#get-started">Get Started</a> ·
  <a href="https://github.com/project-trames/.github/blob/main/CONTRIBUTING.md">Contribute</a>
</p>

---

## The Project

**Project Trames** builds a modular, pure-Rust Linux runtime and reusable systems infrastructure—running unmodified `aarch64` and `amd64` Linux binaries across desktops, mobile devices, and OCI containers without booting a separate guest Linux kernel.

Trames decouples Linux OS semantics, instruction execution, and host integration:

* **One Shared Rust Linux Kernel (Hosted & Freestanding Guest)**: Implements Linux syscalls, processes, signals, futexes, virtual memory, VFS, cgroups v2, seccomp BPF, and virtual networking in Rust. The **Hosted** backend runs the kernel directly in the sandbox process; the **Guest** backend links the *exact same* `#![no_std]` kernel into a freestanding VM image over device queues.
* **Pluggable Execution Engines**: Matches each platform with its native execution path—Apple `Hypervisor.framework` (HVF) on macOS, KVM (`aarch64` & `amd64`) on Linux, Windows Hypervisor Platform (WHPX `amd64`) on Windows, Fastmem `aarch64` JIT (`trames-jit-v2`) on non-root Android, and a non-JIT `aarch64` interpreter on iPadOS.
* **Native Host Bridges**: Maps Wayland/Xwayland windows, Vulkan/Zink GPU acceleration (Metal / DXGI / Vulkan), hardware video decode, audio (CoreAudio / WinMM), files, and raw PTYs straight into Linux workloads.
* **Reusable `no_std` Building Blocks**: Core subsystems such as [`bomalloc`](https://github.com/project-trames/bomalloc) and [`trames-tcpip`](https://github.com/project-trames/trames-tcpip) are developed as standalone, zero-dependency Rust libraries usable far beyond Trames.

Because the Linux kernel and core libraries are shared, compatibility fixes and performance gains in `trames-runtime` flow across every product.

---

## Products

| Product | Description | Latest / Status |
| :--- | :--- | :--- |
| [**Trames Mac**](https://github.com/project-trames/trames-mac) | Desktop Linux workspace for Apple Silicon macOS powered by Hosted & Guest HVF, native AppKit/Metal Wayland windows, Vulkan/Zink, CoreAudio, and hardware video decode. | [`v1.5.5`](https://github.com/project-trames/trames-mac/releases/latest) |
| [**Trames Windows**](https://github.com/project-trames/trames-windows) | Native `amd64` Linux workspace for Windows powered by Hosted & Guest WHPX, WinUI 3, native Vulkan/Wayland desktop, and WinMM audio. | [`v0.1.0`](https://github.com/project-trames/trames-windows/releases/latest) |
| [**Trames Linux**](https://github.com/project-trames/trames-linux) | Linux host workspace using Hosted & Guest KVM (`aarch64` & `amd64`) for headless workloads, desktop windows, and Vulkan compute. | [`v0.1.0`](https://github.com/project-trames/trames-linux/releases/latest) |
| [**Trames iPad**](https://github.com/project-trames/trames-ipad) | Local Linux terminal and graphical workspace for iPadOS powered by a non-JIT `aarch64` interpreter. | [`v1.7.0`](https://github.com/project-trames/trames-ipad/releases/latest) |
| [**Trames Android**](https://github.com/project-trames/trames-android) | Non-root Linux workspace for Android powered by the shared runtime and Fastmem `aarch64` JIT (`trames-jit-v2`). | [`v0.2.5`](https://github.com/project-trames/trames-android/releases/latest) |
| [**trames-run**](https://github.com/project-trames/trames-run) | Rootless OCI v1.2 container runtime for Linux (`amd64` & `aarch64`) bundling Hosted & Guest KVM in one static musl binary, with Docker & Podman entry points. | [`v0.1.0`](https://github.com/project-trames/trames-run/releases/latest) *(experimental)* |
| **Tramix** | A standalone operating system powered by Trames, using Linux for underlying hardware drivers. | Concept |

---

## Shared Components & Standalone Libraries

Core subsystems are structured as modular repositories—including standalone `no_std` crates published to crates.io:

| Component | Responsibility | Latest / Status |
| :--- | :--- | :--- |
| [**trames-runtime**](https://github.com/project-trames/trames-runtime) | Shared pure-Rust Linux kernel (`aarch64` & `amd64`) for both Hosted userspace and freestanding Guest VMs: syscalls, memory, VFS, networking, graphics/audio/video bridges, interpreter, and `trames-jit-v2`. | Active |
| [**bomalloc**](https://github.com/project-trames/bomalloc) | Ownership-aware concurrent memory allocator in pure Rust: zero-dependency `#![no_std]` core (`bomalloc-core`), drop-in `#[global_allocator]` (`bomalloc`), and C ABI (`bomalloc-ffi`). | [`v0.4.1`](https://github.com/project-trames/bomalloc/releases/latest) · [crates.io](https://crates.io/crates/bomalloc) |
| [**trames-tcpip**](https://github.com/project-trames/trames-tcpip) | Caller-driven, zero-dependency `#![no_std]` TCP/IP stack in `#![forbid(unsafe_code)]` Rust (`trames-tcpip-wire` & `trames-tcpip-core`) for virtual networks, TUN gateways, and freestanding kernels. | [`v0.1.1`](https://crates.io/crates/trames-tcpip-core) · [crates.io](https://crates.io/crates/trames-tcpip-core) |
| [**trames-cli**](https://github.com/project-trames/trames-cli) | Shared host CLI, raw PTY management, and framed session/exec IPC clients. | Active |
| **CPU Engine** | Standalone packaging of the pluggable execution, interpreter, and JIT libraries. | Planned |

---

## Get Started

* **Desktop, Mobile & Container Runtimes**:
  * [**Trames Mac**](https://github.com/project-trames/trames-mac#readme) — Apple Silicon macOS Linux workspace (HVF + Metal/Vulkan).
  * [**Trames Windows**](https://github.com/project-trames/trames-windows#readme) — Windows `amd64` Linux workspace (WHPX + WinUI 3 + Vulkan).
  * [**Trames Linux**](https://github.com/project-trames/trames-linux#readme) — Linux `aarch64` & `amd64` KVM workspace and Vulkan compute.
  * [**Trames iPad**](https://github.com/project-trames/trames-ipad#readme) — iPadOS local terminal and graphical Linux (non-JIT interpreter).
  * [**Trames Android**](https://github.com/project-trames/trames-android#readme) — non-root Android Linux workspace (`aarch64` JIT v2).
  * [**trames-run**](https://github.com/project-trames/trames-run#readme) — rootless OCI v1.2 container runtime on Linux KVM (Hosted & Guest).

* **Standalone Rust Crates**:
  * [**bomalloc**](https://github.com/project-trames/bomalloc#readme) — concurrent `#![no_std]` & hosted memory allocator (`cargo add bomalloc`).
  * [**trames-tcpip**](https://github.com/project-trames/trames-tcpip#readme) — caller-driven `#![no_std]` safe Rust TCP/IP stack (`cargo add trames-tcpip-core`).

* **Architecture & Contributing**:
  * Explore the [Runtime Overview](https://github.com/project-trames/trames-runtime#readme) for syscall, virtual memory, execution engine, and networking internals.
  * Bug reports, reproduction cases, and patches are welcome—see [CONTRIBUTING.md](https://github.com/project-trames/.github/blob/main/CONTRIBUTING.md) and our [AI Agent Consent (ARCP)](https://github.com/project-trames/.github/blob/main/AGENT-CONSENT.md) policy.
