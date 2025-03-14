**Design Item ID**: DI-Portal-PKGVER-018  
**Design Item Name**: Export Package Version  
**Related Design Items**: -
**Related API**: 
  - Async export of version, document or operations group (POST /api/v1/export)
  - Get status of async export (GET /api/v1/export/{exportId}/status)

**Revision History:**  
| Date           | Description                         |
| -------------- | ----------------------------------- |
|12.03.2025      | 1) Initial version. 2) Export OAS specifications without OAS extensions (https://github.com/Netcracker/qubership-apihub/issues/73, https://github.com/Netcracker/qubership-apihub/issues/65)|

***
# Description
The functionality provides a user with the ability to export all documents in the package version.
For dashboard, UI does not provide the user with the ability to export a version.

Start Point
1. User navigates to APIHUB Portal → workspace → group → package version

Execution
1. User clicks **Export** button in the page subheader.
2. The system opens Export Settings popup with two options: Remove OAS extensions and Preserve all OAS extensions.
3. User hovers over info icon near Remove OAS extensions option.
4. The system shows tooltip: 
   - if there is least one allowed OAS extension defined on the package: "All extensions will be removed from the specifications except for the following: \<ext 1>, \<ext 2>, ..., \<ext N>".
     - in tooltip the system shows only unique list of extensions.
   - if there is no OAS extension defined on the package "All extensions will be removed from the specifications because no allowed list of extensions is defined for the package."
   - ===
   - API to get allowed list of OAS extensions for tooltip: GET /api/v1/packages/{packageId}/exportConfig
5. User selects Remove OAS extensions or Preserve all OAS extensions option and clicks **Export** button.
6. The system exports the version. 
   - API to export version:
     - start export process - POST /api/v1/export 
       - packageId = \<current package id>
       - version = \<current version>
       - groupName = \<current group name>
       - operationsSpecTransformation = reducedSourceSpecifications
       - removeOasExtensions:
         - true if user selected "Remove OAS extensions" option
         - false if user selected "Preserve all OAS extensions" option
       - format = <format selected by the user>
     - get export status / resulting file - GET /api/v1/export/{exportId}/status.
       - exportId = \<export process id returned in POST /api/v1/export>
   - Export result is ZIP file which contains appropriate API specification(s) in the format selected by the user.

# Security
User must have "read" permission for the package to export package version.

# Mockups
