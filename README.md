<p align="center">
  <a href="https://www.vonbrubeck.com">
    <img src="./assets/vonbrubeck-github-readme-banner.png" alt="VonBrubeck" width="650">
  </a>
</p>

# Ryan Brubeck

AI security researcher and agentic security engineer. I find and disclose vulnerabilities in MCP servers, AI agents, and LLM application infrastructure, and I build the agent harnesses I do that research with.

**Focus:** MCP security · AI agent security · LLM application security · offensive security · vulnerability research · secure code review · AI red teaming · coordinated disclosure

**Open to** security research, application security, and AI security engineering roles, and to scoped source-code audits. Reach me through [vonbrubeck.com/contact](https://www.vonbrubeck.com/contact) or [LinkedIn](https://linkedin.com/in/brubeckr).

[Personal work portfolio](https://www.vonbrubeck.com/work) · [Download my cybersecurity resume](./Ryan_Brubeck_Resume_Cybersecurity_2026.pdf) · [Selected High and Critical findings](https://www.vonbrubeck.com/research) · [Bug write-ups](https://www.vonbrubeck.com/writeups)

## Security research

- **57 externally validated findings** in a conservative evidence-gated ledger. Severity is recorded per finding; I do not combine the ledger's High, High-ish, and Medium-High categories into one High/Critical total.
- **18 directly attributable public records** across vendor advisories, security bulletins, releases, and maintainer-confirmed issues. The validated-findings and public-credit totals measure different things.
- **AWS:** Publicly credited by AWS for a PostgreSQL MCP read-only enforcement bypass leading to OS command execution under specific elevated database-role prerequisites. AWS rates it Important; the linked GitHub advisory rates it Critical. [AWS-2026-104](https://aws.amazon.com/security/security-bulletins/2026-104-aws/) / [GHSA-fph8-pg5w-78fv](https://github.com/awslabs/mcp/security/advisories/GHSA-fph8-pg5w-78fv) / CVE-2026-87911.
- **IBM MCP Context Forge:** Publicly credited for a [RestrictedPython sandbox escape](https://github.com/IBM/mcp-context-forge/security/advisories/GHSA-xm98-3vcf-fph7), rated Critical for HTTP exposure and High for stdio. The project added [regression coverage](https://github.com/IBM/mcp-context-forge/compare/v1.0.1...v1.0.2). A second [published SSRF advisory](https://github.com/IBM/mcp-context-forge/security/advisories/GHSA-c7vv-9h9c-fvj4) credits me; its update narrows the claim: the REST tool path was not exploitable as filed, while Gateway/A2A paths were source-evident but not runtime-validated in that update.

- **Newer High and Critical records**, listed with sources at [vonbrubeck.com/research](https://www.vonbrubeck.com/research): Google MCP Toolbox for Databases path traversal ([CVE-2026-11720](https://www.cve.org/CVERecord?id=CVE-2026-11720), Critical), Langroid SQLChatAgent blocklist bypass ([GHSA-6xc5-4r68-67fc](https://github.com/advisories/GHSA-6xc5-4r68-67fc) / CVE-2026-54760, Critical), Windows-MCP unauthenticated PowerShell control over HTTP transports ([GHSA-vrxg-gm77-7q5g](https://github.com/advisories/GHSA-vrxg-gm77-7q5g) / CVE-2026-48989, High), and Uni-CLI browser-originated localhost requests ([GHSA-v3f4-w7r7-v3hm](https://github.com/advisories/GHSA-v3f4-w7r7-v3hm), High).

I count a result only after a maintainer, platform, published advisory, fix, or case trail validates it. Scanner output and unconfirmed submissions are not counted as wins.

## Agentic security engineering

- **Custom offensive-security harness.** I built and run a custom offsec harness for agentic security engineering and vulnerability discovery. Coding agents work in staged, evidence-gated steps on dedicated Linux hosts around the clock, under a script supervisor rather than a model. Candidate findings are reviewed by a separate session on a different model family, proofs are re-run offline with a negative control, and code citations are checked mechanically. Nothing is submitted without me.
- **Coding agents every day.** I have worked with Claude Code and the Codex CLI daily since early 2026, across three machines, including multi-agent orchestration, subagents, custom skills, hooks, and MCP servers.
- **Evals.** I run regular evals on my own agent workflows to track drift, token usage, and efficiency per token and per unit of time. Answer keys are computed by script before the model answers, and judgment calls go to a blinded judge from a different model family.
- **Operations.** Context budgeting and session rotation, model routing across providers, quota and spend guards, refusal detection, and isolated review environments for untrusted code.

**Tools I use daily:** Claude Code, Codex CLI, MCP (stdio and HTTP transports), Python, Bash, TypeScript/Node.js, Linux, tmux, systemd timers, SSH, Tailscale, Docker, QEMU, bubblewrap, git and the GitHub CLI, ripgrep, jq, Semgrep, Gitleaks, Slither, Aderyn, Foundry, nmap, Lynis, Chrome DevTools Protocol, Next.js, Prisma, SQLite, PostgreSQL.

## Publicly attributable security work

These records directly name Ryan, `dodge1218`, or vonbrubeck as reporter, finder, issue author, or coordinated-disclosure contributor:

- [AWS Security Bulletin AWS-2026-104](https://aws.amazon.com/security/security-bulletins/2026-104-aws/) / [GHSA-fph8-pg5w-78fv](https://github.com/awslabs/mcp/security/advisories/GHSA-fph8-pg5w-78fv) / CVE-2026-87911 — PostgreSQL MCP read-only enforcement bypass leading to OS command execution under specific elevated database-role prerequisites
- [GHSA-jj4w-pfgv-4mrm](https://github.com/obot-platform/obot/security/advisories/GHSA-jj4w-pfgv-4mrm) — Obot Docker quickstart mapped reachable unauthenticated users to Owner/Admin capabilities
- [GHSA-vj7q-gjh5-988w](https://github.com/advisories/GHSA-vj7q-gjh5-988w) — MCP Python SDK WebSocket Host/Origin validation
- [GHSA-rjr6-rcgv-9m7m](https://github.com/advisories/GHSA-rjr6-rcgv-9m7m) — MCP Ruby SDK DNS-rebinding and Host/Origin protection
- [GHSA-5h93-6whr-6q8j](https://github.com/advisories/GHSA-5h93-6whr-6q8j) — MCP Python SDK cross-origin redirect forwarding of custom headers and request bodies
- [GHSA-q3h7-gpc9-2rxc](https://github.com/SigNoz/signoz/security/advisories/GHSA-q3h7-gpc9-2rxc) — SigNoz Querybuilder SQL injection through telemetry key names
- [GHSA-m2jq-w2wv-43fh](https://github.com/rmaher001/z2m-mcp/security/advisories/GHSA-m2jq-w2wv-43fh) — unauthenticated Zigbee2MQTT MCP control on reachable SSE deployments
- [GHSA-j7h9-2jh7-g967](https://github.com/advisories/GHSA-j7h9-2jh7-g967) — MCP SSH Tool path-policy bypass and bearer-token comparison weakness
- [GHSA-hwpp-h97w-2h3j](https://github.com/advisories/GHSA-hwpp-h97w-2h3j) — Repomix local-file secret-scanning bypass
- [GHSA-f3jg-756w-gm35](https://github.com/advisories/GHSA-f3jg-756w-gm35) — Gryph sensitive tool-payload storage
- [Heimdall MCP v0.2.1](https://github.com/sarva-20/heimdall-mcp/releases/tag/v0.2.1) — command-injection remediation and public release credit
- [mcp-shell issue #13](https://github.com/sonirico/mcp-shell/issues/13) — execution-security finding cluster fixed in v0.6.0; counted as one root cause
- [Termux MCP issue #2](https://github.com/termuxgpt/termux-mcp/issues/2) — default external bind and unauthenticated command surface
- [x64dbg MCP v1.0.8](https://github.com/SetsunaYukiOvO/x64dbg-mcp/releases/tag/v1.0.8) — browser-originated local MCP security flaw and shipped hardening
- [DeepCode issue #128](https://github.com/HKUDS/DeepCode/issues/128) — unsafe shell execution in MCP command tools leading to sandbox hardening
- [MariaDB MCP issue #55](https://github.com/MariaDB/mcp/issues/55) / [fix commit](https://github.com/MariaDB/mcp/commit/64876fb1a4cb81bf51564c46eb60401097c067cc) — sensitive `SHOW` variants bypassed the intended read-only policy
- [IBM GHSA-xm98-3vcf-fph7](https://github.com/IBM/mcp-context-forge/security/advisories/GHSA-xm98-3vcf-fph7) — RestrictedPython sandbox escape in `python_sandbox_server`; HTTP exposure rated Critical, stdio rated High
- [IBM GHSA-c7vv-9h9c-fvj4](https://github.com/IBM/mcp-context-forge/security/advisories/GHSA-c7vv-9h9c-fvj4) — SSRF via outbound redirects; advisory update records a withdrawn REST-path claim and limits remaining paths as described above

Private, unpublished, uncredited, identity-ambiguous, and disputed-attribution records are intentionally excluded from this public-credit list.

## Research practice

My reports use pinned-source review, non-destructive proof-of-concept transcripts, negative controls, adversarial falsification, private-route-first disclosure, and patch verification. The goal is a report a maintainer can reproduce, fix, and safely publish—not a scanner-generated claim.

Current research areas include MCP and agent/tool trust boundaries, server-side authentication, SSRF and redirect controls, unsafe command execution, sandbox escapes, authorization failures, path traversal, and insecure deployment defaults.

## Public projects

- [Agent Surface Map](https://github.com/dodge1218/agent-surface-map) — local-first install-risk scanner for MCP servers, skills, plugins, and coding-agent tools; CLI and MCP server, with a top-ten AI tool security review checklist
- [ProofTicket](https://github.com/dodge1218/pt) — structured handoffs, human approvals, and proof-of-work receipts for human and AI coworkers (Next.js, Prisma, MCP adapter)
- [zen](https://github.com/dodge1218/zen) — CPU and RAM audit and cleanup for AI-agent workflows
- [PromptLens](https://github.com/dodge1218/promptlens) — local-first AI usage analytics for exported conversations
- [task-rag-mcp](https://github.com/dodge1218/task-rag-mcp) — local MCP retrieval for task instructions and project memory
- [Breaking Apps Hackathon](https://github.com/dodge1218/breaking-apps-hackathon) — AI-assisted Playwright regression checks
- [VonBrubeck Discovery MCP](https://github.com/dodge1218/vonbrubeck-discovery-mcp) — public discovery interface for VonBrubeck information
- [Agent Surface Demo MCP](https://github.com/dodge1218/agent-surface-demo-mcp) — demonstration MCP repository for Agent Surface Map
- [Skill Naming Standard](https://github.com/dodge1218/skill-naming-standard-sample) — free sample for the Agent Skill Builder Pack
