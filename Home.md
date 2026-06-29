# MarcusMedina.Fluent.Data.Sql

Fluent SQL query builder — build parameterized SQL strings in a readable, chainable API.

```bash
dotnet add package MarcusMedina.Fluent.Data.Sql
```

## Pages
- [[Getting Started]]
- [[API Reference]]

## Quick Example

```csharp
using MarcusMedina.Fluent.Data.Sql;

var sql = FluentSql
    .Select("name", "age")
    .From("users")
    .Where("age", ">", 18)
    .OrderBy("name")
    .Build();
// "SELECT name, age FROM users WHERE age > 18 ORDER BY name"
```

## Links
- [NuGet.org](https://www.nuget.org/packages/MarcusMedina.Fluent.Data.Sql/)
- [GitHub](https://github.com/MarcusMedinaPro/MarcusMedina.Fluent.Data.Sql)
