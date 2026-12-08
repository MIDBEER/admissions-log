<p align="center">
  <img src="docs/images/banner.png" alt="Admissions Log: every contact with a prospective family, from first enquiry to the first 90 days" width="100%" />
</p>

<p align="center">
  <img src="docs/images/badges/google-apps-script-4285f4-ed1934.svg" alt="Google Apps Script" />
  <img src="docs/images/badges/google-sheets-34a853-4c2951.svg" alt="Google Sheets" />
  <img src="docs/images/badges/javascript-v8-f7df1e-ae288c.svg" alt="JavaScript V8" />
  <img src="docs/images/badges/ui-thai-0f1e35-c874ca.svg" alt="UI: Thai" />
</p>

Admissions Log turns the Google Sheet an admissions team already works in into a small case-management tool. Every contact with a prospective family is logged in one place, follows a seven-stage journey from first enquiry to the first 90 days after the child starts, and always has a next step, a due date and an owner. History cannot be quietly rewritten, response times are measured, and confirmed families get a welcome checklist of their own. It was built for a school's admissions office, and this repository is a demo copy: the families, staff and records shown are fictional.

The source code is private. This repository presents the project: what it does, how it is built, and screenshots.

## Screenshots

<table>
  <tr>
    <td colspan="2"><img src="docs/images/dash.png" alt="Dashboard: KPI tiles for response time, overdue follow-ups and checklist care calls, the follow-up list and families by stage and status" /></td>
  </tr>
  <tr>
    <td colspan="2"><img src="docs/images/person.png" alt="Per-family view: stage progress, next step, welcome checklist progress with 90-day care calls and the contact timeline" /></td>
  </tr>
  <tr>
    <td width="45%" valign="top"><img src="docs/images/entry.png" alt="Contact entry form with child, parent, stage, direction, channel, summary, outcome and next step" /></td>
    <td width="55%" valign="top"><img src="docs/images/manage.png" alt="Edit and delete window listing logged contacts" /></td>
  </tr>
  <tr>
    <td colspan="2" align="center"><sub>Screenshots use invented demo data. The interface is in Thai.</sub></td>
  </tr>
</table>

## Features

| Area | What it does |
|---|---|
| Admission menu | A menu inside the spreadsheet opens four windows: log a contact, edit or delete, dashboard and per-person view, plus tools to create a child's checklist and refresh the checklist overview |
| Contact entry | One form for each contact: child as "nickname / class", parent, stage 1 to 7, who contacted whom, channel, summary, concerns, promises made, outcome, next step, due date and owner |
| Checked on save | The date cannot be in the future; open cases must have a next step, a due date (no earlier than the contact and at most 400 days out) and an owner; families that decline or withdraw must have a reason and where they went instead |
| Response time | A first enquiry records its source and when it was received and answered. The minutes are worked out for you, even across midnight, and shown against the standard: 1 hour in working hours, 24 hours outside them |
| Locked history | Lines logged before today cannot be changed, in the form or by typing in the sheet; a mistake is fixed by adding a correction line with a reason. Today's lines can still be edited or deleted with a reason, and the old values are kept in a change-log tab |
| Automatic stamps | Date, time, "logged at" and "logged by" fill themselves in, whether a line comes from the form or is typed straight into the sheet |
| Tamper check | Each time the file opens, the log is compared with a hidden copy; lines that were deleted, sorted or moved outside the normal flow are written to the change log and counted on the dashboard |
| Data erasure | A named data steward can erase a family under data-protection law: every log line, the hidden copy, old traces in the change log and the child's checklist tab. Only a note of the erasure is kept (when, how many lines, by whom, why), with no personal data |
| Welcome checklist | A tab per child, created from a template only once the family has confirmed. Its header pulls from the log, marking an item done stamps the date, and it tracks the care calls and meetings of the first 90 days |
| Checklist overview | One list of every child's checklist (progress, overdue items, care calls due and done) built from live formulas; updating the template can be pushed to existing tabs without touching anything staff typed by hand |
| Dashboard | KPI tiles such as new families this month, average first-reply time, share answered on time, follow-ups overdue or due within 2 days, families confirmed without a checklist and lines changed outside the normal flow; the follow-up list; families by stage, status, source and reason |
| Per-person view | For one child: the stage bar, contact details, next step, checklist progress, 90-day care calls and the full contact timeline, with a correction button on each line. A second mode groups the open work by staff member |

## Highlights

- **Lives where the team already works.** It is a script bound to the admissions spreadsheet, not a separate app. Staff can use the windows or type in the sheet as before; both paths get the same automatic stamps and the same lock on older lines, so the safeguards do not depend on changing habits.
- **An append-only log without a database.** Every saved line is mirrored to a hidden copy. When someone edits an older line in the sheet, the edit trigger puts the original back, but only if the rest of the row still matches the copy, so a sort or a deleted row is reported rather than overwritten with the wrong values.
- **No lost or stale writes.** Saves and deletes run under a document lock. Each line the windows show carries a fingerprint of its contents, and a save is refused if the line changed since it was opened.
- **Safe against the usual spreadsheet accidents.** If someone inserts or moves a column, the script notices that its stamp column has moved and stops writing, with a warning, instead of filling the wrong cells. The dashboard reads named ranges, so adding rows to a summary tab does not break it, and formula cells in each checklist warn before they are typed over.
- **Privacy built in.** Children are logged by nickname and class, erasure is limited to one named person and leaves an audit note without personal data, and every deletion or correction records who did it and why.
- **Tested without Google.** A Node self-check runs the real script against in-memory fake sheets and covers validation, saving and corrections, deletion, the tamper check, erasure and the checklist formula sync. A local preview with invented data is how these screenshots were made.

## Tech stack

- **Platform:** Google Apps Script (V8 runtime), bound to a Google Sheet
- **Data:** Google Sheets tabs for the log, its hidden copy, the change log, family status, KPI formulas, the overview and one checklist per child
- **Front end:** one HTML page with plain JavaScript and CSS, opened as dialog windows from the sheet menu
- **Automation:** simple triggers for edits and file open, document locks, protected ranges and named ranges
- **Testing:** Node.js self-check with fake sheet objects

## Architecture

```mermaid
flowchart LR
    S["Admissions staff"] -->|menu| W["Dialog windows<br/>entry, edit or delete,<br/>dashboard, per person"]
    S -->|types in the sheet| E["Edit trigger<br/>stamps, lock old lines,<br/>mirror to hidden copy"]
    W -->|google.script.run| F["Server functions<br/>validate, save, correct,<br/>delete, erase, read views"]
    O["Open trigger"] --> C["Tamper check and<br/>checklist overview refresh"]
    F --> LOG[("Contact log")]
    E --> LOG
    F --> AUD[("Change log")]
    C --> AUD
    E --> SH[("Hidden copy")]
    C --> SH
    LOG --> KPI["Family status and<br/>KPI formula tabs"]
    KPI --> F
    LOG --> CL["Welcome checklist<br/>tab per child"]
    CL --> OV["Checklist overview"]
```

The script has two server modules and one page. The sheet module owns the menu, the edit and open triggers, the hidden copy and the checklist tabs. The window module validates and writes entries, keeps the change log, handles erasure and serves the data for the dashboard and per-person views. A single HTML page renders all four windows.

## Notes

Demo copy: the families, children, staff and dates in the screenshots are invented, and staff appear only as placeholders.

## Author

Built by **Waramet Densaimat** ([@MIDBEER](https://github.com/MIDBEER)).
