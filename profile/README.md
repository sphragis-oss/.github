<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/sphragis-oss/.github/main/assets/banner.svg">
  <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/sphragis-oss/.github/main/assets/banner.svg">
  <img alt="sphragis-oss" src="https://raw.githubusercontent.com/sphragis-oss/.github/main/assets/banner.svg" width="100%">
</picture>

<br/>

<p align="center">
  <strong>Open source tools you actually control.</strong>
</p>

<p align="center">
  <a href="https://sphragis.eu"><img src="https://img.shields.io/badge/website-sphragis.eu-111111?style=flat-square" alt="Website"></a>
  <a href="https://github.com/sphragis-oss/sphragis/blob/main/LICENSE"><img src="https://img.shields.io/badge/ethos-no_SaaS_in_the_data_path-d92b21?style=flat-square" alt="No SaaS in the data path"></a>
</p>

---

**sphragis-oss** builds self-hosted, trust-first software: nothing leaves your machine and no code runs unless you explicitly allow it. Every project carries an ancient Greek name for the thing it actually is: the seal, the chorus leader, the board.

## Projects

### [sphragis](https://github.com/sphragis-oss/sphragis) · σφραγίς, the seal

<a href="https://github.com/sphragis-oss/sphragis/releases"><img src="https://img.shields.io/github/v/release/sphragis-oss/sphragis?include_prereleases&style=flat-square&color=d92b21&label=release" alt="Release"></a>
<a href="https://github.com/sphragis-oss/sphragis/blob/main/LICENSE"><img src="https://img.shields.io/github/license/sphragis-oss/sphragis?style=flat-square&color=d92b21" alt="License"></a>
<a href="https://goreportcard.com/report/github.com/sphragis-oss/sphragis"><img src="https://goreportcard.com/badge/github.com/sphragis-oss/sphragis?style=flat-square" alt="Go Report Card"></a>

The **EU AI Act compliance gateway**: a single Go binary that sits between your apps and any OpenAI- or Anthropic-compatible LLM, with first-class support for **Claude Code**. It strips personal data out of every request *before* it leaves your network and writes a tamper-evident, hash-chained audit log. If the audit write fails, the call is not forwarded. The seal pressed into wax proved a document untampered; that is exactly what `sphragis verify` does.

```bash
# point any client at the gateway; PII is tokenized before it leaves the machine
export SPHRAGIS_UPSTREAM_BASE_URL=https://api.anthropic.com
sphragis serve                                  # listens on :8787

export ANTHROPIC_BASE_URL=http://localhost:8787 # Claude Code now runs through it

# later: prove the audit log was never altered
sphragis verify ~/.sphragis/audit.jsonl
# OK: 42 records, chain intact
```

### [choragos](https://github.com/sphragis-oss/choragos) · χορηγός, the chorus leader

<a href="https://github.com/sphragis-oss/choragos/releases"><img src="https://img.shields.io/github/v/release/sphragis-oss/choragos?include_prereleases&style=flat-square&color=d92b21&label=release" alt="Release"></a>
<a href="https://github.com/sphragis-oss/choragos/blob/main/LICENSE"><img src="https://img.shields.io/github/license/sphragis-oss/choragos?style=flat-square&color=d92b21" alt="License"></a>

A **secure multi-agent coding orchestrator**. Choragos runs a team of AI coding agents in its own TUI with PTY panes and routes every agent's LLM traffic through sphragis, so the whole chorus gets local PII redaction and a tamper-evident audit trail by construction. The choragos led and funded the chorus; here it leads a chorus of agents.

### [pinax](https://github.com/sphragis-oss/pinax) · πίναξ, the board

<a href="https://github.com/sphragis-oss/pinax/releases"><img src="https://img.shields.io/github/v/release/sphragis-oss/pinax?style=flat-square&color=d92b21&label=release" alt="Release"></a>
<a href="https://github.com/sphragis-oss/pinax/blob/main/LICENSE"><img src="https://img.shields.io/github/license/sphragis-oss/pinax?style=flat-square&color=d92b21" alt="License"></a>

A **config-driven, LLM-buildable dashboard framework for Obsidian**: tables, kanban boards, heatmaps, stats and forms on top of the notes you already have, all from a single `profile.json`. Trust is a per-profile boundary: web embeds, command buttons, note writing and custom widget code are separate toggles, all off by default, and an imported profile never inherits trust you granted another. Ready-made dashboards live in [pinax-profiles](https://github.com/sphragis-oss/pinax-profiles).

## Repositories

| Repository | Description |
|------------|-------------|
| [`sphragis`](https://github.com/sphragis-oss/sphragis) | Core gateway: proxy, PII/secret redaction, hash-chained audit log, `verify` and `anchor` |
| [`choragos`](https://github.com/sphragis-oss/choragos) | Multi-agent coding orchestrator with enforced compliance routing through sphragis |
| [`pinax`](https://github.com/sphragis-oss/pinax) | Dashboard framework for Obsidian: live, trust-gated, built from one `profile.json` |
| [`pinax-profiles`](https://github.com/sphragis-oss/pinax-profiles) | Community dashboard profiles for pinax, zero trust on import |
| [`homebrew-sphragis`](https://github.com/sphragis-oss/homebrew-sphragis) | Homebrew tap for installing the `sphragis` CLI on macOS |

<br/>

<p align="center">
  <sub>
    <a href="https://sphragis.eu">sphragis.eu</a> · open source · built in the open
  </sub>
</p>
