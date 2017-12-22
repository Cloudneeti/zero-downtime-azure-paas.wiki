### Deployment Steps

1. Clone repository [zero-downtime-azure-paas](https://github.com/AvyanConsultingCorp/zero-downtime-azure-paas)
2. Go to folder deployment folder (zero-downtime-azure-paas/deployment)
3. Click on Files menu in explorer and select "open windows powershell > open windows powershell as administrator"
4. Update deploymentPrefix,globalAdminUsername and packageVersion in following command and paste the modified command in powershell window.

`.\Deploy.ps1 -deploymentPrefix '<deployment_prefix_max_7_char>' ``
`-tenantId '46d804b6-210b-4a4a-9304-83b93e71784d' ``
`-tenantDomain 'pcidemoxoutlook560.onmicrosoft.com' ``
`-subscriptionId '0e322896-86cf-4b55-95d9-0e6bdbec1c1c' ``
`-globalAdminUsername '<user_name>@avyanconsulting.com' ``
`-location 'eastus' ``
`-deploymentPassword 'Hcbnt54%kQoNs62' -packageVersion <package version [v1, v2]>`
5. After deployment succeeded, go to the azure portal, you should be able to see five different resource group
   * {prefix}-artifacts-rg
   * {prefix}-backend-rg
   * {prefix}-operations-rg
   * {prefix}-workload-{version}-rg
   * {prefix}-network-rg