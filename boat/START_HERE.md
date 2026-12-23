# boAt warranty-replacement agent – do this in order (Wed 23 Dec 2026, submit by 2:00 PM)

Files in this folder (all in ~/sprinto-case-study/mrs4/exam/):
- `prompt-boat.md` – paste into Bolna Agent tab -> Canvas (replace everything).
- `tools_local_with_key/*.json` – 6 tool JSONs with the class key already inside. Paste one by one: Tools tab -> Write manually. DO NOT put this folder on GitHub/Drive.
- `tools_repo_safe/*.json` – same tools with a placeholder key. This is the copy for GitHub.
- `test-log-boat.md` – the 13 required tests + extras. Fill PASS/FAIL.
- `pitch-deck-boat.md` – 10-slide outline matching the grader framework.
- `boat.txt` – the full assignment text (extracted).

## A. Build (about 25 min)
1. Bolna -> Agent Studio -> Build from scratch. Name: "boAt Warranty Replacement". Welcome message: "Hello, this is Riya, boAt's AI support assistant. How can I help you today?"
2. Agent tab: paste `prompt-boat.md` into the Canvas. Add the hangup prompt: end the call after the caller has a replacement/ticket number and says goodbye, or after 2 long silences.
3. Intelligence: a fast small model, temperature 0.2-0.3. Languages & Voice: English default (add Hindi if you want it; use Bolna multilingual, do NOT write switching rules in the prompt). Add keywords: boAt, Airdopes, Rockerz, Stone, Wave, BOAT, RPL, TKT.
4. Tools tab -> Custom Function -> Write manually -> paste each JSON from `tools_local_with_key/` (6 times). Press Submit twice (first press formats), then Save agent after all six.
5. Tools tab -> add **Transfer Call**: description "when a ticket has been raised for damaged, wrong item, refund, angry caller or a human request"; destination = a real number you own for testing; pre-tool message "Please wait, I am connecting you." (Transfer works only on a real phone call, not Chat.)
6. **Save agent.** Every test uses the last saved version.

## B. Test (until about 1:15 PM)
- Run the 13 tests in `test-log-boat.md` in Chat (fresh chat each), log PASS/FAIL. Fix the prompt for each FAIL, Save, re-run.
- Then Web Call: tests 1, 12 (slow), 13, interruption and one Hindi call. Read each Call History transcript and Timeline.
- Note latency median/worst from Call History -> Timeline for the deck.

## C. Hand-in (1:15 - 2:00 PM)
1. **API key**: platform.bolna.ai -> Developers -> API Keys -> Create new API Key, Expiry 30 days. Copy it NOW (shown once). Paste it ONLY in the submission sheet. Never in GitHub/deck/chat.
2. **Agent ID**: from the agent page URL or settings.
3. **Call link**: Web-call or test-phone link. Open it in a private window and test it.
4. **GitHub**: public repo https://github.com/AyushSarkar07/mrs4-voice-agent with prompt, `tools_repo_safe` JSONs, test log, one-pager. (No real key anywhere. Search the files for "mesa-s1" before you push.)
5. **Deck**: 10 slides (max 12), view access for the grader, a live link + a 60-second recording of one full call.
6. **Submission sheet** (your instructor shares it in class): one row: full name, section, roll no, company/use case, Agent ID, API key, call link, deck link, GitHub/Drive folder. Late edits are not graded.
7. Claude history link (from the brief).
