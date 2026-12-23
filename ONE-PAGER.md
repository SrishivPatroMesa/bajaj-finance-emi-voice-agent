# One-page note: EMI reminder voice agent

**Use case:** Bajaj Finance EMI reminder (student case study, mock data). **Buyer:** Head of Customer Support.
**Agent ID:** `0b7e27d4-68a7-443e-8d6b-ccc4f01b63f3`

## What it does
Calls a borrower, verifies loan ID and date of birth, says the EMI and due date, then records a promise or creates a payment link. English and Hindi. Disputes and hardship are escalated for follow-up and the call ends.

## Latency per turn (Bolna Call History)
| Measure | Result |
|---|---|
| Median | Not yet measured: needs voice calls |
| Worst | Not yet measured: needs voice calls |

## Cost per call
Bolna shows $0.06 per minute for this setup. At an assumed 1.5 minutes and ₹90 to the dollar: 1.5 x 0.06 x 90 = **₹8.10 (estimate)**.

## Business case for 100,000 calls a month (all estimates)
| Line | Amount |
|---|---|
| Human baseline at ₹12 a call | ₹12.0 lakh |
| AI calls at ₹8.10 | ₹8.1 lakh |
| Gross saving | ₹3.9 lakh |
| Human follow-up on 15% of calls | ₹1.8 lakh |
| **Net saving** | **₹2.1 lakh a month** |
| Payback on ₹5 lakh setup | About 2.4 months |

₹12 sits within a vendor benchmark of ₹9.20 to ₹14.50 per human call (caller.digital). Net saving falls to zero at about 1.9 minutes a call.

## Testing
Text chat: 8 faults found and fixed, each re-tested. Full log in `tests/test-results.md`. Voice tests: not yet run.

## Limits
Consent and privacy rules sit in the prompt, not on a server. Escalations are not sent to a team automatically. Payment links are created, not delivered. No Telegram message: the case pack has no notify endpoint.
