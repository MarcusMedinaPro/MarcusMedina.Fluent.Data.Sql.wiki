# Getting Started

## Install

```bash
dotnet add package MarcusMedina.Fluent.Data.Sql
```

Requires .NET 10+

## Basic SELECT

```csharp
using MarcusMedina.Fluent.Data.Sql;

var sql = FluentSql
    .Select("id", "name", "email")
    .From("customers")
    .Build();
// SELECT id, name, email FROM customers
```

## With WHERE and ORDER

```csharp
var sql = FluentSql
    .Select("*")
    .From("orders")
    .Where("status", "=", "pending")
    .And("total", ">", 100)
    .OrderBy("created_at", descending: true)
    .Build();
```

## INSERT

```csharp
var sql = FluentSql
    .Insert("users")
    .Value("name", "Anna")
    .Value("age", 25)
    .Build();
// INSERT INTO users (name, age) VALUES ('Anna', 25)
```

## UPDATE

```csharp
var sql = FluentSql
    .Update("users")
    .Set("email", "new@example.com")
    .Where("id", "=", 42)
    .Build();
```

## DELETE

```csharp
var sql = FluentSql
    .Delete("sessions")
    .Where("expired", "=", true)
    .Build();
```
