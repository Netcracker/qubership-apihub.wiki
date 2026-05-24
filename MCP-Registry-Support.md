

| Design Item ID | DI-Portal-MCP-001 |
| :---- | :---- |
| Design Item Name | MCP Registry Support |
| Related Design Items |  |
| Related API | • Get MCP contract entities (GET /api/v1/packages/{packageId}/versions/{version}/mcp/{entity})  • Get MCP contract entity details (GET /api/v1/packages/{packageId}/versions/{version}/mcp/{entity}/{entityId})  • Get package version content (extended) (GET /api/v2/packages/{packageId}/versions/{version}) \- new contracts.mcp block  • Global Search (extended) (POST /api/v4/search) \- new types: \[mcp\] and contracts\[\] in response  • Publish package version (BuildConfig extended) \- files\[\].metadata.mcpEndpoint, doc type mcp |
| Revision History |  |

# Summary

This design document describes the MCP support and rendering in APIHUB Portal.

# Assumptions

* Doc View for MCP artifacts is out of scope. Only Raw View is rendered.  
* MCP is not included in version comparison. Showing MCP changes between versions is out of scope.

# Domain Concepts

MCP entity \- a single logical item tied to one MCP endpoint URL and one entity kind (init, tool, prompt, or resource). It is referenced by entityId in the Contracts API.

| Value | Description |
| ----- | ----- |
| init | The MCP initialize artifact (shown in the portal as Overview). At most one per MCP endpoint. In API responses, kind is init and name is fixed to "initialize". The portal uses the label Overview in navigation and screens (Use Case 2). |
| tool | A discovered MCP tool. name is the tool name from the MCP spec. URL segment in API path is tools (plural). |
| prompt | A discovered MCP prompt. name is the prompt name from the MCP spec. URL segment in API path is prompts (plural). |
| resource | A discovered MCP resource. name is the resource name from the MCP spec. URL segment in API path is resources (plural). |

MCP endpoint \- the URL value of mcpEndpoint (e.g. https://api.example.com/mcp). All entities discovered from one file share the same mcpEndpoint. Several MCP files \= several distinct mcpEndpoint values in one version.

# Use Cases

### Use Case 1: Package Version Summary

The user opens a package version (Overview / Summary tab). If the published version contains MCP entities, an MCP block is added under the existing API type blocks (REST, GraphQL, AsyncAPI, ...).

* If the response of GET /api/v2/packages/{packageId}/versions/{version} contains contracts.mcp with at least one non-zero counter, the system shall render an MCP block on Summary with the totals (Init, Tools, Prompts, Resources).  
* If there is exactly one MCP endpoint in the version, the system shall not render the inner MCP Endpoints sub-list. The block shows only counters and a single deep link into the registry.  
* If there are two or more MCP endpoints, the system shall render an MCP Endpoints list with one row per unique mcpEndpoint.

| № | Description | UI (Mockup) | API / Logic |
| ----- | ----- | ----- | ----- |
| 1 | Render MCP block on Summary with counters per kind (Init / Tools / Prompts / Resources). | [Figma \- 1.0](https://www.figma.com/design/Yh7cjYj1FpHeDWt1hYMAkT/-APIHUB--Tasks?node-id=3476-72286) | GET /api/v2/packages/{packageId}/versions/{version} returns contracts.mcp \= { init, tools, prompts, resources } (integers, default 0). Block is shown only if at least one is \> 0\. |
| 2 | When there is only one MCP endpoint, hide the MCP Endpoints sub-row. | need to create 1.1 without MCP Endpoints | TBD \- not in PR \#427. contracts.mcp returns only counts, not the list of unique mcpEndpoint values. Front-end has no way to know endpoint count from Summary response alone. See \# UI vs API gaps (gap 1). |
| 3 | When there are 2+ MCP endpoints, render one row per endpoint URL with deep link to the registry filtered by that endpoint. | [Figma \- 1.0](https://www.figma.com/design/Yh7cjYj1FpHeDWt1hYMAkT/-APIHUB--Tasks?node-id=3476-72286) | TBD \- not in PR \#427. Same as row 2\. Workaround: fetch GET .../mcp/init and group entities by mcpEndpoint. |

### Use Case 2: Overview (Init artifact)

When the user opens the registry of an MCP endpoint, the system shall fetch the single init entity and render it as the Overview screen.

| UI area | Source field in init data | Required | Rendering rule |
| ----- | ----- | ----- | ----- |
| Title line | serverInfo.name, serverInfo.version | Yes (both expected in a valid init file) | One line of plain text: {name} {version} with a single space between them (for example Microsoft Learn MCP Server 1.0.0). |
| Capabilities | capabilities | Yes | Section heading Capabilities. Under it, a bullet list of supported artifact kinds. Include an item only if the corresponding key exists under capabilities. Map keys to display labels: tools → Tools, resources → Resources, prompts → Prompts. |
| Instructions | instructions | No | Section heading Instructions. Render the string body below (plain text). If instructions is missing, null, empty, or whitespace only, hide the entire Instructions section including its heading |

| № | Description | UI (Mockup) | API / Logic |
| ----- | ----- | ----- | ----- |
| 1 | Render full Overview: title {serverInfo.name} {serverInfo.version}, Capabilities: list, Instructions: body. | [Figma \- 2.0](https://www.figma.com/design/Yh7cjYj1FpHeDWt1hYMAkT/-APIHUB--Tasks?node-id=3476-72152) | GET .../mcp/init/{entityId} → data.serverInfo, data.capabilities, data.instructions. |
| 2 | Render Overview with partial description in the Instruction. | [Figma \- 2.1](https://www.figma.com/design/Yh7cjYj1FpHeDWt1hYMAkT/-APIHUB--Tasks?node-id=3476-72155) | Same endpoint. |
| 3 | Render Overview without Instructions | [Figma \- 2.2](https://www.figma.com/design/Yh7cjYj1FpHeDWt1hYMAkT/-APIHUB--Tasks?node-id=3476-72158) | Same endpoint. |

### Use Case 3: MCP Registry \- Browse and Entity Details

Within a published package version, the user navigates the MCP Registry by choosing an MCP endpoint (when several exist), then an artifact type for that endpoint (Overview, Tools, Prompts, or Resources). The portal shows the corresponding entity list; selecting a row opens the entity detail card (Raw View).

* If the user selects an artifact in the dropdown, the system shall call GET .../mcp/{entity} for the matching URL segment (init, tools, prompts, resources).  
* If the user selects Overview in the dropdown, the system shall show Use Case 2 (init entity), not a artifact list.  
* If the user clicks an artifact row, the system shall navigate to the entity card and call GET .../mcp/{entity}/{entityId}.  
* The system shall render Raw View by default. Doc View is out of scope.

| № | Description | UI (Mockup) | API / Logic |
| ----- | ----- | ----- | ----- |
| 1 | Open the dropdown and pick an artifact (for example Tools). | [Figma \- 3.0](https://www.figma.com/design/Yh7cjYj1FpHeDWt1hYMAkT/-APIHUB--Tasks?node-id=3476-72149) | GET .../mcp/tools (or prompts / resources). Returns entities. Overview uses init (Use Case 2). |
| 2 | Open entity card. Raw View is the default. | [Figma \- 3.1](https://www.figma.com/design/Yh7cjYj1FpHeDWt1hYMAkT/-APIHUB--Tasks?node-id=3476-72181) | GET .../mcp/{entity}/{entityId}. Response \= McpContract \+ data. |
| 3 | Entity card detailed view (metadata header and Raw View body). | [Figma \- 3.2](https://www.figma.com/design/Yh7cjYj1FpHeDWt1hYMAkT/-APIHUB--Tasks?node-id=3476-72278) | Same endpoint. Header from top-level fields (kind, name, mcpEndpoint, documentId). Body from data. |

### Use Case 4: Publish \- Upload and View Documents

The user uploads documents in Configure package version. MCP files and other document types can be staged and published.

* If the user drags documents into the upload area, the system shall add them to the publish queue with resolved document type.  
* If a file is type \= mcp, the system shall require BuildConfig.files\[\].metadata.mcpEndpoint before publish.  
* If the user clicks Publish, the system shall POST build configuration.

| № | Description | UI (Mockup) | API / Logic |
| ----- | ----- | ----- | ----- |
| 1 | Drag-and-drop documents into the upload area. | [Figma \- 4.0](https://www.figma.com/design/Yh7cjYj1FpHeDWt1hYMAkT/-APIHUB--Tasks?node-id=3476-72256) | Front-end stages files locally. |
| 2 | Staged documents with type detection. Add MCP artifacts to publish. | [Figma \- 4.1](https://www.figma.com/design/Yh7cjYj1FpHeDWt1hYMAkT/-APIHUB--Tasks?node-id=3476-72261) | Document type includes mcp |
| 3 | Mixed upload: MCP-related and unrelated documents in one publish. | [Figma \- 4.2](https://www.figma.com/design/Yh7cjYj1FpHeDWt1hYMAkT/-APIHUB--Tasks?node-id=3476-72360) | Artifacts bound to mcpEndpoint metadata. Other types uploaded as regular documents. |
| 4 | After publish, view Overview in registry. | [Figma \- 4.3](https://www.figma.com/design/Yh7cjYj1FpHeDWt1hYMAkT/-APIHUB--Tasks?node-id=3476-72405) | Read path: Use Case 2\. |
| 5 | View artifact content in Raw View | [Figma \- 4.4](https://www.figma.com/design/Yh7cjYj1FpHeDWt1hYMAkT/-APIHUB--Tasks?node-id=3476-72452) | GET .../mcp/{entity}/{entityId} with Raw View only. |

### Use Case 5: Publish \- Multiple MCP Endpoints

When the user configures publish with several MCP endpoints or loads artifacts into more than one endpoint.

* If two MCP files use different mcpEndpoint values, the system shall publish two endpoint groups.  
* If the user creates an endpoint slot in the UI, the front-end shall capture the URL as mcpEndpoint in file metadata.

| № | Description | UI (Mockup) | API / Logic |
| ----- | ----- | ----- | ----- |
| 1 | Sequential upload of artifacts into different endpoints. | [Figma \- 5.0](https://www.figma.com/design/Yh7cjYj1FpHeDWt1hYMAkT/-APIHUB--Tasks?node-id=3476-72253) | One MCP discovery file per endpoint. |
| 2 | Create an MCP endpoint slot for uploadable files. | [Figma \- 5.1](https://www.figma.com/design/Yh7cjYj1FpHeDWt1hYMAkT/-APIHUB--Tasks?node-id=3476-72266) | URL stored as BuildConfig.files\[\].metadata.mcpEndpoint. |
| 3 | One MCP endpoint loaded in configure UI. | [Figma \- 5.2](https://www.figma.com/design/Yh7cjYj1FpHeDWt1hYMAkT/-APIHUB--Tasks?node-id=3476-72292) | Same publish flow. |
| 4 | Transfer documents to the file upload area. | [Figma \- 5.3](https://www.figma.com/design/Yh7cjYj1FpHeDWt1hYMAkT/-APIHUB--Tasks?node-id=3476-72503) | Front-end progress UI. |
| 5 | Upload more artifacts for another MCP endpoint. | [Figma \- 5.4](https://www.figma.com/design/Yh7cjYj1FpHeDWt1hYMAkT/-APIHUB--Tasks?node-id=3476-72355) | Same as step 1 for a second endpoint. |
| 6 | Two MCP endpoints loaded in configure UI. | [Figma \- 5.5](https://www.figma.com/design/Yh7cjYj1FpHeDWt1hYMAkT/-APIHUB--Tasks?node-id=3476-72531) | Configure context only. After publish, Summary behavior is Use Case 1 (row 3 TBD mockup). |

### Use Case 6: Publish \- Portal Upload Rules

Validation while uploading in configure package version.

* If the user uploads several documents of the same MCP artifact type for one endpoint, the system shall block the action on the client.

| № | Description | UI (Mockup) | API / Logic |
| ----- | ----- | ----- | ----- |
| 1 | Upload different documents to the portal. | [Figma \- 6.0](https://www.figma.com/design/Yh7cjYj1FpHeDWt1hYMAkT/-APIHUB--Tasks?node-id=3476-72241) | General mixed upload on portal. |
| 2 | Block duplicate document type for same endpoint. | [Figma \- 6.1](https://www.figma.com/design/Yh7cjYj1FpHeDWt1hYMAkT/-APIHUB--Tasks?node-id=3476-72271) | TBD \- not in api. Front-end validation only. |

### Use Case 7: Publish \- Overview Required

* If there is no Overview (init) file when needed, the system shall show a notification.  
* If Overview is missing for an endpoint, the system shall disable Publish until the init file is added.  
* Upload order does not matter.

| № | Description | UI (Mockup) | API / Logic |
| ----- | ----- | ----- | ----- |
| 1 | Notification when no overview artifact at upload time. | [Figma \- 7.0](https://www.figma.com/design/Yh7cjYj1FpHeDWt1hYMAkT/-APIHUB--Tasks?node-id=3476-72247) | TBD \- not in api. Front-end derives state from upload queue. |
| 2 | Chaotic upload allowed. Publish enabled only after Overview file. | [Figma \- 7.1](https://www.figma.com/design/Yh7cjYj1FpHeDWt1hYMAkT/-APIHUB--Tasks?node-id=3476-72295) | TBD \- not in api. Front-end gate on presence of init file per endpoint. |

### Use Case 8: Edit MCP Endpoint URL

The user edits the URL of an existing MCP endpoint after publish.

* If the user clicks the edit-URL action on an MCP endpoint, the system shall open a popup with the current URL pre-filled.  
* If the user confirms a new URL, the system shall persist the change and show a confirmation notification.

| № | Description | UI (Mockup) | API / Logic |
| ----- | ----- | ----- | ----- |
| 1 | Edit URL name inline. | [Figma \- 8.0 Edit URL name](https://www.figma.com/design/Yh7cjYj1FpHeDWt1hYMAkT/-APIHUB--Tasks?node-id=3476-72302) | TBD \- not in api. |
| 2 | Edit URL name via popup. | [Figma \- 8.1 Edit URL popup](https://www.figma.com/design/Yh7cjYj1FpHeDWt1hYMAkT/-APIHUB--Tasks?node-id=3476-72306) | TBD \- not in api. Same as row 1 |
| 3 | Notification after URL change. | [Figma \- 8.2 Notification](https://www.figma.com/design/Yh7cjYj1FpHeDWt1hYMAkT/-APIHUB--Tasks?node-id=3476-72316) | TBD \- not in api. Toast / notification trigger missing. |

### Use Case 9: Delete MCP Endpoint

The user deletes an entire MCP endpoint and all its entities.

* If the user picks delete on an MCP endpoint, the system shall show a confirmation popup with the count of entities that will be removed.  
* If the user confirms, the system shall remove the endpoint and all init / tools / prompts / resources entities of that endpoint.

| № | Description | UI (Mockup) | API / Logic |
| ----- | ----- | ----- | ----- |
| 1 | Delete confirmation popup. | [Figma \- 9.0 Delete endpoint popup](https://www.figma.com/design/Yh7cjYj1FpHeDWt1hYMAkT/-APIHUB--Tasks?node-id=3476-72311) | TBD \- not in api. No DELETE endpoint for an MCP endpoint. |
| 2 | State after delete. | [Figma \- 9.1 After delete](https://www.figma.com/design/Yh7cjYj1FpHeDWt1hYMAkT/-APIHUB--Tasks?node-id=3476-72321) | TBD \- not in api. Same as row 1\. |

### Use Case 10: Edit / Add / Delete artifact Labels

The user manages labels attached to a single MCP artifact (tool / prompt / resource).

* If the user opens a artifact and edits its labels, the system shall persist the new label set.  
* If the user adds a label via the add-label popup, the system shall append it and show it in the artifact card.

| № | Description | UI (Mockup) | API / Logic |
| ----- | ----- | ----- | ----- |
| 1 | Edit labels inline. | [Figma \- 10.0 Edit labels](https://www.figma.com/design/Yh7cjYj1FpHeDWt1hYMAkT/-APIHUB--Tasks?node-id=3476-72325) |  |
| 2 | Edit labels via popup. | [Figma \- 10.1 Edit labels popup](https://www.figma.com/design/Yh7cjYj1FpHeDWt1hYMAkT/-APIHUB--Tasks?node-id=3476-72333) |  |
| 3 | Add label via popup. | [Figma \- 10.3 Add label popup](https://www.figma.com/design/Yh7cjYj1FpHeDWt1hYMAkT/-APIHUB--Tasks?node-id=3476-72343) |  |
| 4 | Show added labels. | [Figma \- 10.4 Added labels](https://www.figma.com/design/Yh7cjYj1FpHeDWt1hYMAkT/-APIHUB--Tasks?node-id=3476-72352) |  |
| 5 | Edit labels (state). | [Figma \- 10.2 Edit labels (state)](https://www.figma.com/design/Yh7cjYj1FpHeDWt1hYMAkT/-APIHUB--Tasks?node-id=3476-72329) |  |

### Use Case 11: Delete artifact

The user deletes a single artifact (tool / prompt / resource).

* If the user picks delete on a artifact, the system shall show a confirmation popup.  
* If the user confirms, the system shall remove the artifact from the version.

| № | Description | UI (Mockup) | API / Logic |
| ----- | ----- | ----- | ----- |
| 1 | Delete artifact (button). | [Figma \- 11.0 Delete artifact](https://www.figma.com/design/Yh7cjYj1FpHeDWt1hYMAkT/-APIHUB--Tasks?node-id=3476-72348) |  |
| 2 | Delete artifact (confirmation). | [Figma \- 11.1 Delete artifact popup](https://www.figma.com/design/Yh7cjYj1FpHeDWt1hYMAkT/-APIHUB--Tasks?node-id=3476-72338) |  |

### Use Case 12: Replace Existing artifact Document

The user replaces a artifact of a previously published MCP endpoint with a newer version of the same document.

* If the user uploads a document of the same MCP kind for an existing endpoint, the system shall present "replace" as the default action.  
* If the user confirms, the system shall replace the document and update the corresponding MCP entities.

| № | Description | UI (Mockup) | API / Logic |
| ----- | ----- | ----- | ----- |
| 1 | Upload same-type artifact into existing endpoint. | [Figma \- 12.0 Same-type into existing endpoint](https://www.figma.com/design/Yh7cjYj1FpHeDWt1hYMAkT/-APIHUB--Tasks?node-id=3476-72534) |  |
| 2 | Select an existing endpoint and load existing artifacts. | [Figma \- 12.1 Load existing artifacts](https://www.figma.com/design/Yh7cjYj1FpHeDWt1hYMAkT/-APIHUB--Tasks?node-id=3476-72540) |  |
| 3 | Confirm document is replaced. | [Figma \- 12.2 Document replaced](https://www.figma.com/design/Yh7cjYj1FpHeDWt1hYMAkT/-APIHUB--Tasks?node-id=3476-72537) |  |

### Use Case 13: Warning \- Endpoint Missing Required artifact

When an MCP endpoint is missing a required artifact (e.g. init Overview), the system shall surface a warning so the user can add the missing file.

* If an endpoint has any tools / prompts / resources but no init Overview, the system shall show a warning sign next to that endpoint.  
* If the user adds the missing file and selects the right endpoint for it, the warning shall be cleared after publish.

| № | Description | UI (Mockup) | API / Logic |
| ----- | ----- | ----- | ----- |
| 1 | Render warning on the endpoint with missing artifact. | [Figma \- 13.0](https://www.figma.com/design/Yh7cjYj1FpHeDWt1hYMAkT/-APIHUB--Tasks?node-id=3476-72523) | Per-endpoint completeness not in Summary API. Workaround: group GET .../mcp/init by mcpEndpoint. See gap 4\. |
| 2 | Add the missing file and select the required endpoint. | [Figma \- 13.1 Add missing file](https://www.figma.com/design/Yh7cjYj1FpHeDWt1hYMAkT/-APIHUB--Tasks?node-id=3476-72517) | Existing publish flow with BuildConfig.files\[\].metadata.mcpEndpoint. |
| 3 | Document added (post-publish). | [Figma \- 13.2 Document added](https://www.figma.com/design/Yh7cjYj1FpHeDWt1hYMAkT/-APIHUB--Tasks?node-id=3476-72528) | Same. |

### Use Case 14: Documents Tab \- Empty State and Type Icons

MCP artifacts are grouped under dedicated endpoint sections, unlike other contract types. Each artifact within an MCP endpoint is displayed with a dedicated MCP-specific icon.

| № | Description | UI (Mockup) | API / Logic |
| ----- | ----- | ----- | ----- |
| 1 | Empty State on Documents Tab. | [Figma \- 14.0](https://www.figma.com/design/Yh7cjYj1FpHeDWt1hYMAkT/-APIHUB--Tasks?node-id=3476-72289) | UI-only empty state in Documents context. Not the same as an empty GET .../mcp/{entity} list. |
| 2 | Document type / option icons (Tools, Resources, etc.). | [Figma \- 14.1](https://www.figma.com/design/Yh7cjYj1FpHeDWt1hYMAkT/-APIHUB--Tasks?node-id=3476-72167) | Icons mapped on the client. Applies to Documents Tab, not MCP Registry collection dropdown. |

### Use Case 15: Global Search \- MCP entities (Figma 15.x)

After selecting MCP in the API Type filter, Global Search searches across all artifact types within MCP endpoints simultaneously. Search results display matching artifacts regardless of their type, while each result includes an artifact-specific icon next to its name for easier identification.

| № | Description | UI (Mockup) | API / Logic |
| ----- | ----- | ----- | ----- |
| 1 | Empty state for Global Search. | [Figma \- 15.0 Search Empty State](https://www.figma.com/design/Yh7cjYj1FpHeDWt1hYMAkT/-APIHUB--Tasks?node-id=3476-72170) | Existing search endpoint. |
| 2 | Filled state. Icons only for MCP artifacts. | [Figma \- 15.1 Search Filled](https://www.figma.com/design/Yh7cjYj1FpHeDWt1hYMAkT/-APIHUB--Tasks?node-id=3476-72176) | POST /api/v4/search with types: \["mcp", ...\]. Response contracts\[\]: SearchResultContract\[\] with contractType: "mcp" and kind: McpContractKind. |

# Backend

## Database

mcp\_entities:

* Primary key: (package\_id, version, revision, mcp\_entity\_id)  
* Columns: kind (varchar), name (varchar), mcp\_endpoint (varchar), metadata (jsonb), data\_hash (varchar, nullable, FK to mcp\_entity\_data.data\_hash), document\_id (varchar)

mcp\_entity\_data:

* Primary key: data\_hash (varchar)  
* Columns: data (bytea) \- the raw discovery payload, deduplicated by hash

fts\_mcp\_search\_text:

* Columns: package\_id, version, revision, mcp\_entity\_id, status, kind, search\_data\_hash, data\_vector \- feeds Global Search

## API Contract Changes

### BuildConfig.files\[\] \- new metadata field

| Field | Type | Required | Default | Description |
| ----- | ----- | ----- | ----- | ----- |
| metadata | object | No | \- | Open-ended file-level metadata. For MCP discovery files (type \= mcp), the publisher sends mcpEndpoint (required for MCP files) and optional mcpServerName. DDL files typically omit this object. |

Context: the field is an open additionalProperties: true object. API documents two recognized keys (mcpEndpoint, mcpServerName) but the schema does not constrain other keys.

### VersionContent \- new contracts field

| Field | Type | Required | Default | Description |
| ----- | ----- | ----- | ----- | ----- |
| contracts | VersionContractsSummary | No | \- | Counts of contract entities published in this version. Has two sub-objects: ddl: { tables, views } and mcp: { init, tools, prompts, resources }. Returned only when includeSummary \= true. |

### McpContract \- new schema (response of MCP list and details)

| Field | Type | Required | Default | Description |
| ----- | ----- | ----- | ----- | ----- |
| entityId | string | Yes | \- | Logical identifier {safeEndpoint}.{kind}.{name}. |
| kind | McpContractKind | Yes | \- | init / tool / prompt / resource. |
| name | string | No | \- | "initialize" for init. Tool / prompt / resource name for others. |
| mcpEndpoint | string | Yes | \- | URL of the MCP endpoint. |
| documentId | string | No | \- | Source document identifier. |
| packageRef | string | No | \- | packageId@version reference. |
| metadata | object | No | \- | Kind-specific discovery metadata. |
| data | object | No | \- | Original payload, only on the details endpoint. |

### DocumentType enum \- new values

mcp added.

### Global Search \- searchCommonParamsV4

* apiType is marked deprecated. Clients should migrate to types: string\[\] which accepts rest / graphql / protobuf / asyncapi / ddl / mcp.  
* Response gets a new contracts: SearchResultContract\[\] array next to operations\[\].

## Component: backend (mcpContractService)

1. Resolves the version \+ revision via publishedRepo.GetVersion.  
2. Lists MCP entities by (packageId, version, revision, kind) with optional textFilter (case-insensitive substring on mcp\_entity\_id) and limit / offset pagination.  
3. Fetches one entity with raw data payload by joining mcp\_entities to mcp\_entity\_data on data\_hash.  
4. Computes the version-level summary by GROUP BY kind over mcp\_entities and returns counts per kind.  
5. Validation at publish time: every MCP contract entry in the archive must have a non-empty mcpEndpoint (otherwise publish fails with InvalidPackageArchivedFile).

## Component: builder / publish pipeline

1. The archive produced by builder is expected to contain contracts/mcp.json (a PackageMcpContractsFile with the list of MCP contracts) and a contracts/mcp/ folder with one file per MCP entity (referenced by contentPath).  
2. On publish, the backend reads contracts/mcp.json, hashes each payload (XXHash128), deduplicates into mcp\_entity\_data, and writes one row per entity into mcp\_entities. Search-text rows go into fts\_mcp\_search\_text.  
3. DDL contracts follow a parallel flow (contracts/ddl.json, contracts/ddl/, contracts/ddl-comparisons.json). MCP has no comparison file because MCP entities are not diffed.

# UI vs API gaps

| \# | UI behavior | Source frames | Why it is a gap | Suggested API |
| ----- | ----- | ----- | ----- | ----- |
| 1 | "MCP Endpoints" sub-list on Summary (hide when 1 endpoint, show when 2+) | [1.0](https://www.figma.com/design/Yh7cjYj1FpHeDWt1hYMAkT/-APIHUB--Tasks?node-id=3476-72286) (Use Case 1 row 3\) | VersionContent.contracts.mcp returns only per-kind counts. It does not return the list of distinct mcpEndpoint values, so the front-end cannot decide whether to show the sub-list or count endpoints without an extra request. Workaround: call GET .../mcp/init and group by mcpEndpoint. | Add an endpoints: string\[\] (or endpoints: { url, counts }\[\]) field next to contracts.mcp counts. |
| 2 | Block duplicate-type upload to one endpoint | [6.1](https://www.figma.com/design/Yh7cjYj1FpHeDWt1hYMAkT/-APIHUB--Tasks?node-id=3476-72271) | No backend validation rule. Today only enforceable on the client. | Either a builder-side validation surfaced in the publish error, or a publish-time backend check. |
| 3 | "No overview" notification \+ Publish gated by Overview | [7.0](https://www.figma.com/design/Yh7cjYj1FpHeDWt1hYMAkT/-APIHUB--Tasks?node-id=3476-72247), [7.1](https://www.figma.com/design/Yh7cjYj1FpHeDWt1hYMAkT/-APIHUB--Tasks?node-id=3476-72295) | No backend signal. Front-end has to derive completeness from the staged upload set. | Either a publish-time validation that fails on missing init per endpoint, or a publishability endpoint that returns blocking / warning issues. |
| 4 | Warning on endpoint missing required artifact | [13.0](https://www.figma.com/design/Yh7cjYj1FpHeDWt1hYMAkT/-APIHUB--Tasks?node-id=3476-72523) | Per-version counts exist, per-endpoint counts do not. Front-end has to fetch each kind and group by mcpEndpoint to detect "no init for this endpoint". | Per-endpoint summary endpoint: GET .../mcp/endpoints returning \[{ mcpEndpoint, init, tools, prompts, resources }\]. |
| 5 | Edit MCP endpoint URL (in-place \+ popup \+ notification) | [8.0](https://www.figma.com/design/Yh7cjYj1FpHeDWt1hYMAkT/-APIHUB--Tasks?node-id=3476-72302), [8.1](https://www.figma.com/design/Yh7cjYj1FpHeDWt1hYMAkT/-APIHUB--Tasks?node-id=3476-72306), [8.2](https://www.figma.com/design/Yh7cjYj1FpHeDWt1hYMAkT/-APIHUB--Tasks?node-id=3476-72316) | No PATCH / PUT for mcpEndpoint. The value is captured at publish time as file metadata and is immutable after publish. | PATCH /api/v1/packages/{packageId}/versions/{version}/mcp/endpoints/{mcpEndpoint} body { mcpEndpoint: string }. |
| 6 | Delete MCP endpoint | [9.0](https://www.figma.com/design/Yh7cjYj1FpHeDWt1hYMAkT/-APIHUB--Tasks?node-id=3476-72311), [9.1](https://www.figma.com/design/Yh7cjYj1FpHeDWt1hYMAkT/-APIHUB--Tasks?node-id=3476-72321) | No DELETE for an MCP endpoint. | DELETE /api/v1/packages/{packageId}/versions/{version}/mcp/endpoints/{mcpEndpoint} removing all entities of that endpoint. |
| 7 | Edit / Add / Delete artifact labels | [10.0](https://www.figma.com/design/Yh7cjYj1FpHeDWt1hYMAkT/-APIHUB--Tasks?node-id=3476-72325), [10.1](https://www.figma.com/design/Yh7cjYj1FpHeDWt1hYMAkT/-APIHUB--Tasks?node-id=3476-72333), [10.2](https://www.figma.com/design/Yh7cjYj1FpHeDWt1hYMAkT/-APIHUB--Tasks?node-id=3476-72329), [10.3](https://www.figma.com/design/Yh7cjYj1FpHeDWt1hYMAkT/-APIHUB--Tasks?node-id=3476-72343), [10.4](https://www.figma.com/design/Yh7cjYj1FpHeDWt1hYMAkT/-APIHUB--Tasks?node-id=3476-72352) | McpContract has no labels field at all. BuildConfig.files\[\].labels is publish-only and per-file, not per-entity. | Add labels: string\[\] to McpContract and an endpoint PATCH .../mcp/{entity}/{entityId}/labels. |
| 8 | Delete artifact | [11.0](https://www.figma.com/design/Yh7cjYj1FpHeDWt1hYMAkT/-APIHUB--Tasks?node-id=3476-72348), [11.1](https://www.figma.com/design/Yh7cjYj1FpHeDWt1hYMAkT/-APIHUB--Tasks?node-id=3476-72338) | No DELETE for an individual MCP entity. | DELETE .../mcp/{entity}/{entityId}. |
| 9 | Replace a single document of an existing endpoint | [12.0](https://www.figma.com/design/Yh7cjYj1FpHeDWt1hYMAkT/-APIHUB--Tasks?node-id=3476-72534), [12.1](https://www.figma.com/design/Yh7cjYj1FpHeDWt1hYMAkT/-APIHUB--Tasks?node-id=3476-72540), [12.2](https://www.figma.com/design/Yh7cjYj1FpHeDWt1hYMAkT/-APIHUB--Tasks?node-id=3476-72537) | The only path today is full republish (new revision via the existing publish flow). No partial-replace API. | Decide whether to support partial replace or to standardize on full republish \+ UI label "Replaced in revision N". |
| 10 | Overview field mapping (serverInfo, capabilities, instructions) on init data | [2.0](https://www.figma.com/design/Yh7cjYj1FpHeDWt1hYMAkT/-APIHUB--Tasks?node-id=3476-72152), [2.1](https://www.figma.com/design/Yh7cjYj1FpHeDWt1hYMAkT/-APIHUB--Tasks?node-id=3476-72155), [2.2](https://www.figma.com/design/Yh7cjYj1FpHeDWt1hYMAkT/-APIHUB--Tasks?node-id=3476-72158) | Backend returns opaque data. Field rules are documented in Use Case 2\. Front-end derives Instructions visibility from instructions only. | Optional: overviewSummary: { hasInstructions } on init details response. |
|  |  |  |  |  |
|  |  |  |  |  |

# Mockups

