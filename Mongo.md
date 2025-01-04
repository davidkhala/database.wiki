keywords: NoSQL, Developer Data Platform

> MongoDB allows developers to think of their data similarly to how they structure their code

Atomicity
- writing and reading with a single document is an atomic operation natively
- transactions are only needed for multi-document updates that must be atomic
# Compared to 

## RDBMS
Compatibility
- [SQL to MongoDB Concept Mapping](https://docs.mongodb.com/manual/reference/sql-comparison/)
  - Query API as alternative for SQL
- JSON Relational Duality by BI Connector
- [SQL to Aggregation Mapping](https://docs.mongodb.com/manual/reference/sql-aggregation-comparison/)


Compete
- [benchmark:PostgreSQL vs. MongoDB for GenAI workload](https://thenewstack.io/benchmarking-postgresql-vs-mongodb-for-genai/)

Migrate 
- [Tool](https://www.mongodb.com/zh-cn/docs/relational-migrator/)
  - source:  Oracle, SQL Server, MySQL, PostgreSQL or Sybase ASE
## NoSQL
- [compatible DB in cloud](https://www.mongodb.com/resources/compare/compare-documentdb-cosmosdb)
- [AWS Dynamo](https://www.mongodb.com/resources/compare/mongodb-dynamodb)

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
- Since June 2016

Unique features compared to license
- Atlas Search
- Atlas Data Lake
- Atlas Online Archive


# Compatible vendors
## Singlestore

## Azure

# History
- multi-document ACID transactions introduced in MongoDB 4.0

# Key concerns
Easy to build with no training and get wrong
- Issue can arise too late!
- Performance impact

DBAs should be trained and certified
- Unless using Atlas

