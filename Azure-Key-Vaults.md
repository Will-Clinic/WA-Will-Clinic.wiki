This page will provide as an explanation/tutorial with Azure Key Vault and the implementation within the Will Clinic Application. This documentation will be following pretty closely to [Microsoft tutorial](https://docs.microsoft.com/en-us/azure/key-vault/tutorial-web-application-keyvault) but will be more pointed to our specific implementation. In order to get started, make sure that you have an azure account.

As of writing this, there are two ways to that you can implement the following and both are very similar.
* Azure Cloud Shell
* Azure CLI for Powershell

The steps are the same regardless of which interface you choose to use. If you want to follow exactly with this tutorial, you will need to download the [the latest Azure CLI](https://docs.microsoft.com/en-us/cli/azure/install-azure-cli?view=azure-cli-latest) for Powershell. 

<br/>

***
### Getting Started

First, you will need to login to your azure account with the following command:
```
az login
```

If you don't already have a specific resource group created, you can also use the azure cli to do that for you with the following command:
```
az group create --name "NameOfResourceGroup" --location "Westus2"
```
If you don't know which location, you can leave it blank and it will give you the list of possible locations. Then you can press the `up-arrow` key and fill in the blank. For this, we have chosen to use West US 2 since that is a server grouping close to us. 