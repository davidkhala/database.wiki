https://docs.snowflake.com/en/developer-guide/stored-procedures-vs-udfs
# Stored Procedure
Generally to perform administrative operations by executing SQL statements.(DDL or DML)

# User-defined function (UDF)
Calculate and return a value. 
- A function always returns a value explicitly by specifying an expression.
- Can be called as part of a SQL statement
- Your output needs to include a value for every input row or every group. e.g. `SELECT MyFunction(col1) FROM table1;`

