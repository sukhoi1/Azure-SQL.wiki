https://docs.microsoft.com/en-us/azure/sql-database/sql-database-elastic-query-overview
https://docs.microsoft.com/en-us/azure/sql-database/sql-database-elastic-query-vertical-partitioning
* Comment on query format.

CREATE DATABASE SCOPED CREDENTIAL ExternalSqlServer
 WITH IDENTITY = 'user',
 SECRET = 'password'; 


 CREATE EXTERNAL DATA SOURCE ExternalCredName WITH
    (TYPE = RDBMS,
    LOCATION = 'serverName',
    DATABASE_NAME = 'dbName',
    CREDENTIAL = ExternalSqlServer,
);