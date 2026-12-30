# Aegentis — AI Agent Security & Governance Layer

**Founder / Lead:** Ahmad Raza  
**Stage:** Early-stage / Validation & Prototype (MENA/SWANA Responsible Tech & AI Applicant)

Aegentis sits between AI agents and their external tools (email, databases, APIs, and business apps) to prevent prompt injection, unauthorized tool calls, and accidental data leakage.

## Core Loop: Test · Enforce · Prove
- **Test (Pre-release):** Run repeatable attack scenarios in CI/CD and fail the build if an unsafe action succeeds.
- **Enforce (Runtime):** Route tool calls through a gateway (MCP proxy) with identity checks, trust labels, policy rules, injection/intent signals, and `ALLOW` / `BLOCK` / `ASK HUMAN` decisions (fail-closed).
- **Prove (Audit & Reporting):** Generate tamper-evident logs, alerts, and client-ready reports covering attack success rate, false blocks, and added latency.

## Multilingual Safety Focus
Includes evaluation scenarios across **English, Urdu, and Roman Urdu** to address real-world prompt injection and tool misuse in regional and global deployments.

## Planned Architecture
- **Gateway & Policy Engine:** Python, FastAPI, MCP SDK, fail-closed rule evaluation
- **AI Risk Signals:** Prompt-injection detection (e.g., DeBERTa-v3 baseline) and intent checks
- **Storage & UI:** PostgreSQL audit/approval store, React approval & reporting dashboard
- **Delivery:** Docker, Docker Compose, GitHub Actions security gate

## Validation & Status
- Currently in desk research, architecture design, and stakeholder interview planning (targeting software houses and AI teams for controlled staging pilots).
- Full source code and benchmarks will be published progressively as milestones complete.
