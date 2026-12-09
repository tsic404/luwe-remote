# luwe-remote

`luwe-remote` carries remote desktop access for LUWE: connection negotiation,
session attachment, capture, and input transport. It does not add a second
compositor or a second identity authority.

## Where it sits

- Configured from `luwe-settings` under "Remote desktop"; there is no separate
  Remote application. The same page carries the remote-login switch and the
  per-session sharing control.
- Works with Seatloom, which owns seats, views, and the actual input decision,
  and with the session agent, which owns the identity of a login. Remote only
  negotiates, captures, and transports what those authorities already allow.
- Keeps a remote share as its own authorization: application access to files,
  screenshots, and windows stays with `xdg-desktop-portal-luwe`, and neither
  side inherits the other's permission.

## Design intent

- Allow a remote login to be authorized in advance, so a user does not have to
  be at the machine first, and let that login start a new session or transfer an
  approved existing one. After a transfer the local seat shows the system login
  page, not desktop content.
- When a physical seat is empty and the same account authenticates locally,
  resume the resumable session automatically; the remote side stops showing and
  operating it.
- Keep remote sharing on the local machine: with both sides and the system
  approving, both can operate the same desktop; a view-only connection cannot
  send input, and stopping the share removes its remote effect.
- Treat remote login, transfer, and sharing as separate decisions. A network
  connection, view-only access, or remote input never substitutes for
  authorization and local authentication.

## What it will not do

- Migrate processes across hosts, start a second compositor, or act as an
  identity authority.
- Implement co-control with two exclusive leases, or open both ends to control
  during a transfer.
- Restore an old authorization automatically, or let a remote side confirm an
  authorization on the local user's behalf.

## Status

**Design only.** This repository contains no code, no build, no package, and no
release, so there is nothing to install or run yet. The authoritative behavior
is the design in the project design repository (`tsic/lume-design`, private;
ask a maintainer for access), under `luwe-remote/`:

- `01-scope.md` — position, goals, scope, and forbidden behavior.
- `design/contracts.md` and `design/modules.md` — external contracts and module
  responsibilities.
- `usage/scenarios.md` and `usage/prototype.md` — remote login, handoff, shared
  desktop, and stop states.
- `verification/criteria.md` and `verification/uat.md` — acceptance criteria and
  user acceptance steps.

## Contributing

There is no contribution guide, test suite, release process, or security
policy published yet; open an issue here for now. No license has been declared.
