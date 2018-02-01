> ##  
> ## Please refer to the slide deck  [Zero Downtime Architecture.PPTX](https://github.com/AvyanConsultingCorp/zero-downtime-azure-paas/blob/develop/Solution_Architecture/Zero-Downtime%20Architecture.pptx)
> ##  

## How to Guide - Demonstrating Zero Downtime 
### a. Objective of the POC  
*  Understand how to manage Zero-downtime in an Azure PaaS: specifically - Assume a three tier application, changes to any of the tier should not cause downtime even during production deployment.
*  Proof for an Azure PaaS Deployment Architecture
*  Provide a foundational Architecture to form the basis of new greenfield deployment patterns for NBME’s Azure adoption.

### b. Prerequisites 
1. A member (not a live/hotmail/gmail guest) user in the Azure Active Directory with the Directory role of Global AD Administrator.  
2. Access to codebase (download the code base)
3. Azure tenant id and tenant domain name
4. Azure subscription
5. Access to subscription as Azure Active Directory global admin and password. (Global AD user should be granted Owner/Contributor access to the Azure Subscription. Left Navigation Bar > Subscriptions > Select subscription > Access Control (IAM) > **+ Add**

### c. Deployment Steps
#### a. If you are running from Azure CloudShell
1. Navigate to-  
```
cd $Home\Downloads
```

2. Clone the master branch of [zero-downtime-azure-paas](https://github.com/AvyanConsultingCorp/zero-downtime-azure-paas) repository using following command.
```
git clone  https://github.com/AvyanConsultingCorp/zero-downtime-azure-paas
````

3. Navigate to deployment folder.
```
cd $Home\Downloads\zero-downtime-azure-paas\deployment
```

#### b.If you are running from Windows PowerShell 

1. Clone the master branch of [zero-downtime-azure-paas](https://github.com/AvyanConsultingCorp/zero-downtime-azure-paas) repository using following command.
```
git clone  https://github.com/AvyanConsultingCorp/zero-downtime-azure-paas
````

2. Go to deployment folder "zero-downtime-azure-paas\deployment" in file explorer. Click on File Menu and select option "open windows powershell as administrator" and run following.
```
Split-Path($PWD) | ls -Recurse -Filter *.ps1 | Unblock-File
```

# Demo Scenarios
## 1 STEP 1: Site Admin DEPLOYS entire stack containing V1 
  **deploy time:** 20-25 min  
If you are running from Windows PowerShell. Run the following command to install required modules.
```
.\NBME-Demo.ps1 -Command InstallModules -packageVersion v1 `
                -deploymentPrefix 'prefix' `
                -globalAdminEmail '{your_email_id_access_to_tenant_domain}' `
                -tenantId '{active directory tenant id}' `
                -subscriptionId '{subscription id}' `
                -tenantDomain '{tenant domain name}' `
                -deploymentPassword '{alphanumeric password}' `
                -location 'eastus' `

```
Then Run the following command specific to your environment.  
```
.\NBME-Demo.ps1 -Command Deploy -packageVersion v1 `
                -deploymentPrefix 'prefix' `
                -globalAdminEmail '{your_email_id_access_to_tenant_domain}' `
                -tenantId '{active directory tenant id}' `
                -subscriptionId '{subscription id}' `
                -tenantDomain '{tenant domain name}' `
                -deploymentPassword '{alphanumeric password}' `
                -location 'eastus' `

```
The above script with add following components
- Install relevant powershell modules
- Prompt for the global AD administrator password, required to create service principals and test user credentials for the application to work
- Resource groups deployed are
  - < prefix>-artifacts-rg
  - < prefix>-backend-rg
  - < prefix>-networking-rg
  - < prefix>-operations-rg
  - < prefix>-workload-v1-rg


   **A web test gets deployed along with v1 version that hits the traffic manager endpoint, the web test does ping the traffic manager endpoint from 5 different locations in 5 minutes time interval**
   

#### Monitors traffic: Verification steps
1. Functional Acceptance Criteria :  
     1.1 Verify application is working  : Go to {prefix}-webapp-v1 and browse endpoint url.
* In azure portal navigate to the < prefix>-workload-v1-rg-->{prefix}-webapp-v1 --> and click on URL field as as shown below. It will navigate to user list UI. 
![v1 list](https://github.com/AvyanConsultingCorp/zero-downtime-azure-paas/blob/master/images/webapp1_URL.png)

   **User List** 
![v1 list](https://github.com/AvyanConsultingCorp/zero-downtime-azure-paas/blob/master/images/zd-v1-ui.png)
       
   **Create New User by Clicking on "Create New" link on List Page.**
![v1 create](https://github.com/AvyanConsultingCorp/zero-downtime-azure-paas/blob/master/images/zd-v1-create.png)
       
   **Edit user information by Clicking on "Edit" link on List Page.**
![v1 edit](https://github.com/AvyanConsultingCorp/zero-downtime-azure-paas/blob/master/images/zd-v1-edit.png)
       
   **Verify documents in the cosmos database. You should see following fields** 
* In azure portal navigate to the < prefix>-backend-rg-->Open the CosmosDB resource (< prefix>-zdt-cmdb)-->Open the Query explorer and click on Run Query button as shown below.

       - Name
       - Email 
    
 ![v1 data](https://github.com/AvyanConsultingCorp/zero-downtime-azure-paas/blob/master/images/cosmosdb_v1.png)

2. Operational Acceptance Criteria : 

   2.1 Go to Application Insights Analytics and run query 
```
requests | where name contains "Application Version-v"
``` 
 You should see version v1 under result table.  

![](https://github.com/AvyanConsultingCorp/zero-downtime-azure-paas/blob/master/images/zdt-app-insights-analytics.png)

   2.2 Go to OMS and Integrate App Insights with OMS. Steps can be found [here](https://blogs.technet.microsoft.com/msoms/2016/09/26/application-insights-connector-in-oms/).

   * Go to "operations" resource group, and open application insight analytics and see the request operation "Application Version-v1" coming as following.

![v1 log](https://github.com/AvyanConsultingCorp/zero-downtime-azure-paas/blob/master/images/zd-v1-log.png)


   * Go to "Availability" section of application insight and see the availability as 100%.

![availability](https://github.com/AvyanConsultingCorp/zero-downtime-azure-paas/blob/master/images/avail-100.png)

## 2 STEP 2: Site Admin DEPLOYS v2 stack. No production traffic to v2 
  **deploy time :** ~15 min

Run the following command specific to your environment. 
```
.\NBME-Demo.ps1 -Command Deploy -packageVersion v2 `
                -deploymentPrefix 'prefix' `
                -globalAdminEmail '{your_email_id_access_to_tenant_domain}' `
                -tenantId '{active directory tenant id}' `
                -subscriptionId '{subscription id}' `
                -tenantDomain '{tenant domain name}' `
                -deploymentPassword '{alphanumeric password}' 
```

#### Monitors traffic: Verification steps
1. Go to "workload-v2-rg" resource group, open webapp-v2 and get endpoint url. browse the web app url you would be able to see the user interface as follows:

     **List Users**
![v2 ui](https://github.com/AvyanConsultingCorp/zero-downtime-azure-paas/blob/master/images/zd-v2-ui.png)

     **Create New User**
![v2 create](https://github.com/AvyanConsultingCorp/zero-downtime-azure-paas/blob/master/images/zd-v2-create.png)

     **Edit User Information**
![v2 edit](https://github.com/AvyanConsultingCorp/zero-downtime-azure-paas/blob/master/images/zd-v2-edit.png)

## STEP 3: DevOps team VERIFIES V2 is working fine. No production traffic to v2
1. Go to Cosmos db and explore the data in Query Explorer section as follows. Verify application version field  :
* In azure portal navigate to the < prefix>-backend-rg-->Open the CosmosDB resource (< prefix>-zdt-cmdb)-->Open the Query explorer and click on Run Query button as shown below.

       - Name
       - Email 
       - Phone 

![v2 data](https://github.com/AvyanConsultingCorp/zero-downtime-azure-paas/blob/master/images/cosmosdb_v2.png)
   
## 4  STEP 4: Site admin and DevOps puts v2 in rotation (spin up v2). Some live traffic to v2 
    **deployment time :** ~5 min

Run the following command specific to your environment.

```
.\NBME-Demo.ps1 -Command Spin -packageVersion v2 `
               -deploymentPrefix 'prefix' `
               -globalAdminEmail '{your_email_id_access_to_tenant_domain}' `
               -tenantId '{active directory tenant id}' `
               -tenantDomain '{tenant domain name}' `
               -subscriptionId '{subscription id}' `
               -deploymentPassword '{alphanumeric password}' 
```

#### Monitors traffic: Verification steps

* DevOps team verifies v2 getting hit from traffic manager
1. Go to "workload-v2-rg" resource group, open webapp-v2 and get endpoint url. browse the web app url you would be able to see the user interface as follows:

2. Go to "operations" resource group, and open application insight anaylitics and see the request operation "Application Version-v1" and "Application Version-v2" coming as following.

![v1 v2 working](https://github.com/AvyanConsultingCorp/zero-downtime-azure-paas/blob/master/images/zd-v1v2-log.png)


> ### At this moment 
> - V1 and v2 are both in the App gateway backend pool
> - Existing users (current users) who are using the application (v1) **will** continue to use v1 (try it with chrome browser)
> - New users coming to the application **will** experience v2 (try it with chrome incognito)


## STEP 5:  Site admin and DevOps - Deprecates v1  
   **deployment time:** ~5 min

Run the following command specific to your environment.
```
.\NBME-Demo.ps1 -Command remove -packageVersion v1 `
               -deploymentPrefix 'prefix' `
               -globalAdminEmail '{your_email_id_access_to_tenant_domain}' `
               -tenantId '{active directory tenant id}' 
               -tenantDomain '{tenant domain name}' `
               -subscriptionId '{subscription id}' `
               -deploymentPassword '{alphanumeric password}' 
```
#### Monitors traffic: Verification steps
* DevOps team verifies v1 is removed**
1. Go to "operations" resource group, and open application insight analytics and see the request operation "Application Version-v2" coming as following.

![v2 log](https://github.com/AvyanConsultingCorp/zero-downtime-azure-paas/blob/master/images/zd-v2-log.png)

2. Login to Azure Portal / Subscription
3. Check if all the ResourceGroup with version 1 and deploymentPrefix are removed.

## STEP 6: Clear Deployment 

Run following command to clear all the resources deployed during the demo.
```
.\NBME-Demo.ps1 -Command ClearAllResources -packageVersion v2 `
                -deploymentPrefix 'prefix' `
                -globalAdminEmail '{your_email_id_access_to_tenant_domain}' `
                -tenantId '{active directory tenant id}' `
                -subscriptionId '{subscription id}' `
                -tenantDomain '{tenant domain name}' `
                -deploymentPassword '{alphanumeric password}' 
```

Verification steps -
1. Login to Azure Portal / Subscription
2. Check if all the ResourceGroup with deploymentPrefix is cleared.

