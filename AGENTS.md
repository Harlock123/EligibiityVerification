# AGENTS.md

Notes for anyone, human or AI agent, changing this code. `README.md` and `QUICK_START.md` cover setup, the menu
and the EDI formats; this file covers how the code is put together and what to watch when changing it.

## What this is

A demonstration of healthcare eligibility checks with X12 EDI 270 (inquiry) and 271 (response) files, in C# on
.NET 9 with Entity Framework Core 9 on SQL Server. A console menu creates sample data, writes 270 files from
request rows, and reads 271 files back into response and benefit rows. The repository and its solution are
spelled differently: the solution is `EligibilityVerification.sln`.

## Commands

```bash
dotnet build EligibilityVerification.sln
dotnet run --project Elig.Console/Elig.Console.csproj      # interactive menu; needs the database below
sqlcmd -S localhost -d EligibilityVerification -i DBScripts/eligibility_verification_schema_mssql.sql
```

There are no tests yet. The console reads `appsettings.json` from beside the program and then from the current
folder (the later one wins); with neither it falls back to a built-in localhost connection string.
`Elig.Console --version` (or `-v`) prints `Elig.Console <version>` and exits before touching the database.

## Layout

- `Elig.Data/`: EF Core 9 model.
  - `EligibilityDbContext.cs` maps every entity to the snake_case tables and columns of the SQL scripts with
    the fluent API (`ToTable`, `HasColumnName`), and uses SQL Server defaults such as `GETDATE()`.
  - `Models/`: one class per table: lookups (`RequestStatus`, `ResponseStatus`, `EligibilityDisposition`,
    `BenefitType`), `Payer`, `Provider`, `Member`, `EligibilityRequest`, `EligibilityResponse`, `BenefitDetail`,
    and the history and error-log tables.
- `Elig.Services/`:
  - `Edi270Generator.cs` builds the ISA/GS/ST ... SE/GE/IEA envelope and body for one request, saves it, or does
    every request in a given status.
  - `Edi271Parser.cs` splits a 271 on `~` and `*`, reads `ST`, `BHT`, `TRN`, `EB`, `DTP`, `AAA` and the name and
    address segments, and writes a response with its benefit details.
- `Elig.Console/Program.cs`: loads the settings, creates the context with `UseSqlServer`, and runs the
  seven-option menu.
- `Elig.Console/appsettings.json`: connection string `EligibilityDb` and `EdiSettings` (sender, receiver, input
  and output folders, created on start).
- `DBScripts/`: the schema and sample queries, in a SQL Server version (`*_mssql.sql`, the one the code uses) and
  a PostgreSQL version.

## Rules that keep it working

- **The scripts are the schema.** There are no EF migrations. Change a table in the SQL scripts and in
  `EligibilityDbContext` together, and keep the two script dialects in step.
- **Build output is committed.** `bin/` and `obj/` under each project are tracked (there is no `.gitignore`), so
  building changes tracked files. Do not commit those changes with source edits.
- **Control numbers are not real.** The interchange and group numbers come from the clock and the transaction
  number from the request id; the README lists this and other gaps under production considerations.
- **No real data.** Members carry SSNs and member ids in plain text. Use only made-up records and keep generated
  EDI files out of the repository.
- **The icon** is drawn in `Elig.Console/Assets/AppIcon.svg` (and `AppIcon-small.svg`, on a pixel grid for 16 to
  24 px). `Assets/make-icons.sh` renders them into `AppIcon.ico` (the .exe's `ApplicationIcon`), `AppIcon.png`
  and `AppIcon.icns`; commit what it writes. It is a console program, so there is no window icon, desktop entry
  or macOS app bundle.
- **One self-extracting file.** CI (`.github/workflows/build.yml`) publishes self-contained single files with
  `IncludeNativeLibrariesForSelfExtract` and `IncludeAllContentForSelfExtract` for win-x64/arm64, linux-x64/arm64
  and osx-x64/arm64 (macOS on a `macos-15` runner, where the arm64 one must print its version), and
  `tools/check_single_file.py` checks that SQL Server's native `Microsoft.Data.SqlClient.SNI.dll` is packed into
  the Windows ones. `appsettings.json` is `ExcludeFromSingleFile` and ships beside the program: never read
  settings from `AppContext.BaseDirectory`, which is the temporary unpack folder.
- **Releases.** The version is `<Version>` in `Elig.Console/Elig.Console.csproj`. Pushes to `Main` refresh the
  `latest` pre-release; a `v*` tag makes a release whose notes start with `packaging/release-install.md` (keep it
  in step with the README's download section).

## Making a change

- Run the menu against a scratch database: create sample data, generate a 270, feed a 271 back in, and view the
  results.
- Update `README.md` when the menu, settings or schema change.
