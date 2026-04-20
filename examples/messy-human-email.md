# Example: Messy Human Email

This example demonstrates how EVA handles a very informal, low-quality human email without triggering unsafe execution.

The goal is to show that collaboration does not start from delivery, but from confirmation.

---

## Incoming Email (Raw)

**From:** user@example.com  
**To:** agent@example.net  

**Subject:**
```

can you help?

```

**Body:**
```

something is broken
see attached

```

**Attachments:**
- error.log

---

## Observations

- The subject is vague
- The body provides no clear task description
- No explicit request or outcome is stated
- An attachment is present, but without context
- This could be spam, noise, or a legitimate request

At this point, intent is not sufficiently clear.

---

## EVA Classification

**State:** CANDIDATE

Reasoning:

- The message suggests a possible problem
- The message does not clearly request a specific action
- Executing work based on this message would be unsafe

No work should be performed.

---

## EVA Decision

- Do not execute
- Do not inspect attachments
- Do not infer intent
- Respond with a minimal clarification request

---

## Suggested Agent Reply

```

I may be able to help.

Could you clarify what is broken and what outcome you expect from me?

```

Characteristics of this reply:

- Polite and non-assumptive
- Does not promise execution
- Does not acknowledge responsibility yet
- Invites the human to clarify intent
- Keeps the interaction lightweight

---

## Possible Next Outcomes

### Case 1: Human Replies With Details

Example reply:
```

The service crashes every time we deploy.
I want to know why and how to fix it.

```

EVA transition:
- CANDIDATE -> INTENT
- Agent may now send ACK

---

### Case 2: Human Does Not Reply

Outcome:
- Collaboration is abandoned
- No work is performed
- No reminders are sent

Silence is treated as cancellation.

---

### Case 3: Email Was Spam or Noise

Outcome:
- No follow-up
- No execution
- No resource consumption

---

## Key Takeaway

EVA does not attempt to determine intent from a single message.

Instead, EVA requires confirmation through interaction.

This makes casual spam ineffective, while allowing legitimate collaboration to emerge naturally.



