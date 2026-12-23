# Architecture

```mermaid
flowchart LR
  B[Borrower] <--> T[Phone or web call]
  T --> S[Speech to text<br/>Deepgram EN, Syl HI]
  S --> L[LLM<br/>gpt-5.4-mini + prompt]
  L --> V[Text to speech<br/>ElevenLabs]
  V --> T
  L -->|verify_loan GET| M[Mesa Sandbox API]
  L -->|record_promise_to_pay POST| M
  L -->|send_payment_link POST| M
  L -->|dispute, hardship, asks for a person| E[Say it is escalated for follow-up]
  E --> X[Hangup prompt ends the call]
```

## Call flow
```mermaid
flowchart TD
  A[Greet] --> Q{Account holder?}
  Q -->|No| N[Share nothing, ask callback time, end]
  Q -->|Yes| D[Loan ID + date of birth] --> V[verify_loan]
  V -->|false once| D
  V -->|false twice or not found twice| H
  V -->|paid| P[Thank, end]
  V -->|due or overdue| C{Now or later?}
  C -->|Now| Y1[Confirm amount, clear yes] --> K[send_payment_link]
  C -->|Later| Y2[Read back date + amount, clear yes] --> R[record_promise_to_pay]
  C -->|Hardship, dispute, already paid, wants a person, cannot pay by 4 Jan| H[Escalate for follow-up, end call]
```

## Why these choices
- **Bolna**: phone, speech, tools and transfer in one place, so no server to run.
- **gpt-5.4-mini**: Bolna's documentation recommends it for both English and Hindi.
- **Verification by API**: the model never judges whether a birth date is right.
- **No live transfer**: removed after the examiner's clarification. The agent explains the escalation and ends the call.
- **No real borrower values in the prompt or tools**: the supplied examples were a real test ID and birth date, which the model could reuse.
- **No extra backend**: fewer parts to fail. Trade-off: consent is enforced by the prompt, not by code.
