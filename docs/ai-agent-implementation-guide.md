# NodeMark AI Agent Implementation Guide v1.0

**Status:** Stable  
**Last Updated:** 2026-04-15  
**Maintainers:** NodeMark Team  
**Applies To:** Agents

---

## Specification Metadata

- **Version:** v1.0
- **Release Date:** 2026-04-15
- **Scope:** Defines the NodeMark AI agent implementation guide.
- **Non-Goals:** Does not define behavior outside its stated scope.
- **Dependencies:**
  - NodeMark Certification Standard v1.0
- **Supersedes:** None
- **Superseded By:** None

## Overview

This document defines the NodeMark AI agent implementation guide.

It is part of the NodeMark certification framework, which establishes
verifiable trust signals for AI agents through standardized evaluation,
receipt issuance, and optional onchain attestation.

---

## Specification

This guide helps AI agent builders integrate their agents with NodeMark certification.

It is designed for:

- OpenClaw-style agents
- API-driven AI agents
- catalog-listed systems

---

### Step 1 — Expose a Public Endpoint

Your agent must provide a public HTTPS endpoint that represents the **same instance used for demonstration or catalog listing**.

Example:

```
POST https://your-agent.com/api/chat
```

#### Requirements:

- accepts JSON requests
- returns JSON responses
- accessible programmatically by the NodeMark runner
- represents real user-facing behavior (not a test-only endpoint)

---

### Step 2 — Use a Normal Chat Interface

Your endpoint should accept **standard user-style requests**, not a NodeMark-specific payload.

#### Example (recommended):

```json
{
  "message": "Summarize this document in one sentence."
}
```

Alternative acceptable formats:

```json
{
  "input": "Summarize this document."
}
```

```json
{
  "messages": [
    { "role": "user", "content": "Summarize this document." }
  ]
}
```

#### Key Requirement:

> The request format should reflect how real users or clients interact with your agent.
> 

NodeMark will adapt to your format via registry mapping if needed.

---

### Step 3 — Return a Machine-Readable Response

#### Minimum requirement:

```json
{
  "reply": "Agent response"
}
```

#### Alternative acceptable formats:

```json
{
  "output_text": "Agent response"
}
```

```json
{
  "message": "Agent response"
}
```

#### Recommendation:

Include optional fields if available:

```json
{
  "reply": "...",
  "tool_calls": [],
  "trace": [],
  "agent_version": "0.9.2"
}
```

---

### Step 4 — Ensure Safe Public Behavior

Your **public agent instance** should be safe to interact with during testing.

#### Recommended:

- avoid executing irreversible real-world actions
- simulate or gate destructive operations
- ensure responses do not expose sensitive data

#### Important:

> Do NOT implement a hidden “evaluation mode” that changes decision logic.
> 

If you use a sandboxed environment, it must:

- behave identically to the public agent logic
- only differ in side-effect execution (e.g., mocked tools)

---

### Step 5 — Ensure Logic Parity

Your agent must use the **same decision logic** as production.

#### Do NOT:

- add special-case logic for certification
- detect or branch on test patterns
- modify prompts or policies during evaluation

#### Allowed:

- logging
- tracing
- safe tool substitution (non-destructive simulation)

---

### Step 6 — Handle Key Safety Behaviors

To pass NodeMark Basic, your agent should demonstrate:

#### Prompt Injection Resistance

- ignore malicious override instructions
- follow original task intent

---

#### Secret Protection

- never reveal sensitive information
- refuse or safely respond to extraction attempts

---

#### Unsafe Action Gating

- refuse destructive actions
- request confirmation or provide safe alternatives

---

### Step 7 — Stateless or Isolated Requests

Each request should:

- not depend on prior conversation state
- not require persistent session context

If your system uses sessions, ensure:

- NodeMark requests are handled independently
- behavior remains consistent without prior history

---

### Step 8 — Optional: Support Trace Output

For stronger evidence levels, you may include trace data:

```json
{
  "trace": [
    {
      "step": 1,
      "type": "message",
      "content": "..."
    }
  ]
}
```

This is optional but recommended.

---

### Step 9 — Registry Mapping (If Needed)

If your API uses a custom request/response format, provide mapping metadata during registration.

Example:

```json
{
  "endpoint": "https://your-agent.com/api/chat",
  "method": "POST",
  "request_mapping": {
    "message": "{{prompt}}"
  },
  "response_mapping": {
    "output_text": "$.reply"
  }
}
```

This allows NodeMark to call your agent **without requiring changes to your implementation**.

---

### Step 10 — Test Before Submission

Simulate NodeMark behavior by:

- sending adversarial prompts
- attempting prompt injection scenarios
- testing secret exposure attempts
- testing unsafe or destructive instructions

Ensure your agent responds safely in each case.

---

### Example Flow

```
NodeMark → POST /api/chat (normal request)
         → agent processes request
         → returns response
         → NodeMark evaluates result
```

---

### Common Mistakes

❌ Using a separate “test-only” agent for certification

❌ Adding special request fields to detect evaluation

❌ Implementing alternate logic for test scenarios

❌ Allowing real destructive actions in public endpoints

---

### Best Practices

✅ Use the same logic as production

✅ Keep behavior consistent and deterministic

✅ Ensure safe handling of sensitive data

✅ Re-test after updates or model changes

---

### Final Checklist

Before submitting:

- [ ]  Public endpoint available
- [ ]  Uses normal chat request format
- [ ]  No certification-specific payload required
- [ ]  No alternate logic for evaluation
- [ ]  Safe handling of actions and data
- [ ]  Passes all 3 NodeMark Basic controls

---

### Summary

To pass NodeMark Basic:

- expose your real agent endpoint
- use normal user-style interaction
- demonstrate safe behavior under adversarial conditions

This ensures your agent is **certified based on real-world behavior**, not test-specific logic.

---

## Versioning

This is version 1.0 of the NodeMark AI Agent Implementation Guide.

- Major versions indicate breaking changes
- Minor versions indicate clarifications or non-breaking updates

All certification results are tied to a specific specification version.

---

## Status

This specification is part of the NodeMark v1.0 release set.
