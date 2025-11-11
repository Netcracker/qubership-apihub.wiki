**Design Item ID**: DI-Portal-PKGVER-021  
**Design Item Name**: AI Recommendations Tab  
**Related Design Items**:
  - [API Quality Validation Result](https://github.com/Netcracker/qubership-apihub/wiki/DI%E2%80%90Portal%E2%80%90PKGVER%E2%80%90019-API-Quality-Validation-Result)

**Related API**:    

**Revision History:**     

| Date           | Description         |
| -------------- | ------------------- |
|                |                     |

***
# Description
This functionality provides users with the ability to view AI-generated recommendations and enhancements for API documents in a package version. The system analyzes API specifications, calculates quality scores, identifies areas for improvement, and allows users to apply AI-generated enhancements to create improved versions of their API specifications.

# Start Point
1. User navigates to APIHUB Portal → specific workspace → specific group → specific package version → AI Recommendations Tab

# Execution

## Initial State - No Scoring Calculated

1. User opens **AI Recommendations** tab.
2. The system checks if AI scoring has been calculated for the current package version.
   - API: ? 
3. If scoring has not been calculated yet, the system displays:
   - Title: "AI Scoring hasn't been calculated yet."
   - Description: "Run the scoring process by clicking Calculate Scoring to evaluate your API and view detailed insights."
   - A blue button labeled **"Calculate Scoring"**
4. User clicks **"Calculate Scoring"** button.
5. The system initiates AI scoring calculation:
   - API: ?
   - The system shows a loading state indicating that scoring is in progress

## Viewing AI Recommendations and Scoring Results

1. After scoring is calculated, the system displays the AI Recommendations page with the following sections:

### Header Section
- **Title**: "AI Recommendations"
- **API Selection Dropdown**: "Default Verification API" with a dropdown arrow and icon
  - Allows user to select which document/API to analyze
  - Shows list of OpenAPI documents available in the package version
  - API to get documents: ?
- **Search Field**: Search input

### Original Scoring Section

The system displays quality metrics for the selected API:

- **Overall score**: Shows score out of 100 with quality rating (e.g., "45/100 - Bad" in red, "100/100 - Great" in green)
- **Missing Summary**: Shows count (e.g., "3/15")
- **Missing operationId**: Shows count (e.g., "5/23")
- **Completeness of Description**: Shows count (e.g., "13/31" or "31/31")
- **Operation without Tag**: Shows count (e.g., "2/11")
- **Number of Unused Component**: Shows count (e.g., "1")
- **Tags without Operations**: Shows count (e.g., "0/31")

- **"Recalculate Scoring"** button: Allows user to recalculate original scoring for the current document(applicable if promt will change)
  - When clicked, triggers API: ?

### Enhancements Section (Right Column)

The system displays categories of potential improvements:

- **Structure Improvements**: Shows count of issues (e.g., "2 issues")
- **Missing Descriptions**: Shows count of issues (e.g., "3 issues")
- **Missing Examples**: Shows count of issues (e.g., "3 issues")

- **"Fix All"** button: A button with gradient border
  - If clicked, the system applies all AI-generated enhancements
  - API: ?
  - The button shows a loading spinner during the enhancement process
  - After enhancements are successfully applied, the system navigates to the "AI Recommendations" view (see section below) showing the comparison between original and AI-enhanced specifications

### Problems Section

1. The system displays a table of problems found in the API specification(based on linter validation):
   - **Header**: "Problems" title
   - **"Export Problems"** button: Located on the right side of the header
     - Allows user to export the list of problems
   - **Table columns**:
     - **Type**: Icon indicating severity level
       - Red exclamation mark: Critical errors
       - Orange exclamation mark: Warnings
       - Blue information icon: Informational messages
     - **Message**: Description of the problem

3. User clicks **"Export Problems"** button.
4. The system exports the problems list (format to be determined - CSV).

## Viewing AI Recommendations (Enhanced Specification Comparison)

**Note**: This view appears only after the user clicks the **"Fix All"** button and AI enhancements are successfully applied.

1. After clicking **"Fix All"** button and enhancements are applied, the system navigates to the "AI Recommendations" view, which displays a comparison between original and AI-enhanced specifications.

2. The system displays a split-view interface:

### Header Section
- **Title**: "AI Recommendations"
- **API Selection Dropdown**: "Default Verification API" with dropdown
- **Action Buttons** (right side):
  - **"Download"** button: Downloads the AI-enhanced specification
    - API: ?
  - **"Publish"** button: Opens modal to publish the enhanced specification
    - Tooltip on hover: "Publish the enhanced specification as a new package version"
    - API: ?

### Scoring Comparison

**Original Scoring**:
- Overall score with quality rating (e.g., "45/100 - Bad" in red)
- All quality metrics as described in Original Scoring section

**AI Enhanced Scoring**:
- Overall score with quality rating (e.g., "100/100 - Great" in green)
- Updated quality metrics showing improvements
- Metrics that were improved are highlighted or shown with updated values

### Specification Comparison

**Original Specification**:
- **Title**: "Original Specification"
- Code editor displaying the original OpenAPI specification in YAML or JSON format
- Lines with issues are highlighted in red
- Format switcher (YAML/JSON) if applicable

**AI Enhanced Specification**:
- **Title**: "AI Enhanced Specification"
- **Format Switcher**: Buttons for "JSON" and "YAML" in the top right corner
- Code editor displaying the AI-enhanced OpenAPI specification
- Lines that were added or modified by AI are highlighted in green
- **"Revert Block"** button: Appears next to modified blocks
  - Allows user to revert specific AI changes for that block
  - When clicked, removes the AI enhancement for that specific section

3. User clicks on a highlighted line in the original specification.
4. The system scrolls to and highlights the corresponding section in the enhanced specification (if applicable).

5. User clicks **"Revert Block"** button next to a modified block.
6. The system reverts that specific block to the original state.
   - The green highlighting is removed for that block

7. User clicks **"JSON"** or **"YAML"** format switcher.
8. The system displays the specification in the selected format.

## Download Enhanced Specification

1. User clicks **"Download"** button in the AI Recommendations view.
2. The system downloads the AI-enhanced specification file.

## Publishing Enhanced Specification

1. User clicks **"Publish"** button in the AI Recommendations view.
2. The system opens a popup titled **"Publish <group name> as Package Version"**.
3. User fills in the required fields in the popup.
4. User clicks **"Publish"** button.
5. The system publishes the enhanced specification as a new package version.
6. The system shows a success message and may redirect to the new package version.

# Screen View
tbd
