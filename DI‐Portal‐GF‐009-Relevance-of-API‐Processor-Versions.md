**Design Item ID**: DI-Portal-GF-009  
**Design Item Name**: Relevance of API-Processor Versions  
**Related Design Items**:  
**Related API**:  
**Revision History:**  

| Date           | Description                         |
| -------------- | ----------------------------------- |
|                |                                     |

# Assumptions:
1. The requirements are applicable to both packages and dashboards; further using the word package will mean both packages and dashboards.
2. Actual builder version can be "unknown" 
3. Currently, there are cases when new builder version was released, but no migration was performed. So in this case builder version of builded revision will not the same as actual one. Therefore, it was decided to perform migration every time when new version of api-processor released.
4. Current story consider cases when downgrade of builder version is possible.
5. The requirements are applicable only to the state when migration is **not** running.

# Requirements
1. The system shall show warning message for version (revision), if the versions of the api-processor on the client, on the backend and the one with which the current version was builded do not match.
2. The system shall prohibit publication of the new version (revision) and show an appropriate error message if the versions of the api-processor on the client, on the backend and the one with which the current version was builded do not match.
3. Appropriate locations where warning messages shall be displayed see in section "Locations where warning messages are displayed".
4. Сases of api-processor versions mismatch see in "Cases with api-processor versions mismatch" section.

## Cases with api-processor versions mismatch:
1. **Case 1:** "client builder version = be builder version" **&** "revision api-processor version < client api-processor version" **&** "client api-processor version = be api-processor version".
     | revision api-processor version | client api-processor version | be api-processor version |
     | ------------------------------ | ---------------------------- | ------------------------ |  
     | 1                              | 2                            | 2                        |

2. **Case 2:** "client builder version = be builder version" **&** "revision api-processor version > client api-processor version" **&** "client api-processor version = be api-processor version".
     | revision api-processor version | client api-processor version | be api-processor version |
     | ------------------------------ | ---------------------------- | ------------------------ |  
     | 2                              | 1                            | 1                        |

4. **Case 3:** client builder version < be builder version.
5. **Case 4:** client builder version > be builder version.

## Locations where warning messages are displayed:
1. Package version page including all tabs (overview, operations, etc.) and menu items (summary, activity history, etc.)
     - If current package version (revision) has one of the problems from the section "Cases with api-processor versions", the system shall show warning icon with tooltip on hover:
         - tooltip for case 1: "The data in the version may be incorrect, as the data has not been processed according to the latest system rules. Please republish the version and if this does not help, contact the system administrators."
         - tooltip for case 2: "The data in the version may be incorrect, please contact the system administrators."
         - tooltip for cases 4 & 5: "The data in the version may be incorrect, as the data has not been processed according to the latest system rules. Please clear your browser caches and if this does not help, contact the system administrators."

     ![Version Summary for Package Version](https://github.com/user-attachments/assets/75541fdb-41ba-4494-a70c-39ac041e2881)

2. Operation's document view (for all available views - doc, simple, etc.)
     - If current package version (revision) has one of the problems from the section "Cases with api-processor versions", the system shall show warning icon with tooltip on hover:
         - tooltip for case 1: "The data in the version may be incorrect, as the data has not been processed according to the latest system rules. Please republish the version and if this does not help, contact the system administrators."
         - tooltip for case 2: "The data in the version may be incorrect, please contact the system administrators."
         - tooltip for cases 3 & 4: "The data in the version may be incorrect, as the data has not been processed according to the latest system rules. Please clear your browser caches and if this does not help, contact the system administrators."

     ![Doc View for Document](https://github.com/user-attachments/assets/edf16d46-f13e-4a63-a4e7-7e8f84a7f54d)

3. "Select Versions to Compare" and "Select Revisions to Compare" popups:
     - If one of the selected package/revision has one of the problems from the section "Cases with api-processor versions", the system shall show warning message and disable "Compare" button:
         - message for case 1: "The data in the version \<'version'> may be incorrect, as the data has not been processed according to the latest system rules. Please republish the version and if this does not help, contact the system administrators."
         - message for case 2: "The data in the version \<'version'> may be incorrect, please contact the system administrators."
         - message for cases 3 & 4: "The data in the version may be incorrect, as the data has not been processed according to the latest system rules. Please clear your browser caches and if this does not help, contact the system administrators."
     - for cases 1 & 2, if both versions/revisions have api-processor versions problem, then warning message shall be displayed for version/revision from the "current" field.
 
     ![Frame 1321315407](https://github.com/user-attachments/assets/47cf7ddd-d5fb-4b27-b28e-f4b0e0965373)

4. "Compare Packages" (available in case of dashboards comparison only), "Compare Package API", "Compare <apiType> API" (with comparison of operations content) pages
     - If one of the compared package/revision has one of the problems from the section "Cases with api-processor versions", the system shall show warning icon with tooltip on hover:
         - tooltip for case 1: "The data in the version may be incorrect, as the data has not been processed according to the latest system rules. Please republish the version and if this does not help, contact the system administrators."
         - tooltip for case 2: "The data in the version may be incorrect, please contact the system administrators."
         - tooltip for cases 3 & 4: "The data in the version may be incorrect, as the data has not been processed according to the latest system rules. Please clear your browser caches and if this does not help, contact the system administrators."
     - If both compared versions/revisions have the problem with api-processor versions, then the system shall show warning messages for each version/revision.

     ![Frame 1321315456](https://github.com/user-attachments/assets/bcdc171c-a58f-45b0-9d21-6dd4355083dd)

5. "Publish", "Copy Package Version", "Publish <group name> as Package Version" popups: 
     - If selected previous release version has one of the problems from the section "Cases with api-processor versions", the system shall show warning message and disable "Publish"/"Copy" button:
         - message for case 1: "The data in the version \<'version'> may be incorrect, as the data has not been processed according to the latest system rules. Please republish the version and if this does not help, contact the system administrators."
         - message for case 2: "The data in the version \<'version'> may be incorrect, please contact the system administrators."
         - message for cases 3 & 4: "The data in the version may be incorrect, as the data has not been processed according to the latest system rules. Please clear your browser caches and if this does not help, contact the system administrators."
     
     ![Frame 1321315455](https://github.com/user-attachments/assets/3fb41de4-92f1-4c8b-bd81-e91fd415fea7)

6. "Add package popup" popup (available for dashboards only)
   - If selected previous release version has one of the problems from the section "Cases with api-processor versions", the system shall show warning message and disable "Add" button:
         - message for case 1: "The data in the version \<'version'> may be incorrect, as the data has not been processed according to the latest system rules. Please republish the version and if this does not help, contact the system administrators."
         - message for case 2: "The data in the version \<'version'> may be incorrect, please contact the system administrators."
         - message for cases 3 & 4: "The data in the version may be incorrect, as the data has not been processed according to the latest system rules. Please clear your browser caches and if this does not help, contact the system administrators."

     ![Group 57246](https://github.com/user-attachments/assets/abcea3d9-ffcc-44cb-b2f2-6fdaf767c95f)
