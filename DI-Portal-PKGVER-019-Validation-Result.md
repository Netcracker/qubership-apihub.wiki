**Design Item ID**: DI-Portal-PKGVER-019  
**Design Item Name**: Validation Result 
**Related Design Items**: -  
**Related API**: 
**Revision History:**    

| Date | Description |
| ---- | ----------- |
|      |             |

---


# Description
This functionality is only applicable if the Linter Service is enabled in the system. When the Linter Service is disabled, the API Quality tab does not appear in the UI, and none of the features described here are accessible. In enabled mode, this functionality provides users with the ability to view the results of API quality validation (Spectral-based) for each published API version. Results are visualized through summary dashboards and detailed violation views. Validation is performed automatically upon publishing or republishing an package version, and the results are shown in the Summary and API Quality tabs.

# Start Point
1. User navigates to APIHUB Portal → specific workspace→ specific group→ specific package version → Summary tab 
2. User navigates to APIHUB Portal → specific workspace→ specific group→ specific package version → API Quality tab

# Execution
In the Summary Page:

1. User clicks **[Summary]** tab. 
    - API: GET /api/v1/packages/{packageId}/versions/{versionId}/validation/summary
2. The system displays the "Quality Validation" block under the "REST API Validation":
    - If Linter Service is enabled and validation results are available:
       - The system displays the following:
          - Validation ruleset: Name of the ruleset used for validation and its status (e.g., <Name> (<Status>)).
          - Quality Rating: A score indicating how well the API adheres to quality standards.
          - Number of quality issues: Grouped by severity: Errors (red), Warnings (orange), and Info messages (blue).
    - If Package version was published before the Linter Service was enabled:
       - The system displays the following static message under Quality Validation: "No validation results. Republish the version to start quality validation for the new revision.".
    - If Linter Service is still processing validation:
       - The system displays the following message: "Validation is in progress, please wait...".

In the API Quality Tab:

1. User clicks on the **[API Quality]** tab.
    - API: GET /api/v1/packages/{packageId}/versions/{versionId}/validation/documents
    - If the validation status is inProgress or noResults, the **[API Quality]** tab is disabled. A tooltip is shown when hovering over the disabled tab with the message: "Validation results are not yet available. Please wait until validation is complete or republish the version."
2. The system automatically selects and displays the first document from the current package version and shows its validation results.
    - The system allows the user to select a different document from the dropdown list to view its validation results.
       - Note: The document dropdown includes a search field that allows users to search documents by name. This search is fully handled on the frontend; the backend always returns the full list of documents in the response.
       - API: GET /api/v1/packages/{packageId}/versions/{versionId}/validation/documents/{fileId}/details
3. The system displays a split screen layout with the following content:
    - Left panel: Displays a categorized list of validation results, grouped by severity:
       - Red icon for Errors
       - Yellow icon for Warnings
       - Blue icon for Info messages
    - Each validation result includes a message text explaining the issue.
4. User clicks on a validation message on the left panel:
    - The system highlights the corresponding line in the API spec on the right panel, allowing navigation and contextual viewing of the error/warning/info in the source spec.
5. The system also shows the validation ruleset name and status above the left panel, under the "Validated by" label.
    - If the user clicks the ruleset name: 
       - API: GET /api/v1/rulesets/{id}
       - The system opens a popup containing:
          - The full name of the ruleset
          - A clickable link to download the ruleset YAML file.
          - The activation history for that ruleset, listed as date ranges.
