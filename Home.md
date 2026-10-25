# DataverseGen

DataverseGen is a Windows CLI (.NET 10) that reads Dataverse (Power Platform) metadata and generates early-bound **C#** or **TypeScript** code with [Scriban](https://github.com/scriban/scriban) templates. It also generates typed wrappers for Custom APIs.

## Quick start

```powershell
dataversegen init      # create dataversegen.config.json
dataversegen           # generate code (run in the folder with the config)
```

See [Getting Started](Getting-Started) for installation and the first run.

## Pages

| Page | What is in it |
|---|---|
| [Getting Started](Getting-Started) | Installation (ZIP / dotnet tool), `init`, first run, credentials |
| [CLI Reference](CLI-Reference) | Commands and options of `generate`, `init`, `templates` |
| [Configuration](Configuration) | Every field of `dataversegen.config.json`, C# and TypeScript examples |
| [Templates](Templates) | Built-in and project Scriban templates |
| [Custom APIs](Custom-APIs) | Generating and using Custom API request/response wrappers |
| [Output and Reporting](Output-and-Reporting) | Console output, log file, parallelism, performance report |
| [Development](Development) | Building, testing, architecture, conventions, releases |
| [Wiki Maintenance](Wiki-Maintenance) | How this wiki is kept up to date |
| [Changelog](https://github.com/bpedziwiatr1/Datavers-gen-cli/releases) | Release notes on GitHub Releases |

Source code and releases: <https://github.com/bpedziwiatr1/Datavers-gen-cli>
