# NimadFlow

NimadFlow builds open-source tools for keeping humans in control of AI agents.

The core idea is **action-bound, one-time human approval**: an agent may carry out a risky action only after a person approves that exact action, and each approval can be used at most once. Anything the agent reads is treated as data, not as an instruction.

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
