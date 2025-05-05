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
The public ruleset URL must end with the .yaml extension to be correctly recognized by Spectral CLI and VSCode extension. If the URL does not end with .yaml, users may encounter an error such as: "Unexpected token".

# Start Point
1. User navigates to APIHUB Portal Settings → Ruleset Management tab.

# Execution
**Precondition:** The Linter Service must be enabled.
The system verifies if the [qubership-api-linter-service](https://github.com/Netcracker/qubership-api-linter-service) is enabled. If the service is disabled, the corresponding tab is not shown, and the functionality is effectively disabled.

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

**To create new ruleset:**
1. User clicks **[Add New Ruleset]** button.
2. System opens Create Ruleset popup:
   - Ruleset Name (required)
   - Ruleset File (YAML format required)
3. User inputs the required fields and uploads a YAML file and clicks **[Create]** button.
4. System validates the uploaded file format:
   - If the file format is incorrect, then the system rejects the upload, displaying a parsing error message.
   - If the file format is correct, then the system saves the ruleset and sets its status to "Inactive".
     - API call to save the validated ruleset - POST /api/v1/rulesets
5. System adds the newly created ruleset to the Ruleset Management table.

**To activate a ruleset:**
1. User hover over an "Inactive" ruleset from the Ruleset Management table and clicks **[Activate]** icon.
   - If the ruleset is already Active, then the system disables or hides the Activate icon, preventing any action.
2. System displays a confirmation dialog with the message: "Activating this ruleset will automatically deactivate the currently active one. Do you want to proceed?"
3. User clicks the **[Proceed]** button in the confirmation dialog to confirm.
   - API call to activate the selected ruleset - POST /api/v1/rulesets/{id}/activate
4. System sets the chosen ruleset status to "Active", automatically changing the status of the previously active ruleset to "Inactive".
5. System updates the activation history and refreshes the first page of the ruleset list to reflect the new active status.
   - The newly activated ruleset appears at the top of the list and used to validate all newly published API specifications.

**To delete a ruleset:**
1. User hover over an "Inactive" ruleset from the ruleset list.
2. The system uses the canBeDeleted flag (returned from GET /api/v1/rulesets) to determine whether the delete icon should be enabled:
   - If canBeDeleted is false, the delete icon is disabled and a tooltip is shown with the message:
"Cannot be deleted because some package versions have been validated against this ruleset."
   - If canBeDeleted is true, the delete icon is active. In this case:
     - User clicks the **[Delete]** icon.
     - System displays a confirmation prompt: "Delete ruleset?"
     - User clicks the **[Delete]** button in the confirmation dialog to confirm the deletion.
     - System deletes the selected ruleset.

**To download a ruleset original file:**
1. User hover over a ruleset from the Ruleset Management table.
2. User clicks **[Download]** icon.
   - API call to retrieve the original ruleset file - GET /api/v1/rulesets/{id}/downloadFile
     - inlineContent = false
3. System retrieves and downloads the original YAML ruleset file to the user's local machine.

**To use a ruleset in Spectral CLI / VSCode Extension:**
1. User hover over a ruleset from the Ruleset Management table.
2. User clicks **[Copy Public URL]** icon.
3. The system generates a public URL that does not require authentication and follows a known format: "https://<current_server>/api/v1/rulesets/{id}/download"
   - Public API to access ruleset file content - GET /api/v1/rulesets/{id}/download
     - inlineContent = true
4. The system displays a confirmation message: "Success, link copied."
   - If the user pastes the copied URL into a browser, the system displays the ruleset content as raw plain text.
   - If the user uses the copied URL in the Spectral CLI or VSCode Spectral extension, the system applies the selected ruleset to validate OpenAPI specifications.
