# NimadFlow

I build open-source tools that keep a person in control of what an AI agent is allowed to do.

The core idea is **action-bound, one-time human approval**: an agent may carry out a risky action only after a person approves that exact action, and each approval can be used at most once. Anything the agent reads is treated as data, not as an instruction.

## How NimadFlow Intervenes (Architecture & Execution Flow)

NimadFlow sits on the **execution path**, between an AI agent's decision to act and the system that would carry the action out. It does not try to police what the agent thinks or reads. It controls what the agent is allowed to **do**.

```mermaid
flowchart LR
  A["AI Agent Request"] --> Q{"Read / query<br/>or irreversible action?"}
  Q -->|"Read / Query"| P["Pass-through<br/>no friction"]
  Q -->|"Irreversible action<br/>(payment, delete, send, permission change)"| G["NimadFlow Execution Gate<br/>Fail-Closed<br/>Pre-Execution Intercept<br/>Human Passkey Approval<br/>Scope Lock"]
  G -->|"Approved: exact action, one time"| E["Single-Use Scoped Execution"]
  G -->|"No approval, expired, reused,<br/>or out of scope"| B["Blocked: not executed"]
  E --> R["Cryptographic Verification Receipt<br/>approved action vs. executed result"]
```

**Where it intervenes, step by step**

1. **AI agent request.** The agent plans its work and asks to call an external tool.
2. **NimadFlow execution gate (the intervention point, immediately before execution).** The request is intercepted before it reaches the target system. The gate is **fail-closed**: if there is no valid approval, it does not execute. The exact action and its parameters (target, amount, recipient) are fixed and shown to a person, who approves with a **passkey** (for example a fingerprint). The approval is **scope-locked** to that exact action.
3. **Single-use scoped execution.** Only the approved action runs, only once, and only within the approved scope. A reused, expired, or altered request is rejected.
4. **Cryptographic verification receipt.** What was approved and what was actually executed are recorded and can be checked afterwards.

| Path | What happens |
|---|---|
| **Read / Query** (search, read a document, look up data, draft text) | **No friction, pass-through.** Nothing irreversible happens, so the agent keeps working at full speed. |
| **Irreversible actions** (payments and transfers, deletion, permission changes, sending email or messages) | **Intercepted and locked** right before execution until a human approves that exact action. |

**Why an execution-path gate, not only prompt guardrails**

Prompt-only guardrails are instructions inside the model's context. The same context can also carry injected text from web pages, documents, or tool output, so a guardrail can be talked around, and nothing outside the model checks whether the instruction was followed. An execution-path gate does not depend on the model obeying: the action has to pass through the gate before it reaches the target system, and without a valid, matching, unused human approval the gate stays closed. The agent can *ask*; it cannot *execute* on its own.

This describes the control pattern. The kit and reference implementations in these repositories are conformance tests and references, not a security proof.

## agent-control-kit

[**agent-control-kit**](https://github.com/nimadflow/agent-control-kit) is an MIT-licensed conformance kit for human-approval and agent-control checks.

- Current release: [**v0.1.0**](https://github.com/nimadflow/agent-control-kit/releases/tag/v0.1.0)
- Human-approval conformance vectors: **HAP-001..HAP-107**
- One-command self-check: `python3 -I -S scripts/self_check.py` (54 checks)
- A GitHub Actions CI template for running the checks in your own repository

```bash
git clone https://github.com/nimadflow/agent-control-kit
cd agent-control-kit
python3 -I -S scripts/self_check.py
```

## Other repositories

- [action-bound-approval-ref](https://github.com/nimadflow/action-bound-approval-ref): reference implementation of action-bound one-time approval (CoSAI WS4 #401). Not a security proof.
- [releak-action-approval-replication](https://github.com/nimadflow/releak-action-approval-replication): pre-registered simulation of ReLeak and plan-injection attacks against action-bound one-time approval.

## Links

- Verify: <https://www.nimadflow.com/verify>
- About: <https://www.nimadflow.com/about>
- Contact: [sanghyun@nimadflow.com](mailto:sanghyun@nimadflow.com)

Sponsorships support continued development, testing, documentation, and public write-ups of this work. Thank you for helping keep people in charge of what their agents do.
