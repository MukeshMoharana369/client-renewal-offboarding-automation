# Client Renewal & Offboarding Automation

This repository contains a **time-based client lifecycle automation** designed for coaches and consultants.

The system manages what happens **at the end of a client’s program** and ensures every client reaches a clear outcome — **renew, pause, or exit** — without chasing, awkward follow-ups, or missed decisions.

---

## What This Automation Is

This automation is a **decision-management system**, not a sales system.

It exists to:
- Handle program completion cleanly
- Ask for a clear next-step decision at the right time
- Record outcomes automatically
- Prevent silent client drop-offs

The system focuses on **timing and clarity**, not persuasion.

---

## When the Automation Starts

The automation runs on a **time-based trigger**.

It activates when:
- A client is marked as `ACTIVE`
- The program end date is approaching (e.g. 7 days before completion)
- No decision has been recorded yet

It does **not** depend on:
- Client behavior
- Coach memory
- Manual reminders

---

## What the Automation Does

At a high level, the workflow:

1. Detects that a program is nearing its end  
2. Sends a neutral decision request email  
3. Waits for a structured client response (with a fixed time limit)  
4. Records the decision automatically  
5. Updates the client lifecycle status  
6. Ends cleanly

If the client does not respond within the allowed time, the system automatically completes the program.

---

## Supported Client Outcomes

The system supports three explicit outcomes:

- **RENEW** — Client continues into a new program cycle  
- **PAUSE** — Client pauses without pressure or follow-up  
- **EXIT** — Client finishes the program cleanly  

Every client reaches **one and only one** outcome.

---

## What This Automation Does NOT Do

This is intentional.

The automation does **not**:
- Sell or upsell programs
- Convince or persuade clients
- Negotiate pricing
- Replace human conversations
- Make decisions on behalf of the coach

It only creates structure and removes ambiguity.

---

## Role of AI (If Used)

AI, if included, is used **internally only** to:
- Prepare context
- Summarize client history
- Reduce manual thinking time

AI does **not**:
- Message clients
- Pressure decisions
- Act autonomously

---

## Data Model

The system uses a **single Google Sheet** as the source of truth.

Each row represents one client and includes:
- Client identity
- Program dates
- Lifecycle status
- Recorded decision
- Decision timestamps

Humans read the data.  
Automations write to it.

---

## Who This Is For

This automation is useful if:
- Programs are time-bound
- Renewals are often forgotten
- Clients leave without formal closure
- Revenue becomes unpredictable near program end

It is especially relevant for:
- Coaches
- Consultants
- Service-based operators with fixed-duration programs

---

## Philosophy

This workflow follows a simple principle:

> Systems should manage timing and structure.  
> Humans should handle conversation and judgment.

---

## Status

This repository contains a **working automation system** intended as a reference implementation.

It is designed to be adapted, not blindly reused.

---

