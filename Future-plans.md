I will continue to add features and enhancements to analyzer. Some short term goals:
- Complete [Dapper](https://github.com/StackExchange/dapper-dot-net) support
 - Implement analysis for list support feature of Dapper
 - Implement analysis for multi mapping
- Add some other call site analyzers. Most likely:
 - EntityFramework 6
 - EntityFramework Core

Eventually I will also try to figure out, how to provide similar functionality for other databases apart from SQL Server. As far as I know, there is nothing similar to functions that analyzer is currently using. I am aware of only two options:
- Write SQL parser and load database model into analyzer to check for syntactic and semantic correctness. Complicated by the number of SQL dialects, not to mention real problem of extracting expected parameters and query result set metadata. Probably would not work except for simple queries.
- Execute query against database inside transaction and rollback. Catch any errors and report them. While this could be relatively straightforward, it will have multiple other problems, such as potentially slow execution and incomplete diagnostics since errors do not provide all required information.

I also think that it would make sense to implement code fix providers for some specific diagnostics. This way developer could quickly correct code to conform to specified query.

Ultimately I would like to have tools which would enable me to write raw SQL queries in C# code with intellisense enables, so I can discover database objects right inside C# source file and that if something changes in database, compiler will complain so I can discover errors and correct them. This way we could remove those pesky ORM and runtime query generation if we don't need ORM functionality and still have great development experience. This analyzer tries to solve compile time errors part, for intellisense there would have to be VS extension. Maybe one day I will throw myself into this as well. 