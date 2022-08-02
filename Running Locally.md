The easiest way to edxperiment with `pledge-manager` is to run it locally. This page describes how you can do that.

## Pre-requisites

- [Docker](https://docs.docker.com/get-docker/)
- [DAPR](https://docs.dapr.io/getting-started/)

## SignalR Service

TBA

## Redis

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

*Using a terminal session, start the backend campaigns*

```
cd src/backend/campaigns
bash ./start-selfhosted.sh
```

*Using a terminal session, start the simulator to simulate donors and pledges*

```
cd src/backend/simulator
bash ./start-selfhosted-simulate-donors.sh
bash ./start-selfhosted-simulate-pledges-one-campaign.sh
```

*Using Postman, issue different commands as needed*

Use the [Postman collection](./src/backend/postman/pledge-manager-collection.json):
- Create an institution
- Create an associated campaign (for now please use CAMP-00001 as the identifier :-))
- Submit several pledge for several donors 

## Frontend

*Using a terminal session, start the frontend API*

```
cd src/frontend/api
- dotnet run
```

*Using a browser, access the frontend in a browser*
[https://localhost:6002](https://localhost:6002)

