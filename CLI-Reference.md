# CLI Reference

```powershell
dataversegen [generate] [options]
dataversegen init [options]
dataversegen templates [options]
```

`generate` is the default command. The aliases `--init` / `-i` and `--templates` / `-t` map to the `init` and `templates` commands.

## generate

Reads `dataversegen.config.json` from the current directory (or `--config`), connects to Dataverse and writes the generated files.

| Option | Description |
|---|---|
| `-c`, `--config <PATH>` | Path to the config file. Default: `dataversegen.config.json` in the current directory. |
| `-v`, `--verbose` | Show debug output and full stack traces on the console. |
| `--log [PATH]` | Write a full-detail log file (default `dataversegen.log` in the current directory, overwritten per run). |
| `-p`, `--parallel <N>` | Number of concurrent Dataverse requests / file writes. Default: the server's recommendation, limited to 1-8. `1` = sequential. |
| `--no-clear` | Do not remove previously generated files that were not written in this run (overrides `ClearOutputDirectory`). |
| `--no-pause` | Never wait for a key press before exiting. |

Exit code `130` is returned after Ctrl+C. See [Output and Reporting](Output-and-Reporting).

## init

Creates a starter `dataversegen.config.json`.

| Option | Description |
|---|---|
| `-n`, `--namespace <NAMESPACE>` | Namespace of the generated code. |
| `-t`, `--type <TYPE>` | Generator type: `cs` or `ts`. |
| `--single` | Generate a single output file instead of one file per entity. |
| `-o`, `--out <DIRECTORY>` | Output directory. |
| `-y`, `--yes` | Do not prompt; use defaults for options that are not provided. |
| `-f`, `--force` | Overwrite an existing config file. |

## templates

Copies the built-in Scriban templates into your project so you can customize them. See [Templates](Templates).

```powershell
dataversegen templates -t ts -n MyTs
```

| Option | Description |
|---|---|
| `-t`, `--type <TYPE>` | Template set to copy: `cs` or `ts`. |
| `-n`, `--name <NAME>` | Template set name (folder under the templates directory). Defaults to `MyTemplate` / `MyTsTemplate`. |
| `-d`, `--dir <DIRECTORY>` | Templates directory name (`TemplateDirectoryName` in the config). |
| `-f`, `--force` | Overwrite existing template files. |
