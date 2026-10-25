# Getting Started

DataverseGen runs on Windows only (it uses Windows Credential Manager).

## Install

### ZIP / exe

Download a ZIP from the [GitHub Releases](https://github.com/bpedziwiatr1/Datavers-gen-cli/releases):

- `includedotnet` - self-contained, no .NET runtime needed.
- `nodotnet` - framework-dependent, requires the .NET 10 runtime.

The ZIPs also contain example templates.

### dotnet tool

Requires the .NET 10 runtime. Download `DataverseGen.Tool.<version>.nupkg` from a release into a folder and run:

```powershell
dotnet tool install --global DataverseGen.Tool --add-source <folder-with-nupkg>
dotnet tool update --global DataverseGen.Tool --add-source <folder-with-nupkg>
dotnet tool uninstall --global DataverseGen.Tool
```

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

With `EnableConnectionStringValidation` set to `true`, the string is validated per `AuthType` before connecting. Secrets are masked in console output and logs.

## Console window behavior

The app waits for a key press before exiting only when it runs in its own console window (e.g. the exe was double-clicked). From an existing terminal it exits right away; `--no-pause` disables the pause in every case.
