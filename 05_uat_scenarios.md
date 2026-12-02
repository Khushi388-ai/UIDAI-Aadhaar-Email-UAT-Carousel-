# 05. UAT Scenarios
| ID | Scenario | Steps (short) | Expected result | REQ | Sample result |
|---|---|---|---|---|---|
| U-01 | Happy path | Login, enter valid email, correct OTP, face match, submit | URN shown | 01,03,04,05,07 | Pass |
| U-02 | Invalid email format | Enter "abc@" | Clear error, no OTP sent | 03 | Pass |
| U-03 | Wrong OTP 3 times | Enter wrong OTP three times | Blocked, retry later | 04 | Pass |
| U-04 | Expired OTP, resend | Wait past expiry, request new OTP | New OTP works | 04 | Pass |
| U-05 | Face match fails | Attempt in dim light | Not submitted, retry help shown | 05 | **Fail (D-02)** |
| U-06 | Submit at 31 Dec 23:59 | Submit with test clock | Fee Rs 0, "Free" label | 02,06 | **Fail (D-01)** |
| U-07 | Submit at 1 Jan 00:00 | Submit with test clock | Rs 75 shown before submission | 02,06 | Pass |
| U-08 | Same email as current | Enter current email | Clear message | 03 | Pass |
| U-09 | Check URN status and mail | Track URN, open confirmation email | Status and confirmation shown | 07,08 | Pass |

Result: 9 run, 7 passed, 2 failed (fictional sample data).
