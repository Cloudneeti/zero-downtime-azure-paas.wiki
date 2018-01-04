### Version-1 Screen
Static Title That its Version-1 

Editable Fields
1 Name
2 Email

CosmosDB
{Application version = v1,
Name : from text box,
Email : from text box
}

### Version2 Screen
Static Title That its Version-2 

Editable Fields
1 Name
2 Email 
3 Phone number

CosmosDB
{Application version = v2,
Name : from text box,
Email : from text box
Phone : from text box
}


### Operational Acceptance Criteria : 
2.1 Go to Application Insights : query for requests | where name contains "Get-v" ==> You should see version v1 under result table 
2.2 Go to OMS : Manual configuration for App Insight, Key Vault Analytics, Web App, Activity Logging and Cosmos DB should be working

### Telemetry
We should see "Application Version-1" Instead of "Get-V1"
