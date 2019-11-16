https://stackoverflow.com/questions/16084350/sql-except-performance

Option 1:
> select count(distinct SRC.Id)
> from Source as SRC
> where SRC.Id not in (select distinct x.Id from Dest);

Option 2:
> select SRC.Id from Source as SRC
> except 
> select x.Id from Dest;
> -- IS ALSO SLOW

Option 3: 
* https://stackoverflow.com/questions/16084350/sql-except-performance
> select SRC.Id from Source as SRC
> except
> select x.Id from Dest
> **option (hash join, merge join)**;
