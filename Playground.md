**Design Item ID**:  
**Design Item Name**: Playground  
**Related Design Items**:  
**Related API**:  
**Revision History:**  

| Date           | Description                         |
| -------------- | ----------------------------------- |
|||

***
# Description
The Playground functionality allows users to send REST requests to a server, making it easy to test APIs with real data. Users don’t need to manually configure request parameters, as all parameters are automatically derived from the API specification. This means users only need to provide the parameter values. If the specification includes a server URL, it will be selected automatically. However, if no server information is provided in the specification, users can manually enter a custom URL. Since request parameters are defined by the specification, users cannot add or remove parameters directly within the Playground. 

# Start Point  
1. User navigates to APIHUB Portal → specific workspace→ specific group→ specific package version → API Operations/ Deprecated Operation tab

# Execution  
1. The user clicks on operation.
2. The system opens the Doc view.  
3. User clicks Playground button.  
4. The system opens a right sidebar displaying server field. By default, Server field is pre-filled with the first server from the servers list.  
   - If the Server field is empty, the Send button is disabled, and a tooltip appears on hover: "Please add a server."  
   - In the server field the system shows selected url concatenated with the operation path.  
     - If the full URL and path are too long to fit in the field, the system shows a truncated version from the start.  
     - On hovering over the truncated URL, a tooltip displays the full server URL along with the operation path.
5. When the user clicks on the server field, the system displays a list of servers collected from the currently opened operation. The system collects servers from:  
   - operation object
   - If no servers object is specified in the operation object, then from the path item object  
   - If no servers object is specified in either the operation object or the path item object, then from the document level
   - For each server in the list, the system displays a caption based on the server's description in the specification:    
     - If the description field is present, its value is used as the caption.      
     - If the description field is missing, a dash (-) is displayed as the caption.  
   - If a server URL contains variables (e.g., https://{abc}.example.com), the system generates all possible combinations using the available variable values. If a description is provided for these combinations in specification, it will be displayed in the dropdown. If no description is provided, then the system shows dash as caption.  
   - If the server URL specified in the specification is a relative URL, the system ignores that server and does not display it in the list.
6. Users can manually add a custom server through two available flows:
   - Add Custom Server URL  
   - Use Agent Proxy (only available if the current package has a service name)  
7. Add Custom Server – Popup Behavior:  
   - When the user clicks the Server field and then clicks "Add Custom Server" button, the system displays a popup. The behavior of the popup depends on whether the current package has a service name.        
   - If the package has a service name    
     - The system opens the "Add Custom Server" popup.  
     - A combo box is displayed with the following options:  
       - Add Custom Server URL (selected by default)  
       - Use Agent Proxy  
     - Depending on the selected option, the fields displayed in the popup will vary (described in the flows below).  
   -  If the package does NOT have a service name      
      - The system opens a simplified "Add Custom Server" popup.  
      - No combo box is shown.  
      - The popup displays only the following input fields:  
        - Server URL (required field)  
        - Description 
8. Add custom server URL flow:
   - This flow is available in both popup variations.  
   - It is used when the user selects "Add Custom Server URL" from the combo box, or when using the simplified "Add Custom Server" popup that does not include a combo box:
     - If the user fills only the Description field and clicks Add.  
     - The system displays an error for the Server URL field: “The field must be filed”.  
     - If the user enters a relative URL in the Server URL field and clicks Add button.  
     - The system shows an error message for Server URL field: “The value must be an absolute URL”.  
     - If user specifies the absolute URL in the Server URL field and clicks the Add button.  
     - The system adds the server, shows notification “Server has been added” and selects this server in the server field.  
       - The server is added at the end of the server list.
       - Uses the Description (if provided) as the server caption, or a dash (-) if not.  
       - The system saves the server in the local storage.  
9.  Use Agent Proxy flow:  
    - This flow is only available if the current package has a service name.  
    - When the user selects "Use Agent Proxy" from the combo box in the "Add Custom Server" popup:  
    - The system displays the following fields:    
      - Server URL (read-only preview):  
        - The Server URL field is pre-populated with a template in the following format:  `https://apihub.example.com/apihub-nc/agents/<cloud>/namespaces/<namespace>/services/<service-name>/proxy`   
        - The field is read-only and dynamically updates as the user selects values for Cloud and Namespace.    
        - Initially, the <cloud> and <namespace> placeholders are in bold, indicating no values have been selected yet.    
        - As values are selected:  
          - The \<cloud> placeholder is replaced with the selected Cloud value.  
          - The <namespace> placeholder is replaced with the selected Namespace value.  
          - Once both are selected, the URL is fully resolved with no bold placeholders.     
      - Cloud (dropdown)    
      - Namespace (dropdown, disabled until a Cloud is selected)  
      - Service (pre-filled and disabled; taken from the current package's service name)  
      - Description (optional)  
    - After the user fills all required fields and clicks the Add button:  
      - The system adds server, shows notification “Server has been added” and selects this server in the server field.  
      - The server is added at the end of the server list.  
      - Uses the Description (if provided) as the server caption, or a dash (-) if no description is provided.  
      - The system saves the server in the local storage. 
10.  Removing Custom Servers:  
     - The system allows the removal of custom servers from the list of servers in the dropdown.  
     - If the server originates from the specification, the system prevents its removal and displays a tooltip “Server from API specification cannot be deleted.”  
11. Sending the Request:  
    - The user selects a server from the list or manually adds a custom server, which is then set in the Server field.  
    - The user fills in the required request parameters, if any.  
    - The user clicks the Send button.  
    - The system displays the response in the same right sidebar of the Playground.



# Screen View
tbd