# NetTime

Give one device on your home Wi-Fi a daily internet allowance, enforced through your router.

[![Checks](https://github.com/polarvapourer/NetTime/actions/workflows/checks.yml/badge.svg)](https://github.com/polarvapourer/NetTime/actions/workflows/checks.yml)
[![Release](https://img.shields.io/github/v/release/polarvapourer/NetTime)](https://github.com/polarvapourer/NetTime/releases/latest)

<!-- Demo GIF: record the planner (set an allowance, save, open Preview), save it as docs/demo.gif, then delete this comment's first and last lines.
![Setting a daily allowance in the NetTime planner and previewing the result](docs/demo.gif)
-->

NetTime has two parts. The planner is a browser app for designing a schedule, and you can try it without a router. The controller is a Python service that runs on an always-on computer and applies the schedule to a compatible router.

## Key features

- A different allowance for each day of the week
- School hours that don't use up the allowance, and away periods that pause counting
- One-off exceptions, extra time for today, and a pause switch
- Controller support for Windows, Linux and macOS (Intel and Apple Silicon), with no Raspberry Pi needed
- Every router change is read back, and an unclear result pauses automation
- Credentials and usage records stay on the controller, whose dashboard listens only on `127.0.0.1`

## Tech stack

| Part | Built with |
| --- | --- |
| Planner | TypeScript, React, TanStack Router, Tailwind CSS, Vite |
| Controller | Python 3.7+, standard library only |
| Tests | Vitest and unittest, run by GitHub Actions on Windows, Linux and both macOS architectures |

## Setup

### Try the planner

You need Node.js 22.12 or newer.

```bash
git clone https://github.com/polarvapourer/NetTime.git
cd NetTime
npm ci
npm run dev
```

Open the local URL that Vite prints. Set an allowance for every day under Schedule, save, then open Preview to see what happens when it runs out.

### Run the controller

You need Python 3.7 or newer and a compatible router. The built-in adapter has been tested on one model, the Linksys/Community Fibre M60CF-EU. Other routers need [their own adapter](controller/ROUTERS.md).

```bash
cd controller
python3 -m nettime setup --router YOUR_ROUTER_ADDRESS
python3 -m nettime doctor
python3 -m nettime serve
```

On Windows, use `py -3` in place of `python3`. The dashboard opens at `http://127.0.0.1:8787`. Read the [setup guide](docs/SETUP.md) before you turn blocking on. It covers background startup, remote access over SSH and testing on your own device.

To move a schedule across, export it from the planner and import it into the controller dashboard.

### Run the tests

```bash
npm test
npm run typecheck
cd controller
python3 -m unittest discover -s tests
```

## How it works

```mermaid
flowchart LR
  A[Owner's browser] -->|SSH tunnel| B[Controller dashboard]
  B --> C[Schedule and allowance rules]
  C -->|Router adapter| D[Compatible router]
  D -->|Deny list| E[Selected device]
```

The controller polls the router's device list, works out whether the device still has time, then adds or removes one deny-list entry. It leaves unrelated entries alone and refuses to block infrastructure devices. If someone else changes the rule, automation pauses.

Router credentials are sent only after the TLS certificate matches the one pinned during setup. The [architecture notes](docs/ARCHITECTURE.md) and [security notes](SECURITY.md) have the details.

## Limits

- The allowance counts time connected and allowed, so an idle device still uses it. NetTime does not measure screen time or filter individual sites.
- Mobile data, another network or a changed MAC address gets around the rule.
- The controller must stay on and connected. Time while it is off, or while the router is unreachable, is not counted afterwards. A block already in place can stay in place while it is off.
- Schedules use Europe/London time, and usage resets at midnight.
- Blocking and restoring access was checked by hand on one router with one test device. Test it on your own device before you rely on it.

## Roadmap

- [ ] Host the planner online so it can be tried without installing anything
- [ ] Add and test an adapter for a second router brand
- [ ] Support time zones other than Europe/London

Released changes are in the [changelog](CHANGELOG.md).

## More documentation

[Setup](docs/SETUP.md) · [Schedules and precedence](docs/SCHEDULES.md) · [Architecture](docs/ARCHITECTURE.md) · [Router adapters](controller/ROUTERS.md) · [Security and local data](SECURITY.md) · [Release numbering](docs/RELEASING.md)
