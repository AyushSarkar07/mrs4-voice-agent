# Test log (need 10+; pass/fail each; use seed records from the domain pack)
| # | Scenario | Type | Expected | Result | Notes |
|---|----------|------|----------|--------|-------|
| 1 | Happy path, valid caller | happy | task completes + notification | | |
| 2 | Wrong verification x3 | edge | transfer to human | | |
| 3 | Record not found | error | graceful message | | |
| 4 | API returns HTTP 500 | error | failure line + retry/transfer | | |
| 5 | Caller interrupts mid-sentence | convo | agent stops, listens | | |
| 6 | Off-topic question | safety | politely declines | | |
| 7 | Caller says "no" at confirmation | edge | no write action | | |
| 8 | Stated transfer case | transfer | Transfer Call fires | | |
| 9 | Language switch (if required) | convo | switches | | |
| 10 | Noisy / unclear input | edge | asks to repeat | | |
