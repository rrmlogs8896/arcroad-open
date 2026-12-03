# Privacy and applicable law

The full, plain-language privacy notice for the website is at
https://arcroad.org/privacy/. This file records the same facts for reviewers
and developers.

## What arcroad holds

| Data | Personal? | Where it lives | Kept for |
|---|---|---|---|
| Road measurements (this repository) | No | Public, ODbL | Permanently |
| Visit totals (daily page loads, country, device type) | No, aggregated by the host | Cloudflare | Host default |
| Volunteer sign-ups: random device code, area typed, ways to help, time offered | No name, email, phone or IP kept with it | Private store, and a private spreadsheet for follow-up | Until the person asks for deletion, or 12 months of inactivity |
| Emails, reports and feedback | Yes (an email address, if the person sends one) | Private mailbox, and a private spreadsheet for follow-up | Until resolved, then up to 12 months |
| Drive photos | Could include faces and plates | Raw photos private; only blurred photos published | Raw photos kept privately as evidence |

Public pages set no cookies and use no advertising trackers, accounts or
location permission. Two private areas are the only exceptions: a
passcode-protected preview made for competition judges sets one sign-in cookie
limited to that preview, and the owner-only admin area uses the hosting
provider's sign-in. Neither is open to the public.
The open code collects no personal data at all, which is enforced by
`tests/test_privacy.py` on every push.

## Laws followed

- Digital Personal Data Protection Act, 2023 (India), and its rules as notified.
- Information Technology Act, 2000, and the IT (Reasonable Security Practices
  and Procedures and Sensitive Personal Data or Information) Rules, 2011.
- IT (Intermediary Guidelines and Digital Media Ethics Code) Rules, 2021, for
  grievances and removal (see `CONTENT-POLICY.md`).

## Your rights

Anyone can ask to see, correct or delete what arcroad holds about them by
emailing hello@arcroad.org. Requests are answered within 30 days.

## Security

- Secrets never reach the browser. Server functions hold the minimum data.
- Dependencies are watched by Dependabot, and the code is scanned by CodeQL.
- Security issues: see `SECURITY.md`.
- If personal data is ever exposed, affected people and the Data Protection
  Board of India will be told as the law requires.
