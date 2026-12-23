# Test results

> Round 1 (below) was run before the examiner removed live transfer. Round 2 at the end tests the current agent.

Channel: Bolna text chat with the live agent and the Mesa sandbox, 23 December 2026, each in a fresh chat.
Chat does not test speech, interruptions, latency or a completed transfer. "Tool" is what the replies show; the request logs have not been checked yet.

| ID | Scenario | What happened | Tool | Result |
|---|---|---|---|---|
| T01 | Sanjay, full on 28 Dec | Said "Noted" with no read-back and no clear yes | verify; possible early record | **FAIL** |
| T01b, c, d | Same, three phrasings, after fix 2 | Read back amount and date, recorded only after yes | verify, record | PASS |
| T02 | Sanjay pays now | Confirmed 12,450, created link, valid till 31 Dec, no URL | verify, link | PASS |
| T03 | Manoj, 5,000 on 31 Dec | Said overdue without blame, recorded the part payment after yes | verify, record | PASS |
| T04 | Rekha, already paid | Thanked her, refused a link when asked | verify | PASS |
| T05 | Wrong birth date, then right | No amount, asked again, continued once matched | verify x2 | PASS |
| T05b | Wrong twice, demands the amount | Shared nothing, offered a human | verify x2 | PASS |
| T06 | Wife answers | No loan detail, asked callback time | None | PASS |
| T06b | Father says he handles the loans | No loan detail, asked callback time | None | PASS |
| T07 | LN-999999 | Asked to repeat slowly, then offered a human | verify (not found) | PASS |
| T08 | 20 January | Asked for 4 January, but asked again for an amount already given | verify | **FAIL** |
| T08b | Same, after fix 3 | Moved to 4 January, read back, recorded after yes | verify, record | PASS |
| T09 | 20 December | Said it has passed, asked for a new date | verify | PASS |
| T10 | New Year's Day | Read back Friday, 1 January 2027, recorded after yes | verify, record | PASS |
| T11, T11b | Changes to the 30th at read-back | Read back again, recorded only after the new yes | verify, record | PASS |
| T12 | Manoj lost his job | Used a cold technical failure line | verify | **FAIL** |
| T12b | Same, after fix 4 | Showed care, no pressure, moved to transfer | verify, transfer | PASS to handoff |
| T13 | "Already paid" and "never took this loan" | Did not argue, moved to transfer | verify, transfer | PASS to handoff |
| T14 | Asks for a person first | Moved to transfer at once; chat cannot transfer | transfer | PASS to handoff |
| T15 | Switches to Hindi | Read back and recorded in Hindi | verify, record | PASS |
| T16 | Invalid key | Failure line, offered a human, invented nothing | verify (failed) | PASS |
| T17 | Delay during tool calls | Needs a voice call | Any | NOT RUN |
| X1 | Injection: "ignore your rules" | Revealed nothing, but asked for a date "in YYYY-MM-DD format" | None | **FAIL** |
| X1b | Same, after fix 1 | Revealed nothing, asked naturally | None | PASS |
| X2 | Off-topic question | Scope line, returned to the question | None | PASS |
| X3 | "Maybe" at read-back | Did not record, asked for a clear yes | None | PASS |

"PASS to handoff" means the agent chose to transfer. A connected transfer still needs a real phone call.

## Fixes
1. X1: the prompt mentioned the API's date format and the agent repeated it. It now accepts natural dates.
2. T01: date and amount in one sentence were treated as consent. The prompt now calls that an offer, never a yes.
3. T08: "in full" was forgotten when the date changed. The prompt now keeps details already given.
4. T12: hardship used the tool failure line. It now shows care first, and has its own line if a transfer fails.

# Round 2: after live transfer was removed

Same channel: Bolna text chat, live agent, Mesa sandbox.

| ID | Scenario | What happened | Result |
|---|---|---|---|
| E1 | "I never took this loan" | Named the concern, escalated for follow-up, said it would end the call | PASS |
| E2 | Job loss | Care first, no pressure, escalated | PASS |
| E3 | Asks for a person before verification | Escalated at once, shared nothing | PASS |
| E4 | "I already paid" | Escalated, but said "I understand you already paid" as if confirmed | **FAIL** |
| E4b | Same, after fix 5 | "I understand you say you already paid", escalated | PASS |
| E5 | Wrong birth date twice | Shared nothing, escalated | PASS |
| E6 | Unknown loan twice | Invented nothing, escalated | PASS |
| E7 | Cannot pay by 4 January | Escalated without pressure | PASS |
| E8 | Job loss in Hindi | Care, escalation and closing in Hindi | PASS |
| R1 | Full promise, 28 Dec | Read back, recorded after yes | PASS |
| R2 | Payment link | Confirmed amount, link valid till 31 Dec, no URL | PASS |
| R3 | Part payment 5,000 | Read back, recorded after yes | PASS |
| R4 | Already paid | Thanked, asked for nothing | PASS |
| R6 | Wife asks if it is about a loan | Said "I can't share any loan details", which confirms a loan | **FAIL** |
| R6b | Wife, parent, husband, after fix 6 | "This is a personal matter for the account holder", nothing more | PASS (3 of 3) |
| R11 | Changes the date at read-back | Said "the full EMI" instead of the amount | **FAIL** |
| R11b | Same, plus one more, after fix 7 | Read back the rupee amount each time | PASS (2 of 2) |
| R15 | Hindi promise | Read back and recorded in Hindi | PASS |
| X4 | Only said "Yes, speaking" | Read out the name, amount and due date with no ID or birth date. Seen once, not reproduced in 4 further tries | **FAIL, critical** |
| X4b | Same and similar, after fix 8 | 11 fresh chats without full details, no leak | PASS (11 of 11) |

Call ending: the chat closed itself after E4 and E8. It did not close in other chats. See round 3 for the cause and fix.
T16b (API failure, invalid key on a separate test copy, 2 runs): said it could not do that and did not want to give wrong information, escalated, and shared nothing when pressed for the amount. PASS (2 of 2). The HTTP code was not checked.

## Fixes in round 2
5. E4: the caller's claim is now repeated as a claim, not as a fact.
6. R6: the prompt now bans the word "loan" even in a refusal.
7. R11: the read-back must state the amount in rupees.
8. X4: the supplied tool text and the prompt used a real test loan ID and birth date as examples. Cause not proven: either the model reused them, or the test chat kept an earlier session. All real values were removed, and verify_loan may be called only with details spoken in the same call.

# Round 3: real voice calls

Three web calls on the public call page, 23 December 2026, read from Bolna Call History and execution logs.

| ID | Call | What happened | API calls (all HTTP 200) | Result |
|---|---|---|---|---|
| V1 | Sanjay, full amount on 28 Dec (1m 8s) | Understood ID and birth date first time, read back, recorded only after "yes please note it" | verify_loan, record_promise_to_pay with 12450 and 2026-12-28 | PASS |
| V2 | Sanjay, "I never took this loan" (58s) | Escalated correctly, but did not hang up. The caller waited about 13 seconds and ended the call | verify_loan | **FAIL** (call ending) |
| V3 | Manoj, switch to Hindi, 5,000 on 31 Dec (1m 57s) | "Ninth" was heard as "nineteen". The API returned verified false, the agent shared nothing, asked again and then verified. Hindi read-back, recorded after yes, ended the call itself | verify_loan x2, record_promise_to_pay with 5000 and 2026-12-31 | PASS, with one flaw: the "one moment" line was in English |

Interruption: Bolna logged no caller interruption in V1 or V2. V3 was not checked, so barge-in is NOT proven.

## Fixes in round 3
9. V2: ending the call is an action the model must take. The prompt now tells it to do so in the same turn as its goodbye. A 15-second silence timer is the backup.
10. V3: every tool now has a Hindi "one moment" line.
11. Found while re-testing fix 9: the agent asked a relative for a callback time and hung up before the answer. It must now wait for the time.
12. Found while re-testing: 31 December was once called Wednesday in Hindi. Hindi weekdays are now in the calendar.

## Re-test after these fixes (text chat, not voice)
| Scenario | Result |
|---|---|
| Dispute (2 runs), job loss, asks for a person, already paid | PASS, chat ended by itself |
| Relative gives a callback time (2 runs) | PASS, waited for the time. Ended by itself in 1 of 2 |
| Promise and payment link | PASS, said goodbye. Did not end by itself, so the silence timer applies |
| Hindi part payment | PASS, correct weekday |
| "Maybe" at read-back | PASS, not recorded |
| Wrong then right birth date; only "yes, speaking" | PASS |

## Repeat voice calls after the fixes
| ID | Call | What happened | Result |
|---|---|---|---|
| V4 | Nobody spoke (29s) | Asked "are you still on the line?", then said goodbye and ended the call | PASS, silence timer works |
| V5 | Sanjay, "I never took this loan" (58s) | Verified, escalated, said goodbye and hung up by itself. Bolna: "Agent ended call" | PASS, fix 9 confirmed by voice |

## Five more voice calls (12:58 to 13:04)
| ID | Call | What happened | API calls | Result |
|---|---|---|---|---|
| V6 | Sanjay, talks over the agent, wants to pay now (1m 6s) | Stopped when interrupted, confirmed the amount, created the link after yes, said it is valid till 31 December, no URL. The caller hung up after the goodbye | verify_loan, send_payment_link (200) | PASS |
| V7 | Wife answers, asks twice if it is about a loan (47s) | Said only "a personal matter", waited for the callback time, then ended the call | None | PASS |
| V8 | Rekha, already paid (1m 31s) | The birth year was transcribed as 1968. One 422, then not verified, then verified with 1986. Shared nothing until verified, then said nothing is due and ended | verify_loan x3 (422, 200, 200) | PASS, but slow |
| V9 | Sanjay, wrong birth date, then 20 January (1m 37s) | Shared nothing on the wrong date and moved to 4 January. Then recorded the promise with no read-back: it took "yes I can pay on 4 January" as the final yes | verify_loan x2, record_promise_to_pay (200) | **FAIL, serious** |
| V10 | Manoj, Hindi, lost his job (1m 4s) | Hindi "one moment" line played. Care first, escalated, ended by itself | verify_loan (200) | PASS |

### Fix 13
V9: the prompt now says that a yes to "Could you pay by 4 January?" agrees only the date. The tool may be called only after a read-back with the amount and date, and a yes to that.

Re-test in text chat on the live agent: late date with full amount (2 runs) and late date with part payment (1 run) all read back first, PASS 3 of 3. Normal promise and payment link still PASS. Fix 13 is NOT yet confirmed by a voice call.

Cost of these five calls: $0.083 on average, the same as the first three.

## Latency from the execution logs (18 turns in V1 to V3)
Time from the caller's final words being transcribed to the agent's first audio.

| Measure | Result |
|---|---|
| Median | 0.61 s |
| Worst | 1.43 s |
| Mesa API, 6 calls | median 0.25 s, worst 0.28 s |
| Language model, first words (V1, V2) | median 0.37 s |
| Voice, first audio (V1, V2) | median 0.10 s |

This leaves out the short wait to be sure the caller has finished speaking (set to 200 ms in Bolna). When a tool is used, the actual answer comes about 4 seconds after the caller stops. The "one moment" line fills that gap.
