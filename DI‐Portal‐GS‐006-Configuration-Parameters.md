**Design Item ID**: DI-Portal-GS-006  
**Design Item Name**: Configuration Parameters  
**Related Design Items**: -  
**Related API**: 
  - System configuration (GET /api/v1/system/configuration)
  - Update global system configuration parameters (PATCH /api/v1/system/configuration)

**Revision History:**  

| Date           | Description                         |
| -------------- | ----------------------------------- |
|||

***

# Description
This feature allows a system administrator to configure a global regular expression (regex) pattern (versionPattern) that enforces naming conventions for all package versions across the system, regardless of their status (draft, release, or archived). The configured global pattern applies system-wide and serves as a baseline for validating all package versions.

When a user creates a package version, the system validates the version against the global version pattern to ensure compliance. For versions in release status, the system additionally enforces package-level regex pattern (releaseVersionPattern) if defined, which can only further restrict the global pattern but cannot override or relax it.

# Start Point
1. APIHUB → Global Setting → Configuration Parameters tab.

# Execution
1. User clicks **Edit** button.
2. User hovers over the info icon near the Version Pattern field.
3. The system displays a tooltip with the following message: "Define a regular expression that all version names (draft, release, archived) must match. Do not include “@” — it’s reserved by the system."
4. The system displays the current global version pattern in the **Version Pattern** field. If no pattern is configured, the system applies and displays the default version pattern based on the following rules:  
   1. Allowed characters: uppercase letters A–Z, lowercase letters a–z, digits 0–9, underscore (_), period (.), tilde (~), hyphen (-), and space.
   2. The version name must not start or end with a space character.
   3. The version name must include at least one non-space character.
   4. The version pattern cannot be empty.
5. API to show System configuration – GET /api/v1/system/configuration
6. User enters a custom regex pattern into the **Version Pattern** field and clicks **Save** button.
7. The system validates the entered regex pattern by attempting to compile it.
   1. If the regex pattern is invalid (fails to compile), the system rejects the input and displays the following error message: "Version Pattern \<pattern> has invalid pattern format"
   2. The invalid pattern is not saved.
   3. If the regex pattern is valid, the system proceeds to step 8.
8. The system updates the value of **Version Pattern** field, and shows notification “Version Pattern has been updated”
   1. API to update version pattern – PATCH /api/v1/system/configuration
      1. VersionPattern = value from Version Pattern field
   2. **Note**: The new pattern only affects the validation logic for future version names during the release process; it does not impact existing version names or other stored data.


# Security

Only users with the System Administrator role are authorized to configure and update the global version pattern (versionPattern).


# Mockups

<img src="https://github.com/user-attachments/assets/90308906-7397-413f-95f2-29661538daa4" width="250" />
<img src="https://github.com/user-attachments/assets/689b3dbe-c438-4da4-9343-5eaef72f7081" width="250" />
<img src="https://github.com/user-attachments/assets/8697cf30-3ad7-4a1b-aaa8-6716cf91202f" width="250" />
<img src="https://github.com/user-attachments/assets/4adf0224-2683-452e-9c47-def92a506b61" width="250" />
<img src="https://github.com/user-attachments/assets/292e70cb-3cba-40bb-982b-a5ff96adc6db" width="250" />
<img src="https://github.com/user-attachments/assets/e0c3f8d9-8f98-4f4f-a754-02afb39d012e" width="250" />
<img src="https://github.com/user-attachments/assets/735de7ed-2616-41c4-b1a0-54424a2f7228" width="150" />
<img src="https://github.com/user-attachments/assets/69b85903-15ac-4f90-ad7c-dad2e3ca601f" width="250" />
