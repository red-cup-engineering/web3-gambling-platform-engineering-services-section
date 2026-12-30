---
name: keeping-venue-account-custody
description: "Keep a prediction market account's credentials and balances with the service responsible for that account."
---

# Keep a prediction market account's credentials and balances with the service responsible for that account

The account custodian keeps credentials for approved executors and checks cash balances and positions. The custodian cannot move funds or place orders.

1. Read the ledger's view of the venue account.
2. Observe the venue's cash and positions.
3. Propose a reconciliation for any mismatch; an absent account is proposed, never assumed.
