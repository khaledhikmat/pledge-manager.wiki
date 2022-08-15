## Macro Architecture

![Macro Architecture](./media/pm-macro-architecture.png)

## Azure Services
- SignalR: Real-time updates to Blazor App clients
- Redis: State Store and Pub/Sub in local mode
- CosmosDB: Domain Entities in local & published mode
- Service Bus: Pub/Sub in published mode
- Azure Container Apps: hosts all containers

**Please note** that we considered Azure Static Web Apps (SWA) to host the frontend but there were some friction with SignalR. Since our frontend relies heavily on SignalR, we opted to go with a non-SWA site. The net effect is that the frontend (client and API) will scale together in Azure Container Apps as opposed to scaling independently had they been running in SWA.

Please refer to the [[Backend Developer Notes | Backend]] and [[Frontend Developer Notes | Frontend]] for more details on how the application is designed.



