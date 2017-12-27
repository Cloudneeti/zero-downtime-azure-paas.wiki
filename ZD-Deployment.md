### ~Deployment Steps~ (Please Refer Demo Page)

1. Clone repository [zero-downtime-azure-paas](https://github.com/AvyanConsultingCorp/zero-downtime-azure-paas)
2. Go to folder deployment folder (zero-downtime-azure-paas/deployment)
3. Click on Files menu in explorer and select "open windows powershell > open windows powershell as administrator"
4. Update deploymentPrefix,globalAdminUsername and packageVersion in following command and paste the modified command in powershell window.

`.\Deploy.ps1 -deploymentPrefix '<deployment_prefix_max_7_char>' ``
`-tenantId '<tenant_id>' ``
`-tenantDomain '{domain name}.onmicrosoft.com' ``
`-subscriptionId '<subscription_id>' ``
`-globalAdminUsername '<user_name>@avyanconsulting.com' ``
`-location 'eastus' ``
`-deploymentPassword 'Hcbnt54%kQoNs62' -packageVersion <package version [v1, v2]>`
5. After deployment succeeded, go to the azure portal, you should be able to see five different resource group
   * {prefix}-artifacts-rg
   * {prefix}-backend-rg
   * {prefix}-operations-rg
   * {prefix}-workload-{version}-rg
   * {prefix}-network-rg