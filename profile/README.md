<p align="center">
  <img src="https://raw.githubusercontent.com/mask-green/.github/main/assets/org-banner.svg" alt="Mask Green — Fail-Closed AI Systems" width="100%"/>
</p>

We engineer fail-closed sandboxes, deterministic agent harnesses, and low-overhead verification tooling for high-reliability AI development workflows on **Linux** and **macOS**.

---

### Flagship Open-Source Projects

- **[`ai-capsule`](https://github.com/mask-green/ai-capsule)** — 7-layer fail-closed containerized AI devbox, shared-netns kernel `TPROXY` + dual-`nftables` kill-switch architecture, isolated browser launcher, offline Bun CLI symbol-table auditor, and **28/28** workspace hygiene suite for **macOS & Linux**.
- **[`agent-redteam-fixtures`](https://github.com/mask-green/agent-redteam-fixtures)** — 12 canary-instrumented supply-chain & sandbox trap repositories (`git fsmonitor`, symlinks, `1.6 MiB` PNG `zTXt` bombs, EXIF/XMP injections, `.claude/settings.json` / `.mcp.json` hijacks, UID credential harvesting) with a unified CLI & SARIF 2.1.0 evaluator for AI coding agents.
- **[`policy-portability-lab`](https://github.com/mask-green/policy-portability-lab)** — Cross-OS differential equivalence & drift verifier (`macOS Seatbelt` vs `Linux Bubblewrap` vs `Docker` vs `sandbox-runtime`) running 16 hermetic probes to catch `AF_UNIX` VFS-vs-NetNS bypasses, `/tmp -> /private/tmp` firmlink drift, UDP DNS leaks, and `EPERM` vs `ENOENT` existence oracles.

---

### Engineering Principles

- **Deterministic Guards Over Prose:** Enforce network, filesystem, and runtime boundaries via kernel `nftables`, binary wrappers, and structural binary chunk parsers rather than prompt instructions.
- **Zero-Trust Airlocks:** Keep host credentials, historical `.git` remotes, image EXIF/XMP metadata, and local environment overrides physically separated from agent runtimes.
- **Reproducible Minimalism:** Pinned container digests, zero-token offline self-tests (`--network none`), and streaming `age`-encrypted state backups.

---

### Lab & Contact

- **Engineering Channel & Release Notes:** [t.me/maskgr_lab](https://t.me/maskgr_lab)
- **Security & Inquiries:** `maskgrllc@gmail.com`
