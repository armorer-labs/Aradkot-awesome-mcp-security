# Awesome MCP Security [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

> A curated list of resources for securing [Model Context Protocol](https://modelcontextprotocol.io) servers, clients, and agents — specifications, research, tooling, and defensive guides.

**Defensive focus.** This list collects material that helps you *protect* MCP deployments. It does not host or link exploit payloads or attack tooling intended against systems you don't own.

Maintained by [MCP Defense](https://defensemcp.com). Contributions welcome — see [Contributing](#contributing).

## Contents

- [Start Here](#start-here)
- [Specifications & Standards](#specifications--standards)
- [Defensive Guides (defensemcp.com pillars)](#defensive-guides-defensemcpcom-pillars)
- [Research & Papers](#research--papers)
- [Tools](#tools)
- [Threat Models & Matrices](#threat-models--matrices)
- [Compliance & Governance](#compliance--governance)
- [Talks & Videos](#talks--videos)
- [Newsletters & Blogs](#newsletters--blogs)
- [Contributing](#contributing)

## Start Here

New to MCP security? Read in this order:

1. [MCP Security Best Practices](https://defensemcp.com/mcp-security-best-practices) — the baseline every deployment should meet.
2. [MCP Vulnerabilities](https://defensemcp.com/mcp-vulnerabilities) — the failure modes, with examples.
3. [MCP Threat Matrix](https://defensemcp.com/mcp-threat-matrix) — attacker tactics mapped to detections and mitigations.
4. Run [mcp-security-scanner](https://github.com/Aradkot/mcp-security-scanner) against your own config.

## Specifications & Standards

- [MCP Authorization Spec (2025-06-18)](https://modelcontextprotocol.io/specification/2025-06-18/basic/authorization) — OAuth 2.1, audience binding, confused-deputy and token-passthrough rules. The normative source.
- [MCP Security Best Practices (spec)](https://modelcontextprotocol.io/specification/2025-06-18/basic/security_best_practices) — token passthrough, confused deputy, session hygiene.
- [OAuth 2.1 (draft-ietf-oauth-v2-1)](https://datatracker.ietf.org/doc/html/draft-ietf-oauth-v2-1-13) — the auth model MCP builds on.
- [RFC 8707 — Resource Indicators for OAuth 2.0](https://www.rfc-editor.org/rfc/rfc8707.html) — token audience binding.
- [RFC 9728 — OAuth 2.0 Protected Resource Metadata](https://datatracker.ietf.org/doc/html/rfc9728) — how servers advertise their auth server.
- [RFC 9068 — JWT Profile for Access Tokens](https://www.rfc-editor.org/rfc/rfc9068.html) — the `aud` claim used for audience validation.
- [RFC 7591 — Dynamic Client Registration](https://datatracker.ietf.org/doc/html/rfc7591).

## Defensive Guides (defensemcp.com pillars)

The MCP Defense knowledge base, organized around the five security pillars: **Identity & Access**, **Network & Runtime**, **Data Controls**, **Model Safety**, and **Observability & IR**.

- [MCP Security Best Practices](https://defensemcp.com/mcp-security-best-practices) — authentication, least privilege, token handling, transport security.
- [MCP Vulnerabilities](https://defensemcp.com/mcp-vulnerabilities) — tool poisoning, confused deputy, secrets-in-config, supply chain, token passthrough.
- [MCP Prompt-Injection Defense](https://defensemcp.com/mcp-prompt-injection-defense) — direct vs. indirect injection, cross-tool exfiltration, content isolation.
- [MCP Compliance](https://defensemcp.com/mcp-compliance) — audit logging, evidence, data controls, governance baselines.
- [MCP Guardrails](https://defensemcp.com/mcp-guardrails) — runtime input/output filtering, human-in-the-loop, egress allowlists.
- [MCP Threat Matrix](https://defensemcp.com/mcp-threat-matrix) — ATT&CK-style tactics → detection → mitigation.

## Research & Papers

- Prompt Injection (Greshake et al.) — "Not what you've signed up for: Compromising Real-World LLM-Integrated Applications with Indirect Prompt Injection." Foundational for MCP-T03.
- OWASP Top 10 for LLM Applications — LLM01 Prompt Injection, LLM06 Excessive Agency, LLM08 (tooling) map directly onto MCP risks. <https://genai.owasp.org>
- Confused-deputy and token-passthrough analyses referenced in the MCP spec's Security Considerations.
- Tool-poisoning and "rug-pull" tool-definition drift writeups from the MCP security research community.

> Add a paper via PR with a one-line note on which MCP threat it informs.

## Tools

Defensive / auditing tooling:

- [mcp-security-scanner](https://github.com/Aradkot/mcp-security-scanner) — static + light live-probe auditor for MCP configs and endpoints (this list's companion).
- [Armorer Guard](https://github.com/ArmorerLabs/Armorer-Guard) — local Rust scanner and MCP proxy for runtime prompt-injection, credential-leakage, exfiltration, and risky tool-call detection before execution.
- Secret scanners usable on MCP configs: gitleaks, trufflehog, detect-secrets.
- SARIF-aware code scanning (GitHub Advanced Security) to surface scanner output in PRs.
- Guardrail / policy layers for runtime injection defense (see [MCP Guardrails](https://defensemcp.com/mcp-guardrails)).

> Tooling entries must be defensive. Attack frameworks are out of scope for this list.

## Threat Models & Matrices

- [MCP Threat Matrix](https://defensemcp.com/mcp-threat-matrix) — the maintained matrix this list aligns to.
- [MITRE ATLAS](https://atlas.mitre.org) — adversarial ML tactics; useful framing for agent threats.
- [MITRE ATT&CK](https://attack.mitre.org) — the tactic taxonomy the MCP matrix mirrors.

## Compliance & Governance

- [MCP Compliance](https://defensemcp.com/mcp-compliance) — audit logging and evidence patterns for MCP.
- NIST AI Risk Management Framework — governance scaffolding for agentic systems.
- OWASP LLM Security & Governance Checklist.

## Talks & Videos

- Conference talks on MCP tool poisoning, indirect prompt injection, and agent exfiltration (community-curated).
- MCP Defense walkthroughs and webinars — linked from <https://defensemcp.com>.

> Add a talk via PR with speaker, venue/year, and the threat(s) it covers.

## Newsletters & Blogs

- [MCP Defense Blog](https://defensemcp.com) — deep dives mapped to the pillar pages above.
- Vendor and independent security blogs covering MCP and agentic AI (curated, no marketing-only posts).

## Contributing

PRs welcome. Please keep entries:

- **Defensive** — protection, detection, hardening, governance. No exploit payloads or attack tooling against systems you don't own.
- **Specific** — one line on *what* it is and *which MCP threat* it addresses.
- **Live & relevant** — working links, MCP-related, not pure marketing.

See [`CONTRIBUTING.md`](./CONTRIBUTING.md). By contributing you agree to the [MIT License](./LICENSE).

---

Maintained by [MCP Defense](https://defensemcp.com) · Companion tool: [mcp-security-scanner](https://github.com/Aradkot/mcp-security-scanner)
