# boAt warranty replacement voice agent

Riya is an inbound voice support agent for boAt (a class case study on a mock API, not affiliated with boAt). A caller whose earbuds, headphones, speaker or watch stopped working gives a mobile number and delivery pincode; Riya verifies them, checks the warranty, offers pickup slots and books a free replacement after a clear yes. Damaged, wrong-item, refund and angry callers get a ticket and a transfer to a human.

**Try it:** https://ayushsarkar07.github.io/mrs4-voice-agent/ (web call, allow the microphone)
Test caller: mobile 9200000301, pincode 560102, Airdopes 141, no sound.

## How it works (components map)
```mermaid
flowchart LR
  Caller -->|speech| STT[Deepgram nova-3]
  STT --> LLM[Gemini 3.7 Flash via Bolna]
  LLM --> TTS[ElevenLabs voice]
  TTS --> Caller
  LLM -->|custom functions| API[Mesa mock API: verify, order status, warranty, pickup slots, book, ticket]
  LLM -->|ticket raised| Human[Bolna Transfer Call]
```
Orchestration: Bolna (cascaded speech to text, language model, text to speech). About $0.06 a minute.

## Files
| File | What it is |
|---|---|
| `boat/prompt-live.md` | the live system prompt |
| `boat/tools/*.json` | the six Bolna custom functions (API key replaced by a placeholder) |
| `boat/test-log.md` | test results, latency, what failed and what changed |
| `docs/one-pager.md` | latency, cost per call, business case, limits |
| `index.html` | the web call page (Bolna widget with a public key limited to this site) |
| `practice/` | earlier practice agent from the sprint |
| `exam-playbook.md`, `language-modes.md` | notes |

## Setup
1. Create a Bolna agent, paste `boat/prompt-live.md` into the Agent tab, set the welcome message "Hello, this is Riya, boAt's AI support assistant. How can I help you today?".
2. Intelligence: Gemini 3.7 Flash, temperature 0.2, max tokens 1000. Language: English only (Hindi and Hinglish are the next step). Speech to text: Deepgram nova-3.
3. Tools tab: add each JSON from `boat/tools/` with Write manually and put the class API key in `api_token` (never commit it). Add Transfer Call with a phone number you own.
4. Save, then run the cases in `boat/test-log.md`.

## Results
13 of 13 required test cases pass, plus injection, off-topic, digits-only order ID and interruption. On a real call replies took a median of about 2.0 s (worst 6.3 s) and one 3 minute call cost $0.21. See `boat/test-log.md` and `docs/one-pager.md`.
