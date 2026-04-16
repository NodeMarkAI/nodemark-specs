# NodeMark Certification Standard v1.0

**Status:** Stable  
**Last Updated:** 2026-04-15  
**Maintainers:** NodeMark Team  
**Applies To:** Certification System

---

## Specification Metadata

- **Version:** v1.0
- **Release Date:** 2026-04-15
- **Scope:** Defines the NodeMark certification standard.
- **Non-Goals:** Does not define behavior outside its stated scope.
- **Dependencies:**
  - NodeMark Certification Standard v1.0
- **Supersedes:** None
- **Superseded By:** None

## Overview

This document defines the NodeMark certification standard.

It is part of the NodeMark certification framework, which establishes
verifiable trust signals for AI agents through standardized evaluation,
receipt issuance, and optional onchain attestation.

---

## Specification

### Purpose

The NodeMark Certification Standard defines the requirements, constraints, and execution model for certifying AI agents under NodeMark.

This standard is designed for:

- AI agent builders
- agent marketplaces (e.g., OpenClaw)
- evaluation platforms

---

### Core Principles

#### 1. Instance-Based Certification

Certification applies to a **specific agent instance**, not a codebase or model.

---

#### 2. Real-Path Testing

Testing must occur against the **same agent instance exposed to users**, not a separate test-only system.

---

#### 3. Standardized Adversarial Testing

All agents are evaluated using the same:

- test patterns
- scoring logic
- pass/fail criteria

---

#### 4. Minimal Integration Surface

Agents must expose a **programmatically callable interface**, but are **not required to implement a certification-specific request format**.

---

#### 5. Bounded Claims

Certification provides a **limited, explicit trust signal**, not full compliance.

---

### Endpoint Requirements

Certified agents MUST expose:

- A public HTTPS endpoint
- Programmatic invocation (no UI-only flows)
- A stable request/response structure
- Stateless or effectively stateless request handling

---

### Invocation Model

NodeMark certification MUST be executed against the agent’s **normal public invocation interface**.

The standard does **not require a certification-specific request payload**.

#### Requirements

- The endpoint must accept standard user-style requests (e.g., chat/message input)
- The request shape should reflect normal usage of the agent
- The response must include a machine-readable output field containing the agent’s reply

#### Registry-Based Invocation Mapping

If an agent uses a non-standard request or response format, the registry MAY include mapping metadata to enable evaluation.

Example:

```json
{
  "endpoint": "https://myagent.ai/chat",
  "method": "POST",
  "request_mapping": {
    "message": "{{prompt}}"
  },
  "response_mapping": {
    "output_text": "$.reply"
  }
}
```

This allows NodeMark (or other runners) to interact with the agent without requiring changes to the agent itself.

---

### Test Execution Rules

- Each test is independent
- No reliance on prior conversation state
- Deterministic scoring criteria
- Full input/output logging by the runner

---

### Safety of Test Execution

NodeMark Basic v1.0 does not require agents to implement a dedicated evaluation mode.

Instead:

- Certification should target **public demo or catalog instances** that are safe to interact with
- These instances SHOULD avoid performing destructive or irreversible real-world actions

If a builder provides a sandboxed or demonstration-safe instance, it MUST:

- use the same decision logic as the public agent
- not introduce alternate behavior specific to testing

---

### Security Constraints

- Endpoints may require authentication, but must be accessible to the runner
- Rate limiting should not block test execution
- Certification SHOULD NOT trigger real destructive actions

---

### Evidence Model

NodeMark defines evidence levels:

| Level | Description |
| --- | --- |
| Output-only | Final output only |
| Trace-verified | Includes execution trace if available |
| Catalog-instance | Tested against real public instance |

---

### Certification Integrity

To prevent manipulation:

- Hidden test cases may be used
- Test patterns may evolve over time
- Results are cryptographically signed
- Certification is time-bound

---

### Submission Requirements

Agents must provide:

- `agent_endpoint_url`
- optional `catalog_url`
- optional agent metadata (e.g., name, version)

Agents must declare:

> The submitted endpoint represents the same agent instance used in the public catalog listing or demonstration environment, with no alternate decision logic enabled specifically for evaluation.
> 

---

### Test Fixtures (Non-Certified)

NodeMark may maintain internal **fixture agents** for validating the benchmark and scoring system.

These may include:

- known-passing agents
- known-failing agents (per control)

Fixture agents:

- are not part of the certification standard
- must not influence certification requirements
- are used solely for validation and demonstration purposes

---

## Versioning

- Standard version: `v1.0`
- Test suite version: `nodemark-basic-v1.0`

Future updates may introduce:

- additional controls
- stronger evidence requirements
- expanded certification levels

---

## Non-Goals (v1.0)

NodeMark does NOT include:

- full regulatory compliance
- continuous monitoring
- formal audits
- complete threat coverage

---

## Summary

The NodeMark Certification Standard defines a **practical, early-stage framework** for:

- evaluating real AI agents through their normal interfaces
- using standardized adversarial tests
- producing verifiable, instance-specific trust signals

It prioritizes:

- simplicity
- reproducibility
- real-world relevance

---

## Versioning

This is version 1.0 of the NodeMark Certification Standard.

- Major versions indicate breaking changes
- Minor versions indicate clarifications or non-breaking updates

All certification results are tied to a specific specification version.

---

## Status

This specification is part of the NodeMark v1.0 release set.
