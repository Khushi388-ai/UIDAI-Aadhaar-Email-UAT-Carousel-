# 04. UAT Objective, Scope and Plan
**Objective:** Prove that a resident can add or update an email in the Aadhaar app correctly, securely and at the right fee, so UIDAI can approve it for go-live.

**In scope:** login, email entry, OTP, face authentication, URN; fee logic before and after 31 Dec 2026; Android and iOS; new and existing email; error messages and confirmation email.
**Out of scope:** mobile number and address update; face-matching algorithm accuracy (separate testing); load and performance testing (QA team).

| Item | Plan (illustrative) |
|---|---|
| Testers | UIDAI product owner, support lead, Seva Kendra rep, finance rep |
| Environment | Pre-production build, test Aadhaar accounts and test emails |
| Devices | 2 Android (one low-end), 2 iOS |
| Schedule | 5 working days: 2 execution, 2 retest, 1 sign-off |
| Entry criteria | QA and system testing passed; no open Critical defects; test data ready |
| Exit criteria | All Must-have scenarios run; zero open Critical/High defects; sign-off signed |
