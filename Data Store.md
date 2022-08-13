Pledge Manager uses Cosmos for its domain entities:

![Cosmos Object Model](./media/pm-cosmos-object-model.png)

Campaigns are stored fully in the `Campaign Container` and partially in the `Meta Container`. Since the partition key is set as `Campaign ID` in the `Campaign Container`, the need for the `Meta Container` becomes obvious which is to search for campaigns while avoiding cross-partition queries.

The `Campaign Container` also stores `Pledges` and `Donors` using the Campaign ID as the partitiion key. This way, all the campaign related items are stored in the same partition. 

Since the `Campaign Container` stores non-homegenous items (Campaigns, Pledges and Donors), there is a need to add a discriminating field to allow for quick searches.

The object model relies on de-normalization to allow for quick queries. For example, campaigns contain institution names. While de-normalization is great for querying, it does add an additinal complexity which is to update campaigns when institution names change, for example. 


