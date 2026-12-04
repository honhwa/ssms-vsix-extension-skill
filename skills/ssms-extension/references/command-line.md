# SSMS 22 command line

Switches `SSMS.exe` accepts, for opening SSMS in a known state while developing or testing an
extension, and for recovering when it will not start. The program is in
`C:\Program Files\Microsoft SQL Server Management Studio 22\Release\Common7\IDE` (`Preview` in
place of `Release` for the preview channel).

SSMS 22 accepts far fewer switches than Visual Studio's `devenv.exe`, although it runs on the same
shell. Anything not listed here is rejected with an **"Invalid Command Line"** dialog that shows
the usage text, and SSMS does not start. That includes `/safemode`.

## Contents

- [Syntax](#syntax)
- [Connection switches](#connection-switches)
- [Other switches](#other-switches)
- [Examples](#examples)
- [Behaviour to plan around](#behaviour-to-plan-around)

## Syntax

```text
SSMS.exe [file_name[,file_name]*] [switches]
```

Files to open come first, separated by commas. Switches accept `-` or `/`.

## Connection switches

From SSMS's own usage text (`SSMS.exe` with an unknown switch shows it):

| Switch | Meaning |
| --- | --- |
| `-S <server>` | SQL Server instance to connect to: `server`, `server\instance`, `(localdb)\MSSQLLocalDB` |
| `-d <database>` | Database to connect to |
| `-U <user>` | SQL Server login. Omit `-U` and `-A` for Windows authentication |
| `-A <method>` | Authentication method, a `Microsoft.Data.SqlClient.SqlAuthenticationMethod` name (list below) |
| `-C` | Trust the server certificate without validating it |
| `-N <option>` | Encryption: `Optional`, `Mandatory` (default) or `Strict` |
| `-i <hostname>` | Name expected in the server certificate (CN or SAN), when it differs from the server name |
| `-dn <name>` | Display name for the connection |

`-A` values in SSMS 22 (Microsoft.Data.SqlClient 6.0): `SqlPassword`, `ActiveDirectoryPassword`,
`ActiveDirectoryIntegrated`, `ActiveDirectoryInteractive`, `ActiveDirectoryServicePrincipal`,
`ActiveDirectoryDeviceCodeFlow`, `ActiveDirectoryManagedIdentity`, `ActiveDirectoryMSI`,
`ActiveDirectoryDefault`, `ActiveDirectoryWorkloadIdentity`.

The usage text has no password switch.

## Other switches

| Switch | Meaning |
| --- | --- |
| `-log [<file>]` | Writes the activity log. With no file it goes to `%AppData%\Microsoft\SSMS\22.0_<id>\ActivityLog.xml`; with one, to that file. See [build-install-debug.md](build-install-debug.md#logs) |
| `-nosplash` | No splash screen |
| `-updateConfiguration` | Rebuilds SSMS's cached configuration of installed packages, then exits (no window, a few seconds, exit code 0). Needed after deleting an extension's folder by hand; see [build-install-debug.md](build-install-debug.md#troubleshooting) |

`-updateConfiguration` is not in the usage text but works; it comes from the Visual Studio shell.

## Examples

```powershell
$ssms = 'C:\Program Files\Microsoft SQL Server Management Studio 22\Release\Common7\IDE\SSMS.exe'

# Activity log at the default location, for package load failures
& $ssms -log

# Open a script connected to LocalDB with Windows authentication, logging to a chosen file
& $ssms "C:\test\probe.sql" -S "(localdb)\MSSQLLocalDB" -C -log "C:\test\activity.xml"

# Azure SQL with Microsoft Entra MFA (built from the usage text; not tested)
& $ssms -S "myserver.database.windows.net" -d MyDb -A ActiveDirectoryInteractive -U "user@contoso.com"

# After deleting an extension's folder by hand
& $ssms -updateConfiguration
```

## Behaviour to plan around

Tested in SSMS 22 (22.200):

- **A connection from the command line is confirmed first.** SSMS opens the file, shows
  "Connect to the following server?" with the server and authentication type, and connects only
  after Yes. The dialog has a "Do not show this message again" box. An automated test has to
  answer it. It is a WinForms dialog whose Yes button UI Automation exposes without an Invoke
  pattern; clicking it means sending `BM_CLICK` to the button's own window handle.
- **`-log` takes an optional file name, which can swallow the next switch.** `/log -S server`
  was rejected as an invalid command line, while `-S server -C -log <file>` worked. Give `-log` a
  file name when combining it with other switches, or use it alone.
- **`/safemode`, `/resetsettings` and the other `devenv.exe` switches** are not in SSMS's usage
  text. `/safemode` is rejected (tested); assume the rest are too until tried. There is no way to
  start SSMS with extensions disabled: remove the broken one instead (see
  [build-install-debug.md](build-install-debug.md#troubleshooting)).
- A window opened with `-S` can take a moment to finish connecting. `Query.Execute` sent to it
  too early fails with "Command "Query.Execute" is not available".
