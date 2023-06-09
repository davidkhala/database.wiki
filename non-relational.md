# Hierarchical Database
- Only allow each child to have one parent
- same tree structure like file system
## Network Database
The network database model was a progression from the [hierarchical database](https://mariadb.com/kb/en/understanding-the-hierarchical-database-model/).
- This model allows each child to have multiple parents
- ?Allows each record to be related to multiple primary records (parents) and multiple secondary records (child).
![image](https://github.com/davidkhala/databases/assets/7227589/9ad0a9d8-b297-454a-8d7a-3dc80fb9b2d0)

Cons
- Difficult to implement and maintain
- Although more flexible than the hierarchical model, it still has flexibility problems after data is populated
- The programmer still has to understand the data structure well in order to make the model efficient.

Implementation vendors
- Integrated Data Store (IDS)
- Integrated Database Management System(IDMS)
- Raima Database Manager

## Graph database
![image](https://github.com/davidkhala/databases/assets/7227589/d10fa773-77e9-4b7b-8055-6f28521d1f03)
