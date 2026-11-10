The companion server ([[Companion server]]) shows the dashboard at its address, for example `http://192.168.1.10:8787`.
The dashboard has no sign-in. Each computer on the LAN can open it.

## Pages

| Page | URL | What it shows |
|---|---|---|
| Overview | `/` | Flags, the worst layouts, the worst scripts and the latest freezes. |
| Layouts | `/layouts` | The freezes for each layout. |
| Layout | `/layout?file=<file>&name=<layout>` | One layout. |
| Scripts | `/scripts` | The freezes for each script. Freezes with no script name are one group, "No script name". |
| Script | `/script?file=<file>&name=<script>` | One script. |
| Users | `/users` | The freezes for each account. |
| User | `/user?account=<account>` | One account. |
| Clients | `/clients` | The FileMaker Pro clients, and which clients are connected. |
| Client | `/client?id=<id>` | One client. |
| Freezes | `/freezes` | All freezes, newest first. You can filter on `layout`, `script`, `account` and `client`. |
| Freeze | `/freeze?id=<id>` | One freeze. |
| Setup | `/setup` | The server settings (see below). |

## Controls

Most pages have the same controls. The controls add these parameters to the URL:

| Parameter | Values | Meaning |
|---|---|---|
| `range` | `today`, `7d`, `custom` | The time range. With `custom`, also give `from=YYYY-MM-DD&to=YYYY-MM-DD`. |
| `file` | a file name | Show only the freezes of this FileMaker file. |
| `cmp` | `1` | Compare to last week. |

Compare to last week:

- Today compares with the same day last week, up to the same time.
- 7 days compares with the 7 days before.
- A custom range compares with a range of the same length before it.

Days and hours use the time zone of the server (`--tz`, or else the time zone of the Mac).

## Setup

| Section | Settings |
|---|---|
| Server | The address and the listen address. |
| Event token | Show the token, or make a new token. |
| Flags | Layout p95 over (default 8.0 s), client quiet after (default 30 min), plug-in older than (default 0.1.0). Flags only highlight. The server sends nothing. |
| Recording | The freeze threshold and the FileMaker Server port for the startup script step. |
| Retention | Keep events (default 30 days), keep daily totals (default 730 days). |
| Startup script step | The `FlightRecorder_Start` calculation to copy into your FileMaker solution. |

## How the numbers are calculated

The rules are in [Design: Companion server](Design#companion-server).

## JSON calls

The dashboard also has JSON calls for scripts, for example `GET /api/v1/status` and `GET /api/v1/freezes`.
They are in [[Ingest API]].
