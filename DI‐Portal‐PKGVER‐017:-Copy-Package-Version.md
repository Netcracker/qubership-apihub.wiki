**Design Item ID**: DI-Portal-PKGVER-017  
**Design Item Name**: Copy Package Version  
**Related Design Items**: -  
**Related API**: 
  - Copy package version to another package (POST /api/v2/packages/{packageId}/versions/{version}/copy)  
  - Get publish process status (GET /api/v2/packages/{packageId}/publish/{publishId}/status)  
  - Get packages list (GET /api/v2/packages)


**Revision History:**  

| Date           | Description                         |
| -------------- | ----------------------------------- |
|||

***
# Description  
This functionality allows users to copy package version (source files) to the same or another package version.  

# Start Point  
1. User navigates to APIHUB Portal → workspace → group → package → version

# Execution
1. User clicks **Copy** button.  
Note: There is no case when Copy button is disabled. Whether a user has permission to copy (i.e. publish) a version to another package or not depends on the target package and version status.  
2. The system displays popup "Copy Package Version" with the following fields:  
- Target Package section:  
  - Workspace - required field, predefined with current workspace.  
    - API to get workspaces - GET /api/v2/packages:  
    - kind = workspace  
    - textFilter = \<use input> in case of search  
  - Package - required field. Field allows selecting a package from the selected workspace. The field is disabled if target workspace field is empty.  
    - API to get packages - GET /api/v2/packages:  
    - kind = package  
    - parentId = \<workspace id from Workspace field>  
    - showAllDescendants = true  
    - textFilter = \<use input> in case of search  
- Target Version Info section:  
  - Version - target package version, predefined with current package version.  
  - Status - target package version status, predefined with status of current package version.  
  - Labels - target package version labels, predefined with label(s) of current package version.  
  - Previous release version - previous release version from target package.  
3. User fills the required fields and clicks **Copy**.  
4. The system displays loading wheel in Copy button and popup remains opened until new version is published in the target package.  
5. The system gets sources of package and publishes (server-side building) them in the target package version.  
- API to copy package version - POST /api/v2/packages/{packageId}/versions/{version}/copy:  
  - packageId = \<current (to be copied) package id>  
  - version = \<current (to be copied) package version>  
  - targetPackageId = \<package id of the target package selected in Copy Package Version>  
  - targetVersion = \<target version specified in Copy Package Version>  
  - targetPreviousVersion = \<target previous release version selected in Copy Package Version>  
  - targetStatus = \<target version status selected in Copy Package Version>  
  - targetVersionLabels = \<target version labels specified in Copy Package Version>  
- API to get status of publication (copy) process - GET /api/v2/packages/{packageId}/publish/{publishId}/status  
  - packageId = \<package id of the target package selected in Copy Package Version>  
  - publishId = \<response from POST /api/v2/packages/{packageId}/versions/{version}/copy>  
6. If new version is published successfully, the system shows notification "The package version was copied. Check it out".  
7. User clicks **Check it out**.  
8. The system opens newly published target package version.

# Screen View
tbd