# Carl Martin Dahl

AI governance, fail-closed decision architecture, and structured problem-solving.

I focus on clarifying what a system is actually allowed to do — under whose
authority, with what evidence, within which egress boundary, and when it must
stop — before technical capability is allowed to act.

I combine governance architecture with hands-on work in Python, OPA Rego, and
Node.js, using frontier AI models across multiple providers as structured peers
for analysis, implementation, and adversarial cross-review rather than decision
authorities.

## Selected Projects

- **[Governance-First Security Architecture (GFSA)](https://github.com/CarlMartinDahl/governance-first-security-architecture)** *(CC BY-SA 4.0)* —
  An independent, documentation-first reference architecture for governing
  sensitive human- and AI-assisted decisions. Includes 5 deterministic
  pre-action policy gates outside the AI (+ Pre-Deployment Regulatory Gate 0),
  typed fail-closed stop states (`STOP_*`), hard "Point of No Return" red lines,
  a zero-dependency offline Python simulator (`100/100 PASS`, `0` adversarial
  `ALLOW` bypasses, in-process `NO_NETWORK` guard), an OPA Rego v1 reference, an
  interactive tabletop CLI, a runnable 2-hour Assessment Worksheet, EU AI Act
  (incl. Art. 27 FRIA) / GDPR / CRA / NIS2 alignment mappings, a 69-second
  visual concept overview, and explicit disclosure of 7 open boundaries
  (`Gap O` + `Gaps P–U`) that policy gates alone cannot solve. Input based on
  GFSA was also submitted to the European Commission / AI Office public
  consultation on the draft Article 27 FRIA template.
- **[Governance Contracts](https://github.com/CarlMartinDahl/governance-contracts)** —
  Contract-first, fail-closed JSON schemas, validators, and tested Node.js seams
  for source-bound human-review workflows ([90-second synthetic demo](https://carlmartindahl.github.io/governance-contracts/)).
- **[AI Collaboration Protocol](https://github.com/CarlMartinDahl/ai-collaboration-protocol)** —
  A 1-page collaboration charter, zero-dependency MCP/CLI preflight tools, and a
  72-run evaluation proof ([project page](https://carlmartindahl.github.io/ai-collaboration-protocol/)).

## Focus

- Agentic AI governance, pre-action policy gates (`OPA Rego`), and fail-closed stop states
- EU AI Act (Art. 5, Art. 14, Art. 27 FRIA), GDPR, CRA, and NIS2 design alignment
- Traceability, blast-radius limits, operational risk, and human accountability
- Contract-first, source-bound foundations for legally sensitive human-review workflows

## Boundaries

These repositories are independent architecture, research, and synthetic
verification work. They do not make legal or evidentiary conclusions, do not
claim security certification, regulatory compliance, or production readiness,
and do not authorize live processing of real personal data or unsupervised
operational deployment.

## Connect

- [LinkedIn](https://www.linkedin.com/in/carlmartindahl/)
