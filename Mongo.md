keywords: NoSQL, Developer Data Platform

> MongoDB allows developers to think of their data similarly to how they structure their code

Atomicity
- writing and reading with a single document is an atomic operation natively
- transactions are only needed for multi-document updates that must be atomic
- [white paper](https://cdn.bfldr.com/2URK6TO/at/79kbxqr6rmp96cvgx3vnhqc/ljybtwsye0gzyeq9z-Embedding-GenAI-with-MongoDB.pdf)
Uses GridFS to store larger assets natively

AI integrations
- > MongoDB integrates with popular AI frameworks like TensorFlow and PyTorch
- No built-in LLM integration like Oracle
  - It only provides [vector search in Atlas](https://www.mongodb.com/products/platform/atlas-vector-search)

![image](https://github.com/user-attachments/assets/1adbcbbc-c2c0-4152-9251-1214c162d82f)

# Compared to 

## RDBMS
Compatibility
- [SQL to MongoDB Concept Mapping](https://docs.mongodb.com/manual/reference/sql-comparison/)
- JSON Relational Duality by BI Connector
- [SQL to Aggregation Mapping](https://docs.mongodb.com/manual/reference/sql-aggregation-comparison/)


Compete
- [benchmark:PostgreSQL vs. MongoDB for GenAI workload](https://thenewstack.io/benchmarking-postgresql-vs-mongodb-for-genai/)

Migrate 
- [Tool](https://www.mongodb.com/zh-cn/docs/relational-migrator/)
  - source:  Oracle, SQL Server, MySQL, PostgreSQL or Sybase ASE
  - Released at [Jun 22, 2023](https://www.mongodb.com/zh-cn/docs/relational-migrator/release-notes/#1.1.2-changelog)
## NoSQL
- [compatible DB in cloud](https://www.mongodb.com/resources/compare/compare-documentdb-cosmosdb)
- [AWS Dynamo](https://www.mongodb.com/resources/compare/mongodb-dynamodb)
- Singlestore
- [CouchBase](https://github.com/davidkhala/database/wiki/CouchBase)
- [Couchdb](https://github.com/davidkhala/database/wiki/Couchdb)
## Time Series
Compatibility
> MongoDB offers sharding, columnar compression, densification, deletes, and gap-filling for time series collections.

# Products



## Enterprise Advanced (License)

## Compass
- Work like mysql workbench, including
  - Mongosh
  - Aggregation Builder
  - **Visual explain Plans**

## Atlas
- Managed Mongo DB cluster in multi-cloud(aws,azure,gcp)
- The HTAP platform
![image](https://github.com/user-attachments/assets/df3db7d9-7c2b-4cb1-a18b-9c816fb39e7c)

Unique features compared to license
- Atlas Search
- Atlas Data Lake
- Atlas Online Archive
- Atlas Vector Search
  - [playbook](https://www.mongodb.com/developer/products/atlas/semantic-search-mongodb-atlas-vector-search/)
- Atlas Stream processing
  - GA in [May 2, 2024](https://www.mongodb.com/blog/post/introducing-atlas-stream-processing-simplifying-path-reactive-responsive-even-driven-apps)

### Voyage AI
connect 
- [REST API](https://www.mongodb.com/docs/api/doc/atlas-embedding-and-reranking-api/)
- [python sdk](https://www.mongodb.com/docs/voyageai/api-and-clients/?client-curl-default=curl#python-client)



### [Atlas Data Federation](https://www.mongodb.com/products/platform/atlas-data-federation)
> Query, transform, and aggregate data from multiple MongoDB Atlas databases and cloud object storage

#### [Atlas SQL Interface](https://www.mongodb.com/products/platform/atlas-sql-interface)
> Atlas SQL Interface only supports read operations.
> You cannot write data to your Atlas cluster with the Atlas SQL Interface.
- Enabled by having a Data Federation instance


### Deprecated: Data API
[announcement](https://www.mongodb.com/blog/post/atlas-data-api-generally-available-connectionless-data-access-over-https)
> As of September 2024, Atlas Data API and HTTPS Endpoints are deprecated
- It will be removed on September 30, 2025.
### Deprecated: Atlas Device SDK
> As of September 2024, Atlas Device SDKs are deprecated. 
- Atlas Device SDKs will be removed on September 30, 2025.
- It is made up of on-device database (Realm) and Atlas Device Sync
  - Realm will continue to exist as an open source project
  - Community Branches
    - [C++](https://github.com/realm/realm-cpp/tree/community)
    - [Flutter](https://github.com/realm/realm-dart/tree/community)
    - [Kotlin](https://github.com/realm/realm-kotlin/tree/community)
    - [.NET](https://github.com/realm/realm-dotnet/tree/community)
    - [JavaScript](https://github.com/realm/realm-js/tree/community)
    - [Swift](https://github.com/realm/realm-swift/tree/community)

#### Realm

[MongoDB Realm is a mobile database solution](https://www.geeksforgeeks.org/realm-sync-and-local-cohabitation-in-mongodb/)

#### Deprecated: Atlas Device Sync
entry point for [App Services Authentication and User Management](https://www.mongodb.com/docs/atlas/app-services/users/#std-label-users-and-authentication)

Results of deprecation
- Authentication Triggers will no longer be executed when user events (for example: login or create) occur.
- App Services Wire Protocol is also deprecated alongside the Realm SDKs.
- Data Access Permissions (Rules and Roles)

[Alternative Solutions](https://www.mongodb.com/docs/atlas/app-services/sync/device-sync-deprecation/)



# History
- The company was established in 2007 by former executives and engineers from DoubleClick, which Google acquired and now uses as the backbone of its advertising products
- In summer of 2016, MongoDB Atlas was announced
- multi-document ACID transactions introduced in MongoDB 4.0

# Key concerns
Easy to build with no training and get wrong
- Issue can arise too late!
- Performance impact

DBAs should be trained and certified
- Unless using Atlas

# Partner works


migration
- Integrated Business Planning(IBP) with tooling for community: DynamoDB, Marklogic, CosmosDB, Cassandra to Atlas
- [modernize towards Atlas](https://www.mongodb.com/solutions/use-cases/modernize)
  - [Briefing video](https://learn.mongodb.com/learn/course/si-architect-mongodb-use-cases/main/mongodb-use-cases?client=partners&page=3)
  - certified partner program: [Tata](https://www.mongodb.com/company/partners/tcs), [ACN](https://www.mongodb.com/company/partners/accenture), [infosys](https://www.mongodb.com/company/partners/infosys) and [capgemini](https://www.mongodb.com/company/partners/capgemini)
[Industry](https://www.mongodb.com/solutions/industries)

# Limit
> 原来数据层基于 MongoDB 设计构建的，查询问题不少 ，后面成功迁移到 Elasticsearch 平台上，服务器数据量从15台降低到3台，查询性能还大幅度提升十倍，详细可阅读笔者另一篇文章[《从 MongoDB 迁移到 ES 后，我们减少了80%的服务器》](https://developer.aliyun.com/article/762697?spm=a2c6h.12873581.0.0.16b56ec7NurHaM&groupCode=es)

