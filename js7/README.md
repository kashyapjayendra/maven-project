# JS7 Workload Automation - Every 2 Hours Schedule

This directory contains JS7 JOC Cockpit configuration files that implement a job
running every 2 hours, equivalent to the cron expression:

```
0 */2 * * *
```

This fires at minute 0 of every 2nd hour: 00:00, 02:00, 04:00, 06:00, 08:00,
10:00, 12:00, 14:00, 16:00, 18:00, 20:00, 22:00 (UTC).

## File Structure

```
js7/
  calendars/
    everyday.calendar.json    # Calendar covering all 7 days of the week
  workflows/
    every_2_hours_job.workflow.json  # Workflow with a single shell job
  schedules/
    every_2_hours_job.schedule.json  # Schedule: repeat every 2h from 00:00-23:59
```

## How It Works

| JS7 Object | Purpose |
|-------------|---------|
| **Calendar** (`everyday`) | Defines which days the schedule is active -- all 7 weekdays, effectively every day. |
| **Workflow** (`every_2_hours_job`) | Contains the executable job instruction. Edit the shell script inside `jobs.every_2_hours_job.executable.script` to add your actual logic. |
| **Schedule** (`every_2_hours_job`) | Binds the workflow to the calendar with a repeat period of `02:00:00`, starting at `00:00:00` and ending at `23:59:59`. |

## Cron-to-JS7 Mapping

| Cron Field | Value | JS7 Equivalent |
|------------|-------|----------------|
| Minute     | `0`   | `begin: "00:00:00"` (starts at the top of the hour) |
| Hour       | `*/2` | `repeat: "02:00:00"` (2-hour interval) |
| Day of Month | `*` | Calendar includes all days |
| Month      | `*`   | Calendar date range spans all months |
| Day of Week | `*`  | Calendar includes all 7 weekdays |

## Deployment

1. Import the calendar first: upload `calendars/everyday.calendar.json` via
   JOC Cockpit under **Resources > Calendars**, or deploy it through the JS7
   REST API.
2. Import the workflow: upload `workflows/every_2_hours_job.workflow.json` via
   **Workflows** or deploy via API.
3. Import the schedule: upload `schedules/every_2_hours_job.schedule.json` via
   **Resources > Schedules** or deploy via API.
4. Deploy and release all three objects to the target Controller/Agent.

## Customization

- **Change the agent**: Update `agentName` in the workflow's job definition.
- **Change the timezone**: Update the `timeZone` field in both the workflow and
  schedule JSON files.
- **Change the interval**: Modify the `repeat` value in the schedule's period
  (e.g., `"01:00:00"` for hourly).
- **Restrict to weekdays only**: Remove `"SATURDAY"` and `"SUNDAY"` from the
  calendar's `includes.weekdays` array.
