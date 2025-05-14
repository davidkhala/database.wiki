# ConnectionLess
[Challenge of Serverless: Database Connections](https://upstash.com/blog/serverless-database-connections)

> For example, with PlanetScale/Supabase/Fauna, you can consider them "connectionless" - connecting pooling isn't an issue, as database queries are made over HTTP! They provide a database as an API. -- [A planetscale community discussion](https://github.com/planetscale/discussion/discussions/535#discussioncomment-6981422)


The data revolution along with serverless app revolution, is **ConnectionLess**
- aka. Data API


# Providers
- [PlanetScale](https://github.com/davidkhala/database/wiki/PlanetScale)
  - > The main advantage of our [database-js](https://github.com/planetscale/database-js) driver is that it can be used in serverless environments that don't allow traditional database connections.
- [Supabase](https://github.com/davidkhala/database/wiki/Supabase)
- [NeonDB](https://github.com/davidkhala/database/wiki/Neon)
- [Deprecated: MongoDB Atlas Data API](https://github.com/davidkhala/database/wiki/Mongo#deprecated-data-api)
- Azure Cosmos
  - https://learn.microsoft.com/en-us/rest/api/cosmos-db/cosmosdb-resource-uri-syntax-for-rest
  - https://learn.microsoft.com/en-us/javascript/api/overview/azure/cosmos-readme?view=azure-node-latest
- [upstash](https://github.com/davidkhala/database/wiki/upstash)


Add-ons
- [A list of software that turns your database into a REST/GraphQL API](https://github.com/dbohdan/automatic-api)
- ~[serverless-mysql](https://github.com/jeremydaly/serverless-mysql)~
  - It still requires you to call `await mysql.end()` to release connection
  - `client-side solution`: unexpected termination of client still leave server-side zombie connection.
- [RESTHeart](https://github.com/SoftInstigate/restheart)
  - a Java backend server that provides REST, GraphQL, and WebSocket APIs
  - only support MongoDB as data storage.

# Common solution practice
2 tiers connection limit 
- When a database reaches the soft-limit we start to terminate the idle connections. We continue to accept new connection requests until the hard-limit is reached. If the database reaches the hard limit then we start rejecting new connections.
- Similar to AWS Lambda approach
