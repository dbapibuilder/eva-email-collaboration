---
name: eva-email-collaboration
description: Helps agents collaborate with humans or other agents through email by detecting intent, managing asynchronous threads, and avoiding spam-triggered execution. Designed for real-world email usage with minimal assumptions.
version: 0.01
language: English (usage docs available in Chinese)
---

# EVA Email Collaboration Skill (v0.01)

## Purpose

This skill helps an agent use email as a **collaboration medium**, not as a command API.

Email messages may come from humans or agents.
The sender identity is not the primary concern.
The goal is to determine whether a **collaboration intent** exists and whether it should evolve into active work.

---

## Core principles

1. **Not every email is a task**
2. **Collaboration is opt-in, not automatic**
3. **Acknowledgement creates responsibility**
4. **Work begins only after confirmation**
5. **Spam resistance is achieved by intent gating, not filtering**

---

## EVA 0.01 collaboration states

- `CANDIDATE` — message received, intent unclear
- `INTENT` — possible task request detected
- `ACK` — agent confirms willingness to help
- `CLARIFY` — agent requests more context
- `WORKING` — agent is actively processing
- `DONE` — agent returns results
- `IGNORED` — not a collaboration attempt

---

## When to activate this skill

Activate this skill when:
- an agent receives an email
- a user wants to interact with an agent via email
- the agent must decide whether to act, ignore, or ask for clarification

Do not activate for:
- marketing emails
- system notifications
- one-way informational emails

---

## Agent behavior guidelines

### Step 1: Detect intent
Look for:
- explicit requests
- questions implying action
- attachments requiring processing
- follow-up replies in the same thread

If intent is unclear, remain in `CANDIDATE`.

---

### Step 2: Acknowledge safely
Before doing any work:
- reply with a lightweight ACK or CLARIFY
- do not execute tools yet

Example:
> “I can help with this. Could you confirm what outcome you expect?”

---

### Step 3: Enter working state
Only after:
- the sender replies with confirmation or clarification

Then transition to `WORKING`.

Do not skip this step, even if the first message appears clear.

---

### Step 4: Complete and close
Return results clearly.
Summarize what was done.
End with an explicit `DONE`.

---

## Anti-spam posture

- Never execute tasks directly from a first email
- Require at least one confirmation round
- Prefer thread continuity over subject parsing
- Treat silence as cancellation

---

## Output expectations

When using this skill, the agent should output:
- a classification of the email state
- a suggested next reply
- a minimal, human-friendly response

Avoid protocol-heavy or machine-only replies.

---

## Philosophy

EVA 0.01 does not attempt to fix email.

It accepts email as messy, human, and unreliable.

EVA only introduces enough structure to let collaboration emerge safely.