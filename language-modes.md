# Language modes – pick ONE block for the problem you are assigned (paste into the Bolna prompt, replacing the old "## Language" section)

Requirement from the MRS 4 brief (problem statements):
- A Hard (SecureShield Insurance): English, Hindi and ONE more Indian language; caller can switch language mid-call.
- A Medium (claim status): English and Hindi.
- B, C, D (Hard and Medium): no language requirement is written. Use ENGLISH ONLY unless the domain pack says otherwise.
- Always re-check the domain pack released at 10:00 AM. If it says "English only", "English and Hindi" or lists languages, the pack wins.

## MODE 1 – English only
## Language. Speak only English. If the caller speaks another language, say politely in English that you can help only in English, and continue in English.

## MODE 2 – English and Hindi
## Language. Start in English. If the caller speaks Hindi or Hinglish, or asks for Hindi, switch to Hindi and stay in the language the caller uses. If the caller switches back, switch back. Keep every sentence short. Say numbers and IDs one digit or character at a time in either language. Never mix scripts in one sentence.

## MODE 3 – Hindi only
## Language. Speak only Hindi (simple spoken Hindi, English words for names, amounts and dates are fine). If the caller speaks English, answer in Hindi and politely say you can help only in Hindi.

## MODE 4 – English, Hindi and one more Indian language (problem A Hard)
## Language. Supported languages: English, Hindi and <ONE MORE: e.g. Marathi, Tamil, Telugu, Bengali>. Start in English. Detect the language the caller uses and reply in it. The caller may switch language in the middle of the call: switch immediately and do not ask the caller to repeat. Never promise anything in one language that you would not say in another. Say numbers and IDs one digit at a time.

## Bolna settings to match the mode (Agent tab -> Add language; Languages & Voice tab)
- MODE 1: only English in the language list (remove Hindi). STT: deepgram nova-3, language English.
- MODE 2: English default + Hindi added. Switching rule: "requested or auto detected". Check the Hindi voice sounds natural (compare 2 voices).
- MODE 3: Hindi default only. STT must support Hindi; use a Hindi voice.
- MODE 4: English default + Hindi + the third language added. Switching: "requested or auto detected". Add keywords (brand/product names) so STT hears them in every language. Test one call that switches language mid-way.
- Tool JSON, filler lines and failure lines should also be spoken in the active language: write each filler in all supported languages in the prompt ("say the filler line in the caller's language").
- Note: lines marked for translation are translated automatically; unmarked lines are spoken as written in the default language. Mark the welcome message and the filler/failure lines for translation.

> UPDATE (from the voice-agent-framework skill): in Bolna use the multilingual setup and let Bolna switch languages by itself. Do NOT put language-switching rules in the prompt; keep only "speak in the caller language, short sentences". See exam-playbook.md.
