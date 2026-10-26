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

Steps 2-4 run in `Core/Pipeline/GenerationPipeline` (called by `GenerateCommand`, which keeps config loading, credential prompts, Ctrl+C and error rendering).

1. **Config** - `dataversegen.config.json` is read into `ConfigModel` and checked by `ConfigValidation`; an empty `ConnectionString` is read from / prompted into Credential Manager (`DataverseGen-{Namespace}`).
2. **Connect** - `DataverseConnector` wraps `ServiceClient`; validators per `AuthType` when validation is enabled.
3. **Load metadata** - `DataverseMetadataConverter` (entities) and `DataverseCustomApiConverter` (custom APIs).
4. **Generate** - `ScribanGenerator` (a `BaseGenerator` orchestrator) delegates to `EntitiesScribanGenerator` (branches on `TemplateEngine.Type` x `IsSingleOutput`) and `CustomApiScribanGenerator` (custom API files); both render views from `Generators/Views`.

Core never writes to the console; everything goes through `IGenerationReporter`. All reporters must be thread-safe because workers run in parallel.

## Conventions

- C#: tabs, file-scoped namespaces; Core/Cli use explicit types instead of `var`. Core has `Nullable` disabled; Cli and Tests have it enabled.
- MSTest 4: use `Assert.ThrowsExactly<T>`.
- Commits use Conventional Commit prefixes (`feat`, `fix`, `refactor`, `perf`, `docs`, `test`, `ci`, `build`, `chore`, `style`, `remove`/`delete`/`drop`, `sec`/`security`), typically scoped with an issue number: `feat(#36): ...`. The release workflow groups commit subjects into Keep-a-Changelog sections, so subjects must be specific.

## Branching and releases

Versioning uses GitVersion 6. Tests run on PRs and pushes to `develop`. Pushing a `release/x.y.z` branch builds the ZIPs and the tool package, opens a PR to `main` and publishes a GitHub Release.

Version format is `Major.Minor.Patch`, for example `3.0.36`:
- Major.Minor come from the `release/x.y.z` branch name or from a plain `x.y.z` tag on `main`.
- Patch is GitVersion's `CommitsSinceVersionSource` (commits since the version source), so it grows with every commit on the release branch.
- `build.ps1` and `release.yml` compute it and pass `-p:Version=...` to `dotnet publish` and `dotnet pack`. ZIPs, the `.nupkg` and the release tag (`v3.0.36`) all use it, with no `-release.N` suffix.
- `GitVersion.yml` sets `tag-prefix: ''`, so the `v<version>` tags created by the workflow are ignored as a version source (otherwise the patch counter would reset). Only plain `x.y.z` tags count.
- To bump Major.Minor, tag a commit on `main` with the new version, for example `3.1.0`.

Release requirements:
- Settings → Actions → General → "Allow GitHub Actions to create and approve pull requests" must be enabled.
- `main` must share history with the release branch, otherwise the PR cannot be created.

In Git Bash, pass `MSYS_NO_PATHCONV=1` to `dotnet-gitversion` so `/config`-style switches are not rewritten into paths.
