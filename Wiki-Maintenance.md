# Wiki Maintenance

The wiki is a separate git repository (`Datavers-gen-cli.wiki`) and is the source of truth for user documentation. The code repository's README is only a short overview that links here.

## When to update which page

| Change in the code | Update |
|---|---|
| New or changed config field (`ConfigModel`) | [Configuration](Configuration) |
| New or changed command/option (`DataverseGen.Cli/Commands`) | [CLI Reference](CLI-Reference) |
| Template set, template model or property rename | [Templates](Templates) |
| Custom API generation, naming or template variables | [Custom APIs](Custom-APIs) |
| Console UI, log, parallelism, performance report | [Output and Reporting](Output-and-Reporting) |
| Install, packaging, credentials | [Getting Started](Getting-Started) |
| Build, test, architecture, release process | [Development](Development) |

## Process

1. Make the code change and update the matching wiki page(s) in the same piece of work.
2. Tick the "Wiki updated (or not needed)" box in the pull request template.
3. Commit and push the wiki repo separately, using the `docs:` prefix, e.g. `docs: document --no-clear option`.

New pages must be linked from [Home](Home) and `_Sidebar.md`.

## Changelog

There is no hand-written changelog. The release workflow builds Keep-a-Changelog notes from Conventional Commit subjects and publishes them with each [GitHub Release](https://github.com/bpedziwiatr1/Datavers-gen-cli/releases), so commit subjects must be specific.
