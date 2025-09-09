**Design Item ID**: DI-Portal-GS-004   
**Design Item Name**: Ruleset Management for API Quality Check  
**Related Design Items**: 
  - [API Quality Validation Result](https://github.com/Netcracker/qubership-apihub/wiki/DI%E2%80%90Portal%E2%80%90PKGVER%E2%80%90019-API-Quality-Validation-Result)
  - [Version Summary](https://github.com/Netcracker/qubership-apihub/wiki/DI%E2%80%90Portal%E2%80%90PKGVER%E2%80%90001-Version-summary)   

**Related API**:   
  - Get a list of rulesets (GET api/v1/rulesets)
  - Create a new ruleset (POST api/v1/rulesets)
  - Get ruleset metadata (GET /api/v1/rulesets/{id})
  - Delete a ruleset (DELETE /api/v1/rulesets/{id})
  - Get activation history for a ruleset (GET /api/v1/rulesets/{id}/activation)
  - Activate a ruleset (POST /api/v1/rulesets/{id}/activation)
  - Download Spectral ruleset file (GET /api/v1/rulesets/{id}/data)

**Revision History:**    

| Date       | Description |
| ---------- | ----------- |
| 12.05.2025 | initial version for https://github.com/Netcracker/qubership-apihub/issues/118 / https://github.com/Netcracker/qubership-apihub/issues/117 |

---

# Description
This functionality enables system administrators to manage Spectral rulesets used to lint OpenAPI specifications and show the result (for more information see TBD) in APIHUB. Linting is performed by the [qubership-api-linter-service](https://github.com/Netcracker/qubership-api-linter-service). The system administrator can manage rulesets against which the system will validate OpenAPI specifications. Rulesets are organized by API type (OpenAPI 3.0, OpenAPI 3.1). When the Linter Service is enabled, a new system user visiting the Ruleset Management tab for the first time will see one default out-of-the-box (OOB) rulesets for each supported API type, with one active ruleset per API type. This default rulesets is used automatically to validate all newly published OpenAPI documents unless the administrator activates a different one.

# Assumption
1. The public ruleset URL must end with the .yaml extension to be correctly recognized by Spectral CLI and VSCode extension. If the URL does not end with .yaml, users may encounter an error.
2. qubership-api-linter-service always has at least one ruleset and exactly one active ruleset; i.e. there is no state of the service where no rulesets exist or all existing rulesets are inactive.

# Start Point
1. User navigates to APIHUB Portal Settings → Ruleset Management tab.

# Execution
**Precondition**: qubership-api-linter-service must be enabled.
The system verifies if the [qubership-api-linter-service](https://github.com/Netcracker/qubership-api-linter-service) is enabled:
1. API to check of linter service is enabled - GET /system/info:
    - if linterEnabled = true, then it means linter service is enabled.
2. If the service is disabled, the Ruleset Management tab is not shown, and the functionality is effectively disabled.

**To view list of existing rulesets:**
1. User clicks Ruleset Management tab in Portal settings.
2. The system opens Ruleset Management page and shows API type selector dropdown.
3. User can select different API types from the dropdown to filter rulesets.
4. The system shows the following information in the table for the selected API type:
    - Ruleset Name - A unique name for the ruleset.
    - Activation History - Historical active periods displayed as date ranges
       - The system shows only the latest 100 activation records.
    - Status - Current state of the ruleset:
       - Active — Currently used for validating newly published OpenAPI specifications.
       - Inactive — Not currently in use; available for activation.
    - API to show list of all rulesets - GET /api/v1/rulesets. Rulesets in the response are sorted as follows:
       - First, active ruleset.
       - Second, rulesets with no activation history, sorted by creation date/time in descending order.
       - Then, rulesets with activation history, sorted by last activation date/time in descending order.

qubership-api-linter-service provides OOB ruleset which is active by default.

**To create new ruleset:**
1. User clicks **[Add New Ruleset]** button while viewing rulesets for a specific API type.
2. System opens Create Ruleset popup with title "Create Ruleset for [API Type]" (e.g., "Create Ruleset for OAS 3.1"):
    - Ruleset Name (required field)
    - Ruleset File (required field, the field allows the user to select YAML file from local filesystem)
3. User fills the required fields and clicks **Create** button.
4. System creates new ruleset. New ruleset has Inactive status.
     - API to create new ruleset - POST /api/v1/rulesets
5. System shows the newly created ruleset in the Ruleset Management table for the current API type view.

**To activate a ruleset:**
1. User hovers over ruleset in Active status.
2. The system shows disabled **Activate** button and shows tooltip on button hover: "The ruleset is already active".
3. User hovers over ruleset in Inactive status and clicks **Activate** button.
2. System displays a confirmation dialog with the message: "Activating this ruleset will automatically deactivate the currently active one. Do you want to proceed?"
3. User clicks the **[Proceed]** button in the confirmation dialog to confirm.
4. System sets the chosen ruleset status to "Active", automatically changing the status of the previously active ruleset to "Inactive".
    - API to activate the selected ruleset - POST /api/v1/rulesets/{id}/activation.
5. System refreshes the page and shows updated state of rulesets.

**To delete a ruleset:**
1. User hovers over an ruleset from the ruleset list.
2. The system checks if the ruleset can be deleted:
   - API to check if the ruleset can be deleted - GET /api/v1/rulesets:
       - if canBeDeleted = false, then it cannot be deleted. There are two criteria that must be met delete ruleset:
         - ruleset is in inactive status **AND**
         - currently no package version revision exists that was validated against this ruleset
3. If the ruleset cannot be deleted and its current status is active, the system disables **Delete** button and show the following tooltip on button hover: "Active ruleset cannot be deleted"
4. If the ruleset cannot be deleted and its current status is inactive, the system disables **Delete** button and show the following tooltip on button hover: "The ruleset cannot be deleted due to existing versions that have been validated against this ruleset".
5. If the ruleset can be deleted, then user clicks the **[Delete]** button.
6. The system displays a confirmation prompt: “Delete ruleset?”
     - User clicks the **[Delete]** button in the confirmation dialog to confirm the deletion.
7. The system deletes the selected ruleset.
     - API to delete ruleset - DELETE /api/v1/rulesets/{id}:
       - \<id> - id of the selected ruleset.

**To download a ruleset original file:**
1. User hover over a ruleset from the Ruleset Management table.
2. User clicks **[Download]** icon.
3. System downloads the original YAML ruleset file to the user's local machine.
    - API call to retrieve the original ruleset file - GET /api/v1/rulesets/{id}/download
       - inlineContent = false
       - \<id> - id of the selected ruleset

**To get public link to ruleset (inline content):**
1. User hover over a ruleset from the Ruleset Management table.
2. User clicks **[Copy Public URL]** icon.
3. The system (client) generates a public URL according to the following format: "https://<current_server>/api/v1/rulesets/{id}/download", where \<id> is id of current ruleset.
     - API to access ruleset file content - GET /api/v1/rulesets/{id}/data
         - inlineContent = true
         - \<id> - id of the selected ruleset

# Security
1. UI for ruleset management is available only for system administrator user.
2. API for ruleset creation, activation, deletion are available only for system administrator user.
3. API to download ruleset / get public link to ruleset is public API without any authorization.

# Mockups
<img width="9720" height="7285" alt="OpenAPI Ruleset Management for API Linter_second_version" src="https://github.com/user-attachments/assets/eea2f9b8-390a-4fd9-8119-a08f399e915b" />