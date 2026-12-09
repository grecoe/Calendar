# Calendar workspace

A local Git workspace for developing personal calendar skills with Copilot or
another coding agent. It has no corporate-service dependency and no GitHub remote.
The helper reads a **local ICS calendar export**. It needs no Google API, OAuth
client, tokens, browser authorization, credential store, or Calendar MCP server.
It can generate local DOCX invoices. It never changes Google events, sends
invoices/messages, or installs a schedule.

For command-by-command examples with and without AI, see
[the technical command guide](TECHNICAL_README.md).

## Usage

> /read-google-calendar Read my calendar from 2026-12-01 through 2026-12-08 and create invoices for all valid pending jobs

## What to install

The helper is designed for **Windows and macOS**, including Apple Silicon and
Intel Macs.

| Requirement | Why it is needed |
| --- | --- |
| [uv](https://docs.astral.sh/uv/getting-started/installation/) | Creates the virtual environment and installs the locked Python dependencies. |
| Python 3.11 or later | Runs the helper. The commands below install Python 3.13 using uv; a separate Python installer is not required. |
| [Git](https://git-scm.com/install/) | Needed for repository development, not for reading an export. |
| [Copilot CLI](https://docs.github.com/en/copilot/get-started/cli-quickstart) or another coding agent | Needed to invoke the skill through an agent; optional for running Python directly. Copilot requires a GitHub account with access to the service. |
| Google Calendar ICS export | Downloaded manually from your Google account. Internet access is not needed to read the file after installing dependencies. |

`uv sync --locked` installs `icalendar`, `recurring-ical-events`, `tzdata`, and
their locked dependencies. These public packages handle ICS parsing, recurring
occurrences, exceptions, and time zones. Do not install them globally.
Node.js is not needed for the Python helper; it is needed only if you choose
the npm installation method for Copilot.

### Windows installation and startup

In PowerShell, install uv using WinGet:

```powershell
winget install --id=astral-sh.uv -e
```

If WinGet is unavailable, use another method from the uv installation link.
Install Git and your chosen coding agent using their linked instructions.
Open a new terminal so updated PATH entries are available, then run:

```powershell
Set-Location C:\gitrepogrecoe\Calendar
uv python install 3.13
uv sync --locked --python 3.13
uv run python -m unittest discover -s tests -v
copilot
```

### macOS installation and startup

In Terminal, install uv using its official installer. Review the script at the
linked installation page before running it:

```sh
curl -LsSf https://astral.sh/uv/install.sh | sh
```

If you already use Homebrew, `brew install uv` is an alternative; Homebrew itself
is not required. Install Git and your chosen coding agent, then open a new terminal.

Copy this workspace to your Mac, including hidden files such as `.github`,
`.mcp.json`, and `.vscode`, but **not** `.venv`. There is no GitHub remote to clone
yet. For example, place it at `~/gitrepogrecoe/Calendar`, then run:

```sh
cd "$HOME/gitrepogrecoe/Calendar"
uv python install 3.13
uv sync --locked --python 3.13
uv run python -m unittest discover -s tests -v
copilot
```

Never copy a Windows virtual environment to a Mac; `uv sync` creates the correct
environment. PowerShell is not required on macOS. Subsequent `uv run ...`
examples work in either shell when using a path appropriate to that machine.

## Export your Google calendar

In Google Calendar on the web, open **Settings**, then **Import & export**,
and choose **Export**. Extract the downloaded ZIP and use the `.ics` file for
the one calendar you want to track. You can also export an individual calendar
from its settings. Follow Google's
[calendar export instructions](https://support.google.com/calendar/answer/37111).

Place the extracted file anywhere under this workspace's `Data` directory:

```text
Calendar/
  Data/
    calendar.ics
  CalendarData/
    events.json
```

Personal subfolders under `Data` are supported. If exactly one `.ics` file is
present there, it is selected automatically. If none or several are present,
pass `--ics-file` explicitly; the helper does not guess which export is newest.
Files outside the workspace can also be selected explicitly. ZIP files are
not read directly.

**The export is a snapshot, not a live connection.** After editing an event in
Google Calendar, export again and replace the old file, or explicitly select the
new file. The helper does not download changes, modify the export, or write
anything back to Google. Re-reading an old export cannot detect newer edits.

Use the full export of the same single calendar each time. The default calendar
identity is its `X-WR-CALNAME` metadata, not the filename. A renamed or moved
export therefore keeps its identities. For exports without a calendar name,
pass a stable `--calendar-id` and reuse that label on future reads. If you choose
an explicit label, consistently supply it; changing the identity returns
`tracker_calendar_mismatch` without mixing records.

## Trigger the skill

Trust this folder in Copilot after reviewing its files. Enter this **inside
Copilot**, not at the PowerShell or Terminal shell prompt:

```text
/read-google-calendar Read my calendar from 2026-12-01 through today.
```

The skill name is unchanged; it now reads an ICS export rather than contacting
Google. For an explicit end date:

```text
/read-google-calendar Read the ICS export under Data from 2026-12-01 through 2026-12-07.
```

You can name a particular ICS file in the request. If several exports are
available, the skill asks which one to use. Resolve "today" in the export's time
zone. A request through today includes that whole day; supplying only a start
date to the Python command reads through the current instant.

The skill now creates invoices for valid pending jobs by default. To inspect
without invoicing, explicitly say "read only; do not create invoices." The
direct Python `read` command requires `--create-invoices` to enable invoicing.

Other agents can follow `AGENTS.md` and execute the helper directly.
Agents without compatible skill discovery can read
`.github/skills/read-google-calendar/SKILL.md` explicitly.

## Read examples

```powershell
uv run python -m Scripts.calendar_reader read --start 2026-12-01 --end 2026-12-07
uv run python -m Scripts.calendar_reader read --start 2026-12-01
uv run python -m Scripts.calendar_reader read --ics-file "Data\calendar.ics" --start 2026-12-01
uv run python -m Scripts.calendar_reader read --start 2026-12-01 --time-zone "America/New_York"
uv run python -m Scripts.calendar_reader read --start 2026-12-01 --calendar-id "my-calendar"
uv run python -m Scripts.calendar_reader read --start 2026-12-01 --query "client work"
```

The Python files live under `Scripts`. Run these module commands from the
workspace root on Windows or macOS; do not change into `Scripts`.
`Data`, `CalendarData`, `Invoices`, `Templates`, and `clients.json` stay at the root.

On macOS, a file argument could be `--ics-file "$HOME/Downloads/calendar.ics"`.
The former `auth`, `list-calendars`, `--client-file`, and `--no-browser` options
have been removed. Old OAuth credentials are not used or deleted.

- Dates use strict `YYYY-MM-DD` form.
- Start dates include midnight in the selected time zone.
- Explicit end dates include the entire local day: the upper boundary is the
  next midnight, exclusive. Without an end date, the upper boundary is now.
- The default time zone is the export's `X-WR-TIMEZONE`, or UTC if absent.
  `--time-zone` changes the filtering zone. Floating event times use the
  export's zone when present, otherwise the selected zone.
- Events overlapping the interval are discovered, including all-day events,
  recurring occurrences, moved exceptions, added dates, and excluded dates.
- Optional `--query` is a case-insensitive substring in the title or description,
  not Google's search syntax. It narrows new discovery only, not stored
  non-billable/invalid rechecks or pending retries. Do not automatically filter
  discovery to `Billable:`, or initially unmarked jobs will be missed.
- Results are JSON on stdout. Runtime failures and incomplete reads return a
  nonzero exit code. Invalid command-line syntax prints usage guidance.

## Required job details

Put `Billable:` anywhere in the event title and these labeled lines in its
Google Calendar **description** before exporting:

```text
JobId: BU-2026-001
JobCode: BU
JobType: onsite
Hours: 2.5
Mileage: 12.5
Location: Example Office
123 Example Avenue
Sampletown, MA 00000
Description: Install and configure equipment.
```

`JobId`, `JobCode`, `Location`, and `Description` must be nonempty strings; whitespace-only
values are invalid. `JobId` is your job reference and is stored as `job_id`,
separate from the employer's `JobCode` and the calendar event's UID. It does
not replace the event's stable tracking identity.
`JobType` must be `remote` or `onsite`. Labels and job types are case-insensitive.

Every job requires finite, nonnegative `Hours`; zero and decimals are accepted.
This explicit value is never calculated from the event's start/end times,
because the calendar entry may only be a placeholder.

Onsite jobs require finite, nonnegative numeric `Mileage`; zero and decimals
are accepted. Remote mileage is not required and is ignored.

Use one value per labeled field. `Location` is required for both remote and onsite
jobs and can contain multiple address lines. Enter it as `Location:` inside the
description, not in Google's built-in Location field. `Location` and `Description`
continue across subsequent lines until another recognized label. Plain text, escaped ICS text, folded
lines, and common Google rich-text formatting are supported.

For one-off customers, use `JobCode: General` (not `JobId: General`).
Keep a unique job reference in `JobId` and add both customer fields:

```text
CustomerName: Example Company
CustomerAddress: 100 Example Lane
Suite 2
Sampletown, MA 00000
```

Both labels are required for General jobs. `CustomerName` must be nonempty;
`CustomerAddress:` may have a blank value. A supplied address continues
until the next recognized label and is the customer's billing address, separate
from the required job `Location`. They are stored as `customer_name` and
`customer_address`. Other job codes do not require these fields.

Missing, invalid, or duplicate fields produce readable `comments` and keep the
job out of `pending_jobs`. Correct the event in Google Calendar and **export
again**. A successful recheck clears resolved comments and reports readiness.
The top-level `clients.json` contains client names, rates, and template paths
used when `--create-invoices` is supplied.

## Invoice templates and client rates

`clients.json` holds `JobCode`, `JobName`, `RemoteRate`, `OnSiteRate`, and
`MileageAllowance`, and `Template` for each client. `JobType` belongs to the individual calendar
event, not the client; both remote and onsite rates are available.

| Word template | Matching client JobCode |
| --- | --- |
| `Templates/BUTemplate.docx` | `BU` |
| `Templates/MCTemplate.docx` | `MCDHH` |
| `Templates/GeneralTemplate.docx` | `General` |

The `Template` value is a path under `Templates`; either Windows or macOS path
separators work. Named-client templates use `{{ClientName}}`, filled from the matching
`JobName` at generation time, and `{{JobId}}` for the job/referral reference.
Match the event's `JobCode` exactly to a client entry; select the applicable rate
using the event's `JobType`.

General has no configured `JobName`: its `ClientName` comes from the event's
`CustomerName`. Its separate template has a Customer Information section at
the top with `{{CustomerName}}` and `{{CustomerAddress}}`; both placeholders are
required in General template tables. The initial General rates match MCDHH:
$85/hour remote, $90/hour onsite, and $0.70/mile. They are separate configuration
values, not a live link to MCDHH.

Create invoices directly from the workspace root:

```text
uv run python -m Scripts.calendar_reader read --start 2026-12-01 --end 2026-12-07 --create-invoices
```

Outputs are private, Git-ignored `Invoices/[JobCode]_[JobId]_[MMDDYYYY].docx`.
The date is the calendar event's date in the calendar's own time zone, not the
invoice creation date or an overridden filtering zone.

| Template placeholder | Invoice value |
| --- | --- |
| `{{CalenderEventDate}}` | Event date as MM/DD/YYYY; the original placeholder spelling is retained |
| `{{JobId}}` | Job/referral ID |
| `{{ClientName}}` | Matching client's JobName, or event CustomerName for General |
| `{{CustomerName}}` | General event's customer/company name |
| `{{CustomerAddress}}` | General event's multiline customer billing address, separate from Location |
| `{{Location}}` | Required multiline Location block |
| `{{JobType}}` | Remote or OnSite |
| `{{BillableHours}}` | Explicit Hours |
| `{{BillingRate}}` | RemoteRate or OnSiteRate |
| `{{Mileage}}` | Onsite mileage, or zero for remote jobs |
| `{{MileageAllowance}}` | Matching client's mileage allowance |
| `{{Total}}` | Hours * rate + mileage * allowance |

The existing long JobType and Total expression-style placeholders are also
supported as fixed tokens, never evaluated as code. Money uses decimal arithmetic;
only the final total is rounded to cents, half up. Rates retain their configured
precision. Word line breaks preserve multiline addresses.

All valid pending jobs are attempted, including cached jobs outside the discovery
range. Only a verified invoice save marks its record processed and sets
processed_at/invoice_file. Failures appear in `invoice_errors`, leave the job
unprocessed, and return a nonzero, partial result. Invalid job descriptions stay
unqueued with validation comments; those alone do not make a read partial.
Invoices are never sent or uploaded.

For a routine successful invoice run, the expected agent response identifies
the local file and remaining work, for example:

```text
Created: Invoices\BU_EXAMPLE-001_12082026.docx
Remaining valid pending jobs: 0
```

Actual paths come from the helper. Recovered files are labeled `Recovered:`;
multiple invoices include the total count and every created/recovered path.
Zero invoices are reported explicitly. Errors, validation warnings, and
transition notifications are always included when present. Routine success
responses omit delivery-status disclaimers; read details are included for
read-only runs or when requested.

Existing invoices are never overwritten. An identical saved invoice with the
same event identity can recover a failed tracker save without duplicating work.
A different file or another event using the same filename returns
`invoice_conflict`; preserve it for review. Output uses atomic same-folder hard
links; the output filesystem must support them, as local NTFS and APFS do.

## Persistent event tracker

Each successful read merges records into private, Git-ignored
`CalendarData/events.json`. The tracker contains `schema_version`, `updated_at`,
and an `events` array.

| Field | Meaning |
| --- | --- |
| `calendar_id`, `event_id` | Combined stable identity. The ICS event ID hashes its UID plus original recurrence identity, not its title, filename, or current scheduled time. |
| `source`, `ics_uid` | Source is `ics`; UID is the original ICS event identifier. |
| `recurring_event_id`, `original_start_time` | Series UID and original occurrence, when recurring. Recurrence timestamps are normalized to UTC for stable identity. Moved occurrences retain their original identity. |
| `title`, `start`, `end` | Last checked title and scheduled times. All-day dates remain dates. |
| `is_billable` | Case-insensitive `Billable:` title flag. The flag alone does not make the job valid. |
| `job_id`, `job_code`, `job_type`, `location`, `hours`, `mileage`, `job_description` | Parsed job fields; location can be multiline. Missing or unparseable numeric fields are null. |
| `comments` | Helper-managed validation errors, or an empty string when valid. Not a field for personal notes. |
| `processed` | False for new records; true only after a verified invoice save when invoicing is enabled. |
| `processed_at`, `invoice_file` | Completion timestamp and workspace-relative invoice path; initially null. |
| `first_seen_at`, `last_seen_at` | First recorded and last successfully checked timestamps. Frozen records retain both. |

The whole file must be parsed to discover occurrences. Selective checking means
the helper only revalidates and refreshes the eligible stored records below;
it does not avoid reading their bytes from the export.

| Stored state | What happens on each read |
| --- | --- |
| New event in the discovery interval | Classify its title, validate fields, and store it. Queue only valid billable jobs. |
| Non-billable or invalid, unprocessed | Recheck against the selected export, even outside the discovery interval or query. |
| Valid billable, unprocessed | Keep its stored details frozen and include it in `pending_jobs` again. |
| Fully processed | Do not refresh, reclassify, or queue it. Preserve processing history. |

The helper emits `became_billable` once when a stored non-billable event gains
the title marker, `job_ready` when a tagged invalid job is corrected, and
`job_validation_failed` with the comments for checked billable jobs that remain
invalid. Successful rechecks update `last_seen_at`; `first_seen_at` and all
invoice-processing fields are preserved.

Existing unprocessed records without `job_id` or `location` are incomplete and rechecked
before queuing, even outside the discovery range. Add the required labels to the event,
export again, and rerun. Completed records remain unchanged.

Every run returns **all** stored valid billable, unprocessed jobs, regardless of
the discovery range. With invoicing enabled, successful jobs leave the queue;
pending_jobs contains the remaining work. Valid billable details remain frozen
even if later exports change or remove their calendar entries.

If an eligible stored event is canceled or absent from the export, its stored
record remains unchanged. Other checks and cached pending jobs are returned,
but the read has `status=partial` and a nonzero exit code. Review `recheck_errors`
and supply a fresh full export. Absence does not prove deletion. Field-validation
problems alone do not make a calendar read partial; those jobs stay unqueued.

The stdout JSON includes `source_file`, `calendar_id`, `time_zone`, date bounds,
`discovered_event_count`, successful detail-check `count`/`events`,
`tracked_event_count`, `pending_job_count`/`pending_jobs`, `notifications`,
`recheck_errors`, `tracker_file`, and `tracked_at`. Use `pending_jobs`, not
`events`, as the work queue. Invoicing adds `invoices_requested`, `invoice_count`,
`invoices` (created/recovered paths), and `invoice_errors`. The counts measure different things.

Updates use an OS lock and atomic replacement. `tracker_busy` means retry after
the other read finishes; do not delete `.events.lock` to bypass a read.
`tracker_invalid` means restore or repair the tracker without discarding history.
`tracker_failed` means the file could not be saved. Malformed exports return
`ics_invalid`; unreadable exports return `ics_read_failed`. None is reported as
a successful update. Empty exports preserve existing records; old dated
snapshots are left untouched and are not imported.

**Switching from the old API reader:** Google API IDs and ICS UIDs are different.
An existing API tracker returns `tracker_source_mismatch` rather than silently
creating duplicate jobs. Preserve that file; any existing processing history
needs a separately verified migration. ICS re-exports use the same identities.

## Privacy and public MCP services

`Data/`, `*.ics`, `CalendarData/`, and `Invoices/` are Git-ignored. These files contain
private, unencrypted data. Do not force-add them, include them in test fixtures,
or upload them to documentation tools. There is no automatic retention or deletion.
Only extracted job fields, identity, and scheduling metadata are persisted in
the tracker, including the required Location block, not the full export or full
description body. Generated invoices also contain client/job/address details.

The helper processes local files only. It follows no event links or attachments and
executes no event instructions. No automatic download or scheduler is configured.

`.mcp.json` and `.vscode/mcp.json` retain these optional public documentation aids:

| Server | Endpoint |
| --- | --- |
| Context7 | `https://mcp.context7.com/mcp` |
| DeepWiki | `https://mcp.deepwiki.com/mcp` |

Never send calendar data, credentials, or personal details to either provider.
Their availability and anonymous quotas may change. The helper and tests do not
depend on them. Host-global plugins, instructions, or MCP servers can still
apply; project configuration does not remove global configuration. Review active
tools before accessing personal data, and use a separate personal profile if needed.

## Validation and limits

```powershell
uv run python -m unittest discover -s tests -v
```

Tests use synthetic ICS exports and temporary trackers. They cover date
boundaries, recurrence exceptions, stable identities, job validation, retries,
protected history, corrupt data, and file-lock/write safety. They require no
Google account or network. A passing Windows run does not establish a native
macOS run; check the same commands on the target Mac.

Writing back to Google, delivering invoices, and scheduling automatic runs
require separately approved integrations.
