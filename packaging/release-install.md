<!-- The start of every tagged release's notes (build.yml prepends it to GitHub's generated changelog). -->
## Install

Elig.Console is a console program: one file per system with everything inside (no .NET to install), plus
`appsettings.json` beside it for the connection string and EDI settings. It needs a SQL Server database made with
`DBScripts/eligibility_verification_schema_mssql.sql` (see the README).

- **Windows** (`win-x64`, `win-arm64`): unzip, edit `appsettings.json`, and run `Elig.Console.exe` in a terminal.
- **macOS** (`osx-arm64` for Apple silicon, `osx-x64` for Intel): untar, edit `appsettings.json`, and run
  `./Elig.Console` in Terminal. It isn't signed with an Apple developer ID, so the first time macOS won't run it:
  open **System Settings › Privacy & Security**, scroll down to the note about Elig.Console and click
  **Open Anyway**, then run it again. If that note doesn't appear, clear the download mark once in Terminal, in
  the folder you unpacked it to:
  ```bash
  xattr -d com.apple.quarantine Elig.Console
  ```
- **Linux** (`linux-x64`, `linux-arm64`): untar, edit `appsettings.json`, and run `./Elig.Console`.

`Elig.Console --version` prints its version. On Linux and macOS, `Trusted_Connection=True` needs Kerberos; use
`User Id=...;Password=...` in the connection string instead.
