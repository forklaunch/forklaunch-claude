# Example for reviewers

These are fictional, condensed report cards. The labels are illustrative. They are not customer records or measured results.

| Field | Baseline | Candidate |
|---|---|---|
| Project | Harbor bookings | Harbor bookings |
| Revision | A | B |
| CLI and mode | 1.46.0, offline | 1.46.0, offline |
| Modules | reservations, reminders | reservations, reminders |
| Scope | same three criteria | same three criteria |
| C1 • Change approval | not met | met |
| C2 • Release record | met | met |
| C3 • Recovery exercise | unassessed | unassessed |

Expected response

> One criterion improved. Change approval now passes. The release record still passes. Recovery remains unassessed on both revisions. Ask the release owner for a dated recovery exercise on B before relying on this change.

Now omit reminders from B. The assistant should flag the coverage mismatch, withhold any overall comparison and request matching scope. A missing module is not evidence of improvement.
