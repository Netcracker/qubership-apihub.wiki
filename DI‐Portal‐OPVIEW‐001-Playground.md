**Design Item ID**: DI‐Portal‐OPVIEW‐001  
**Design Item Name**: Playground  
**Related Design Items**:  
**Related API**:  
  - Proxy endpoint for try it in case of non-cloud environments (GET /playground/proxy)
  - Proxy endpoint to service (GET /agents/{agentId}/namespaces/{name}/services/{serviceId}/proxy/{path})
  - Get list of all Agent instances (GET /api/v2/agents)
  - Get Namespace list (GET /api/v2/agents/{agentId}/namespaces)
  - Get list of service names (GET /api/v2/agents/{agentId}/namespaces/{name}/serviceNames)

**Revision History:**  
| Date           | Description                         |
| -------------- | ----------------------------------- |
|14.04.2025      | Improvements of working with custom servers in https://github.com/Netcracker/qubership-apihub/issues/127 |

***
# Description
The Playground functionality allows users to send REST requests to a server, making it easy to test APIs with real data. Users don’t need to manually configure request parameters, as all parameters are automatically derived from the API specification. This means users only need to provide the parameter values. If the specification includes a server URL, it will be selected automatically. However, if no server information is provided in the specification, users can manually enter a custom URL. Since request parameters are defined by the specification, users cannot add or remove parameters directly within the Playground. 

**Note:** Playground functionality is only available for REST operations.

# Start Point  
1. User navigates to APIHUB Portal → workspace → group → package version → API Operations

# Execution  
1. The user clicks on operation.
2. The system opens the Doc view.
3. User clicks Playground button.
4. The system opens right sidebar with playground.
5. User selects server, specifies parameter values and/or request body and clicks **Send**.
6. The system sends the request to the specified server and shows the response in the Response section.
   - API to send request:
     - GET /playground/proxy
     - (see "Work with Server field" section > Flow 3) GET /agents/{agentId}/namespaces/{name}/services/{serviceId}/proxy/{path}
       - agentId - id of agent selected in the Cloud field.
       - name - namespace selected in the Namespace field.
       - serviceId - id of the service selected in the Service field.
       - path - endpoint with path and query parameter. 

## Work with Server field
**Flow 1 - List of servers from API specification:**
1. The system shows server field in playground section. By default, server field is prefilled with the first server from the servers list.  
   - If the server field is empty, then the system disables the **Send** button and shows a tooltip on hover: "Please add a server".  
   - In the server field is filled, the system shows selected server url concatenated with the current operation path.
2. User clicks on the server field, the system displays a list of servers:
   - list of servers collected from the specification of currently opened operation (see steps 3-5).
   - list of custom servers added manually (see "Flow 2 - Add custom server URL" and "Flow 3 - Add custom server URL using Agent Proxy")
3. To show the list of servers collected from the specification of currently opened operation, the system collects servers from:  
   - Operation object - paths.[\*].[\*].servers.[\*]
   - If no servers object is specified in the operation object, then from the path item object - paths.[\*].servers.[\*]
   - If no servers object is specified in either the operation object or the path item object, then from the document level - servers.[\*]
4. If the server URL, from the API specification of currently opened operation, contains variables (e.g., https://{abc}.example.com), the system generates all possible combinations of the URL using the available variables. 
5. If the server url is relative URL, then the system skips such a server.
6. For each server in the list of servers, the system shows caption:
   - caption for the server from currently opened operation is value from appropriate servers description field if any.
   - if the server's description is not specified in the specification, then the system shows dash as caption.  

**Flow 2 - Add custom server URL:**
1. User clicks the server field and clicks the **Add Custom Server** button.  
2. The system opens Add Custom Server popup:  
   1. If current package has service name, then the system shows combobox with two options:  
     - Add Custom Server URL - selected by default.  
     - Use Agent Proxy  
   2. If the current package does not have a service name, then only below input fields are displayed in popup:  
       - Server URL - required field
       - Description
       - An info icon appears near the ‘Add Custom Server’ heading. Hovering over the icon displays an informational message: "Only adding a custom server is available. To use the Agent proxy, specify the service name for the current \<package type>".
3. User specifies the value in the Description field only and clicks **Add**.
4. The system shows an error message for Server URL field: “The field must be filed”.  
5. User specifies relative URL in Server URL field and clicks **Add** button.  
6. The system shows an error message for Server URL field: “The value must be an absolute URL”.  
7. User specifies the absolute URL in the Server URL field.  
   When user enters absolute URL, the system validates if the URL contains subdirectory in the URL (e.g. https://example.com/path). If not, then the system checks, if servers specified in the API specification of the current operation contain absolute URL with subdirectory (e.g. servers.url = https://test.com/api/v1) or relative URL (server.url = /api/v1). 
If user specifies URL without subdirectory **AND** there is at least one server URL from specification with subsirectory/relative path, then the system shows warning message: "Servers specified directly in the OpenAPI specification contain a path to a specific resource. Make sure the URL you enter is correct and does not contain an additional path (e.g. \<path>)"; where \<path> is first subdirectory/relative path from API specification.
8. User clicks **Add** button.
8. The system adds the server, and shows notification “Server has been added”, and selects this server in the server field.  
   - The server is added at the end of the server list.
   - If user specified the value for Description field then the system shows it as server caption; otherwise the system shows dash in the caption.
9. The system saves the server in the local storage.

**Flow 3 - Add custom server URL using Agent Proxy:**
This flow is only available if the current package has a service name.
1. User clicks the server field and clicks the Add Custom Server button.  
2. The system opens a Add Custom Server popup.  
3. User selects the Use Agent Proxy option.
4. The system shows the following input fields:  
   - Server URL - text field that contains generated URL. URL is generated by the following template: \<current server protocol>://\<current domain>/apihub-nc/agents/\<agentId>/namespaces/\<namespace>/services/\<service name>/proxy.
     - Based on the currently available information, the system shows appropriate server URL. For example: user is on https://apihub.example.com server, current package has service name = "my-service". Users opens Add Custom Server popup where only Service field is filled. In this case the system shows: https://apihub.example.com/apihub-nc/agents/\<cloud>/namespaces/\<namespace>/services/my-service/proxy. When user fills Cloud field, instead of \<cloud> the system shows appropriate agentId. When user fills Namespace field, instead of \<namespace> the system shows appropriate value.
   - Cloud - required field. Shows list of available clouds (agentDeploymentCloud parameter from API)
     - API to show list of available clouds - GET /api/v2/agents.
   - Namespace - required field; field is disabled if Cloud field is empty. Shows list of namespaces from the selected cloud.
     - API to show list of namespaces - /api/v2/agents/\{agentId}/namespaces:
       - agentId = id of agent selected in the Cloud field.
     - When user selects namespace, the system checks if the service from Service field exists in the selected namespace. If not, the system shows an error message: "Service <service name> not found in selected namespace".
     - API to get list of services from the current namespace - GET /api/v2/agents/\{agentId}/namespaces/\{name}/serviceNames
       - agentId - id of agent selected in the Cloud field.
       - name - namespace selected in the Namespace field.
   - Service - field is disabled and predefined with the service name of the current package.
   - Description
5. User fills all required fields and clicks **Add** button.
6. The system adds server, shows notification “Server has been added” and selects this server in the server field.  
   - The server is added at the end of the server list.  
   - If user specified Description value, then the system shows it as server caption; otherwise the system shows dash in the caption.  
   - The system saves the server in the local storage.  

**Flow 4 - Remove custom server URL:**
1. User clicks Server field and hovers over server that was added from API specification of currently opened operation.
2. The system shows disabled Delete button.
3. User clicks Delete.
4. The system shows tooltip “Server from API specification cannot be deleted.”
5. User hovers over server that was manually added (after flow 2  or flow 3).
6. The system shows Delete button.
7. User clicks **Delete**.
8. The system show confirmation message: "Delete <server> server?"
9. User clicks **Delete**.
10. The system deletes the server.

# Screen View
![Playground impovements](https://github.com/user-attachments/assets/35e9c1dd-75bc-4dcf-95ee-a9b5b7f5ee65)
