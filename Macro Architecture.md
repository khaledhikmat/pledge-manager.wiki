### Backend

![Backend Architecture](./media/pledge-manager-arch-slides.002.png)

### Frontend

![Frontend Architecture](./media/pledge-manager-arch-slides.003.png)

### Deployment Options

![Deployment Options](./media/pledge-manager-arch-slides.004.png)

## Microservices

The following are proposed microservices hosted in Azure Container Apps:
- pledgemanager-frontend:
    - Blazor Web Assesmbly (SPA) Client
    - API Endpoints as Server to handle/circumvent CORS
- pledgemanager-camapigns:
    - Users Controller
    - Entities Controller
    - Processors Controller
    - Campaign and User Actors 
    - 3 Pub/Sub: Campaigns, Commands, Pledges (Redis)

**Please note** that we considered Azure Static Web Apps (SWA) to host the frontend but there were some friction with SignalR. Since our frontend relies heavily on SignalR, we opted to go with a non-SWA site. The net effect is that the frontend (client and API) will scale together in Azure Container Apps as opposed to scaling independently had they been running in SWA.

## Azure Services

### MVP:

- SignalR: Real-time updates to Blazor App clients
- Redis: State Store and Pub/Sub
- Azure Container Apps: hosts all containers

