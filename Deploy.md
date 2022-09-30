This page provides basic instructions on how to deploy apps built using the template. 

The template includes a [built-in CI/CD workflow](https://github.com/jasontaylordev/CleanArchitectureBlazor/blob/main/.github/workflows/workflow.yml) to automatically build, test, and deploy your app. This workflow has been built using GitHub Actions, so in order to leverage it, you will first need to create a new GitHub repository for your project. Once complete, follow the steps below to setup your environment and deploy your app to Azure. If you run into any problems, be sure to review the resources included at the end of this page.

## Prerequisites
Install the following before continuing:

* [Azure Command-line Interface (CLI)](https://learn.microsoft.com/en-us/cli/azure/install-azure-cli) (latest version)
* [PowerShell](https://learn.microsoft.com/en-us/powershell/scripting/install/installing-powershell) (latest version)

## Sign in to Azure
Sign in to your Azure account using PowerShell and the Azure CLI:

```bash
az login --use-device-code
```

## Create workload identities
Create two workload identities, one for your test environment and another for your production environment.

Define variables for your GitHub username and repository name:

```bash
$githubOrganizationName='jasontaylordev'
$githubRepositoryName='CleanArchitectureBlazor'
```

Create a workload identity for your test environment:

```bash
$testApplicationRegistrationDetails=$(az ad app create --display-name 'blazor-website-test') | ConvertFrom-Json
$testApplicationRegistrationObjectId=$testApplicationRegistrationDetails.id
$testApplicationRegistrationAppId=$testApplicationRegistrationDetails.appId
```

Create two federated credentials for the workload identity:

```bash
$credential = @{
  name="blazor-website-test";
  issuer="https://token.actions.githubusercontent.com";
  subject="repo:${githubOrganizationName}/${githubRepositoryName}:environment:Test";
  audiences=@("api://AzureADTokenExchange")
} | ConvertTo-Json

$credential | az ad app federated-credential create --id $testApplicationRegistrationObjectId --parameters "@-"

$credential = @{
  name="blazor-website-testbranch";
  issuer="https://token.actions.githubusercontent.com";
  subject="repo:${githubOrganizationName}/${githubRepositoryName}:ref:refs/heads/main";
  audiences=@("api://AzureADTokenExchange")
} | ConvertTo-Json

$credential | az ad app federated-credential create --id $testApplicationRegistrationObjectId --parameters "@-"
```

The first is used when the workflow runs the deploy job, the second is used when the workflow runs the validate job.

Create workload identity and federated credentials for the production environment:

```bash
$productionApplicationRegistrationDetails=$(az ad app create --display-name 'blazor-website-production') | ConvertFrom-Json
$productionApplicationRegistrationObjectId=$productionApplicationRegistrationDetails.id
$productionApplicationRegistrationAppId=$productionApplicationRegistrationDetails.appId

$credential = @{
  name="blazor-website-production";
  issuer="https://token.actions.githubusercontent.com";
  subject="repo:${githubOrganizationName}/${githubRepositoryName}:environment:Production";
  audiences=@("api://AzureADTokenExchange")
} | ConvertTo-Json

$credential | az ad app federated-credential create --id $productionApplicationRegistrationObjectId --parameters "@-"

$credential = @{
  name="blazor-website-productionbranch";
  issuer="https://token.actions.githubusercontent.com";
  subject="repo:${githubOrganizationName}/${githubRepositoryName}:ref:refs/heads/main";
  audiences=@("api://AzureADTokenExchange")
} | ConvertTo-Json

$credential | az ad app federated-credential create --id $productionApplicationRegistrationObjectId --parameters "@-"
```

## Create resource groups and grant the workload identity access

First, create the test environment resource group and grant the workflow identity access:

```bash
$testResourceGroupResourceId=$(az group create --name CleanArchitectureTest --location australiaeast --query id --output tsv)

az ad sp create --id $testApplicationRegistrationObjectId

az role assignment create --assignee $testApplicationRegistrationAppId --role Contributor --scope $testResourceGroupResourceId
```

Next, create the production environment resource group and grant the workflow identity access:

```bash
$productionResourceGroupResourceId=$(az group create --name CleanArchitectureProd --location australiaeast --query id --output tsv)

az ad sp create --id $productionApplicationRegistrationObjectId
														
az role assignment create --assignee $productionApplicationRegistrationAppId --role Contributor --scope $productionResourceGroupResourceId
```

## Prepare GitHub secrets
Run the following code to show you the names and values you need to create as GitHub secrets:

```bash
echo "AZURE_CLIENT_ID_TEST: $testApplicationRegistrationAppId"
echo "AZURE_CLIENT_ID_PRODUCTION: $productionApplicationRegistrationAppId"
echo "AZURE_TENANT_ID: $(az account show --query tenantId --output tsv)"
echo "AZURE_SUBSCRIPTION_ID: $(az account show --query id --output tsv)"
echo "SQL_SERVER_ADMINISTRATOR_LOGIN_PASSWORD_TEST: SecurePassword!111"
echo "SQL_SERVER_ADMINISTRATOR_LOGIN_PASSWORD_PRODUCTION: SecurePassword!999"
```
The passwords above are examples only, be sure to set your own.

Browse to your GitHub repository and select **Settings > Secrets > Actions**. 
For each of the above secrets, select **New repository secret** and set the corresponding names and values.

## Create environments in GitHub
Browse to your GitHub repository and select **Settings > Environments**. Create the following environments:

* Test
* Production

## Deploy your app
Browse to your GitHub repository and select **Actions** and then the **deploy-website-end-to-end** workflow. The workflow can be triggered manually using the workflow_dispatch event trigger or automatically when you push a commit or tag.

## Configure the IdentityServer signing certificate
Create a self-signed certificate within Azure KeyVault for Identity Server token signing. Unfortunately, this is a manual step. Follow 
these instructions; https://github.com/dotnet-presentations/blazor-workshop/blob/main/docs/10-publish-and-deploy.md#setup-a-signing-certificate-with-azure-key-vault.

## Resources
The following resources are highly recommended:

* [Blazor Workshop | .NET Presentations: Events in a Box!](https://github.com/dotnet-presentations/blazor-workshop)
* [Deploy Azure resources by using Bicep and GitHub Actions | Microsoft Learn](https://learn.microsoft.com/en-us/training/paths/bicep-github-actions/)
* [Automate administrative tasks by using PowerShell - Training | Microsoft Learn](https://learn.microsoft.com/en-us/training/paths/powershell/)
