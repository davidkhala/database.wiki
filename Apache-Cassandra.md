tags: OLTP, 存算绑定

# Limit
Denormalization
- like BigQuery
- Cassandra 的 schema 不是根据业务实体设计，而是根据查询路径设计。
- No join




# Vendor
[Stargate](https://stargate.io/)
> API Gateway for Apache Cassandra

[IBM DataStax](https://www.datastax.com/)

Azure
- Azure Managed Instance for Apache Cassandra
- Azure Cosmos DB for Apache Cassandra

Amazon Keyspaces: Cassandra‑compatible but not Cassandra
- 底层是DynamoDB-like 分布式存储，不是LSM Tree
- 缺失功能：自定义 compaction、二级索引、UDF。Cassandra 4.x

# Compete

需求 | 方案
-- | --
高写入吞吐 | Kafka + ClickHouse
分布式 KV | DynamoDB / TiKV
宽表 | HBase
全球多活 | CockroachDB / YugabyteDB
通用 NoSQL | MongoDB

