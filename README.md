# MRS 4 – Voice Agent (<COMPANY / PROBLEM A-D>)

Student: Ayush Sarkar | Mesa PGP C4 | 23 Dec 2026

## 1. Use case
<problem statement, buyer, what the call does end to end>

## 2. Live agent
- Bolna agent ID: <id>
- Call link (web call / test phone): <link>   (NEVER commit the Bolna API key – submit it only in the form)

## 3. Architecture (components map)
```mermaid
flowchart LR
  Caller --> STT --> LLM --> TTS --> Caller
  LLM -->|custom function| SANDBOX[Mesa Sandbox API]
  LLM -->|notify| TG[Telegram / email via sandbox notify]
  LLM -->|transfer rule| HUMAN[Bolna Transfer Call]
```
STT: <provider> | LLM: <model> | TTS: <provider/voice> | Telephony/Web: Bolna

## 4. Prompt
See `prompt.md`.

## 5. Tools (custom functions)
See `tools.json`. Each tool has `pre_call_message` (filler) and a failure line.

## 6. Setup steps
1. Create Bolna agent, paste `prompt.md`.
2. Add tools from `tools.json` (sandbox base URL + auth from the domain pack).
3. Configure Transfer Call tool for: <stated case>.
4. Test in a private window.

## 7. Tests
See `test-log.md` (10+ scenarios, pass/fail) and `eval-set.md`.

## 8. Metrics and business case
See `docs/one-pager.md`.
