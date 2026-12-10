# Calendar events and consolidated invoices

Put `Billable:` anywhere in the event title. Put the labeled fields below in
the event **description**, not Google's built-in Location field. Labels and
job types are case-insensitive; **JobCode is case-sensitive**.

## Select a client/template

| JobCode | Template | Recipient | Extra required description fields |
| --- | --- | --- | --- |
| `BU` | `BUTemplateNew.docx` | Configured Boston University recipient | None |
| `MCDHH` | `MCDHHTemplateNew.docx` | Configured MCDHH Accounts Payable | `RequestId` |
| `DPC` | `DPCTemplateNew.docx` | Event customer | `CustomerName`, `CustomerAddress` |
| `Harvard` | `HarvardTemplateNew.docx` | Event customer | `CustomerName`, `CustomerAddress` |
| `General` | `GeneralTemplateNew.docx` | Event customer | `CustomerName`, `CustomerAddress` |

`BaseTemplateNew.docx` is the common layout. The other new templates share it;
MCDHH adds a Request ID column and a fictional vendor code. Original source
invoices and older templates have not been changed.

## Fields shared by every job

| Label | Requirement |
| --- | --- |
| `JobCode:` | One exact code from `clients.json` |
| `JobType:` | `remote` or `onsite`; use `onsite` for mixed remote/onsite work |
| `Hours:` | Total billable hours: finite, numeric, nonnegative; decimals and zero allowed |
| `Location:` | Nonempty, possibly multiline; use `Remote` for remote work |
| `Description:` | Nonempty assignment description; may span lines |
| `Mileage:` | Required finite, nonnegative miles for onsite/mixed jobs; use `0` when none; ignored for remote jobs |
| `OnSiteHours:` | Optional onsite portion of Hours; defaults to all Hours for onsite jobs, zero for remote jobs |
| `JobId:` | Optional personal reference; omit the label if unused |

`OnSiteHours` must be between zero and Hours. For a remote job it must be zero
if supplied. The remaining `Hours - OnSiteHours` are remote hours. Do not list
the same assignment as both a mixed event and separate remote/onsite events.

The calendar supplies the service date and scheduled start/end times; the
description does not need a date or time label. Times and dates printed for
assignments use the export's calendar time zone, not an overridden filtering
zone. All-day events print `All day`. Scheduled duration never supplies Hours.
An event crossing the billing-span boundary is included once, with its full
explicit Hours, not prorated or split.

MCDHH requires a nonempty `RequestId:` (preserve leading zeros). This is the
vendor's request reference, not the calendar UID or an invoice number. It may
repeat across assignments; each calendar occurrence has its own tracking ID.
Other codes do not require a request ID or a JobId.

For DPC, Harvard, and General, `CustomerName:` must be nonempty and the
`CustomerAddress:` label must be present. Its value may be explicitly blank or
multiline. This is the **billing** address, distinct from the job Location.
Within DPC or Harvard, every included job must specify the same recipient
name/address; a mismatch blocks that company's invoice rather than guessing.
General additionally groups by recipient, so different customers never share
an invoice.

Location, Description, and CustomerAddress continue until the next recognized
label. Use one instance of each label; duplicates are errors. Correct invalid
events in Google Calendar and export again. Invalid jobs are not invoiced.

## Examples

### BU remote

```text
JobCode: BU
JobType: remote
Hours: 8
Location: Remote
Description: Scheduled interpreting coverage.
```

### MCDHH mixed assignment

```text
JobCode: MCDHH
RequestId: 000123
JobType: onsite
Hours: 6
OnSiteHours: 2
Mileage: 50
Location: Example Learning Center
100 Example Road
Sampletown, MA 00000
Description: Four remote hours and two onsite hours.
```

This example bills `4 * 79 + 2 * 84 + 50 * 0.70 + (50 / 50) * 39.50`,
or **$558.50** with the initial MCDHH configuration.

### DPC onsite

```text
JobCode: DPC
JobType: onsite
Hours: 3.5
Mileage: 50
Location: Example Conference Center
Description: Evening interpreting assignment.
CustomerName: Example Consortium
CustomerAddress: 200 Example Avenue
Suite 2
Sampletown, MA 00000
```

### Harvard onsite

```text
JobCode: Harvard
JobType: onsite
Hours: 11
Mileage: 0
Location: Example Campus
Description: Conference interpreting.
CustomerName: Example University
CustomerAddress:
```

### General remote

```text
JobCode: General
JobType: remote
Hours: 2
Location: Remote
Description: Remote interpreting assignment.
CustomerName: Example Company
CustomerAddress: 300 Example Lane
```

## Rates and reimbursement

All amounts are editable in the root `clients.json`; do not put rates in
calendar events.

| JobCode | Remote/base per hour | Onsite per hour | Mileage per mile | Travel |
| --- | ---: | ---: | ---: | --- |
| BU | $86 | $91 | Unconfirmed (`null`) | Disabled |
| MCDHH | $79 | $84 | $0.70 | Miles / 50 * $39.50 |
| DPC | $79 | $84 | $0.70 | Miles / 50 * $39.50 |
| Harvard | $115 | $120 | Unconfirmed (`null`) | Disabled |
| General | $79 | $84 | $0.70 | Disabled |

The supplied BU invoice explicitly shows $86 remote. DPC and MCDHH show a
$79 base and a $5/hour onsite supplement. Harvard's example shows $115 for
onsite work, not an observed remote rate. **At the user's direction**, every
observed rate is treated as a base with $5 added onsite, including Harvard:
its configured $115/$120 is an assumption, not the literal example's rate.
General uses the same $79/$84 state hourly defaults as MCDHH. These remain
separate editable configuration entries, not an automatic link between clients.
These are editable billing assumptions, not an externally verified rate schedule.

Positive BU/Harvard mileage blocks invoicing until MileageAllowance is
configured. Zero mileage is valid without an allowance. Do not substitute
zero for unknown allowances. DPC/MCDHH onsite travel earns **both** mileage
reimbursement and `Mileage / TravelMilesPerHour * TravelHourlyRate`. For mixed
work, list that assignment's travel mileage once. Remote mileage is ignored.

`TravelMilesPerHour` is the formula's assumed travel speed (50), not a measured
speed or a separate charge. `TravelHourlyRate` is the billable travel-time
rate ($39.50/hour), distinct from the interpreting rate. For 50 miles, the
formula bills one hour of travel ($39.50) **plus** $35.00 mileage reimbursement.
This additional travel-time charge is enabled only for DPC and MCDHH; matching
General's interpreting rates does not enable travel-time reimbursement.

Each line shows its service rates, total/onsite hours, mileage reimbursement,
travel reimbursement, and combined amount. Decimal arithmetic adds all
unrounded charges, then rounds **only the final invoice total** to cents,
half up. Intermediate amounts can therefore display more than two decimals.

## Billing date spans and overlap

Run from the repository root, for example:

```powershell
uv run python -m Scripts.calendar_reader read --start 2026-11-20 --end 2026-12-10 --create-invoices
```

The span need not align with a month. Explicit end dates include the whole
day; omitting the end reads through the current instant. Use explicit dates
for repeatable billing. The filtering zone determines span boundaries;
an event overlapping those boundaries is eligible. A snapshot cannot prove
that Google has no newer or omitted events; supply a fresh, full export.

The configured `InvoiceMode: "period"` creates **one invoice per code in this
span**, except General's necessary separation by recipient. The filename is
`Invoices\[JobCode]_[MMDDYYYY start]_[MMDDYYYY end].docx`. General adds a stable
opaque recipient suffix before the dates, not a customer's name.

The small heading table contains:

- **Invoice number:** `[ENTER INVOICE NUMBER]`, to fill in manually in Word.
- **Invoice date:** the span's final included date, not the individual job date.
- **To:** the configured institutional recipient or the event customer fields.
- **Billing period:** the requested inclusive dates.

Previously processed jobs in overlapping spans are reported in
`already_processed` / `already_processed_count` but are never added to a new
invoice or changed. Cached pending jobs outside the span remain pending.
Every read still returns the complete remaining valid pending queue.
Previously generated single-job invoices also remain processed and excluded.

An invalid billable job blocks its code's invoice; a billable job without a
code blocks consolidation because its recipient cannot be determined. A
partial read or `--query` also prevents consolidated invoice creation. This
avoids presenting an incomplete group as a complete invoice. Successful
groups may still complete when a different company's group fails.

Saving and marking all included jobs processed happen under the tracker
lock. Existing files are never overwritten. After a failed tracker save,
retry the **same date span** with unchanged billing configuration/templates
to recover the identical saved invoice. A different span containing events
already present in an unreconciled file returns `invoice_conflict`.
Late new jobs using an existing code/span filename likewise require review;
do not reset processing flags, delete an invoice, or invent a suffix.
After a successful run, manually editing the invoice number is expected and
does not undo processed status.

## Maintaining templates safely

The new files contain a fictional interpreter, address, example.com email,
reserved example phone number, and vendor code. No original document parts,
contacts, job rows, comments, or metadata are copied into them.
**Replace the fictional issuer details locally before using an invoice.**
Keep real issuer/client details in private copies and do not commit them.
Private copies can live in Git-ignored `Templates\private`; point Template
at the appropriate DOCX there.

Preserve the placeholders when customizing the layout. Header/summary tokens
are `{{InvoiceNumber}}`, `{{InvoiceDate}}`, `{{CustomerName}}`,
`{{CustomerAddress}}`, `{{PeriodStart}}`, `{{PeriodEnd}}`, `{{HoursTotal}}`,
`{{LaborTotal}}`, `{{MileageTotal}}`, `{{TravelTotal}}`, `{{InvoiceTotal}}`.
Exactly one table row must contain the line tokens `{{CalendarEventDate}}`,
`{{Time}}`, `{{Description}}`, `{{Location}}`, `{{BillableHours}}`,
`{{OnSiteHours}}`, `{{BillingRate}}`, `{{Mileage}}`, `{{MileageAmount}}`,
`{{TravelAmount}}`, and `{{LineTotal}}`; MCDHH also needs `{{RequestId}}`.
The helper repeats that row for each assignment. Word may split tokens across
runs; the helper handles that. Placeholder expressions are never executed.

`python -m Scripts.create_invoice_templates` reproducibly rebuilds the six
synthetic new templates only. It overwrites those generated files, so do not
use that command on customized public templates. It never opens the original
BU.docx, DPC.docx, Harvard.docx, or MCDHH.docx.

For another client, create a separate exact JobCode in clients.json, specify
its own rates and `InvoiceMode: "period"`, and point Template at a copy of the
base layout. Set `CustomerFromEvent` and `TravelEnabled` explicitly. A
configured recipient needs JobName and CustomerAddress; an event recipient
needs CustomerName and CustomerAddress in every included job. Add travel
speed/rate when enabled. The generator always validates recipient and rate
configuration before saving. Do not infer customer identity from event text.

Clients explicitly left in legacy `InvoiceMode: "job"` (also the default if
the setting is absent) retain the old single-job template/filename workflow.
They still need JobId for their legacy filenames and should not use the new
period templates.
