---
title: "SMM panel operations handbook"
description: "Practical notes for running an SMM panel day to day: provider failover, deposit fraud checks and reseller price tiers."
---

# SMM panel operations handbook

An SMM panel is a shop that resells social media services (followers, views, likes and so on) and passes each order to a provider through an API. Setting one up is the easy part. Most of the work starts later, when a provider stops delivering, a deposit turns out to be stolen money, or a reseller asks for a better price.

This handbook collects short, practical notes on those three situations:

- [Provider failover](/provider-failover): how to notice that a provider is failing and move new orders to a backup without delivering anything twice.
- [Deposit fraud checks](/fraud-checks): the signals worth checking before you let a fresh balance turn into orders, and what to keep in case of a chargeback.
- [Reseller price tiers](/reseller-tiers): how to give volume buyers and child panels a lower price while keeping a margin floor.

Each page ends with a short checklist you can copy into your own runbook.

## Who wrote this

The handbook is written by the team behind [Rentsmmpanels](https://rentsmmpanels.com/), a hosted SMM panel platform: you rent a ready panel with provider import over API v2, automatic status sync and child panels, from $3 a month with 7 days free. You can look around the [demo panel](https://rentsmmpanels.com/demo) without signing up.

The notes apply to any panel, whichever script or platform it runs on. For the request and response formats mentioned here, see the [SMM panel API v2 reference](https://rentsmmpanels.github.io/).
