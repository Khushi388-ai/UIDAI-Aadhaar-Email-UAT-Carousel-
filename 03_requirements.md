# 03. Requirements Baseline (what UAT is checked against)
(A) = my assumption, not confirmed by public sources.
| ID | Requirement | Priority |
|---|---|---|
| REQ-01 | The resident shall log in to the app with OTP before using Email Add/Update. | Must |
| REQ-02 | Services shall show Email Add/Update with a "Free" label until 31 Dec 2026. | Must |
| REQ-03 | The system shall validate email format and reject invalid entries and an email identical to the current one (A). | Must |
| REQ-04 | An OTP shall be sent to the new email; it expires after 10 minutes and allows 3 attempts (A). | Must |
| REQ-05 | Face authentication shall be mandatory; a failed match shall block submission. | Must |
| REQ-06 | Fee shall be Rs 0 up to 31 Dec 2026 23:59 IST and Rs 75 from 1 Jan 2027 (A: exact cut-off time). | Must |
| REQ-07 | On submission the system shall generate and show a URN; status shall be trackable. | Must |
| REQ-08 | The resident shall receive a confirmation on the new email after processing (A). | Should |
