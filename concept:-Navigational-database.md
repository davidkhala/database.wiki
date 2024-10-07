
# Hierarchical Database
- Only allow each child to have one parent
- same tree structure like file system

## Vendor
[CA IDMS](https://github.com/davidkhala/database/wiki/CA-IDMS)

### Cullinet

### IBM IMS


### Oracle CODASYL DBMS
[Introduction](https://www.oracle.com/technetwork/database/database-technologies/rdb/dbms-131998.pdf)

Partner
- [Connx DB adapter](https://www.connx-net.com/wp-content/uploads/2020/03/2018-10-corporate-fs-connx-codasyl-dbms-web.pdf)




# Network Database
The network database model was a progression from the [hierarchical database](https://mariadb.com/kb/en/understanding-the-hierarchical-database-model/).
- This model allows each child to have multiple parents
![image](https://github.com/davidkhala/databases/assets/7227589/9ad0a9d8-b297-454a-8d7a-3dc80fb9b2d0)

Cons
- Difficult to implement and maintain
- Although more flexible than the hierarchical model, it still has flexibility problems after data is populated
- The programmer still has to understand the data structure well in order to make the model efficient.

Implementation vendors
- Integrated Data Store (IDS)
- Integrated Database Management System(IDMS)
- Raima Database Manager

# Graph database
![image](https://github.com/davidkhala/databases/assets/7227589/d10fa773-77e9-4b7b-8055-6f28521d1f03)
## Graph Query Language
[Ref](https://ts2.space/en/a-deep-dive-into-graph-query-languages-cypher-gremlin-and-sparql/)
### Cypher
- Developed by Neo4j
- Expressive syntax that closely resembles natural language makes it easy to read
- Providers
  - SAP HANA Graph
  - RedisGraph

### Apache Gremlin
- Imperative
- More powerful and flexible than Cypher
- Often compared to SQL in terms of its expressiveness and versatility
- Providers
  - Amazon Neptune
  - Azure Cosmos DB
  - JanusGraph.
  - Gremlin-server
### SPARQL

- a declarative graph query language
- developed by the World Wide Web Consortium (W3C) as a standard for querying RDF (Resource Description Framework) data. 
  - RDF is a data model that is used to represent information on the web
- particularly well-suited for querying linked data and semantic web applications. 
- Providers: RDF stores
  - Virtuoso
  - Stardog
  - GraphDB
  - Neo4j
  - Amazon Neptune.