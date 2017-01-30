## What is Trestel.SqlQueryAnalyzer

_Trestel.SqlQueryAnalyzer_ is SQL query analyzer built on .NET compiler platform (Roslyn). Aim of this analyzer is to check raw SQL queries in C# code for syntactic correctness and validating that all referenced objects exist in database. Analyzer also checks that all required input parameters are supplied and are of correct type and that expected output matches one defined in code. While this analyzer is functionally far from F# [FSharp.Data.SqlClient](http://fsprojects.github.io/FSharp.Data.SqlClient/) type provider, which was an inspiration, it is functionally better than [TSqlAnalyezr](https://www.nuget.org/packages/TSqlAnalyzer/0.0.1-alpha3), which provides only syntactic parsing of raw queries.

## How does it work

Analyzer uses support library _Trestel.Database_ which is installed with the NuGet package as analyzer. You first define database hint for assembly, class or method with design time connection string:
```C#
using Trestel.Database.Design;

[assembly: DatabaseHint(@"Data Source=.\SQL2016;Initial Catalog=AdventureWorks2014;Integrated Security=True;")]
```

This attribute has [ConditionalAttribute](https://msdn.microsoft.com/en-us/library/system.diagnostics.conditionalattribute(v=vs.110).aspx) applied, and will not be present in assembly. This way you can have design time connection string defined in source code without explicit conditional compilation regions.

Then you wrap raw SQL query into _SQL.From_ static function:
```C#
var query = SQL.From("SELECT BusinessEntityID, Title, FirstName, MiddleName, LastName, ModifiedDate FROM Person.Person");
```

Function returns the same string as is received by argument and its only aim is to provide marker for analyzer. Analyzer searches for those functions and analyzes only SQL queries which are given as argument to this function. This way you explicitly define which statements you want to analyze.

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

This way analyzer will check that there are correct number of parameters with correct type and that columns returned by query match those defined in code.

## Features and limitations

## Future plans
