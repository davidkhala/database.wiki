[In fact, the genesis of Trino, formerly known as Presto, came about due to these slow Hive query conditions at Facebook back in 2012.](https://trino.io/blog/2020/10/20/intro-to-hive-connector.html)

Trino reuses all of these components (storage, metastore, data organization specification) in Hive architecture except for the runtime.

This is the same approach most compute engines take when dealing with data in object stores, specifically, Trino, Spark, Drill, and Impala

![image](https://user-images.githubusercontent.com/7227589/204124866-5acc62c0-406d-4c6e-9111-183386e06bca.png)



