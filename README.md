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



