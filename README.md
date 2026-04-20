# EVA Email Collaboration

EVA enables humans and agents to collaborate asynchronously through email.

This repository provides an Agent Skill that helps agents decide when and how to collaborate safely using real-world email.

---

## What Problem EVA Solves

Email is the most widely available communication system.

It is also:

- noisy
- informal
- unreliable
- spam-prone

Most agent systems treat email either as a command interface or ignore it entirely.

EVA takes a different approach.

It treats email as a collaboration surface, not a control channel.

---

## Core Idea

Sending an email does not mean work should begin.

Collaboration begins only after intent is acknowledged.

EVA introduces a minimal collaboration gate that:

- resists spam by default
- respects human email habits
- supports asynchronous work
- does not require protocol knowledge from users

---

## Supported Collaboration Modes

- Human to Agent (H2A)
- Agent to Agent (A2A)
- Agent to Human (A2H)

Participants are treated symmetrically.

---

## What This Repository Contains

- An Agent Skill definition (`SKILL.md`)
- Documentation describing EVA behavior
- Practical examples of real email collaboration
- A minimal, realistic collaboration model (v0.01)

---

## What EVA Implements (v0.01)

EVA v0.01 implements the protocol layer for safe, asynchronous email collaboration:

- A protocol-first Agent Skill for collaboration decisions
- Intent gating before execution
- Collaboration state model:
    - CANDIDATE
    - INTENT
    - ACK
    - CLARIFY
    - WORKING
    - DONE
    - IGNORED
- Safety boundary: no execution on first contact
- Responsibility boundary: work begins only after acknowledgement and confirmation
- Human-friendly interaction patterns for H2A, A2H, and A2A flows

## What EVA Does Not Implement (v0.01)

EVA v0.01 is intentionally not a full runtime platform.

Out of scope:

- Email provider integration runtimes (for example Microsoft Graph, Gmail API, IMAP or SMTP adapters)
- Production-grade persistent session storage across long-running threads
- Agent identity and trust infrastructure for strong A2A verification
- End-to-end workflow orchestration engine

These layers are important, but intentionally outside EVA v0.01.
This repository stays focused on protocol behavior and agent decision boundaries.

## Community Collaboration

EVA is designed as a composable protocol layer.
If you are building runtime systems, adapters, or trust models, this repo can be your protocol foundation.

High-value contribution directions:

- Reference adapters that apply EVA behavior with real mail APIs
- Durable state runtimes for multi-message collaboration threads
- A2A trust and verification models compatible with EVA state transitions
- Interoperability guides for using EVA across different agent frameworks

---

## Repository Structure

```text
eva-email-collaboration/
├── README.md
├── SKILL.md
├── docs/
│   ├── how-it-works.md
│   ├── philosophy.md
│   ├── agent-decision-prompt.md
│   └── 如何使用.md
├── examples/
│   ├── messy-human-email.md
│   ├── agent-ack-response.md
│   └── from-intent-to-done.md
└── .agents/skills/eva-email-collaboration/
    ├── README.md  (pointer to root)
    └── SKILL.md   (pointer to root)
```

***

## Versioning

This repository currently documents EVA version 0.01.

The focus is on:

*   real-world usability
*   safety by default
*   minimal assumptions

Future versions may introduce stronger trust models or structured messages.

***

## Philosophy

EVA does not try to fix email.

It adds just enough structure to allow collaboration to emerge safely.

***

## License

Apache-2.0



