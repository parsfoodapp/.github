# Parsfood

Parsfood is a Persian-language restaurant point-of-sale (POS) and back-office desktop application for Windows. The core application is a WinForms executable (`ParsFood.exe`) that manages sales invoices, receipts, menu and recipe stock, purchases, customer and supplier accounts, courier trips, table service, reporting, and user permissions. It also hosts the TCP server used by the external Android waiter client.

## Solution layout

| Project | Responsibility |
|---|---|
| `Parsfood.Presentation` | Builds `ParsFood.exe`. Owns startup, forms, workstation and device adapters, report rendering, printing, and the waiter TCP host. |
| `Parsfood.Application` | Owns use cases, SQL and transaction boundaries, database mapping, station permissions, waiter request handling and sessions, and activation requests. |
| `Parsfood.Domain` | Business models, Shamsi date helpers, status/scope values, and food-option arithmetic. |
| `ParsFood.MenuImport` | Operator-run console utility for importing menu items, descriptions, halls, and tables from Sepand SQL Server. |
| `DatabaseChanges/` | Distributed SQL Server migration scripts applied by the external Migrator application. |
| `tests/` | Standalone regression and architecture test runners. |

## Main features

- Sales invoice registration, revisions, returns, invoice numbering, saved-invoice preview, and printing.
- Table administration, reservations, table cards, table moves, and courier assignment.
- Menu, priced food descriptions, recipes, purchasing, stock transfer, and inventory history.
- Customer and supplier accounts, settlements, bank accounts, funds, and checks.
- Waiter device server with NDJSON messages, waiter sessions, order submission, and payment confirmation.
- Station permissions, role administration, and user administration.
- Stimulsoft reporting and Windows printer integration.
- Parsian and Saman bank POS terminal integration.
- Licensing and device activation support.

## Technology

- Windows / .NET Framework 4.8, WinForms (legacy MSBuild project)
- Microsoft SQL Server via ADO.NET
- Stimulsoft 2023.1.1 (local DLLs under `Parsfood.Presentation/lib/Stimulsoft`)
- `Parsfood.Controls.Ribbon` and custom `ParsFood.UI` design-system controls
- Newtonsoft.Json 13.0.4, raw TCP sockets, HTTPS activation client
- Windows DWM backdrop blur and bank POS native libraries

## Build

Run from the repository root in Visual Studio Developer PowerShell with the .NET desktop build tools. Without Visual Studio MSBuild, use `dotnet msbuild`.

```powershell
MSBuild.exe .\Parsfood.Presentation\Parsfood.Presentation.csproj /restore /t:Build /p:Configuration=Debug /p:Platform=AnyCPU
MSBuild.exe .\Parsfood.Presentation\Parsfood.Presentation.csproj /restore /t:Build /p:Configuration=Release /p:Platform=AnyCPU
```

Build prerequisites include `.NET Framework 4.8` desktop tooling, `NuGet.Config` restoring from nuget.org, local Stimulsoft assemblies, `Parsfood.Controls.Ribbon.dll`, and `pec.pcpos.dll` in the output folder for local builds. See [build prerequisites](docs/architecture/00-overview.md#build-prerequisites).

## Tests

```powershell
MSBuild.exe .\tests\ActivationClient.Tests\ActivationClient.Tests.csproj /restore /t:Build
.\tests\ActivationClient.Tests\bin\ActivationClient.Tests.exe

MSBuild.exe .\tests\FoodOptions.Tests\FoodOptions.Tests.csproj /restore /t:Build
.\tests\FoodOptions.Tests\bin\FoodOptions.Tests.exe

MSBuild.exe .\ParsFood.sln /restore /t:Build /p:Configuration=Debug '/p:Platform=Any CPU'
.\tests\Parsfood.Domain.Tests\bin\Debug\Parsfood.Domain.Tests.exe
.\tests\Parsfood.Application.Tests\bin\Debug\Parsfood.Application.Tests.exe
.\tests\Parsfood.Architecture.Tests\bin\Debug\Parsfood.Architecture.Tests.exe
bash tools/check-layers.sh . --cut-over
```

`build-release.ps1` is a version-changing release workflow; do not use it for read-only verification. Builds do not validate SQL behavior, devices, or database integration, and no formatter or linter is configured.

## Architecture and rules

- [AGENTS.md](AGENTS.md) — project guide, hard rules, and verified commands.
- [Documentation map](docs/documentation-map.md) — canonical architecture, references, decisions, and workflows.
- [System overview](docs/architecture/00-overview.md) — purpose, process boundary, lifecycle, and build prerequisites.
- [Module map](docs/architecture/01-module-map.md) — functional ownership and layer migration state.
- [Invariants](docs/architecture/04-invariants.md) — required database, SQL, permission, waiter, and packaging contracts.
- [WinForms design system](docs/reference/winforms-design-system.md) — visual language and form patterns.
- [Waiter protocol](docs/reference/garson-protocol.md) — canonical wire messages and compatibility rules.

Do not execute database writes or migrations as part of development or validation. The new waiter app and desktop release are paired; the old waiter client is intentionally unsupported.
