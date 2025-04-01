
# History
Couchbase (originally called `Membase`) was formed in 2011 by merging its high-performance key-value store with CouchDB's indexing and querying capabilities.
- **Fork**: Over time, Couchbase diverged significantly from Apache CouchDB

[Link to CouchDB wiki](https://github.com/davidkhala/database/wiki/Couchdb)


# Capalla: DBaaS
On [Azure Marketplace](https://azuremarketplace.microsoft.com/en-us/marketplace/apps/couchbase.couchbase_capella_dbaas?tab=Overview)
 

## Free Tier
[Announcement: September 9, 2024](https://www.couchbase.com/blog/free-tier-capella-dev-available/)
- After a certain amount of time of inactivity, the cluster will be paused and you will receive a communication. 
- You can come in and reactivate the cluster at any point. This might take a few minutes.
- The cluster will be deleted if there is extended period of inactivity (30 days), and of course, you can can create another free tier cluster at any point


## Migrate

### [From MongoDB](https://www.couchbase.com/blog/migrate-from-mongodb-to-couchbase/)
cli `cbmigrate`
- [Source in Github](https://github.com/couchbaselabs/cbmigrate/blob/main/cmd/mongo/README.md)

Limit
- Date and decimal types in MongoDB are converted to strings in Couchbase.
  - Date string is in RFC3339 format.
- wildcard and indexes with collation are currently not supported.?
- Compound index involving arrays and objects require specific syntax adaptations.
- When migrating data from MongoDB time series collections, `cbmigrate` imports data based on the output of the find method. 
  - This means the data is imported in its raw form, rather than the optimized bucket format MongoDB uses internally for performance.
