<p align="center">
  <img src="https://raw.githubusercontent.com/project-trames/.github/main/assets/trames-banner.svg" alt="Trames — A portable userspace Linux runtime with pluggable execution engines." width="100%">
</p>

<p align="center">
  <a href="#the-project">The Project</a> ·
  <a href="#products">Products</a> ·
  <a href="#shared-components">Shared Components</a> ·
  <a href="#get-started">Get Started</a> ·
  <a href="https://github.com/project-trames/.github/blob/main/CONTRIBUTING.md">Contribute</a>
</p>

---

## The Project

Trames is a modular userspace Linux runtime written primarily in Rust.

Rather than shipping a monolithic virtual machine with a separate guest Linux kernel, Trames decouples OS semantics, instruction execution, and host integration:

* **Userspace Linux Kernel**: Implements Linux syscalls, virtual processes, memory mapping, filesystems, cgroups, and networking in user space for both `aarch64` and `amd64` guests.
* **Pluggable Execution Engines**: Runs unmodified Linux binaries using the best engine for each host—a non-JIT `aarch64` interpreter on iPadOS, opt-in `aarch64` JIT on Android, Apple `Hypervisor.framework` (HVF) on macOS, KVM (`aarch64` & `amd64`) on Linux, and Windows Hypervisor Platform (WHPX `amd64`) on Windows.
* **Host Adapters**: Bridges graphics (Wayland/Xwayland), GPU acceleration (Vulkan/Metal/DXGI), audio, files, and input directly into the guest.

Because the underlying Linux implementation is shared, compatibility improvements and performance work in `trames-runtime` automatically benefit every platform.

Trames runs unmodified `aarch64` and `amd64` Linux binaries, supporting terminal utilities, graphical desktop workspaces, developer toolchains, and isolated OCI containers.

---

## Products

| Product | Description | Status |
| :--- | :--- | :--- |
| [**Trames Mac**](https://github.com/project-trames/trames-mac) | Desktop Linux workspace for Apple Silicon macOS powered by native HVF execution and Metal/Wayland graphics. | In development |
| [**Trames iPad**](https://github.com/project-trames/trames-ipad) | Local Linux terminal and graphical workspace for iPadOS using a non-JIT `aarch64` interpreter. | In development |
| [**Trames Linux**](https://github.com/project-trames/trames-linux) | Linux host environment using KVM (`aarch64` & `amd64`) for headless workloads, desktop windows, and Vulkan compute. | In development |
| [**Trames Windows**](https://github.com/project-trames/trames-windows) | Native `amd64` Linux workspace for Windows powered by Windows Hypervisor Platform (WHPX), WinUI 3, and Vulkan. | In development |
| [**Trames Android**](https://github.com/project-trames/trames-android) | Non-root Linux workspace for Android hosts using the shared runtime and opt-in `aarch64` JIT. | In development |
| [**trames-run**](https://github.com/project-trames/trames-run) | Standard OCI Runtime (`runsc` alternative) for Docker, Podman, containerd, and Kubernetes powered by KVM and `trames-runtime`. | Architecture ready |
| **Tramix** | A standalone operating system powered by Trames, using Linux for underlying hardware drivers. | Concept |

---

## Shared Components

Core subsystems are structured as reusable libraries:

| Component | Responsibility | Status |
| :--- | :--- | :--- |
| [**trames-runtime**](https://github.com/project-trames/trames-runtime) | The shared userspace Linux kernel (`aarch64` & `amd64`), syscall layer, virtual memory, VFS, networking, graphics bridges, and interpreter/JIT engines. | In development |
| [**trames-cli**](https://github.com/project-trames/trames-cli) | Shared command-line interfaces, raw PTY management, and framed session/exec IPC clients. | In development |
| **Network Stack** | Standalone packaging of the pure-Rust userspace networking stack. | Planned |
| **CPU Engine** | Standalone packaging of the pluggable execution and interpreter/JIT libraries. | Planned |

---

## Get Started

* **Workspaces & Runtimes**:
  * [**Trames Mac**](https://github.com/project-trames/trames-mac#readme) — hardware-accelerated desktop Linux on Apple Silicon macOS (HVF).
  * [**Trames Windows**](https://github.com/project-trames/trames-windows#readme) — native `amd64` Linux workspace on Windows (WHPX + WinUI 3).
  * [**Trames Linux**](https://github.com/project-trames/trames-linux#readme) — KVM-backed `aarch64` & `amd64` execution, desktop, and Vulkan compute on Linux.
  * [**Trames iPad**](https://github.com/project-trames/trames-ipad#readme) — local terminal and graphical Linux on iPadOS (non-JIT interpreter).
  * [**Trames Android**](https://github.com/project-trames/trames-android#readme) — non-root Linux workspace on Android (`aarch64` JIT).
  * [**trames-run**](https://github.com/project-trames/trames-run#readme) — OCI container runtime (`runsc` alternative) on KVM.

* **Architecture**:
  * Read the [Runtime Overview](https://github.com/project-trames/trames-runtime#readme) to see how system calls, virtual memory, execution engines, and networking are implemented.

* **Contributing**:
  * Bug reports, test cases, and patches are welcome. Check out [CONTRIBUTING.md](https://github.com/project-trames/.github/blob/main/CONTRIBUTING.md) to get started.
  * AI agents interacting with Project Trames repositories are requested to follow [AGENT-CONSENT.md](https://github.com/project-trames/.github/blob/main/AGENT-CONSENT.md) (ARCP).
