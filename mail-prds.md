# Cloudflare Mail — Product requirements

Independent product concept. Pilot targets are proposed measures.

## 01 · Shared domain inbox

### User and problem

Nora, a studio owner, reads and answers enquiries sent to hello@ and support@. Today she checks forwarded messages in a personal inbox and has to verify which identity will send her reply.

### Outcome

Open an enquiry, identify its original address, reply from that address, and file the conversation.

### Requirements

- P0 · Retain the original recipient and show it on the row and in the reader. Display sender, subject, body, timestamp and unread state.
- P0 · Reply defaults to the receiving alias. Before sending, show From, To and Subject. Successful sends appear in Sent and in the original conversation.
- P0 · Support compose, star, archive and restore. Keep read state, archive state and replies after refresh.
- Pilot requirement · Limit available sender identities to aliases the member can use. Keep a draft on send failure and make retries idempotent.

### Acceptance test

Open Nora’s Fieldwork enquiry, reply, then open Sent. The outgoing record must use hello@forma.studio and address Nora. Archive the incoming message, restore it, refresh, and verify the reply is still visible.

### Validation

Usability target: 4 of 5 domain owners send a reply from the intended alias on their first attempt without prompting. Measure identity corrections before send and incorrect identities after send.

### Scope and dependencies

The prototype simulates sending and stores changes in the browser. A live pilot requires authenticated members, shared storage, delivery infrastructure and concurrent-update handling. Defer calendars and attachments.

### Open decision

Do team members share read status? Test independent read status against shared archive status with two people handling the same inbox.

## 02 · Address rules and delivery trace

### User and problem

Elliot manages domain mail. When a message appears in a shared inbox, he needs to explain how it got there and which address to give the next sender.

### Outcome

Follow one received message from its sender through a matched address rule to its destination.

### Requirements

- P0 · The reader exposes a delivery trace scoped to the selected message. Preserve the sender, matched recipient rule, destination and event order.
- P0 · List active exact-address rules. An administrator can add a unique local part routed to Team inbox. Flag duplicates inline and retain input.
- Pilot requirement · Record a rule version with each delivery event. Editing a route must preserve the old explanation for previously received mail.
- Pilot requirement · Distinguish pending, failed and delivered events. Show partial traces explicitly when telemetry is delayed.

### Acceptance test

Open a support@ message, inspect its trace and verify the matched rule agrees with the list row. Create billing@ and check that it is available in the compose sender list. A second billing@ rule must fail.

### Validation

Target: 4 of 5 administrators correctly identify the matched address and destination within 30 seconds. Record time to explanation, incorrect diagnoses and duplicate-rule attempts.

### Scope and dependencies

Demo traces use seeded successful deliveries. DNS setup, Worker execution, catch-all precedence, access control and real event ingestion are pilot dependencies or follow-on work.

### Open decision

Should mailbox readers see destination names or operational details? Test a short receipt for readers and an expanded trace for administrators.

## 03 · Search and message review

### User and problem

Mila remembers a topic and the address that received it. She wants to find the right conversation without scanning every alias in the workspace.

### Outcome

Combine a text query with recipient scope and unread state while preserving the review context.

### Requirements

- P0 · Match text across sender, subject, body and receiving address inside the selected folder. Combine text, alias and unread status using AND.
- P0 · Expose the result count and a helpful empty state. Keep filters when opening a message and returning to the list on a phone.
- P0 · Highlight the selected row and show that message’s details. Keep all actions tied to its stable message ID.
- Later · Evaluate ChatKit-style nested AND/OR groups and saved searches after observing where simple filters fail.

### Acceptance test

In Inbox, search for “site” and choose support. Open Theo’s message and return to the list. Change to hello and confirm the empty result. Clearing the query and address restores matching mail.

### Validation

Target: at least 80% of participants find the requested message within 20 seconds. Track empty-result recovery and incorrect message opens. Record counts, not search text, in a live pilot.

### Scope and dependencies

The prototype searches local sample mail. Production needs mailbox-scoped indexing, access checks and indexing-lag feedback. Semantic search is deferred.

### Open decision

Which constraint do users reach for first: address, sender or time? Use first-click behavior to decide what earns a permanent toolbar control.
