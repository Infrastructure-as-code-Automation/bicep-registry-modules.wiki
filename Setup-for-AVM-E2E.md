> THIS IS A PUBLIC REPOSITORY. DO NOT DISCLOSE ANY CONFIDENTIAL INFORMATION HERE.

### [Configure OIDC](https://azure.github.io/Azure-Verified-Modules/contributing/bicep/bicep-contribution-flow/#2-configure-a-deployment-identity-in-azure)

The identity needs to be "unlimited" User Access Administrator to assign previleged roles.

### [Configure GitHub Secrets](https://azure.github.io/Azure-Verified-Modules/contributing/bicep/bicep-contribution-flow/#3-configure-your-ci-environment).

In addition, add `AZURE_CREDENTIALS` as well in [the format as follows](https://github.com/marketplace/actions/azure-login#creds).

``` JSON
{
    "clientSecret":  "******",
    "subscriptionId":  "******",
    "tenantId":  "******",
    "clientId":  "******"
}
```

### Configure [Custom CI Secrets](https://azure.github.io/Azure-Verified-Modules/contributing/bicep/bicep-contribution-flow/custom-ci-secrets/)

Add `CI_KEY_VAULT_NAME` of repository variable, and add secrets as mentioned in [3364](https://github.com/Azure/bicep-registry-modules/pull/3364).

### Run E2E

A passing example is available for [avm.res.azure-stack-hci.cluster](https://github.com/Infrastructure-as-code-Automation/bicep-registry-modules/actions/runs/12899349772).

If "Remove deployed module" is unchecked, the deployed modules will be kept. When the resource group is deleted at last, do not forget to purge the keyvault.

``` PowerShell
az keyvault purge --name ...
```

### Disclose Custom CI Secrets

Disclose n the pull request as required by Contributing Guide. An example can be found at [3364](https://github.com/Azure/bicep-registry-modules/pull/3364).

### Disclose exception in `avm-validateModuleDeployment/action.yml`

The access token will expire otherwise.
