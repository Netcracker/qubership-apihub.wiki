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
The functionality provides system administrator with the ability to manage rulesets.  
APIHUB provide the ability to validate (lint) OpenAPI specifications and show the result (for more information see TBD). Linting is performed by [qubership-api-linter-service](https://github.com/Netcracker/qubership-api-linter-service). The system administrator can manage rulesets against which the system will validate OpenAPI specifications.

qubership-api-linter-service provide one OOB ruleset which is active by default.

This functionality is only applicable if qubership-api-linter-service is enabled.

# Start Point
1. User navigates to APIHUB Portal Settings → Ruleset Management tab.

# Execution
1. User clicks Ruleset Management tab in Portal settings.
2. The system opens Ruleset Management page, displaying a sorted list of rulesets in the table.
   - Active ruleset is shown at the top.
   - Newly created Inactive rulesets with no activation history are next, sorted by creation date/time (the most recently created appears first).
   - Inactive rulesets that have been activated before (i.e., they have an activation history) follow, sorted by their last activation date/time in descending order (the most recently deactivated on top).
   - API to show list of all rulesets - GET /api/v1/rulesets
   - For each ruleset the system shows the following information in the table:
     - Ruleset Name - A unique name for the ruleset.
     - Activation History - Historical active periods displayed as date ranges
     - Status  - Current state of the ruleset:
       - Active — Currently used for validating newly published APIs.
       - Inactive — Not currently in use; available for activation.


To create new ruleset:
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

To activate a ruleset:
1. User hover over an "Inactive" ruleset from the Ruleset Management table and clicks **[Activate]** icon.
   - If the ruleset is already Active, then the system disables or hides the Activate icon, preventing any action.
2. System displays a confirmation dialog with the message: "Activating this ruleset will automatically deactivate the currently active one. Do you want to proceed?"
3. User clicks the **[Proceed]** button in the confirmation dialog to confirm.
   - API call to activate the selected ruleset - POST /api/v1/rulesets/{id}/activate
4. System sets the chosen ruleset status to "Active", automatically changing the status of the previously active ruleset to "Inactive".
5. System updates the activation history and refreshes the first page of the ruleset list to reflect the new active status.
   - The newly activated ruleset appears at the top of the list and used to validate all newly published API specifications.

To delete a ruleset:
1. User hover over an "Inactive" ruleset from the ruleset list.
2. User clicks **[Delete]** icon.
3. System checks ruleset usage: 
   - API call that attempts to delete the ruleset - DELETE /api/v1/rulesets/{id}
   - If the ruleset is linked to a published package version, then the system blocks deletion and displays an error message: "Some existing package versions have been validated against this ruleset. This ruleset cannot be removed until all such package versions are deleted.".
4. If the ruleset is not linked to any package, then the system displays a confirmation prompt: "Delete <ruleset name> ruleset?".
5. User clicks the **[Delete]** button in the confirmation dialog to confirm the deletion.
6. System deletes the selected ruleset.

To download a ruleset original file:
1. User hover over a ruleset from the Ruleset Management table.
2. User clicks **[Download]** icon.
   - API call to retrieve the original ruleset file - GET /api/v1/rulesets/{id}/downloadFile
3. System retrieves and downloads the original YAML ruleset file to the user's local machine.

To use a ruleset in Spectral CLI / VSCode Extension:
1. User hover over a ruleset from the Ruleset Management table.
2. User clicks **[Copy Public URL]** icon.
3. The system generates a public URL that does not require authentication and follows a known format: "https://apihub.com/api/v1/rulesets/{id}/download"
   - Public API to access ruleset file content - GET /api/v1/rulesets/{id}/download
4. The system displays a confirmation message: "Success, link copied."
   - If the user pastes the copied URL into a browser, the system displays the ruleset content as raw plain text.
   - If the user uses the copied URL in the Spectral CLI or VSCode Spectral extension, the system applies the selected ruleset to validate OpenAPI specifications.




