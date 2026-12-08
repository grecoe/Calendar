# Technical command guide

Run the calendar reader directly from a terminal, or ask Copilot to run the same
Python helper. Both paths use the same ICS file, validation rules, and private
tracker. AI is optional; it does not replace the job-validation logic.

For installation and exporting your calendar, see [README.md](README.md).

## Choose how to run

| | Without AI | With Copilot |
| --- | --- | --- |
| Where you type | PowerShell on Windows or Terminal on macOS | Launch Copilot from that shell, then type the skill request inside Copilot |
| Input | Python command with explicit dates and options | Natural-language request with dates and, optionally, a file |
| Execution | Local Python helper | Copilot invokes the local Python helper |
| Output | JSON and an exit code | A summary of the helper's results and errors |
| Account/network | No AI account; reads can run offline after setup | Copilot requires its own access/sign-in and an AI connection |
| Privacy | Calendar processing stays local; no model is involved | Prompts and tool output, including event details, may be processed by the configured AI provider |

Neither path needs Google OAuth, a Google Cloud project, or a Calendar MCP server.
The helper does not contact Google. Using Copilot is **not** an assurance that
event details remain entirely on your machine. Use the direct commands when
you want to avoid sending calendar content to an AI service.

## 1. Prepare the workspace

Install uv and your chosen Python version using the main README. Copilot is only
needed for the AI-assisted path.

**Windows: PowerShell**

```powershell
Set-Location C:\gitrepogrecoe\Calendar
uv python install 3.13
uv sync --locked --python 3.13
```

**macOS: Terminal**

```sh
cd "$HOME/gitrepogrecoe/Calendar"
uv python install 3.13
uv sync --locked --python 3.13
```

Adjust the workspace path if necessary. Do not copy `.venv` between Windows and
macOS; create it with `uv sync` on each machine.

Export the selected Google calendar, extract any ZIP, and place the `.ics` file
under `Data`, including any personal subfolder. If exactly one ICS file exists
there, no file argument is needed. If several exist, explicitly select one.
The helper never guesses which file is newest.

The Python helpers live under `Scripts`. Run them as modules from the workspace
root, not from inside `Scripts`; this invocation works on Windows and macOS.
`Data`, `CalDownloads`, `Templates`, and `clients.json` stay at the root.

Every example below assumes you are in the workspace root. Commands containing
`Data\calendar.ics` or `Data/calendar.ics` are examples: replace that argument
with your actual export path.

## Calendar event format

Put `Billable:` anywhere in the Google Calendar event's **title** to make it a
billable candidate. The match is case-insensitive. Put the job fields below
in the event's **description** box, one labeled value per field, then export
the calendar.

**Example title**

```text
Billable: Equipment setup
```

**Onsite job: event description**

```text
JobId: BU-2026-001
JobCode: BU
JobType: onsite
Hours: 2.5
Mileage: 12.5
Description: Install and configure equipment.
```

**Remote job: event description**

```text
JobId: BU-2026-002
JobCode: BU
JobType: remote
Hours: 1.5
Description: Provide remote setup assistance.
```

| Description label | Required value |
| --- | --- |
| `JobId:` | Nonempty string identifying the job; stored as `job_id` |
| `JobCode:` | Nonempty employer code, such as `BU` or `MCDHH` |
| `JobType:` | `remote` or `onsite`, ignoring case |
| `Hours:` | Finite, nonnegative number; zero and decimals are accepted |
| `Mileage:` | Finite, nonnegative number for onsite jobs; optional and ignored for remote jobs |
| `Description:` | Nonempty job summary; can continue across multiple lines until the next recognized label |

Labels are case-insensitive, and surrounding whitespace is trimmed. Empty or
whitespace-only strings and duplicate labels are invalid. Negative numbers,
`NaN`, and infinity are invalid for hours and applicable mileage.
`Hours` is the explicit billable duration, **not** the event's scheduled length.
`Description:` is a label inside the description box, not a separate Google
Calendar field.

`JobId` is your own job reference, separate from the employer's `JobCode` and
the calendar's UID/recurring-occurrence identity. It stays a string, including
leading zeros, and does not replace the event's stable tracking identity.
The reader does not yet look up client codes or rates in `clients.json`.

A title marker alone is not enough. For example, `JobId:` without a value
produces a `JobId` error in the record's `comments` in
`CalDownloads/events.json` and keeps it out of `pending_jobs`. Correct the
event, export again, and rerun to clear resolved errors. Existing unprocessed
records missing `job_id` are rechecked before queuing, even outside the current
date range; completed records remain unchanged. Unmarked events are still
tracked and rechecked so they can become billable later.

## 2. Run without AI

Enter these commands directly in PowerShell or macOS Terminal, **not** at a
Copilot prompt. The examples use `--locked --offline` so uv uses the prepared
environment without fetching packages. If dependencies are missing, complete
`uv sync --locked` first.

### Read an inclusive date range

This command works in either shell when the single ICS file is under `Data`:

```text
uv run --locked --offline python -m Scripts.calendar_reader read --start 2026-12-01 --end 2026-12-07
```

The start is local midnight on December 1. The end includes all of December 7.
Dates use the export's time zone unless overridden.

### Read from a date through now

```text
uv run --locked --offline python -m Scripts.calendar_reader read --start 2026-12-01
```

Omitting `--end` means the current instant, not the end of today. To include a
whole final day, supply that day's date explicitly with `--end`.

### Select a particular export

**Windows**

```powershell
uv run --locked --offline python -m Scripts.calendar_reader read --ics-file "Data\calendar.ics" --start 2026-12-01 --end 2026-12-07
```

**macOS**

```sh
uv run --locked --offline python -m Scripts.calendar_reader read --ics-file "Data/calendar.ics" --start 2026-12-01 --end 2026-12-07
```

Absolute paths outside the workspace are also accepted. Quote paths containing
spaces. Reading another file does not create an independent tracker: this
workspace tracks only one calendar.

### Override the filtering time zone

```text
uv run --locked --offline python -m Scripts.calendar_reader read --start 2026-12-01 --end 2026-12-07 --time-zone "America/New_York"
```

### Command reference

```text
uv run --locked --offline python -m Scripts.calendar_reader --help
uv run --locked --offline python -m Scripts.calendar_reader read --help
```

| Option | Meaning |
| --- | --- |
| `--start YYYY-MM-DD` | Required discovery start date, inclusive |
| `--end YYYY-MM-DD` | Optional discovery end date, inclusive; omitted means now |
| `--ics-file PATH` | Select an export; otherwise use the only ICS file under `Data` |
| `--time-zone IANA_ZONE` | Override the filtering time zone; default is the export's zone, or UTC |
| `--calendar-id LABEL` | Stable identity override, required for exports with no calendar name |
| `--query TEXT` | Optional case-insensitive substring in event titles/descriptions; narrows new discovery only |

Use the default calendar identity unless an override is needed. If you choose a
`--calendar-id`, use the same label consistently from the first import onward.
Adding a different label later returns `tracker_calendar_mismatch`.

Normally omit `--query`. Filtering discovery to `Billable:` prevents initially
unmarked events from being recorded for later rechecks.

### Check the exit code

Immediately after running the reader, enter:

**PowerShell**

```powershell
$LASTEXITCODE
```

**macOS Terminal**

```sh
echo $?
```

Once the Python helper starts, its exit codes mean:

| Exit code | Meaning |
| --- | --- |
| `0` | Calendar read and tracker update succeeded. Some jobs may still have validation errors and be unqueued. |
| `1` | Runtime error, or `status=partial` because some stored events could not be rechecked. Inspect the JSON. |
| `2` | Command-line usage error, such as a missing `--start`; usage guidance is not guaranteed to be JSON. |

uv installation, dependency, or Python-launch failures are separate from the
helper's JSON results.

## 3. Run with Copilot

From the workspace root, launch the installed, signed-in Copilot CLI:

```text
copilot
```

Review any workspace-trust and tool-approval requests before approving them.
You do not need to enable unrestricted tool access or add an MCP integration.

Then enter this **inside Copilot**:

```text
/read-google-calendar Read my calendar from 2026-12-01 through today.
```

Or specify the exact date range:

```text
/read-google-calendar Read the ICS export under Data from 2026-12-01 through 2026-12-07.
```

For a specific file, name its actual path in your request:

```text
/read-google-calendar Read Data/calendar.ics from 2026-12-01 through 2026-12-07. Report the pending-job count and validation problems.
```

Copilot uses the project skill at
[`.github/skills/read-google-calendar/SKILL.md`](.github/skills/read-google-calendar/SKILL.md).
The helper still reads a local export, despite the skill's historical name.
Copilot interprets the request, supplies the command arguments, runs the helper,
and summarizes its actual output. It does not refresh the export or generate
invoices.

If the skill is missing, type `/skills` inside Copilot and check that
`read-google-calendar` is available. Project skills are discovered under
`.github/skills`. Confirm you launched Copilot in this workspace rather than a
different repository. Use the direct Python commands if the skill is unavailable.

Other coding agents can read [AGENTS.md](AGENTS.md) and the skill instructions
and execute the same Python commands. Their skill-discovery and invocation
syntax may differ; do not assume Copilot's slash command works in every agent.

## 4. Understand what a read does

A `read` is **not a dry run**: successful and partial reads update
`CalDownloads/events.json`. The source ICS file remains unchanged. The tracker
is private and Git-ignored.

The date range controls **new discovery**, not the entire pending queue.
Previously stored non-billable or invalid unprocessed jobs are rechecked even
outside the range. Every read returns all stored valid billable unprocessed
jobs as retries, regardless of date.

| JSON field | What to use it for |
| --- | --- |
| `status` | Distinguish `ok`, `partial`, and `error` |
| `source_file`, `time_zone` | Confirm the selected export and filtering zone |
| `discovered_event_count` | Occurrences matching the discovery interval and optional query |
| `count`, `events` | Successfully checked eligible event details, possibly outside the interval |
| `pending_job_count`, `pending_jobs` | Valid billable jobs ready for a future processing workflow |
| `notifications` | Newly billable jobs, corrected jobs, and validation problems |
| `recheck_errors` | Stored events canceled or absent from the selected export |
| `tracker_file`, `tracked_event_count` | Saved tracker location and total stored records |

Use `pending_jobs`, not `events`, as the future work queue. Neither list proves
that an invoice was generated. Client names and sample rates are in `clients.json`;
the reader does not use them yet. The file has no `JobType`: that value comes
from each calendar event.

`Templates/BCTemplate.docx` is for `JobCode: BU`, and
`Templates/MCTemplate.docx` is for `JobCode: MCDHH`. Both include `{{JobId}}`
for the job/referral ID. Each Client row is prefilled from the matching client's
`JobName`; the documents do not automatically refresh when the JSON changes.
Future invoice generation should match the event's `JobCode` to `clients.json`
and use its `JobName` as `ClientName`. See
[Invoice templates and client rates](README.md#invoice-templates-and-client-rates).

Job fields and validation are documented in
[Required job details](README.md#required-job-details). `Hours` must come from
the event description, never its scheduled duration. Valid billable records
stay frozen and are retried from cache; completed records are never refreshed
or queued.

## 5. Correct problems and rerun

If a job has validation comments, correct its description in Google Calendar,
export again, replace or explicitly select the new ICS file, and rerun the same
command. Re-reading an old export cannot detect the correction.

| Result | Action |
| --- | --- |
| `ics_file_required` | Extract an ICS file or select one explicitly when several exist |
| `ics_read_failed` / `ics_invalid` | Check the file path and permissions, or obtain a fresh valid export |
| `calendar_id_required` | Supply a stable `--calendar-id` for a nameless export and keep using it |
| `tracker_calendar_mismatch` | Select the original calendar and identity label |
| `tracker_source_mismatch` | Preserve the former Google API tracker; migration must verify the different event IDs before merging |
| `tracker_busy` | Wait for the other read; do not delete the lock to bypass it |
| `tracker_invalid` / `tracker_failed` | Repair/restore the tracker or resolve storage/permission problems without discarding history |
| `status=partial` | Review `recheck_errors` and provide a fresh full export; absence does not prove deletion |

Do not delete `events.json`, edit completion flags, or remove protected records
to make a rerun succeed. Do not place raw JSON output or calendar exports in
tracked files or send them to public documentation MCPs.

## 6. Run development checks without AI

```text
uv run --locked --offline python -m unittest discover -s tests -v
uv run --locked --offline python -m compileall -q Scripts
```

These tests use synthetic calendars and temporary trackers, not personal exports.
They do not require Google access or an AI service. Windows and macOS use the
same Python commands; native macOS execution should be verified on the target Mac.
