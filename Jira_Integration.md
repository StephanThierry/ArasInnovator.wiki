# Aras Innovator - Jira Integration

For an overview of the steps, check out our video: [link will come later]  

This implementation is based on an ArasLab project:  
https://community.aras.com/b/english/posts/calling-a-rest-web-service-from-an-aras-method

## Prereq:
Install the latest version of Aras From aras.com.  

Add the 2 below references to `method-config.xml`. Look at this Aras community [Article](https://community.aras.com/b/english/posts/using-external-dlls-in-aras-innovator) for instructions on how to do that.

`using Newtonsoft.Json;`
`using Newtonsoft.Json.Linq;`

## Data model
Create the ItemType: Jira_ISSUE  


**Properties:**  
 
| Property    | Label       | Datatype     |  Special req.  |
| --------    | -----       | -----------  | -------------- | 
| jiraid      | ID          | String (50)  |                |
| jiraurl     | URL         | String (150) |  Hidden: True  |
| jirakey     | Key         | String (50)  |  Keyes Name Order: 10|
| title	      | Title	    | Federated    |                |
| description | Description | Federated    |                |
| issuetype   | IssueType   | Federated    |                |
| status      | Status      | Federated    |                |

**Server events:** 

| Method| Event | 
| --------    | -----       |
| ARAS_JIRA_REST_onAfterGet | onAfterGet | 
| ARAS_JIRA_REST_onBeforeAdd	| onBeforeAdd| 

**Settings:**  
All settings are contained inside this method:  
`ARAS_JIRA_Settings`  

### ARAS_JIRA_REST_onBeforeAdd	


### ARAS_JIRA_REST_onAfterGet:

