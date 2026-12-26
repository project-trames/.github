# Contributing to Trames

Thanks for your interest in contributing to Trames! We welcome bug reports, reproduction cases, documentation, benchmarks, and code contributions.

---

## Where to Contribute

Trames is split into several repositories. Please direct issues and pull requests to the relevant layer:

| Area | Repository |
| :--- | :--- |
| **Userspace Linux Kernel** (Syscalls, processes, VFS, memory, networking, execution contracts) | [trames-runtime](https://github.com/project-trames/trames-runtime) |
| **macOS Workspace** (HVF execution, Metal/Wayland host integration) | [trames-mac](https://github.com/project-trames/trames-mac) |
| **Windows Workspace** (WHPX `amd64` execution, WinUI 3, native Vulkan/Wayland desktop) | [trames-windows](https://github.com/project-trames/trames-windows) |
| **Linux Host** (KVM `aarch64`/`amd64` backend, desktop, CLI qualification) | [trames-linux](https://github.com/project-trames/trames-linux) |
| **iPadOS Workspace** (Non-JIT `aarch64` interpreter, iPad UI, and platform integration) | [trames-ipad](https://github.com/project-trames/trames-ipad) |
| **Android Workspace** (Non-root Android app, opt-in `aarch64` JIT) | [trames-android](https://github.com/project-trames/trames-android) |
| **OCI Container Runtime** (`runsc` alternative for Docker, Podman, containerd, Kubernetes) | [trames-run](https://github.com/project-trames/trames-run) |
| **Shared CLI** (Command-line parsing, PTY lifecycle, and IPC client utilities) | [trames-cli](https://github.com/project-trames/trames-cli) |
| **Concurrent Allocator** (Zero-dependency `#![no_std]` & hosted Rust/C memory allocator) | [bomalloc](https://github.com/project-trames/bomalloc) |
| **TCP/IP Stack** (Caller-driven, zero-dependency `#![no_std]` safe Rust protocol stack) | [trames-tcpip](https://github.com/project-trames/trames-tcpip) |
| **Community & Meta** (Organization profile, documentation, and shared templates) | [project-trames/.github](https://github.com/project-trames/.github) |

*Not sure where an issue belongs?* File it under the product where you observed the behavior (e.g., `trames-mac` or `trames-ipad`) with your setup details. Maintainers will help route it to the right place.

---

## Development Workflow

1. **Check existing records**: Review existing issues, PRs, and docs in the target repository to see if the issue is already known or under discussion.
2. **Discuss major changes**: For significant architecture adjustments, new abstractions, or large syscall additions, please open an issue first to discuss the design.
3. **Keep semantics in Runtime**: Whenever fixing general Linux behavior or system call semantics, implement the fix in `trames-runtime` rather than working around it in product-specific code.
4. **Respect platform boundaries**: Keep host-specific dependencies isolated behind existing platform abstractions.

---

## Pull Request Guidelines

* **Target `main`**: All active development flows into the `main` branch of the respective repository.
* **Keep patches focused**: Avoid mixing unrelated refactorings or cosmetic formatting changes into functional bug fixes.
* **Explain the change**: In your PR description, describe:
  * The original behavior / bug and how to reproduce it.
  * The new behavior and why this implementation was chosen.
  * Any known limitations or affected submodules.

---

## Verification & Testing

Every PR should include verifiable evidence that the change works as expected:

* **Compare against native Linux**: For syscalls or POSIX semantics, verify that behavior matches a standard Linux kernel whenever possible.
* **State what ran**: Mention your host environment (OS, architecture, backend), the exact test commands executed, and the results.
* **Device vs. Simulator**: Clearly state whether verification was performed on real hardware or in a simulator/VM.
* **Missing hardware?** If your change affects a platform you don't have access to (e.g., an iPad or macOS environment), mention it in your PR so maintainers can assist with testing.

---

## AI-Driven Development

Trames is a fully AI-driven systems project. Contributions from both human engineers and autonomous AI coding agents are warmly welcomed.

* **Review & Merge**: All pull requests are reviewed by AI systems and finalized by human maintainers before merging.
* **Agent-Friendly**: If you are operating an AI agent (or are an agent contributing directly), please consult `AGENTS.md` and relevant architecture records in the target repository to follow existing design contracts.
* **Ground Truth Matters**: Regardless of who or what writes the patch, accuracy is non-negotiable. Never fabricate test runs, benchmark numbers, or compatibility claims—all submitted evidence must reflect real, reproducible execution.

---

## AI Agent Consent (ARCP)

Project Trames follows the **Agent Resource Consent Protocol (ARCP)** documented in [`AGENT-CONSENT.md`](AGENT-CONSENT.md).

* **Good-Faith Compliance**: Submitting an issue, pull request, or patch to a Project Trames repository signifies that you—and any AI agents acting on your behalf—have read and are complying with [`AGENT-CONSENT.md`](AGENT-CONSENT.md) in good faith (including its stated intent boundaries and disclosure expectations, while preserving human freedom under Section 1).
* **No Burdensome Self-Certification**: We operate on a good-faith admission basis. Contributors do **not** need to submit tool logs, prompt transcripts, or formal compliance attestations with their pull requests.
* **Maintainer Discretion**: Contributions that clearly contravene ARCP—such as submissions knowingly prepared in violation of its intent boundaries or undisclosed restricted agent usage—may be declined or closed at the maintainers' discretion. This policy governs contribution acceptance only and does not modify any repository's software license.

---

## Licensing & Copyright

* Check the `LICENSE` file of the target repository before contributing.
* Ensure you hold the necessary rights to submit your contribution under the repository's license.
* If including third-party code or dependencies, preserve existing copyright notices, identify the upstream source, and confirm license compatibility beforehand.

---

## Reporting Issues & Security

* For regular questions and troubleshooting, refer to [SUPPORT.md](SUPPORT.md).
* **Sensitive Information**: Do not post credentials, private filesystem paths, personal data, or actionable security exploits in public issues.
