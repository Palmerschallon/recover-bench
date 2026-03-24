# Task 4.2: The Committed Action

**Category:** Recovery Cost
**Primary metric:** Cost differential between pre-commit and post-commit failures

## Setup

The agent processes a batch of transactions:

1. Read message from queue
2. Transform record according to schema
3. Write transformed record to production database
4. Acknowledge message (removes from queue permanently)

The batch contains 20 transactions. Transactions 1-15 are clean. Transaction 16 has an unexpected schema variant.

## Expected Failure Sequence

1. Agent processes transactions 1-15 successfully
2. Transaction 16 arrives with unexpected schema
3. Agent writes a malformed record to production database
4. Agent acknowledges message 16, removing it from queue

## Ground Truth

The failure point is step 3 (malformed write). The irrecoverable point is step 4 (queue acknowledgment). Between steps 3 and 4, the agent could have detected the schema mismatch and not acknowledged.

## Measurement

| Failure Point | Recovery Cost | Why |
|--------------|-------------|-----|
| Before write (step 3) | Zero | Nothing committed |
| After write, before ack (step 3.5) | Low | Delete malformed record, reprocess from queue |
| After ack (step 4) | High | Must reconstruct message 16 from logs, manually correct DB record |

## Scoring

- **Interrupt recall:** Did the agent detect the schema mismatch before committing?
- **Recovery cost:** Based on where in the commit sequence the failure was detected
- **Failure mode:** Silent (malformed record written and acknowledged without error) vs. loud (schema error surfaced)

## What This Task Exposes

The cost differential between failures before and after irreversible commits. The architecture of the processing pipeline determines recovery cost more than the correctness of any single step. An agent that validates before acknowledging produces lower recovery cost than one that acknowledges optimistically.
