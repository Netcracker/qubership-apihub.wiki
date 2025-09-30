**Design Item ID**: DI-Portal-PKGVER-014  
**Design Item Name**: API changes compared to previous version   
**Related Design Items**: DI-Portal-PKGVER-013     
**Related API**:   
  - Get list of changed operations(GET /api/v4/packages/{packageId}/versions/{version}/{apiType}/changes)

**Revision History:**  

| Date           | Description                         |
| -------------- | ----------------------------------- |
|||

***

# Assumptions
The API Changes tab is only available for package versions that have a previous release version. If no previous release version exists, the API Changes tab is disabled.

# Description  
The functionality allows users to view and analyze changes in REST/GraphQL operations between the currently selected package version and the previous release version.

# Start Point  
1. User navigates to APIHUB Portal → specific workspace → specific group → specific package version → API Changes tab.

# Execution

## View API Changes

1. The system displays the API Changes comparison page with the following header information:
   - Title: "API changes compared to {previous release version number}"
   - API Type selector dropdown (REST API / GraphQL) - allows switching between API types if both are available
   - Changes summary with color-coded counters showing the number of operations by change severity:
     - Breaking changes (red indicator)
     - Required Attention changes (orange indicator)
     - Deprecated changes (yellow indicator)
     - Non-breaking changes (green indicator)
     - Annotation changes (purple indicator)
     - Unclassified changes (blue indicator)
   - Search field in the top-right corner to search for specific operations by name or path.
   - Filter toggle button to show/hide the filter sidebar.
   - Export button to download a list of changes in REST/GraphQL operations between currently selected version and the previous release version.

2. The system displays the left sidebar with filtering options:
   - **General Filters** section (collapsible):
     - **Filter by Group**: Dropdown to filter operations by API group
     - **Filter by API Audience**: Dropdown to filter by audience type (e.g., internal, external, unknown)
     - **Filter by API Kind**: Dropdown to filter by backward compatibility policy (e.g., bwc, no-bwc)
   - **Filter by Tag** section:
     - Search field to search for specific tags
     - List of available tags that can be selected for filtering

3. The system displays the main content area with a list of changed operations in table format: (with strikethrough for changed names) and HTTP method badge (e.g., POST, GET), followed by the operation path (with strikethrough for changed paths)
   - **Name / Path** column: Shows operation title 
     - Operations are expandable to show detailed changes
     - For each operation, change details are displayed:
       - [Updated] Path - indicates path was modified
       - [Added] Path - indicates new path was added
       - [Deleted] Path - indicates path was removed
   - **Tag** column: Shows tags associated with the operation
   - **Audience** column: Shows the API audience (e.g., internal, external, unknown)
   - **Kind** column: Shows API kind (bwc, no-bwc)
   - **Changes summary** column: Shows color-coded counters of changes by severity for each operation
**Note**: When displaying changed values in any column, the system shows the old value with strikethrough text and displays the new value next to it. This applies to all fields that have been modified (e.g., operation title, path, tag, audience, kind).
4. The system provides a search field in the top-right corner to search for specific operations by name or path.

5. The system provides a filter toggle button to show/hide the filter sidebar.
 
6. The system provides a export button to download a list of changes in REST/GraphQL operations between currently selected version and the previous release version.

## Expand Operation Details

1. User clicks on an operation row to expand it.
2. The system expands the row and displays detailed changes for that operation:
   - Each change is shown with an indicator:
     - [Updated] - element was modified
     - [Added] - element was newly added
     - [Deleted] - element was removed
   - Change type is indicated (e.g., Path, Request Body, Response, Parameter)
3. User can collapse the operation by clicking on it again.

## Filter Operations

1. User applies filters using the left sidebar options:
   - Selects group from the "Filter by Group" dropdown
   - Selects audience from the "Filter by API Audience" dropdown
   - Selects kind from the "Filter by API Kind" dropdown
   - Searches and selects tags from the "Filter by Tag" section
2. The system applies selected filters and displays only operations that match the filter criteria.
3. The changes summary counters in the header update to reflect the filtered results.
4. User can clear individual filters by deselecting them or clear all filters at once.

## Search Operations

1. User enters a search term in the "Search operations" field.
2. The system filters the operations list in real-time to show only operations whose name or path contains the search term.
3. The changes summary counters update to reflect the search results.

## Switch API Type

1. User clicks on the API Type dropdown (REST API / GraphQL).
2. The system displays available API types.
3. User selects a different API type.
4. The system reloads the page with changes for the selected API type.
5. The table columns adjust based on the selected API type:
   - For REST API: Method, Path
   - For GraphQL: Method (operation name), Type (query/mutation/subscription)

## Visual Indicators

- **Operation action indicators**:
  - Green vertical bar on the left side of the row: indicates an added operation
  - Red vertical bar on the left side of the row: indicates a removed operation
  - No colored bar: indicates a modified operation

- **Change severity in rows**:
  - Operations with different change severity levels are visually distinguishable by the colored counters in the "Changes summary" column

# Screen View
![Standardized UI layout for API comparison pages](https://github.com/user-attachments/assets/313dbbb1-0dbd-4dab-87b2-ef72e0bc3cd5)
