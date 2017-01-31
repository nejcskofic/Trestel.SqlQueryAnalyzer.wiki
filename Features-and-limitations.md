## Features

Analyzer performs following checks:
- Syntactic correctness of SQL query
- Semantic correctness (all referenced objects exist)
- That all expected parameters are supplied and are of correct type
- That all expected columns in result set are supplied by query and are of correct type

## Limitations

This is work in progress. As such some features are partially done or missing entirely. Described below are some limitations of this analyzer:
- Works only with SQL Server 2012 and up or Azure SQL Database. Analyzer uses two functions/procedures for parsing, validating and supplying required information about raw query which are only present in those versions. Those are [sys.dm_exec_describe_first_result_set](https://msdn.microsoft.com/en-us/library/ff878258.aspx) and [sp_describe_undeclared_parameters](https://msdn.microsoft.com/en-us/library/ff878260.aspx).
- Raw query as argument to _SQL.From_ must be string literal. This means that you cannot pass variable which will at runtime contain SQL query to this function. Since analyzer works at design time on source code, it must see query as it is. This also means that you cannot check dynamically constructed query (for example with branches where you append additional where conditions to SQL query string).
- Currently parameter checks are implemented only for [Dapper](https://github.com/StackExchange/dapper-dot-net). Since there are different ways how to pass parameters to function depending on (micro) ORM or data access provider, each such provider must have it's own analyzer. Check out [[Future plans|Future-plans]] for roadmap regarding other providers.
- Analyzer expects method to have generic signature with one type parameter for result set check. This parameter is then taken for expected type of SQL query. If method is not generic with single parameter, result set analysis will not be performed.
- Any custom mappings that might be defined in code (for example, by using Dapper.SqlMapper.AddTypeMap(System.Type, System.Data.DbType) or Dapper.SqlMapper.AddTypeHandler(System.Type, Dapper.SqlMapper.ITypeHandler) will not be picked up and analyser might report incorrect diagnostics. Analyzer assumes default mappings between types.