## How to use it

Analyzer uses support library _Trestel.Database_ which is installed with the same NuGet package as analyzer. You first define database hint attribute for assembly, class or method with design time connection string:
```C#
using Trestel.Database.Design;

[assembly: DatabaseHint(@"Data Source=.\SQL2016;Initial Catalog=AdventureWorks2014;Integrated Security=True;")]
```

This attribute has [ConditionalAttribute](https://msdn.microsoft.com/en-us/library/system.diagnostics.conditionalattribute(v=vs.110).aspx) applied, and will not be present in built assembly. This way you can have design time connection string defined in source code without explicit conditional compilation regions.

Then you wrap raw SQL query into _SQL.From_ static function:
```C#
var query = SQL.From("SELECT BusinessEntityID, Title, FirstName, MiddleName, LastName, ModifiedDate FROM Person.Person");
```

Function returns the same string as is received by argument and its only aim is to provide marker method for analyzer. Analyzer searches for those functions and analyzes only SQL queries which are given as argument to this function. This way you explicitly define which statements are subject to analysis.

If _SQL.From_ is not argument to another function/method then analyzer checks only syntactic correctness and object references in query. If you want to perform parameter and result set check, _SQL.From_ must wrap query used as parameter to function/method:
```C#
using (var connection = new SqlConnection("<runtime connection string>"))
{
    var name = connection.ExecuteScalar<string>(
      Sql.From("SELECT FirstName FROM Person.Person WHERE BusinessEntityID = @p1"), 
      new { p1 = 1 });
    Console.WriteLine(name);
}
```

Example above uses [Dapper](https://github.com/StackExchange/dapper-dot-net) to execute scalar. Since _SQL.From_ with sql statement is argument to method _ExecuteScalar_, analyzer will check that there is parameter with name _p1_ of type _int_ present in _param_ argument. Since there is anonymous class for _param_ parameter with _p1_ property of type int, there will be no diagnostic reported. Analyzer will also check that we are mapping to either string type, since there is only one column of type string or to class which has _FirstName_ writable property of type string defined. No diagnostic will be raised in above case, since we are correctly mapping to string type.