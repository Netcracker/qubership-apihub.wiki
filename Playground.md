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
Playground functioality allows user send a REST request to a server, so user can easily test APIs on his/her real data. To send a request, user do not need to configure the parameters manually, all the request parameters will be taken directly from the API specification. Therefore, user only need to specify the parameter values. The server URL will also be automatically selected from the specification, if any. However, if the specification does not contain any server information, then user can manually specify any URL in the playground. Since request parameters are taken from specification, user cannot add or remove parameters in the playground itself. 

# Start Point  
1. User navigates to APIHUB Portal → specific workspace→ specific group→ specific package version → API Operations/ Deprecated Operation tab

# Execution  
1. The user clicks on operation.
2. The system opens the Doc view.  
3. User clicks Playground button.  
4. The system opens a right sidebar displaying server field. By default, server field is prefilled with the first server from the servers list.  
   - If the server field is empty then the system disables the Send button and shows a tooltip on hover: "Please add a server.  
   - In the server field the system shows selected url concatenated with the current operation path.  
     - If the full URL and path are too long to fit in the field, the system shows a truncated version from the start.  
     - When the user hovers over the truncated URL, a tooltip displays the full server URL along with the operation path."
5. When the user clicks on the server field, the system displays a list of servers collected from the currently opened operation. The system collects servers from:  
   - operation object
   - If no servers object is specified in the operation object, then from the path item object  
   - If no servers object is specified in either the operation object or the path item object, then from the document level
   - For each server in the list the system shows caption:  
     - caption for the server from currently opened operation is value from appropriate servers description field if any.  
     - if the server's description is not specified in the specification, then the system shows dash as caption.  
   - If the server URL contains variables (e.g., https://{abc}.example.com), the system generates all possible combinations of the URL using the available variables. If a description is provided for these combinations in specification, it will be displayed in the dropdown. If no description is provided, then the system shows dash as caption.  
   - If the server url is relative url, then the system skips such a server.
6. Users can also manually add a custom server via the 'Add custom server URL' or 'Use Agent Proxy' flows.  
7. Add custom server URL flow:
   - User clicks the server field and clicks the Add Custom Server button.  
   - The system opens Add Custom Server popup:  
     - If current package has service name, then the system shows combobox with two options:  
       - Add Custom Server URL - selected by default.  
       - Use Agent Proxy  
     - If the current package does not have a service name, then only below input fields are displayed in popup:  
       - Server URL - required field
       - Description
     - If user specifies the value in the Description field only and clicks Add.  
     - The system shows an error message for Server URL field: “The field must be filed”.  
     - If user specifies relative URL in Server URL field and clicks Add button.  
     - The system shows an error message for Server URL field: “The value must be an absolute URL”.  
     - When user specifies the absolute URL in the Server URL field and clicks the Add button.  
     - The system adds the server, shows notification “Server has been added” and selects this server in the server field.  
       - The server is added at the end of the server list.
       - If user specified the value for Description field then the system shows it as server caption; otherwise the system shows dash in the caption.  
       - The system saves the server in the local storage.  
8. Use Agent Proxy flow:  
   - This flow is only available if the current package has a service name.
   - User clicks the server field and clicks the Add Custom Server button.  
   - The system opens a Add Custom Server popup.  
   - User selects the Use Agent Proxy option.  
   - The system shows the following input fields:  
     - Cloud  
     - Namespace - field is disabled if Cloud field is empty.  
     - Service - field is disabled and predefined with the service name of the current package.  
     - Description  
   - User fills all required fields.
   - Based on the selected inputs, the system generates the appropriate URL and displays it in the Server URL field..  
     - URL is generated by the following logic: \<current server protocol>://\<current domain>/apihub-nc/agents/\<agentId>/namespaces/\<namespace>/services/\<service name>/proxy  
   - User clicks Add button  
   - The system adds server, shows notification “Server has been added” and selects this server in the server field.  
     - The server is added at the end of the server list.  
     - If user specified Description value, then the system shows it as server caption; otherwise the system shows dash in the caption.  
     - The system saves the server in the local storage.  
9. Removing Custom Servers:  
    - The system allows the removal of custom servers from the list of servers in the dropdown.  
    - If the server originates from the specification, the system prevents its removal and displays a tooltip “Server from API specification cannot be deleted.”  
10. Sending the Request:  
    - The user selects a server from the list or manually adds a custom server, which is then set in the Server field.  
    - The user fills in the required request parameters, if any.  
    - The user clicks the Send button.
    - The system displays the response in the same right sidebar of the Playground.



# Screen View
tbd