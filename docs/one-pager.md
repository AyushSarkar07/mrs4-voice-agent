# boAt warranty replacement voice agent: one-pager

**Agent:** Riya, inbound support agent on Bolna. Verifies the caller (mobile number and delivery pincode), checks warranty, offers pickup slots and books a free replacement after a clear yes. For damaged, wrong item, refund or angry callers it raises a ticket and transfers to a human.
**Live call link:** https://ayushsarkar07.github.io/mrs4-voice-agent/

## Latency per turn (Bolna Call History, one real call of 3 min 13 s)
| Part | Median | Worst |
|---|---|---|
| Language model reply (Gemini 3.7 Flash) | about 2.0 s | 6.3 s |
| Speech output | about 0.1 s | 0.18 s |
| Tool call to the API | about 0.3 s | about 0.3 s |
The model is the slow part. Fix applied: shorter prompt rules, 1000 max tokens so replies are not cut off. Next fix: a faster model at the same pass rate.

## Cost per call
- Measured: $0.21 for a 3 min 13 s call, about $0.06 a minute (agent, telephony and Bolna platform fee).
- At the Mesa class benchmarks (Rs 4.50 a minute, Rs 45 per human call, 70% of calls resolved without a person): Rs 13.50 per call, about Rs 19.30 per resolved call.

## Business case
- Buyer: boAt head of customer support.
- At 20,000 warranty calls a month: Rs 5.4 lakh with the agent against Rs 9 lakh with humans only, a projected saving of about Rs 3.6 lakh a month (about 40%).
- Pilot: 4 weeks on one issue type (earbuds, no sound). Go if at least 60% of calls resolve without a person and satisfaction is not lower than today.

## Quality and limits
- 13 of 13 required test cases and 4 of 4 extra cases pass in chat (see boat/test-log.md).
- Guardrails: reads back before booking, books only after a clear yes, never retries a write, speaks only what the API returns, refuses prompt injection.
- Limits: latency measured on one call; Transfer Call tested only up to the ticket in chat; spoken Hindi not yet verified on a call; call volume is an assumption.
