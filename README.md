# NimadFlow

I build open-source execution gates for AI agents.

Read-only work (search, reading docs, drafting) runs without friction. Irreversible actions (payments, deletions, sending messages, permission changes) stop right before execution until a human approves that exact action once.

## Start here

If you are new to this repo set, start with **[agent-control-kit](https://github.com/nimadflow/agent-control-kit)**. You can run the self-check locally in two lines:

```bash
git clone https://github.com/nimadflow/agent-control-kit && cd agent-control-kit
python3 -I -S scripts/self_check.py
```

It runs 54 checks covering the `HAP-001..HAP-107` human-approval vectors and includes a GitHub Actions template if you want to plug it into CI.

## Reference & experiments

Everything else here supports the main kit:

- **[action-bound-approval-ref](https://github.com/nimadflow/action-bound-approval-ref)** — Reference implementation for CoSAI WS4 RFC #401 (one-time, action-bound approval).
- **[releak-action-approval-replication](https://github.com/nimadflow/releak-action-approval-replication)** — Simulation testing ReLeak and plan-injection attacks against the gate.
- **[nf-sci](https://github.com/nimadflow/nf-sci)** — Small Python research capsule for six fixed admission-policy cases with reproducible JSON receipts.

## Links

- Site & verification: [nimadflow.com/verify](https://www.nimadflow.com/verify) · [nimadflow.com/about](https://www.nimadflow.com/about)
- Contact: sanghyun@nimadflow.com
