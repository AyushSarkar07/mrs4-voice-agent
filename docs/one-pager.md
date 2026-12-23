# One-pager – <Company> voice agent (MRS 4)
Student: Ayush Sarkar · Problem: <A/B/C/D, Hard/Medium> · Bolna agent id: <id> · Call link: <link>

## 1. What it does
<2 lines: who calls, what the agent completes end to end, which action it takes outside the call (Telegram/email), when it transfers to a human.>

## 2. Latency per turn (Bolna Call History -> Timeline, __ calls)
| Metric | Value |
|---|---|
| Median reply delay | __ s |
| Worst reply delay | __ s |
| Slowest hop | <endpointing / STT / LLM / TTS / tool> (__ s) |
| Tool-call time (median / p95) | __ s / __ s |
Fix applied: <what you changed> -> <result> (trade-off: <...>)

## 3. Cost per call
| Part | Rs per minute |
|---|---|
| Telephony | __ |
| STT | __ |
| LLM | __ |
| TTS | __ |
| Platform | __ |
| **Total** | **__** |
Average call length __ min -> **Rs __ per call**. Resolution rate __ % -> **Rs __ per resolved call**. Human call Rs __ (assumption: <source>).

## 4. Business case
- Buyer: <role>. Pain: <number>.
- Volume __ calls/month x saving Rs __ per call = **Rs __ per month**.
- Pricing idea: <per minute / per call / per outcome> Rs __.
- Pilot: 4-6 weeks, go/no-go rule: <e.g. containment >= 60% and CSAT not lower than today>.

## 5. Quality and limits
- Tests: __ calls, pass rate __ % (see test-log.md). Failed: <scenario> -> fix <...>.
- Hallucination control: grounding + read-back + no write retry.
- Known limits: <honest list: language, noisy calls, provider outage fallback>.
- At 10,000 calls/day: concurrency limits, second STT/LLM vendor, prompt caching, India data residency, PII masking.
