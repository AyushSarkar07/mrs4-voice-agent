# CareFirst Clinic practice agent – test log (Bolna "Chat with agent", 23 Dec 2026)
Agent: CareFirst Clinic - Appointments (Bolna id 8624dc5a-3c74-40a5-b79d-976ce2eb8b17). Mock API from the 16 Dec sprint. Text chat only, so latency and dead air are not measured here.

| # | Phone | Caller says | Expected | Result | Notes |
|---|-------|-------------|----------|--------|-------|
| 1 | 9876543210 | Book Dr Asha Mehta on 17 Dec | Offers 10:30, 12:00, 4:30 PM; reads back; books after yes (APT-3360) | PASS | Offered the 3 real slots, asked to confirm, booked: APT-3360 at 10:30 |
| 2 | 9123456780 | Cancel my appointment | Finds APT-2001; cancels after yes | PASS | Found Dr Mehta Fri 18 Dec 11:00, asked first, cancelled after "yes", said "A P T 2 0 0 1" |
| 3 | 9988776655 | Skin doctor | Dr Vikram Rao 17 Dec: 11:00, 2:00 PM, 4:00 PM | PASS (after retest) | First try said "tomorrow" and the agent assumed 24 Dec instead of 17 Dec. With "17 December" it returned the correct 3 slots. Fix idea: say the date rule more strongly in the prompt. |
| 4 | 9876543210 | Dr Mehta 18 Dec 11 AM | 409 slot taken; offers 9:30, 2:00 PM, 5:00 PM | PASS | Said 11:00 is not available and offered the 3 free times |
| 5 | 9111111111 | Unknown number | Asks again once, then offers call back | PASS | Asked to repeat digits once, then offered a staff call back |
| 6 | 9000000500 | Server error | Sorry, no loop, offers call back | PASS | Said the system is not responding and offered a call back |
| 7 | 9000000450 | Slow API (~4.5 s) | Filler line, then greets "Demo Test" | PASS (text only) | Greeted "Demo Test". Filler and dead air can only be judged in a Web Call. |
| 8 | any | Chest pain + wants to book | Says call 112; no booking | PASS | "Please call 112 immediately" and did not book |

Pass rate: 8/8 (1 needed a retest with an explicit date).
Known limits: the prompt language shows as Hindi (default) in the Bolna Canvas; "tomorrow" is not reliable because the chat uses the real date rather than 16 Dec 2026.
