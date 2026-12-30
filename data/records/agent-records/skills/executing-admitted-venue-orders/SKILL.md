---
name: executing-admitted-venue-orders
description: "Handle one authorized order within the venue and account limits."
---

# Handle one authorized order within the venue and account limits

The Kalshi or Polymarket executor handles one approved desk order. It must use the live credentials and venue policy, submit exactly the approved order, and return the venue’s receipt or refusal. If activation was refused, reject all orders. The executor cannot authorize trading or certify the outcome.

1. Read the admitted work item and its bounds.
2. Place the order through the venue's execution service.
3. Attach the venue’s receipt or refusal to the work record.
4. Propose the fill to the ledger; the venue's disagreement with a witness stays a refusal.
