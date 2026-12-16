---
title: "Databricks fixes a wrong bill by reversing it, never editing it"
description: "Databricks wrote up its in-house billing engine. The rule that holds it together: a financial fact is never changed in place, so a late contract change becomes a reversal plus a restatement."
pubDate: 'Dec 16 2026 09:00'
imageHeadline: '99.999% accurate billing, no edits in place'
imageTag: 'Billing'
imageExpression: 'squint'
heroImage: '../../assets/post-images/databricks-billing-corrections-append-only.png'
imageTheme: 'red'
---

[Databricks published a write-up](https://www.databricks.com/blog/building-databricks-cross-cloud-billing-and-rating-engine) (Dec 15) of Databricks Billing and Rating (DBAR), the in-house engine that turns billions of daily usage events from AWS, Azure and Google Cloud into one bill. The part worth reading is how it handles the hardest case in billing: the contract changes after the invoice has gone out.

## The example from the post

A customer has a 10% negotiated discount. A metering event says they used 100 units at a list price of $1. Rating turns that into $100 at list, $90 after the discount, and $80 after a $10 credit. If the customer has committed spend, that $80 draws down the commitment.

Now the discount should have been 20%, starting two months ago. The old $80 record may already be on an invoice, so it cannot be overwritten. The system reverses the old $80 and appends the corrected $70. The ledger keeps the original amount, the reversal, the corrected amount and the reason together.

## Why they left third-party billing

The post says the third-party software they started with could not model three things cleanly: custom deal terms that combine commitments, credits, discounts and promotions; corrections that could be replayed and explained deterministically; and marketplace billing, which it treated as separate paths even though customers expect one bill. Traffic had grown 10x in three years, with more than 80% year-over-year growth, and they wanted headroom for another 10-100x.

## Two stores, because the workloads differ

Metering, rating and invoice aggregation run on the Lakehouse: Delta tables with Structured Streaming, each stage reading the previous stage's table on a trigger of roughly one minute. That workload is append-only and scan-heavy.

Contract and invoice state is the opposite: smaller, mutated often, read by key. It lives behind an online RPC layer on a transactional store, because drawing down a commitment is a read-modify-write that must be atomic. Two concurrent draws cannot both spend past the same balance, and row-level transactions guarantee that.

## How retries avoid a second charge

- Every metering event gets a unique ID upstream. Each stage deduplicates on that ID when it writes to its Delta table, so replaying an event writes nothing new.
- Money-moving calls, such as issuing an invoice or drawing down a commitment, carry an idempotency token. The store saves the token and the computed update in one transaction, and a retry with the same token returns the stored result.

## Corrections go through the normal pipeline

A backdated edit creates a correction scoped to the affected customer, time window and products, so nothing is re-rated blindly. The correction pipeline generates retract-and-restate events and does not bill them itself. They flow back through the same path as everyday usage: rating restores the credits and commitment the original consumed, re-rates on the new terms and draws down again, and invoicing reverses the original charge and bills the restated one. The post's phrase for it is "one engine and one answer".

The rating engine itself is a configurable sequence of small operators (list price, discounts, credits, commitment drawdown). Each takes records that share a billing key and returns them marked as success or error, so one bad record does not block the batch. A new promotion usually means adding one operator.

## How they checked it

Before cutover, DBAR ran in parallel with the old system for three months on the same inputs, comparing rated usage, invoices and commitment drawdowns. After cutover, every code change replays a fixed set of inputs and compares the output to a known-good baseline. An unexpected difference fails the build, and an intended one is reviewed before the baseline is updated.

## Limits

- Every number here is Databricks' own: 99.999% reconciliation accuracy, zero customer-impacting incidents since cutover, 25% shorter monthly accounting close, four-nines availability SLO, P90 rating latency "measured in minutes". The post gives no method or baseline for them.
- The five-nines figure is described as validated against the legacy system before cutover, which makes it a comparison against the old system's output, not an independent audit.
- The post names the tradeoff itself: keeping versioned history and replay costs extra storage and compute.
- It is a team's account of its own system, ending with a hiring pitch. It does not say what the transactional store is.

The takeaway I'd draw from the post is the append-and-replay rule, since it is the one idea that does not depend on Databricks' scale: if a number may already be on an invoice, change it by adding entries, not by editing rows.

*This summarizes the source article. I haven't run any of it.*
