<p align="center">
  <img src="https://raw.githubusercontent.com/mask-green/.github/main/assets/org-banner.svg" alt="Mask Green — Fail-Closed AI Systems" width="100%"/>
</p>

We engineer fail-closed sandboxes, deterministic agent harnesses, and low-overhead verification tooling for high-reliability AI development workflows on **Linux** and **macOS**.

---

### Flagship Open-Source Projects

- **[`ai-capsule`](https://github.com/mask-green/ai-capsule)** — 7-layer fail-closed containerized AI devbox, shared-netns kernel `TPROXY` + dual-`nftables` kill-switch architecture, isolated browser launcher, offline Bun CLI symbol-table auditor, and **28/28** workspace hygiene suite for **macOS & Linux**.

---

### Engineering Principles

- **Deterministic Guards Over Prose:** Enforce network, filesystem, and runtime boundaries via kernel `nftables`, binary wrappers, and structural binary chunk parsers rather than prompt instructions.
- **Zero-Trust Airlocks:** Keep host credentials, historical `.git` remotes, image EXIF/XMP metadata, and local environment overrides physically separated from agent runtimes.
- **Reproducible Minimalism:** Pinned container digests, zero-token offline self-tests (`--network none`), and streaming `age`-encrypted state backups.

---

### Lab & Contact

- **Engineering Channel & Release Notes:** [t.me/maskgr_lab](https://t.me/maskgr_lab)
- **Security & Inquiries:** `maskgrllc@gmail.com`
