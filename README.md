<p align="center">
  <img src="assets/profile-banner.svg" alt="Ethan Kilmer — software, systems and applied AI" width="100%" />
</p>

<p align="center">
  <a href="https://twu.software"><img src="https://img.shields.io/badge/Website-twu.software-1b7a68?style=flat-square&labelColor=101b2a" alt="Website: twu.software" /></a>
  <a href="https://github.com/Ethan-da-Tech-Wizard/magi_pact"><img src="https://img.shields.io/badge/Flagship-MAGI%20Pact%20v2.1.0-1e6b7b?style=flat-square&labelColor=101b2a" alt="MAGI Pact v2.1.0" /></a>
  <a href="https://github.com/Ethan-da-Tech-Wizard/magi1-room-template/generate"><img src="https://img.shields.io/badge/1--Click%20Template-Use%20MAGI__1%20Template-1a7f5a?style=flat-square&labelColor=101b2a" alt="1-Click Template: Use MAGI_1 Template" /></a>
  <a href="https://github.com/Ethan-da-Tech-Wizard/ethan-cli-kit"><img src="https://img.shields.io/badge/CLI%20Kit-ethan--cli--kit%20v1.0.0-2d5a7b?style=flat-square&labelColor=101b2a" alt="ethan-cli-kit v1.0.0" /></a>
  <img src="https://img.shields.io/badge/Philosophy-Zero--Dependency%20Stdlib%20First-243b4b?style=flat-square&labelColor=101b2a" alt="Zero-Dependency Stdlib First" />
  <img src="https://img.shields.io/badge/License-MIT%20%2F%20Apache--2.0-3b4d61?style=flat-square&labelColor=101b2a" alt="License: MIT / Apache-2.0" />
</p>

Hey — I'm **Ethan Kilmer**, founder of **[Tech Wizards United LLC](https://twu.software)**.

I build zero-dependency tools that keep AI coding agents safe, coordinated, and out of each other's way — plus Linux security & systems utilities. Everything is documented, tested, and built so real people can actually clone and use it in 60 seconds, whether you're a senior engineer auditing agent pipelines or just curious how to keep an AI assistant from wrecking a repo.

---

## Start Here — Flagship Tools

| Project | What it does | Stack / Highlights |
| --- | --- | --- |
| **[magi_pact](https://github.com/Ethan-da-Tech-Wizard/magi_pact)** | Multi-AI & multi-human coordination bus over Git or Syncthing with claim locks, cross-platform CI, and a local HTTPS Herder GUI. | Python (stdlib) · `v2.1.0` |
| **[magi1-room-template](https://github.com/Ethan-da-Tech-Wizard/magi1-room-template)** | Ready-to-use GitHub template for spinning up a live `MAGI_1` multi-AI coordination room in one click. | GitHub Template · [1-Click Generate](https://github.com/Ethan-da-Tech-Wizard/magi1-room-template/generate) |
| **[ethan-cli-kit](https://github.com/Ethan-da-Tech-Wizard/ethan-cli-kit)** | Local LLM broker and hardware-safe CLI toolkit for running everyday agent and terminal workflows cleanly. | Python (stdlib) · `v1.0.0` |
| **[TWU_Open_Release](https://github.com/Ethan-da-Tech-Wizard/TWU_Open_Release)** | Six-tool safety suite for AI coding agents: secret scanning, write guards, STOP latch, and network/persistence monitors. | Python (stdlib) · Tested suite |
| **[ashr](https://github.com/Ethan-da-Tech-Wizard/ashr)** | Phone-in-the-loop approval supervisor for coding agents — approve or block risky commands from your pocket. | Node (zero npm deps) · 218 pass / 219 run |
| **[agent-guardrails](https://github.com/Ethan-da-Tech-Wizard/agent-guardrails)** | STOP latch, write guards, and secret-scan git hooks for safer local agent execution. | Python (stdlib) · 13 / 57 / 125 pass |
| **[release-kit](https://github.com/Ethan-da-Tech-Wizard/release-kit)** | Scrub private values with placeholders, verify with an independent release gate, and run checks in a sandboxed runner. | Python (stdlib) · 236 pass |
| **[git-secret-shield](https://github.com/Ethan-da-Tech-Wizard/git-secret-shield)** | Pattern + entropy secret detection with a pre-commit git hook (experimental; defense-in-depth, not a silver bullet). | Python (stdlib) · 31 pass |
| **[linux-privilege-audit-engine](https://github.com/Ethan-da-Tech-Wizard/linux-privilege-audit-engine)** | Audits privileged-execution paths across `systemd`, `udev`, `cron`, `sudoers`, and `launchd` for actionable leads. | Python · 50 pass |

<sub>Note: Test counts above are each repository's own test suite re-run on a fresh clone (not an independent third-party audit).</sub>

---

<details>
<summary><strong>More AI, Systems &amp; Linux Security Tools</strong> (11 repos — malware defense, sandboxing, mesh logging &amp; local labs)</summary>

<br />

| Project | What it does | Stack |
| --- | --- | --- |
| [yara-threat-defense-engine](https://github.com/Ethan-da-Tech-Wizard/yara-threat-defense-engine) | Offline malware scanning and threat defense engine combining curated YARA rule compilation and ClamAV integration. | Python |
| [twu-public](https://github.com/Ethan-da-Tech-Wizard/twu-public) | 924 sanitized, open-source systems tools: Linux administration, systemd governors, diagnostic harnesses, and local AI workflows. | Python / Shell |
| [relayscrub](https://github.com/Ethan-da-Tech-Wizard/relayscrub) | Offline scrubber for secrets and personal data in agent traffic (122 tests passing). | Python (stdlib) |
| [policy-command-guard](https://github.com/Ethan-da-Tech-Wizard/policy-command-guard) | Allow/deny policy for agent shell commands, tested against attack lists (15 tests passing; not a sandbox). | Python (stdlib) |
| [mbp14-linux-power](https://github.com/Ethan-da-Tech-Wizard/mbp14-linux-power) | Linux CPU energy performance profiles, RAPL energy accounting, and thermal stability governors for MacBook Pro 14 (27 files, hardware-verified). | Shell / systemd |
| [wireguard-mesh-syslog](https://github.com/Ethan-da-Tech-Wizard/wireguard-mesh-syslog) | Zero-dependency WireGuard mesh remote syslog receiver for edge node survivability, IP allowlisting, and Lynis `LOGG-2154` compliance. | Python (stdlib) |
| [cgroup-process-sandbox](https://github.com/Ethan-da-Tech-Wizard/cgroup-process-sandbox) | Linux `systemd` cgroup v2 resource governance and namespace isolation wrapper preventing OOM freezes and signal leakage. | Shell / systemd |
| [edge-log-shipper](https://github.com/Ethan-da-Tech-Wizard/edge-log-shipper) | Zero-dependency edge log streaming daemon with store-and-forward spooling, CWE-117 log injection sanitization, and WireGuard mesh support. | Python (stdlib) |
| [quarantine-sentinel](https://github.com/Ethan-da-Tech-Wizard/quarantine-sentinel) | Zero-dependency offline file security scanner and automated quarantine sentinel for isolating disguised binaries and suspicious downloads. | Python (stdlib) |
| [tiny_dancer](https://github.com/Ethan-da-Tech-Wizard/tiny_dancer) | Local autonomous LLM execution harness with native deterministic tools, browser interface, strict output gating, and audit trails. | HTML / JS / Python |
| [karl-offline-lab](https://github.com/Ethan-da-Tech-Wizard/karl-offline-lab) | Offline LLM experimentation studio and desktop workbench for prompt iteration, tree-of-thought branching, local RAG retrieval, and trace analysis. | Python |

</details>

<details>
<summary><strong>Math, Schema &amp; Interactive Browser Projects</strong> (6 zero-toolchain web &amp; developer tools)</summary>

<br />

| Project | What it does | Stack |
| --- | --- | --- |
| [EHXTREAM_CALC](https://github.com/Ethan-da-Tech-Wizard/EHXTREAM_CALC) | Dependency-free scientific and graphing calculator built as an embeddable Web Component with a standalone offline build (64 engine tests + 21/21 Playwright browser tests passing). | JavaScript |
| [json_schema_converter](https://github.com/Ethan-da-Tech-Wizard/json_schema_converter) | Generate JSON Schema from JSON, CSV, XML, YAML, and spreadsheets through a Python engine and VS Code extension. | Python |
| [ult](https://github.com/Ethan-da-Tech-Wizard/ult) | Educational browser JRPG using programming challenges, shell commands, SQL, and systems concepts as progression mechanics. | JavaScript |
| [baby_game](https://github.com/Ethan-da-Tech-Wizard/baby_game) | Sensory toddler web playground and keyboard discovery game with 70+ interactive animations, procedural sound synthesis, and Chrome OS touch support. | JavaScript |
| [fortz](https://github.com/Ethan-da-Tech-Wizard/fortz) | Drag-and-drop browser playground for building forts from blankets, pillows, furniture, and lights. | JavaScript |
| [Fashion](https://github.com/Ethan-da-Tech-Wizard/Fashion) | Browser dress-up game with clothing, hair, makeup, and progression, built without a package toolchain. | JavaScript |

</details>

<details>
<summary><strong>How I Work &amp; Engineering Philosophy</strong> (honest AI-assistance disclosure)</summary>

<br />

- **Zero External Runtime Dependencies First:** Pure Python standard library and vanilla JS / Web Components wherever possible — fast to clone, easy to audit, and no bloated dependency trees.
- **Adversarial Verification:** Automated release gates, regression tests, and multi-pass review — because a green check is a starting line, not the finish line.
- **AI-Assisted, Human-Architected:** I am the programmer on all of these. I design them, write the specifications and acceptance tests, direct AI coding agents that generate much of the code, review every change, re-run the checks myself, and decide what I am willing to claim. I do not claim I typed it all by hand. When a check turns out to miss something, I fix it and record it. Most of my repositories are prototypes.

</details>

<details>
<summary><strong>Incidents, Recoveries &amp; By the Numbers</strong> (what went wrong and what I fixed)</summary>

<br />

Large projects fail in many small ways. What I care about is noticing quickly, finding the cause, fixing it, and adding a check so it does not come back:

- **A green gate was not enough.** My release gate reported PASS on a staged release; a separate AI review session (not a person outside the project) then found 23 issues the gate could not see, because it only finds what it was told to look for. All 23 were fixed, each with a regression test, and later independent reviews re-checked them (eight review rounds in total, each finding real bugs the previous round missed). That is why [release-kit](https://github.com/Ethan-da-Tech-Wizard/release-kit) states: *"a PASS means nothing known was found, not that the tree is safe."*
- **My own numbers were wrong.** I recomputed every derived figure in my career documents with a script and found 14 that were wrong as written. I retired each one in writing and rebuilt the documents on a ledger where every claim is marked verified, self-reported, dropped, or held.

**By the numbers (dated snapshot — 2026-11-21):**  
Measured on one Mac with a counting script I wrote. AI-assisted; these are volume counts, not pass rates or quality scores:
- Over 700,000 lines of Python (`712,433` physical lines in `1,982` files, not deduplicated, conflict copies excluded) in the top-level `scripts/` folder of my private workspace.
- `18,788` test functions in `1,469` test files across that private workspace (static definition counts, not pass counts).

</details>

---

<p align="center">
  <strong>Contact:</strong> <a href="mailto:ethan@twu.software">ethan@twu.software</a> &nbsp;|&nbsp; <a href="https://twu.software">https://twu.software</a>
</p>
