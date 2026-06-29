# API Reference

Namespace: `MarcusMedina.Fluent.Data.Sql`

## `FluentSql` — entry points

| Method | Returns | Description |
|--------|---------|-------------|
| `Select(params string[] columns)` | `SelectBuilder` | Start a SELECT query |
| `Insert(string table)` | `InsertBuilder` | Start an INSERT query |
| `Update(string table)` | `UpdateBuilder` | Start an UPDATE query |
| `Delete(string table)` | `DeleteBuilder` | Start a DELETE query |

## `SelectBuilder`

| Method | Description |
|--------|-------------|
| `.From(string table)` | Set the FROM table |
| `.Where(col, op, val)` | Add WHERE condition |
| `.And(col, op, val)` | Add AND condition |
| `.Or(col, op, val)` | Add OR condition |
| `.OrderBy(col, descending?)` | Add ORDER BY |
| `.Limit(n)` | Add LIMIT |
| `.Build()` | Return the SQL string |

## `InsertBuilder`

| Method | Description |
|--------|-------------|
| `.Value(column, value)` | Add a column-value pair |
| `.Build()` | Return the INSERT SQL string |

## `UpdateBuilder`

| Method | Description |
|--------|-------------|
| `.Set(column, value)` | Set a column value |
| `.Where(col, op, val)` | Restrict update scope |
| `.Build()` | Return the UPDATE SQL string |

## `DeleteBuilder`

| Method | Description |
|--------|-------------|
| `.Where(col, op, val)` | Restrict delete scope |
| `.Build()` | Return the DELETE SQL string |

> All `.Build()` calls return a plain `string`. Execute it with your preferred database driver.
