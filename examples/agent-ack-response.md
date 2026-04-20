# Example: Agent Acknowledgement (ACK)

This example explains how an agent should acknowledge a collaboration request under EVA.

The goal of ACK is not to start work.
The goal of ACK is to establish responsibility safely.

---

## Context

A human or another agent has sent an email that appears to request help or action.

The message may be informal, partially specified, or ambiguous.

At this point, EVA has classified the message as INTENT.

---

## What ACK Means in EVA

ACK is a deliberate act.

By sending ACK, the agent is stating:

- I have received your request
- I am willing to collaborate
- I accept responsibility for the next step

ACK does not mean:

- work has started
- execution is complete
- results are guaranteed
- all context is sufficient

---

## When ACK Should Be Used

Use ACK only when:

- the intent is clear enough to proceed
- the agent is willing to take responsibility
- no immediate clarification is required

If important information is missing, use CLARIFY instead.

---

## Example ACK Response

```

I can assist with this request.

I will review the information you provided and follow up with next steps.

```

Characteristics of a correct ACK:

- Clear acceptance of collaboration
- No promise of specific outcomes
- No execution claims
- Neutral and human-readable tone

---

## Incorrect ACK Examples

### Overcommitting ACK (Do Not Use)

```

I will fix this issue today and send you the solution.

```

Why this is incorrect:

- Promises an outcome before work begins
- Creates unrealistic expectations
- Breaks EVA’s safety-first principle

---

### Implicit Execution ACK (Do Not Use)

```

I am analyzing the logs now.

```

Why this is incorrect:

- Suggests work has already started
- Skips the confirmation boundary
- Reduces protection against spam or misuse

---

## ACK vs CLARIFY

If any of the following are true, do not send ACK yet:

- the task scope is unclear
- required inputs are missing
- the expected outcome is ambiguous
- authorization is uncertain

In these cases, use CLARIFY.

Example CLARIFY response:

```

I may be able to help.

Before proceeding, could you clarify what outcome you expect from this request?

```

---

## What Happens After ACK

After sending ACK:

- the agent waits for a reply
- no execution occurs yet
- silence is treated as cancellation

Only after a reply confirming or clarifying intent may the agent enter WORKING state.

---

## Why ACK Is Critical for Safety

ACK is the point where EVA resists spam and accidental execution.

Rules enforced by ACK:

- no work on first contact
- no work without consent
- no work without context confirmation

Spam typically does not reply.
Legitimate collaborators do.

---

## Key Takeaway

ACK is not a formality.

ACK is a boundary.

It protects the agent, the system, and the human by ensuring that collaboration is intentional and explicit.
