The easiest way to experiment with `pledge-manager` is to run it locally. This page describes how you can achieve that.

## Pre-requisites

The following are needed to be installed on your local machine:

- [Docker](https://docs.docker.com/get-docker/)
- [DAPR](https://docs.dapr.io/getting-started/)

For a full list of developer tools, please refer to this [[document | Developer Machine]] for details.

Although we are running in local mode, there are some resources that must be created in Azure:
- Resource Group i.e. `pledge-manager`
- SignalR Free Service in the above resource group i.e. `pledges`
- Cosmos Serverless DB in the above resource group i.e. `pledge-manager-db`

In non-local mode (deployed in [[Azure Container Apps | Azure Container Apps]]), the deployment process (written in Bicep) auto-deploys the required Azure resources. Hence the above Azure resources are only required in local mode. 

In addition, DAPR auto-runs Redis and Zipkin Docker containers when installed locally. Although you can, but there is really no reason to interact with Redis directly. If, however, you feel you need to examine Redis cache, here are some useful commands:

*Using a terminal session, access Redis Docker CLI*

```
docker exec -it dapr_redis redis-cli
```

*Clean Redis* 

```
FLUSHALL
```

*Make sure they are all flushed*

```
KEYS *
```

*To get a key value*

```
HGET statestore||CAMP-00001 data
```

## Backend

The below instructions assume the following:
- You have Powershell 7.x. This runs on Windows, MacOS and Linux machines.
- You have installed the Azure Module: `Install-Module -Name Az`
- You have installed the Azure Account Module: `Install-Module Az.Accounts`
- You performed Azure Connection: `Connect-AzAccount`

*Using a Powershell session, start the backend campaigns*

```
cd src/backend/campaigns
./start-selfhosted.ps1
```

The above Powershell command is quite sophisticated:
- Executes a Powershell script to delete the Pledge Manager Cosmos DB in Azure (to start afresh) and clears out all the local Redis cache.
- Executes a Powershell script as a thred to monitor/ping the backend application. Once it is up, it runs the following against it:
    - Load Sample Data
    - Simulate Donors (by auto-register them)
- Executes a DAPR CLI command to start the backend

## Frontend

*Using a Powershell session, start the frontend API*

```
cd src/frontend/api
./start-selfhosted.ps1
```

## Simulation

*Using a terminal Powershell session, start the simulator to simulate donors and pledges*

```
cd src/scripts
./simulate-pledges.ps1
```

The above command simulates pledges against campaign `CAMP-0001` which is configured for auto-approval.

*Using a browser, access the frontend in a browser*
[https://localhost:6002](https://localhost:6002)

Navigate to `CAMP-0001` campaign to watch real-time pledges coming in from the simulation.
