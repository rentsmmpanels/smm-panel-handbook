---
title: "Deposit fraud checks"
description: "Signals to check before a new SMM panel balance turns into orders, and the records to keep in case of a chargeback."
---

# Deposit fraud checks

A stolen card is the most expensive thing that can happen to a small panel. The client adds funds, spends them on services that are delivered at once, and weeks later the card owner disputes the payment. You lose the money, the provider cost and a chargeback fee on top.

## Signals worth a second look

| Signal | Why it matters |
| --- | --- |
| A brand new account makes a large first deposit | Real clients usually test with a small amount first |
| Several failed card attempts before one succeeds | Typical when someone tries a list of cards |
| Card country differs from the visitor's country | Not proof, but worth checking together with other signals |
| Disposable or random-looking email | Harder to reach the person later |
| The whole balance is spent within minutes on the largest services | Fraud tends to cash out fast |

One signal alone means little. Two or three together are a reason to pause.

## What you can do

- Set a limit on the first card deposit and raise it after a few normal orders.
- Hold card deposits above a threshold for manual review.
- For crypto, credit the balance only after the network confirmations your payment provider recommends.
- Prefer payment methods without chargebacks for large top-ups.

## Records to keep

Payment providers ask for evidence when a dispute comes in. Keep, for every deposit and order: the account email, the IP address, the time, the order links and the delivery status. A clear refund policy on your site helps as well.

## Checklist

- [ ] First-deposit limit for cards
- [ ] Manual review above a set amount
- [ ] Confirmations rule for crypto deposits
- [ ] Order and login logs kept for at least 180 days
- [ ] Refund policy published

Written by [Rentsmmpanels](https://rentsmmpanels.com/), a hosted SMM panel platform. See how payments and balances look in the [demo panel](https://rentsmmpanels.com/demo).
