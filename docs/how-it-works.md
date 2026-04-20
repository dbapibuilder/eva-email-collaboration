# How EVA Works (v0.01)

This document describes how EVA enables humans and agents to collaborate through email in real-world conditions.

This English version is the authoritative reference.
Other language documents should be treated as translations of this file.

---

## What EVA Is (and Is Not)

EVA is not an email automation tool.
EVA is not a command interface.
EVA is not a strict protocol that humans must follow.

EVA is a collaboration gate.

Its purpose is to help an agent decide:

- whether an incoming email represents a collaboration intent
- whether the agent should respond, clarify, or ignore
- when responsibility is established
- when actual work should begin

---

## Design Assumptions

EVA is designed for real email usage, not idealized systems.

Assumptions:

- Humans write emails casually and inconsistently
- Email inboxes contain spam, noise, and unrelated messages
- Subjects may be vague or misleading
- Messages may be short, incomplete, or ambiguous
- Replies may arrive late or out of order
- The sender may be human or agent, and this should not matter

EVA does not attempt to fix these properties.
It works with them.

---

## Core Principle

**Collaboration is not triggered by delivery.  
Collaboration is triggered by commitment.**

An email being received does not mean work should begin.

Work begins only after intent is acknowledged and accepted.

---

## EVA Collaboration States (v0.01)

EVA models collaboration as a small state machine.

### CANDIDATE
An email has been received, but collaboration intent is unclear.

No work is performed.

---

### INTENT
The message appears to request action, help, or analysis.

The agent may respond, but must not execute work yet.

---

### ACK
The agent explicitly confirms willingness to collaborate.

This is the moment responsibility is established.

---

### CLARIFY
The agent requests additional information before proceeding.

Collaboration is paused until clarification is received.

---

### WORKING
The agent is actively processing the task.

Progress updates may be sent.

---

### DONE
The agent returns final results and closes the collaboration loop.

---

### IGNORED
The message is not treated as a collaboration attempt.

No response is required.

---

## Why EVA Resists Spam by Design

EVA does not rely on keyword filters or sender reputation alone.

Instead, EVA requires at least one confirmation round.

Rules:

- The first email never triggers execution
- Attachments alone never trigger execution
- Subjects alone never trigger execution
- Silence cancels collaboration

Spam typically does not reply.
Legitimate collaborators do.

This makes the second interaction the strongest signal.

---

## Human-to-Agent (H2A) Flow

1. A human sends an email, possibly informal or incomplete
2. EVA classifies the message as CANDIDATE or INTENT
3. The agent responds with ACK or CLARIFY
4. The human replies in the same thread
5. The agent enters WORKING
6. The agent returns DONE

The human does not need to learn EVA.
The agent adapts to the human.

---

## Agent-to-Agent (A2A) Flow

From EVA’s perspective, agents are treated as participants, not special cases.

- Agents still ACK before working
- Agents still CLARIFY if context is missing
- Agents still respect thread continuity

This keeps human and agent collaboration symmetric.

---

## Why EVA Does Not Start with Structured Messages

Structured messages may be introduced later.

EVA v0.01 intentionally avoids requiring structure because:

- Humans do not naturally write structured email
- Forcing structure reduces adoption
- Intent emerges through interaction, not format

Structure may appear after collaboration is established, not before.

---

## Failure and Cancellation

EVA treats silence as cancellation.

If no reply is received after clarification or acknowledgement:

- The collaboration is considered abandoned
- No retries are required
- No escalation is assumed

This mirrors human email behavior.

---

## What EVA Guarantees (v0.01)

- No work without confirmation
- No execution on first contact
- Clear responsibility boundaries
- Human-friendly interaction
- Compatibility with existing email habits

---

## What EVA Does Not Guarantee (v0.01)

- Real-time interaction
- Strong sender authentication
- Guaranteed delivery order
- Immediate responses
- Automated task orchestration

These may be addressed in future versions.

---

## Version Scope

- Version: 0.01
- Focus: safety, realism, usability
- Priority order: safety > usability > automation

EVA evolves cautiously.
