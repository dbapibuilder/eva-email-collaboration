# Example: From Intent to Completion

This example demonstrates a complete EVA collaboration flow,
from an informal human email to a completed result.

The purpose is to show how intent is clarified, acknowledged,
and safely executed over email.

---

## Step 1: Human Sends Initial Email

**Subject**
```

can you check this?

```

**Body**
```

something keeps failing
log attached

```

**Attachments**
- error.log

**EVA State**
- CANDIDATE

**Reasoning**
- The message is informal and vague
- No explicit outcome is stated
- Executing based on this message would be unsafe

No work is performed.

---

## Step 2: Agent Requests Clarification

**EVA State**
- CLARIFY

**Agent Reply**
```

I may be able to help.

Could you clarify what is failing and what outcome you expect from this request?

```

**Notes**
- The agent does not promise execution
- The agent does not inspect attachments
- The agent keeps the interaction lightweight

---

## Step 3: Human Replies With Details

**Human Reply**
```

The service crashes after deployment.
I want to understand the cause and how to fix it.

```

**EVA State**
- INTENT

**Reasoning**
- A clear request for analysis is now present
- Expected outcome is stated

---

## Step 4: Agent Acknowledges Responsibility

**EVA State**
- ACK

**Agent Reply**
```

I can assist with this.

I will review the information and follow up with my findings.

```

**Notes**
- Responsibility is explicitly accepted
- No execution is claimed yet
- Collaboration is now established

---

## Step 5: Agent Enters Working State

**EVA State**
- WORKING

**Notes**
- The agent performs analysis internally
- No email is sent during this phase
- Silence is normal and expected

---

## Step 6: Agent Completes and Returns Results

**EVA State**
- DONE

**Final Agent Message**
```

I have reviewed the logs.

The issue is caused by a configuration mismatch introduced during deployment.
The service attempts to load a missing environment variable.

Recommended action:

*   Update the deployment configuration with the required variable
*   Restart the service after applying the change

```

---

## Outcome

- Collaboration completed successfully
- No work was performed without confirmation
- No assumptions were made from the initial message
- The interaction remained human-friendly and safe

---

## Key Takeaway

EVA does not require clean input.

EVA requires confirmation.

Clear collaboration emerges through interaction, not format.