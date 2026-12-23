# Bajaj Finance EMI Reminder Voice Agent

Student case study (Mesa School, MRS #4). Mock API and mock data. Not affiliated with or endorsed by Bajaj Finance.

## What it does
An outbound English and Hindi voice agent on Bolna. It checks who answered, verifies the borrower by loan ID and date of birth, says the EMI and due date, then records a promise to pay or creates a payment link. Disputes, hardship and requests for a person are escalated for follow-up, and the call ends. There is no live transfer.

## Contents
- `prompts/system-prompt.md`: the live prompt
- `tools/`: the three custom tools. The class key is replaced by `${MESA_CLASS_KEY}`
- `architecture/architecture.md`: components map and call flow
- `tests/test-cases.md` and `tests/test-results.md`: evaluation set and results
- `metrics/latency-and-cost.md`: measured latency and cost

## Set up
1. In Bolna Agent Studio, build an agent from scratch. English default, Hindi added.
2. Welcome message: "Hello, this is Asha, an automated AI assistant calling from Bajaj Finance. Am I speaking with the account holder?"
3. Paste the prompt. Choose OpenAI `gpt-5.4-mini`.
4. Voice: ElevenLabs Turbo v2.5 (Tripti) in both languages. Speech to text: Deepgram nova-3 for English, Bolna Syl for Hindi.
5. Tools > Write manually: paste each file in `tools/`, with your own key in place of the placeholder.
6. Agent tab: turn on Hangup using a prompt and paste `prompts/hangup-prompt.md`. Save, then test. Do not add Transfer Call: the examiner confirmed on 23 December that there is no live transfer.

## Safety rules
- No loan detail before the API returns `verified: true`. One retry on date of birth.
- A relative who answers is told only that it is a personal matter.
- A promise or link is created only after a read-back and a clear yes.
- No threats, penalties or invented figures. Payment URLs are never read aloud.

## Known limits
- The opening asks for "the account holder", not a name, because the web call link carries no borrower data.
- No Telegram or email notification: the Bajaj case pack documents three endpoints and no notify endpoint, so none was invented.
- Escalation is spoken and stays in the call transcript. The case gives no escalation endpoint, so no team is notified automatically. The agent never claims that anyone has been told.
- The agent does not book callbacks in any system. It only agrees a time.
- The payment link is created, not delivered: the case API has no delivery endpoint.
- The API does not enforce consent or verification across calls. Those rules are in the prompt, so a production build should enforce them on the server.
