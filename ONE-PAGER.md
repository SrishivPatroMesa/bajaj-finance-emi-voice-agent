# One-page note: EMI reminder voice agent

**Use case:** Bajaj Finance EMI reminder (student case study, mock data). **Buyer:** Head of Customer Support.
**Agent ID:** `0b7e27d4-68a7-443e-8d6b-ccc4f01b63f3`

## What it does
Calls a borrower, verifies loan ID and date of birth, says the EMI and due date, then records a promise or creates a payment link. English and Hindi. Disputes and hardship are escalated for follow-up and the call ends.

## Latency per turn (Bolna Call History)
| Measure | Result |
|---|---|
| Median | 0.61 s |
| Worst | 1.43 s |
| Mesa API | median 0.25 s, worst 0.28 s |

18 turns in 3 real web calls. Measured from the caller's final words being transcribed to the agent's first audio. After a tool call the full answer takes about 4 seconds, covered by a spoken "one moment" line.

## Cost per call
Three real calls cost $0.055, $0.083 and $0.110. Average: $0.0825 for 1m 21s, or about **₹7.40** at an assumed ₹90 to the dollar.

## Business case for 100,000 calls a month (all estimates)
| Line | Amount |
|---|---|
| Human baseline at ₹12 a call | ₹12.0 lakh |
| AI calls at ₹7.40 | ₹7.4 lakh |
| Gross saving | ₹4.6 lakh |
| Human follow-up on 15% of calls | ₹1.8 lakh |
| **Net saving** | **₹2.8 lakh a month** |
| Payback on ₹5 lakh setup | About 1.8 months |

₹12 sits within a vendor benchmark of ₹9.20 to ₹14.50 per human call (caller.digital). Net saving falls to zero if an AI call costs about ₹10.20. Our 2-minute Hindi call cost about ₹9.90, so call length matters most.

## Testing
13 faults found and fixed. 10 real voice calls: 8 passed, 2 failed. One did not hang up; the repeat call did. One recorded a promise without a read-back; the fix passed 3 of 3 in chat but is not yet confirmed by voice. Full log in `tests/test-results.md`.

## Limits
Consent and privacy rules sit in the prompt, not on a server. Escalations are not sent to a team automatically. Payment links are created, not delivered. No Telegram message: the case pack has no notify endpoint.
