# Custom APIs

Custom API request wrappers are generated for both `C#` and `ts` output. There is no separate switch - list the APIs in `CustomApis`.

## Requirements

- `TemplateEngine.Type` is `C#` or `ts`.
- `CustomApis` lists the `uniquename` values to generate (matched case-insensitively). If omitted or empty, nothing is generated and only a warning is shown.
- The environment contains the `customapi`, `customapirequestparameter` and `customapiresponseproperty` tables.

```json
{
  "CustomApis": ["newupdatestatus", "newregistercustomer"]
}
```

## Output

```text
<CustomApiOutDirectory>   (default: <entities folder>/customapi/)
  <class name lowercase>.customapi.cs|ts           e.g. pingrequest.customapi.cs
  <response class name lowercase>.customapi.cs|ts  e.g. getstatusresponse.customapi.cs
```

The wrappers use the unique name as the operation name, request parameter names from metadata and `boundParameter` metadata for bound APIs. APIs with response properties also get a typed response file (C# `OrganizationResponse` subclass, TypeScript `interface`); APIs without response properties get none.

### Type mapping

Request parameters and response properties use the same exact mapping from the Dataverse type: `Boolean`→`bool`, `DateTime`→`DateTime`, `Decimal`→`decimal`, `Float`→`double`, `Integer`/`Picklist`→`int`, `Money`→`Money`, `Guid`→`Guid`, `String`→`string`, `StringArray`→`string[]`, `EntityReference`→`EntityReference`, `EntityCollection`→`EntityCollection`. `Entity` is `EntityReference` in requests and `Entity` in responses. Unknown types fall back to `string`.

Each selected API is logged (`Found custom API: ...`, `Generated custom API: ... -> <file>`). Files from older versions (`<name>.cs` / `<name>.ts`) are removed by `ClearOutputDirectory` only if they carry the auto-generated header; otherwise delete them manually.

## Using generated APIs

Example: custom API `newgetstatus` with request parameter `customerid` (string) and response properties `statustext` (string) and `count` (int) produces `GetStatusRequest` and `GetStatusResponse`.

### C#

`IOrganizationService.Execute` returns the base `OrganizationResponse`, so wrap its `Results` in the generated response class:

```csharp
using Microsoft.Xrm.Sdk;
using MyApp.CustomApis; // the configured Namespace

IOrganizationService service = ...; // e.g. ServiceClient

GetStatusRequest request = new GetStatusRequest("c0ffee00-0000-0000-0000-000000000001");

OrganizationResponse raw = service.Execute(request);
GetStatusResponse response = new GetStatusResponse { Results = raw.Results };

string status = response.StatusText;
int count = response.Count;
```

Bound APIs take the target record as the last constructor argument (`new ProcessStatusRequest(flag, names, new EntityReference("account", id))`); optional parameters are optional constructor arguments. Keys are available as constants, e.g. `GetStatusResponse.ParameterNames.StatusText`.

### TypeScript

The request is the default export of `<name>request.customapi.ts` and exposes `getInternalRequest()`, which `Xrm.WebApi.online.execute` expects. The response is only an interface:

```ts
import GetStatusRequest from "./customapi/getstatusrequest.customapi";
import { GetStatusResponse } from "./customapi/getstatusresponse.customapi";

async function getStatus(customerId: string): Promise<GetStatusResponse> {
	const request = new GetStatusRequest(customerId);
	const httpResponse = await Xrm.WebApi.online.execute(request.getInternalRequest());

	return (await httpResponse.json()) as GetStatusResponse;
}
```

The generated request refers to `IWebApiRequest`, `IWebApiInternalRequest`, `WebApiRequestStructuralProperty` and `WebApiRequestOperationType`; these types must exist in your project (they are not generated).

## Custom API templates

Each file is rendered from `customapi.sbncs` (request) and `customapi.response.sbncs` (response). A project template set may include either; when missing, the built-in one is used. The `Multiple/Main` and `Multiple/TS-Main` example templates include a copy to start from.

Variables in `customapi.sbncs` (Scriban snake_case):

- `class_name`, `operation_name` (already escaped for a string literal); `namespace` (C# only); `operation_type`, `bound_parameter_name` (TypeScript only).
- `properties` - request properties, the bound entity (if any) first.
- `constructor_parameters` - constructor arguments, the bound entity (if any) last.
- C# items: `type`, `property_name`, `parameter_name`, `request_property_name`.
- TypeScript items: `is_bound`, `request_property_name`, `constructor_parameter_name`, `type_script_type`, `web_api_type_name`, `web_api_structural_property`.

Variables in `customapi.response.sbncs`: `namespace` (C# only), `class_name` and `properties` (each with `type` / `type_script_type`, `property_name`, `request_property_name` and, in C#, `summary`).

Output is not post-processed (blank lines are kept), so the template controls the exact layout.
