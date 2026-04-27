# ARTP — Automated Routing to Processing
### RPA Architecture Design · Citi × The Home Depot Canada

## Programme Overview
Extension of Citi's Line Accommodation Program from USA to Canada.
AS-IS: Zero automation in Canada — 5 fully manual workflows.
TO-BE: 5 RPA bots eliminating manual handling end-to-end.

## BA Role
- AS-IS process discovery and documentation
- Gap analysis against USA automation model
- TO-BE bot architecture design
- BRD, process flows, input-output specifications
- Error handling and edge case definition
- Impact checklist and UAT coordination
- Go-live and production sign-off

## Bot Architecture

### Bot 1 — Loader Bot
- **Input:** Shared mailbox (incoming emails)
- **Process:** Email parsing → account detail extraction → structured output
- **Output:** Extracted data file in shared location
- **Trigger:** New email arrival
- **Error handling:** Unrecognised format → alert + escalation queue

### Bot 2 — Account Processing Bot
- **Input:** Loader Bot output from shared location
- **Process:** Line accommodation rules application
- **Output:** Decision file (2 outputs — approval + processing log)
- **Trigger:** Scheduled (defined intervals)
- **Error handling:** Missing input → alert + hold queue

### Bot 3 — Response Bot
- **Input:** THD Canada decision mailbox
- **Process:** Subject line matching → master file update
- **Output:** Updated master files
- **Trigger:** Scheduled
- **Error handling:** Unmatched subject → manual review queue

### Bot 4 — Encryption Bot
- **Input:** Processing output file
- **Process:** Fetch → validate → encrypt → deliver → confirm
- **Output:** Encrypted file to Home Depot + success log
- **Trigger:** Scheduled
- **Error handling:** Validation failure → hold + alert; Delivery failure → retry × 3 → escalate

### Bot 5 — Decline Bot
- **Input:** Declined case data
- **Process:** Decline criteria evaluation → communication trigger → audit log
- **Output:** Decline notification + audit trail
- **Trigger:** Decline flag from Account Processing Bot

## Key Lessons Learned
1. **Define alert triggers for every error scenario** — silent failures are the most dangerous
2. **Interface specifications between bots are as critical as the bots themselves**
3. **Parallel run period is non-negotiable** — production validation before cutover
4. **Impact checklist must include rollback plan** — not just go-live criteria

## Deliverables Produced
- Business Requirements Document (BRD)
- AS-IS Process Flows (5 workflows)
- TO-BE Bot Architecture Diagrams
- Input-Output Specification per Bot
- Error Handling Matrix
- UAT Test Cases
- Impact Checklist
- Go-Live Sign-off Documentation
