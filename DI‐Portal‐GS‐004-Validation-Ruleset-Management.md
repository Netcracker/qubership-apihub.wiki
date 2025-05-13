**Design Item ID**: DI-Portal-GS-004   
**Design Item Name**: Validation Ruleset Management   
**Related Design Items**:  
**Related API**:   
**Revision History:**    

| Date | Description |
| ---- | ----------- |
|      |             |

---


# Description
This functionality enables system administrators to manage Spectral rulesets used to lint OpenAPI specifications and show the result (for more information see TBD) in APIHUB. Linting is performed by the [qubership-api-linter-service](https://github.com/Netcracker/qubership-api-linter-service). The system administrator can manage rulesets against which the system will validate OpenAPI specifications. When the Linter Service is enabled, a new system user visiting the Ruleset Management tab for the first time will see one default out-of-the-box (OOB) ruleset already active. This default ruleset is used automatically to validate all newly published OpenAPI documents unless the administrator activates a different one.

# Assumption
1. The public ruleset URL must end with the .yaml extension to be correctly recognized by Spectral CLI and VSCode extension. If the URL does not end with .yaml, users may encounter an error such as: "Unexpected token".
2. qubership-api-linter-service always has at least one ruleset and exactly one active ruleset; i.e. there is no state of the service where no rulesets exist or all existing rulesets are inactive.

# Start Point
1. User navigates to APIHUB Portal Settings → Ruleset Management tab.

# Execution
**Precondition**: qubership-api-linter-service must be enabled.
The system verifies if the [qubership-api-linter-service](https://github.com/Netcracker/qubership-api-linter-service) is enabled:
1. API to check of linter service is enabled - GET /system/info
    - The API response includes the linterEnabled flag inside the SystemInfo object.
2. If the service is disabled, the Ruleset Management tab is not shown, and the functionality is effectively disabled.

**To view list of existing rulesets:**
1. User clicks Ruleset Management tab in Portal settings.
2. The system opens Ruleset Management page and shows the following information in the table:
    - Ruleset Name - A unique name for the ruleset.
    - Activation History - Historical active periods displayed as date ranges
       - The system shows only the latest 100 activation records
    - Status - Current state of the ruleset:
       - Active — Currently used for validating newly published OpenAPI specifications.
       - Inactive — Not currently in use; available for activation.
    - API to show list of all rulesets - GET /api/v1/rulesets. Rulesets in the response are sorted as follows:
       - First, rulesets with no activation history, sorted by creation date/time in descending order.
       - Then, rulesets with activation history, sorted by last activation date/time in descending order.

qubership-api-linter-service provides OOB ruleset which is Active by default. 

**To create new ruleset:**
1. User clicks **[Add New Ruleset]** button.
2. System opens Create Ruleset popup:
    - Ruleset Name (required)
    - Ruleset File (YAML format required)
3. User inputs the required fields and uploads a YAML file and clicks **[Create]** button.
4. System validates the uploaded file format:
    - If the file format is incorrect, then the system rejects the upload, displaying a parsing error message.
    - If the file format is correct, then the system saves the ruleset and sets its status to "Inactive".
       - API to create new ruleset - POST /api/v1/rulesets
5. System shows the newly created ruleset to the Ruleset Management table.

**To activate a ruleset:**
1. User hover over an "Inactive" ruleset from the Ruleset Management table and clicks **[Activate]** icon.
    - If the ruleset is already Active, then the system disables the Activate icon, preventing any action.
2. System displays a confirmation dialog with the message: "Activating this ruleset will automatically deactivate the currently active one. Do you want to proceed?"
3. User clicks the **[Proceed]** button in the confirmation dialog to confirm.
4. System sets the chosen ruleset status to "Active", automatically changing the status of the previously active ruleset to "Inactive".
    - API to activate the selected ruleset - POST /api/v1/rulesets/{id}/activate.
5. System refreshes the page and shows updated status of rulesets.

**To delete a ruleset:**
1. User hovers over an Inactive ruleset from the ruleset list.
2. The system uses the canBeDeleted flag (returned from GET /api/v1/rulesets) to determine whether the delete icon should be enabled.
    - The canBeDeleted flag returned from the API already takes into account both the ruleset’s current status and whether any existing package versions in the system have been validated using this ruleset. If the ruleset is currently active or has been used to validate any package versions, canBeDeleted is set to false.
        - If canBeDeleted is false, the delete icon is disabled and a tooltip is shown with the message:
"Cannot be deleted because some package versions have been validated against this ruleset."
        - If canBeDeleted is true, the delete icon is active. In this case:
           - User clicks the **[Delete]** icon.
           - The system displays a confirmation prompt: “Delete ruleset?”
           - User clicks the **[Delete]** button in the confirmation dialog to confirm the deletion.
           - The system deletes the selected ruleset.
              - API: DELETE /api/v1/rulesets/{id}
3. User hovers over an Active ruleset from the ruleset list:
    - The delete icon is disabled regardless of the canBeDeleted flag, and a tooltip is shown with the message: "Active ruleset cannot be deleted."

**To download a ruleset original file:**
1. User hover over a ruleset from the Ruleset Management table.
2. User clicks **[Download]** icon.
3. System downloads the original YAML ruleset file to the user's local machine.
    - API call to retrieve the original ruleset file - GET /api/v1/rulesets/{id}/downloadFile
       - inlineContent = false

**To get inline content of ruleset:**
1. User hover over a ruleset from the Ruleset Management table.
2. User clicks **[Copy Public URL]** icon.
3. The system (client) generates a public URL that does not require authentication and follows a format: "https://<current_server>/api/v1/rulesets/{id}/download"
4. The system displays a confirmation message: "Success, link copied."
5. The user pastes the copied URL into a browser, the system displays the ruleset content as raw plain text: 
    - API to access ruleset file content - GET /api/v1/rulesets/{id}/download
       - inlineContent = true




















