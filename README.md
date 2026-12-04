# Ethan Kilmer (`Ethan-da-Tech-Wizard`)

**Founder, [Tech Wizards United LLC](https://twu.software)** — building zero-dependency systems tools, AI agent guardrails, Linux security scanners, and interactive web software.

I focus on deterministic, auditable software that runs cleanly without bloated dependency trees—shipping hardened CLI tooling, sandboxed agent infrastructure, and browser-native applications.

---

## What I Build

### 1. AI Agent Infrastructure & Guardrails
Tools for running, coordinating, and gating autonomous coding agents safely in local and team environments.

| Project | Description | Stack |
| --- | --- | --- |
| [TWU_Open_Release](https://github.com/Ethan-da-Tech-Wizard/TWU_Open_Release) | Six-tool safety suite for AI coding agents: secret scanning, write guards, STOP latch, and network/persistence monitors with documented test coverage. | Python (stdlib) |
| [agent-guardrails](https://github.com/Ethan-da-Tech-Wizard/agent-guardrails) | STOP latch, write guards, and secret-scan git hooks for safe agent execution (13 / 57 / 125 tests passing across `stop_latch` / `write_guards` / `secret_scan_suite`). | Python (stdlib) |
| [release-kit](https://github.com/Ethan-da-Tech-Wizard/release-kit) | Scrub private values with placeholders, verify with an independent release gate, and run checks in a sandboxed test runner (236 tests passing). | Python (stdlib) |
| [magi_pact](https://github.com/Ethan-da-Tech-Wizard/magi_pact) | Zero-dependency multi-human & multi-AI agent coordination bus over Git or Syncthing with a local HTTPS Herder GUI, claim locks, and cross-platform CI. | Python (stdlib) |
| [tiny_dancer](https://github.com/Ethan-da-Tech-Wizard/tiny_dancer) | Local autonomous LLM execution harness with native deterministic tools, browser interface, strict output gating, and audit trails. | HTML / JS / Python |
| [karl-offline-lab](https://github.com/Ethan-da-Tech-Wizard/karl-offline-lab) | Offline LLM experimentation studio and desktop workbench for prompt iteration, tree-of-thought branching, local RAG retrieval, and trace analysis. | Python |

---

### 2. Systems, Security & Linux Tooling
Hardened, offline-first utilities for host auditing, malware defense, cgroup isolation, and resilient edge telemetry.

| Project | Description | Stack |
| --- | --- | --- |
| [yara-threat-defense-engine](https://github.com/Ethan-da-Tech-Wizard/yara-threat-defense-engine) | Production offline malware scanning and threat defense engine combining curated YARA rule compilation and ClamAV integration. | Python |
| [linux-privilege-audit-engine](https://github.com/Ethan-da-Tech-Wizard/linux-privilege-audit-engine) | Privileged-execution path auditor across `systemd`, `udev`, `cron`, `sudoers`, and `launchd` (50 tests passing). | Python |
| [wireguard-mesh-syslog](https://github.com/Ethan-da-Tech-Wizard/wireguard-mesh-syslog) | Zero-dependency WireGuard mesh remote syslog receiver for edge node survivability, IP allowlisting, and Lynis `LOGG-2154` compliance. | Python (stdlib) |
| [cgroup-process-sandbox](https://github.com/Ethan-da-Tech-Wizard/cgroup-process-sandbox) | Linux `systemd` cgroup v2 resource governance and namespace isolation wrapper preventing OOM freezes and process signal leakage. | Shell / systemd |
| [edge-log-shipper](https://github.com/Ethan-da-Tech-Wizard/edge-log-shipper) | Zero-dependency edge log streaming daemon with store-and-forward spooling, CWE-117 log injection sanitization, and WireGuard mesh support. | Python (stdlib) |
| [quarantine-sentinel](https://github.com/Ethan-da-Tech-Wizard/quarantine-sentinel) | Zero-dependency offline file security scanner and automated quarantine sentinel for isolating disguised binaries, double extensions, and malicious downloads. | Python (stdlib) |

---

### 3. Math, Schema & Interactive Web Tools
Zero-toolchain browser software, embeddable components, and developer productivity engines.

| Project | Description | Stack |
| --- | --- | --- |
| [EHXTREAM_CALC](https://github.com/Ethan-da-Tech-Wizard/EHXTREAM_CALC) | Dependency-free scientific and graphing calculator built as an embeddable Web Component with a standalone offline build (64 engine tests + 21/21 Playwright browser tests passing). | JavaScript |
| [json_schema_converter](https://github.com/Ethan-da-Tech-Wizard/json_schema_converter) | Generate JSON Schema from JSON, CSV, XML, YAML, and spreadsheets through a Python engine and VS Code extension. | Python |
| [ult](https://github.com/Ethan-da-Tech-Wizard/ult) | Educational browser JRPG using programming challenges, shell commands, SQL, and systems concepts as progression mechanics. | JavaScript |
| [baby_game](https://github.com/Ethan-da-Tech-Wizard/baby_game) | Sensory toddler web playground and keyboard discovery game with 70+ interactive animations, procedural sound synthesis, and Chrome OS touch support. | JavaScript |
| [fortz](https://github.com/Ethan-da-Tech-Wizard/fortz) | Drag-and-drop browser playground for building forts from blankets, pillows, furniture, and lights. | JavaScript |
| [Fashion](https://github.com/Ethan-da-Tech-Wizard/Fashion) | Browser dress-up game with clothing, hair, makeup, and progression, built without a package toolchain. | JavaScript |

---

## Engineering Philosophy

- **Zero-Bloat Standard Library First:** Pure Python and vanilla JS/Web Components where possible—fast, auditable, and $0 runtime dependencies.
- **Adversarial Verification:** Automated release gates, regression tests, and multi-pass review—because a green check is a starting line, not the finish line.
- **AI-Accelerated, Human-Architected:** I design the architecture, specs, and acceptance criteria, direct AI coding agents to accelerate implementation, and personally verify every diff and test suite before shipping.

---

## Connect

- **GitHub:** [github.com/Ethan-da-Tech-Wizard](https://github.com/Ethan-da-Tech-Wizard)
- **Website:** [twu.software](https://twu.software)
- **Email:** ethan@twu.software
