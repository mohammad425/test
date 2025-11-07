# Two-Man Approval Workflow

This workflow explains how sensitive changes (like deleting a site) require two different people. The goal is to prevent one person from accidentally or intentionally running a destructive command alone.

## Step-by-step

1. **Initiate the request** – Operator A opens the relevant Filament table (for example *Security > Approvals* or the Sites list) and chooses an action that is protected by the two-man rule. Filament shows a summary of what will happen and creates a `TwoManApproval` record with a unique request ID.
2. **Wait for review** – The request status is `pending`. Everyone can see it in Security > Approvals along with the requester’s name, target, and timestamp. Operator A cannot approve their own request.
3. **Secondary approval** – Operator B (must have the `approvals.manage` permission) opens the request, reviews the context, adds an optional comment, and hits **Approve** or **Reject**.
4. **Action executed or blocked** – On approval, Central performs the underlying action (delete site, rotate cert, etc.), logs `two-man-requested` + `two-man-executed` events, and notifies both parties. On rejection, the system stores the reason and no destructive command runs.
5. **Audit trail forever** – Every request keeps its request ID, timestamps, actors, decision, and reason so SOC or auditors can reconstruct what happened.

## Visual Map

```mermaid
flowchart TD
    Start[Operator A requests sensitive action] --> Record[Filament creates TwoManApproval record]
    Record --> Pending[Status = pending & visible in Security > Approvals]
    Pending --> Reviewer[Operator B reviews details]
    Reviewer -->|Approve| Execute[Central runs destructive action]
    Reviewer -->|Reject| Block[Action cancelled; reason logged]
    Execute --> Notify[Both operators get success notification]
    Block --> Notify
    Notify --> Audit[Audit log stores request_id, actors, result]
```

## Friendly example

*Example:* Maria wants to disable a compromised site. She clicks **Request Disable**; Filament shows request ID `APP-8821`. The SOC lead, Kevin, reviews the log, confirms the site is indeed compromised, and approves. The disable job runs, Maria and Kevin both receive toasts, and the audit log now contains `APP-8821` with `requested_by=Maria`, `approved_by=Kevin`, and `status=executed`. If Kevin had rejected the request (maybe the alert was false), the site would stay untouched and the rejection reason would be stored for future reference.

Remember: the same person can never both request and approve. Central enforces that rule automatically.

