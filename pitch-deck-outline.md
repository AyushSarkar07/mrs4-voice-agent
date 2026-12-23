# Pitch deck – 8 slides (fill in during the build; 10 min at the end is enough)
Grader questions it must answer: stack choice, latency per hop, failures, proof (evals), buyer + cost + savings.

1. **Title / the problem** – <Company> · <inbound/outbound> · one line: what the agent does end to end. Who calls and why.
2. **Buyer and pain** – Who buys (CX head / collections head / ops head). Today: human cost per call Rs __, wait time __, calls per day __.
3. **How it works (components map)** – Caller -> Bolna (STT <provider> -> LLM <model> -> TTS <provider>) -> tools (verify, lookup, write, notify) -> Telegram/email; Transfer Call -> human. Paste the README mermaid diagram as an image.
4. **The call flow** – 5 steps: greet -> verify -> main task -> read-back + yes -> confirmation + notify. Where it hands off to a human.
5. **Reliability and safety** – read-back before writes, no retry on writes, never invent facts (grounding), error lines (not found / 409 / 500), human transfer rule, language handling.
6. **Latency** – median __ s, worst __ s (Bolna Call History -> Timeline). Where time goes: endpointing __ / STT __ / LLM __ / TTS __ / tool __. One fix I made (e.g. endpointing 300 -> 450 ms) and its trade-off.
7. **Proof – evals** – __ test calls, pass rate __ %, scenarios: happy, wrong verify, not found, 500, slow tool, off-topic, interruption, transfer. What failed and what I fixed.
8. **Business case** – cost per minute Rs __ (agent + telephony + platform), cost per call Rs __, cost per RESOLVED call Rs __ vs human Rs __; saving per month at <volume> calls = Rs __; limits and next step (pilot 4-6 weeks with a go/no-go rule written first; at 10,000 calls/day: concurrency limits, fallback STT/LLM vendor, prompt caching, India data residency, DPDP consent, PII masking).

Speaker notes: one number and one trade-off per slide. Name your limits; do not hide them.
