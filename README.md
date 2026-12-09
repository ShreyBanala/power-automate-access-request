# Access Request Approval Automation

A Microsoft Power Automate cloud flow that handles system access requests: it sends each request to an approver, logs the decision to Excel, and emails the requester the result.

## How it works
1. **Manual trigger** with 5 inputs: full name, email, system requested, access level, business reason
2. **Start and wait for an approval** (Approve/Reject)
3. **Condition** on the approval outcome
4. **Approved or Rejected branch:** add a row to an Excel Online table, then email the requester

## Tools
Microsoft Power Automate, Approvals, Excel Online, Mail connector

## Problems I solved
- My school account blocked Microsoft Forms, so I replaced the form trigger with a manual trigger with 5 inputs
- The Outlook connection was blocked, so I switched to the Mail connector
- The Approver column logged the approval ID instead of a name, so I fixed it with an expression:
  `first(outputs('Start_and_wait_for_an_approval')?['body/responses'])?['responder/displayName']`

## Screenshots
(add: flow overview, Excel log, approval email, rejection email)
