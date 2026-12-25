<div align="center">

<a href="https://usesaman.github.io/frontend/"><img src="https://raw.githubusercontent.com/usesaman/.github/main/assets/banner.png" alt="Saman: Plan the work. Keep the data." width="100%"></a>

[![Release](https://img.shields.io/github/v/release/usesaman/backend?label=release&color=0b6b53)](https://github.com/usesaman/backend/releases/latest)
[![License: MIT](https://img.shields.io/badge/license-MIT-0b6b53)](https://github.com/usesaman/backend/blob/main/LICENSE)
[![Images: amd64 and arm64](https://img.shields.io/badge/images-amd64%20%7C%20arm64-0b6b53)](https://github.com/orgs/usesaman/packages)

### [Try the demo](https://usesaman.github.io/frontend/) &nbsp;·&nbsp; [Read the docs](https://usesaman.github.io/docs/) &nbsp;·&nbsp; [Install](https://github.com/usesaman/docs/blob/main/src/install.md) &nbsp;·&nbsp; [Discuss](https://github.com/usesaman/backend/discussions)

</div>

Saman is work management you host yourself: **boards, service desks, operations, assets and a wiki** with one
sign-in and one set of people. Also an AI assistant on your own hardware, an MCP server for agents, passkeys and
SSO, and a REST API. In English and German, light and dark.

## A look inside

<table>
<tr>
<td width="50%" valign="top"><img src="https://raw.githubusercontent.com/usesaman/docs/main/src/public/screenshots/backlog.png" alt="Boards"><br><b>Boards</b><br>Kanban and Scrum with backlog, sprints and workflows.</td>
<td width="50%" valign="top"><img src="https://raw.githubusercontent.com/usesaman/docs/main/src/public/screenshots/issue.png" alt="Issues"><br><b>Issues</b><br>Status, fields, checklists, links and history.</td>
</tr>
<tr>
<td width="50%" valign="top"><img src="https://raw.githubusercontent.com/usesaman/docs/main/src/public/screenshots/servicedesk-portal.png" alt="Service desk portal"><br><b>Service desk portal</b><br>Customers ask and follow their requests.</td>
<td width="50%" valign="top"><img src="https://raw.githubusercontent.com/usesaman/docs/main/src/public/screenshots/servicedesk-agent.png" alt="Agent view"><br><b>Agent view</b><br>Reply to the customer or note internally.</td>
</tr>
<tr>
<td width="50%" valign="top"><img src="https://raw.githubusercontent.com/usesaman/docs/main/src/public/screenshots/ops-alerts.png" alt="Operations"><br><b>Operations</b><br>Alerts from your monitoring, with escalations.</td>
<td width="50%" valign="top"><img src="https://raw.githubusercontent.com/usesaman/docs/main/src/public/screenshots/ops-oncall.png" alt="On call"><br><b>On call</b><br>Schedules, handovers and overrides.</td>
</tr>
</table>

## Get started

```sh
mkdir saman && cd saman
curl -fsSLO https://raw.githubusercontent.com/usesaman/backend/main/deploy/docker-compose.yml
curl -fsSL  https://raw.githubusercontent.com/usesaman/backend/main/deploy/.env.example -o .env
# fill in .env, then
docker compose up -d
```

No Docker? [Install natively](https://github.com/usesaman/docs/blob/main/src/install-native.md) on Linux, NixOS, macOS or
Windows Server.

## Repositories

| | |
| --- | --- |
| [**backend**](https://github.com/usesaman/backend) | The server in Rust, migrations, Compose, Helm and native install |
| [**frontend**](https://github.com/usesaman/frontend) | The web app in Next.js, and the demo |
| [**docs**](https://github.com/usesaman/docs) | The documentation |
| [**extension-sdk**](https://github.com/usesaman/extension-sdk) | Build your own apps: schemas, bridge, UI kit and signing |
| [**marketplace-example**](https://github.com/usesaman/marketplace-example) | An example of your own app repository |
| [**app-timetracking**](https://github.com/usesaman/app-timetracking) | Time tracking as an app |

> **Coming from "work"?** Saman is the new name of EversIT's work. The
> [migration guide](https://github.com/usesaman/backend/tree/main/migrate) moves an existing installation over.

<div align="center">

[Contributing](https://github.com/usesaman/.github/blob/main/CONTRIBUTING.md) ·
[Support](https://github.com/usesaman/.github/blob/main/SUPPORT.md) ·
[Security](https://github.com/usesaman/.github/blob/main/SECURITY.md) ·
[Code of Conduct](https://github.com/usesaman/.github/blob/main/CODE_OF_CONDUCT.md)

</div>
