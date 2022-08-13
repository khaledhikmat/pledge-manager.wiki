In order to deploy to Azure Container Apps, we use `Bicep` to auto-provision resources in Azure triggered by Github Actions. 

To run Bicep locally, you need to install `Azure CLI` and run the following command:

```
az deployment sub create --location eastus --template-file ./main.bicep --parameters ./dev-env-params.json
```

Gitun action takes care of the above automatically.