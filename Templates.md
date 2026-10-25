# Templates

Code is rendered with [Scriban](https://github.com/scriban/scriban) templates (`.sbncs`).

## Built-in templates

```json
{ "TemplateName": "Main" }
```

`Main` (case-insensitive) uses the templates embedded in the executable: C# and TypeScript, each in single-file and multiple-file variants.

## Project templates

Any other `TemplateName` loads files from `<current directory>/<TemplateDirectoryName>/<TemplateName>/`:

```text
MyProject
  Templates
    Dataverse-Template
      entity.sbncs
      enums.sbncs
      ...
  dataversegen.config.json
```

```json
{
  "TemplateName": "Dataverse-Template",
  "TemplateDirectoryName": "Templates"
}
```

The folder must contain `entity.sbncs` and `enums.sbncs`, plus the extra files required by the output type. The easiest start is to copy the built-in set:

```powershell
dataversegen templates -t cs -n MyTemplate
```

The release ZIPs also ship example templates (`Multiple/Main`, `Multiple/TS-Main`). See [CLI Reference](CLI-Reference#templates).

## Model naming

Templates see the C# model through Scriban's `ScriptObject.Import`, which renames members to **snake_case** (e.g. `entity.logical_name`). Renaming a model property in the code changes the name templates must use.

### Enum item properties

Each item in `enm.items` exposes: `name` (sanitized identifier), `value`, `label` (raw CRM label), `escaped_label` (label escaped for a C# or TypeScript string literal), `ts_key` (label as TypeScript enum key, quoted when it is not a valid identifier) and `description_xml_safe`. The built-in C# templates add `[Description("{{item.escaped_label}}")]` to every enum member. The built-in TypeScript templates emit `ts_key` instead of `name` when `info.preserve_option_set_labels` is true (config `PreserveOptionSetLabels`); custom templates keep using `item.name` unless updated.

## Output processing

Rendered output goes through `RemoveEmptyLines` and multi-file output is normalized to CRLF. Custom API files are *not* post-processed, so their templates control the exact layout.

## Custom API templates

Optional `customapi.sbncs` (request) and `customapi.response.sbncs` (response) in a project template set override the built-in ones. See [Custom APIs](Custom-APIs#custom-api-templates).
