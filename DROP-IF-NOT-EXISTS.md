https://stackoverflow.com/questions/7887011/how-to-drop-a-table-if-it-exists

https://docs.microsoft.com/en-us/sql/relational-databases/system-catalog-views/sys-objects-transact-sql?redirectedfrom=MSDN&view=sql-server-2017

IF OBJECT_ID('dbo.ExternalTableName', 'ET') IS NOT NULL 
DROP EXTERNAL TABLE dbo.ExternalTableName; 