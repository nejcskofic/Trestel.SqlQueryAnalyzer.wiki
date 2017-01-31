Analyzer will first find all invocations of _SQL.From_ function and will then attempt to extract raw query from argument. If argument is not string literal, analysis will fail and error will be reported. Then analyzer will check if _SQL.From_ method is used as argument to another function/method. In this case it will try to find call site analyzer which supports this method. Currently there are two call site analyzers implemented:
- Analyzer for _Dapper_ methods which can parse parameter information from code and expected result set from generic argument
- Generic analyzer which will only parse expected result from generic methods. Non generic methods are not processed.

In any case raw query is then analyzed with the use of following functions/procedures:
- [sys.dm_exec_describe_first_result_set](https://msdn.microsoft.com/en-us/library/ff878258.aspx) for syntactic correctness, object references usage and for expected result set
- [sp_describe_undeclared_parameters](https://msdn.microsoft.com/en-us/library/ff878260.aspx) for expected parameters

Both functions/procedures are available from SQL Server 2012 onward and on Azure SQL Database. This means that analyzer will not work with SQL Server 2008 or older and with other databases.

After analyzer has both call site information and query information it will try to match parameters and result set metadata. If there are any failures, diagnostic is reported.