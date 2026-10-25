# Development

## Solution layout

| Project | Purpose |
|---|---|
| `DataverseGen.Cli` | Console entry point (Spectre.Console.Cli commands `generate`, `init`, `templates`). Windows only. |
| `DataverseGen.Core` | Config, connection-string validation, metadata loading, generators, templates, reporting. |
| `Tests/DataverseGen.Core.Tests` | MSTest tests for Core (`internal` members visible). |
| `Tests/DataverseGen.Cli.Tests` | MSTest tests for the CLI UI on `Spectre.Console.Testing.TestConsole`. |

## Build and test

```powershell
dotnet build DataverseGen.sln
dotnet test DataverseGen.sln                      # CI: dotnet test DataverseGen.sln --configuration Release
dotnet test DataverseGen.sln --filter "FullyQualifiedName~CustomApiTypeScriptGeneratorTests"
dotnet run --project DataverseGen.Cli             # needs dataversegen.config.json and a live Dataverse env
pwsh -NoProfile -File build.ps1                   # release ZIPs + dotnet tool .nupkg into publish/
```

`build.ps1` requires `dotnet-gitversion` on PATH. Do not enable assembly trimming on publish - it breaks Newtonsoft JSON deserialization of the config.

### Template baselines

`ScribanGeneratorTests` compares the output of all built-in templates with files in `Tests/DataverseGen.Core.Tests/Generators/Baselines/`. After an intended template or model change, set `DATAVERSEGEN_UPDATE_BASELINES=1` for `dotnet test` and review the diff.

## Pipeline

1. **Config** - `dataversegen.config.json` is read into `ConfigModel` and checked by `ConfigValidation`; an empty `ConnectionString` is read from / prompted into Credential Manager (`DataverseGen-{Namespace}`).
2. **Connect** - `DataverseConnector` wraps `ServiceClient`; validators per `AuthType` when validation is enabled.
3. **Load metadata** - `DataverseMetadataConverter` (entities) and `DataverseCustomApiConverter` (custom APIs).
4. **Generate** - `ScribanGenerator` branches on `TemplateEngine.Type` x `IsSingleOutput`, then writes custom API files.

Core never writes to the console; everything goes through `IGenerationReporter`. All reporters must be thread-safe because workers run in parallel.

## Conventions

- C#: tabs, file-scoped namespaces; Core/Cli use explicit types instead of `var`. Core has `Nullable` disabled; Cli and Tests have it enabled.
- MSTest 4: use `Assert.ThrowsExactly<T>`.
- Commits use Conventional Commit prefixes (`feat`, `fix`, `refactor`, `perf`, `docs`, `test`, `ci`, `build`, `chore`, `style`, `remove`/`delete`/`drop`, `sec`/`security`), typically scoped with an issue number: `feat(#36): ...`. The release workflow groups commit subjects into Keep-a-Changelog sections, so subjects must be specific.

## Branching and releases

Versioning uses GitVersion 6. Tests run on PRs and pushes to `develop`. Pushing a `release/x.y.z` branch builds the ZIPs and the tool package, opens a PR to `main` and publishes a GitHub Release. In Git Bash, pass `MSYS_NO_PATHCONV=1` to `dotnet-gitversion` so `/config`-style switches are not rewritten into paths.
