# Getting Started

DataverseGen runs on Windows only (it uses Windows Credential Manager).

## Install

### ZIP / exe

Download a ZIP from the [GitHub Releases](https://github.com/bpedziwiatr1/Datavers-gen-cli/releases):

- `includedotnet` - self-contained, no .NET runtime needed.
- `nodotnet` - framework-dependent, requires the .NET 10 runtime.

The ZIPs also contain example templates.

### dotnet tool

Requires the .NET 10 runtime. To install without NuGet, use the `.nupkg` attached to a GitHub release and a local folder as the package source.

1. Create a local folder for the package, e.g. `C:\nuget_local`:

   ```powershell
   New-Item -ItemType Directory -Force C:\nuget_local
   ```
2. Download `DataverseGen.Tool.<version>.nupkg` from the [latest release](https://github.com/bpedziwiatr1/Datavers-gen-cli/releases/latest) into that folder (browser, or `gh release download --repo bpedziwiatr1/Datavers-gen-cli --pattern "DataverseGen.Tool.*.nupkg" --dir C:\nuget_local`).
3. Install from that folder:

   ```powershell
   dotnet tool install --global DataverseGen.Tool --add-source C:\nuget_local
   ```

To update, download the newer `.nupkg` into the same folder and run:

```powershell
dotnet tool update --global DataverseGen.Tool --add-source C:\nuget_local
```

To remove the tool:

```powershell
dotnet tool uninstall --global DataverseGen.Tool
```

`--add-source` only adds the folder for that command; nuget.org is still queried as well. To avoid any contact with nuget.org, use `--source C:\nuget_local` instead of `--add-source`. A .NET tool package bundles its dependencies, so the folder alone is enough.

Packages built from non-release branches have a prerelease version (e.g. `2.3.10-feature-name.1`); add `--prerelease` (or `--version <version>`) to `install`/`update`, otherwise the package is reported as not found.

The command is `dataversegen`.

## First run

1. In the folder where you want the generator to run, create the config:

   ```powershell
   dataversegen init
   ```

   It prompts for namespace, type (`cs`/`ts`), single/multiple output and output directory. Use `-y` for defaults. See [CLI Reference](CLI-Reference#init).
2. Edit `dataversegen.config.json` - at least `Entities` and, optionally, `CustomApis`. See [Configuration](Configuration).
3. Run `dataversegen` in that folder.

## Connection string and credentials

If `ConnectionString` is empty in the config, the CLI reads it from Windows Credential Manager (key `DataverseGen-{Namespace}`) and prompts for it when missing, then stores it there. This keeps secrets out of the repository.

Example connection string:

```text
AuthType=ClientSecret;Url={url};ClientId={ClientId};ClientSecret={ClientSecret}
```

Interactive sign-in (OAuth, no password stored). A browser window opens when connecting:

```text
AuthType=OAuth;Url=https://contoso.crm.dynamics.com;AppId=51f81489-12ee-4a9e-aaae-a2591f45987d;RedirectUri=http://localhost;LoginPrompt=Auto;
```

For OAuth only `Url`, `AppId` and `RedirectUri` are required. `Username`, `Password` and `TokenCacheStorePath` are optional; `Password` requires `Username`. Without `Username`/`Password` the browser flow needs a loopback `RedirectUri` (`http://localhost`); an `app://` URI only works with username and password.

With `EnableConnectionStringValidation` set to `true`, the string is validated per `AuthType` before connecting. Secrets are masked in console output and logs.

## Console window behavior

The app waits for a key press before exiting only when it runs in its own console window (e.g. the exe was double-clicked). From an existing terminal it exits right away; `--no-pause` disables the pause in every case.
