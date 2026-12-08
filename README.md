# Warehouse Dashboard

## Overview

Warehouse Dashboard is a production monitoring dashboard for any company that displays live wheel manufacturing jobs from Quickbase. It provides a centralized view of shop floor activity, work center queues, elapsed production time, overdue jobs, and rework.

The dashboard is built as a single HTML page using HTML, CSS, and vanilla JavaScript. It communicates directly with Quickbase through the XML API and automatically refreshes production data without requiring users to reload the page.

## Features

* Live production data from Quickbase
* Automatic data refresh every 30 seconds
* Manual refresh using the **Refresh Now** button
* Live clock and last successful refresh timestamp
* Production metrics for active, waiting, overdue, rework, and live jobs
* Job cards grouped by work center
* Multiple work center selection
* Resource and production status filters
* Elapsed production time displayed in hours and minutes
* Color coded job status indicators
* Separate production time targets for machining and other work centers
* Direct links to the corresponding Quickbase records
* Dark interface with responsive layouts for smaller screens
* Error messages for failed API requests and invalid XML responses

## Dashboard Metrics

**ACTIVE:** Jobs without an end time whose calculated status is not WAITING. Includes jobs in process, warning, overdue, and rework.

**WAITING:** Jobs without a start or end time that are not classified as rework.

**OVERDUE:** Unfinished jobs exceeding the assigned production time target, unless classified as rework.

**REWORK:** Unfinished jobs identified as rework.

**LIVE JOBS:** Total records returned by the Quickbase query.

Metrics are calculated across the entire returned dataset and are not affected by the selected dashboard filters. Active, overdue, and rework counts can overlap, so the five metrics should not be added together.

## Production Status Logic

The dashboard calculates each job's status from its rework value, start time, end time, and assigned production time target. Rules are evaluated in the following order:

1. **REWORK (Orange):** The rework field indicates rework.
2. **COMPLETE:** An end time exists. Completed jobs are normally excluded by the default query and are not displayed as job cards.
3. **WAITING (Gray):** No start time exists.
4. **OVERDUE (Red):** Elapsed time exceeds 100% of the assigned target.
5. **WARNING (Yellow):** Elapsed time reaches at least 85% of the target without exceeding it.
6. **IN PROCESS (Green):** The job has started and remains below the warning threshold.

Work centers containing the word `staging` receive a red card border regardless of calculated status. Their resource information is hidden from the job card.

### Production Time Targets

| Work center | Target | Warning threshold | Overdue threshold |
| --- | ---: | ---: | ---: |
| Standard work centers | 24 hours | 20h 24m | More than 24 hours |
| Machining | 48 hours | 40h 48m | More than 48 hours |

The machining target is applied when the work center name, after trimming spaces and converting to lowercase, equals `machining`.

Elapsed time is calculated from the job start timestamp to the current time. It represents calendar time, including nights and weekends, rather than working hours or machine runtime.

## Job Card Information

Each displayed job card includes the order number, order priority, wheel description, size, style, finish, rework indicator, resource (except staging), calculated status, and elapsed time.

Selecting the order number opens the corresponding Quickbase record in a new browser tab.

Work center groups are displayed alphabetically. Jobs within each group are sorted by elapsed time, with the longest running jobs appearing first.

## Dashboard Filters

The available status buttons are **ALL**, **IN PROCESS**, **WAITING**, **OVERDUE**, and **REWORK**.

The work center menu supports selecting multiple work centers at once. The resource menu supports selecting a single resource or displaying all resources. The filters operate together.

Warning jobs are visible under ALL but are not included under IN PROCESS because the current implementation treats WARNING as a separate calculated status.

## Technology Stack

* HTML5
* CSS3
* Vanilla JavaScript
* Quickbase XML API (`API_DoQuery`)
* Browser Fetch API
* DOMParser

No external JavaScript libraries, package manager, build process, or separate application server are required by the supplied HTML.

## Getting Started

### Prerequisites

* A modern web browser with JavaScript enabled.
* Access to the appropriate Quickbase realm and application.
* Permission to read records from the Work Center Time table.
* A valid Quickbase application token if required by the application.
* A hosting environment that permits authenticated requests to the Quickbase realm.

### Setup

1. Save the supplied HTML source as `index.html` or retain your existing HTML filename.
2. Locate the `CONFIG` object near the beginning of the JavaScript section.
3. Update the realm hostname, table ID, application token, and field IDs for your Quickbase environment.
4. Review the refresh interval, production targets, and query settings.
5. Deploy the HTML page in an approved Quickbase environment or another compatible hosting environment.
6. Open the dashboard while signed in to Quickbase and confirm that production records load successfully.

The recommended filename `index.html` is a repository convention, not a requirement imposed by the source code.

## Configuration

The following example uses placeholders rather than publishing actual application identifiers or tokens. Replace the corresponding values in the existing `CONFIG` object and retain its `FIELDS` mapping.

```javascript
const CONFIG = {
    REALM_HOSTNAME: "YOUR_REALM.quickbase.com",
    TABLE_ID: "YOUR_TABLE_ID",
    TABLE_ALIAS: "_DBID_WORK_CENTER_TIME",
    REFRESH_SECONDS: 30,
    TARGET_MINUTES: 1440,
    MACHINING_TARGET_MINUTES: 2880,
    APP_TOKEN: "YOUR_APP_TOKEN",

    FIELDS: {
        recordId: 3,
        rework: 6,
        customer: 27,
        order: 26,
        priority: 74,
        resource: 17,
        wheel: 35,
        workCenter: 31,
        workCenterSorted: 55,
        size: 57,
        style: 58,
        finish: 73,
        machine: 13,
        start: 7,
        end: 8,
        duration: 9,
        orderStatus: 32,
        itemType: 72,
        mostRecent: 34,
        duringLast24Hours: 59,
        status: 61,
        activeStatus: 63
    },

    QUERY: "LIVE_SHOP"
};
```

### Configuration Reference

| Setting | Description |
| --- | --- |
| `REALM_HOSTNAME` | Quickbase realm hostname |
| `TABLE_ID` | Quickbase table identifier used for queries and record links |
| `TABLE_ALIAS` | Configured table alias; currently not used by the request |
| `REFRESH_SECONDS` | Interval between automatic API requests |
| `TARGET_MINUTES` | Standard production target in minutes |
| `MACHINING_TARGET_MINUTES` | Machining production target in minutes |
| `APP_TOKEN` | Quickbase application token |
| `FIELDS` | Mapping between JavaScript properties and Quickbase field IDs |
| `QUERY` | Default live shop query or a custom Quickbase query |

Field IDs are specific to the source table. Verify every field mapping before connecting the dashboard to another table.

### Quickbase Field Mapping

| Field ID | JavaScript property | Purpose |
| ---: | --- | --- |
| 3 | `recordId` | Record identifier |
| 6 | `rework` | Rework indicator |
| 7 | `start` | Production start time |
| 8 | `end` | Production end time |
| 9 | `duration` | Duration field requested from Quickbase |
| 13 | `machine` | Machine information |
| 17 | `resource` | Assigned resource |
| 26 | `order` | Order number |
| 27 | `customer` | Customer information |
| 31 | `workCenter` | Work center name |
| 32 | `orderStatus` | Order status field |
| 34 | `mostRecent` | Most recent indicator |
| 35 | `wheel` | Wheel description |
| 55 | `workCenterSorted` | Work center query sort field |
| 57 | `size` | Wheel size |
| 58 | `style` | Wheel style |
| 59 | `duringLast24Hours` | Last 24 hours indicator |
| 61 | `status` | Quickbase status field |
| 63 | `activeStatus` | Active status field |
| 72 | `itemType` | Item type |
| 73 | `finish` | Wheel finish |
| 74 | `priority` | Order priority |

Not every requested field is displayed or used in the status calculation. The dashboard calculates its own production status and elapsed time instead of directly displaying the Quickbase status or duration fields.

## Quickbase API Integration

The application sends an HTTP POST request to:

```text
https://YOUR_REALM.quickbase.com/db/YOUR_TABLE_ID
```

The request uses the following settings:

```text
Content-Type: application/xml
QUICKBASE-ACTION: API_DoQuery
```

The browser request includes credentials using `credentials: "include"` and supplies the configured application token in the XML request body.

The request includes the configured field IDs, structured XML response format, record IDs, and sorting by work center sort field ascending and start time descending.

### Default Query

When `QUERY` is set to `LIVE_SHOP`, the following query is generated using the configured field IDs:

```text
{'72'.EX.'Wheel'}AND{'8'.EX.''}
```

This retrieves records whose item type is Wheel and whose end time is empty.

The current query does not exclude closed orders, restrict records to the last 24 hours, or require the most recent indicator. A closed order exclusion exists only in a commented section of the source.

To use a different Quickbase query, replace `LIVE_SHOP` with a valid Quickbase query expression in `CONFIG.QUERY`.

### Data Processing

1. `loadData()` builds the XML request and retrieves Quickbase records.
2. `DOMParser` parses the returned XML and checks for API errors.
3. `normalize()` converts each XML record into a JavaScript job object.
4. `statusOf()` assigns the calculated production status.
5. `render()` updates dashboard metrics, filters, and work center groups.
6. `card()` creates the individual job card markup.
7. `recordUrl()` generates the link to the original Quickbase record.

## Refresh Behavior

| Process | Interval |
| --- | --- |
| Clock update | Every second |
| Dashboard rendering and elapsed time recalculation | Every 10 seconds |
| Quickbase data retrieval | Every 30 seconds by default |
| Manual refresh | On demand |

Changing `REFRESH_SECONDS` changes the API polling interval, not the separate clock or rendering intervals.

If a refresh fails, an error is shown while the previous successful dataset remains in memory. Check the last updated timestamp before relying on displayed job counts.

## Repository Structure

Suggested layout for the supplied single page application:

```text
repository/
    index.html
    README.md
```

All dashboard markup, styles, configuration, and JavaScript are currently contained in the HTML file. No additional source files were supplied.

## Deployment and Security

The application is intended to retrieve data through an authenticated Quickbase browser session. Hosting it on the same Quickbase origin is a reasonable deployment option to evaluate. Hosting it on GitHub Pages or another external domain does not guarantee that authenticated API requests will work because browser cross origin and cookie policies may restrict them.

Before publishing the repository:

* Remove real application tokens and any sensitive environment identifiers from public source files.
* Review whether the existing token should be replaced if it has already been shared outside approved environments.
* Remember that any token embedded in browser JavaScript is visible to users who can inspect the page.
* Do not add personal user tokens, passwords, or other private credentials to client code.
* Restrict production data access using appropriate Quickbase permissions.
* Consider an approved server side integration if secrets must remain private or external hosting is required.

The README deliberately uses placeholders for the original realm hostname, table ID, and application token. The original HTML file must be sanitized separately before public publication.

## Troubleshooting

| Issue | What to check |
| --- | --- |
| Quickbase API error | Application token, session, table permissions, field IDs, and query syntax |
| HTTP or network error | Realm hostname, table ID, network access, browser cross origin restrictions |
| Invalid XML | Whether the response is XML rather than an HTML login or error page |
| No jobs displayed | Default query conditions, table contents, and selected filters |
| Stale production data | Last successful refresh timestamp and visible API errors |
| Incorrect elapsed time | Start timestamps, browser clock, and production target settings |
| Unexpected warning or rework behavior | Status calculation rules and raw rework field values |

## Current Limitations

* No record editing or production status updates are performed by the dashboard.
* No persistent filter storage or historical reporting is implemented.
* Warning jobs do not have a dedicated filter or KPI.
* Rework status detection accepts several truthy values, but the card's Yes or No indicator uses a narrower test. Some rework jobs may therefore display `Rework: No`.
* Staging card borders override other status colors.
* The dashboard does not implement explicit API pagination.
* The interface and API integration have not been tested against a live Quickbase environment for this documentation.

## License

No license was included in the supplied source. Confirm the applicable ownership and distribution terms before publishing or distributing the project.

## Project

Warehouse Dashboard
