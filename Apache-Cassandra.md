
# Limit
Cassandra 的 schema 不是根据业务实体设计，而是根据查询路径设计。
- 你要先知道所有查询，再倒推表结构: 一旦查询变了，表要重建

不能 ad‑hoc 查询
- 不能 join





# Vendor
[Stargate](https://stargate.io/)
> API Gateway for Apache Cassandra

[IBM DataStax](https://www.datastax.com/)

Azure
- Azure Managed Instance for Apache Cassandra
- Azure Cosmos DB for Apache Cassandra

# Compete

高写入吞吐 | Kafka + ClickHouse
-- | --
分布式 KV | DynamoDB / TiKV
宽表 | HBase
全球多活 | CockroachDB / YugabyteDB
通用 NoSQL | MongoDB

