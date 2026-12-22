# [![Artisan.Orm Logo](https://raw.githubusercontent.com/lobodava/artisan-orm/master/Logo.png)](https://www.nuget.org/packages/Artisan.ORM) Artisan.ORM

Artisan.ORM is an ADO.NET micro-ORM for SQL Server. It targets .NET Standard 2.1, .NET 8 and .NET 10.

## Install Artisan.ORM 4.1.0

```sh
dotnet add package Artisan.ORM --version 4.1.0
```

[NuGet package](https://www.nuget.org/packages/Artisan.ORM/4.1.0) · [Release notes](https://github.com/lobodava/artisan-orm/releases/tag/v4.1.0) · [Getting started](https://github.com/lobodava/artisan-orm/wiki/Getting-Started)

For .NET Framework and older .NET Core applications that require .NET Standard 2.0, use the 2.x package line.

## What's new in 4.1.0

Version 4.1.0 adds compile-time mapper checks, corrects read projections and cancellation,
clarifies transaction ownership, isolates mapping and parameter caches, and fixes parameter
normalization and graph helper edge cases. The optional DataReply protocol remains available.
Typed `SqlParam` factories mirror the existing `Add*Param` helpers for compact repository calls,
including OUTPUT/RETURN parameters and nullable TVPs. See the [SqlParam guide](https://github.com/lobodava/artisan-orm/wiki/SqlParam).
See the [4.1.0 migration guide](https://github.com/lobodava/artisan-orm/wiki/Whats-New-in-v4.1) and [changelog](https://github.com/lobodava/artisan-orm/blob/master/CHANGELOG.md) for compatibility details.

The repository includes a [Claude Code skill](https://github.com/lobodava/artisan-orm/blob/master/.claude/skills/artisan-orm/SKILL.md) for working
with the library. Sample SQL corrections require explicit deployment; installing the package
never updates a database. Release verification and publication steps are in
[the release checklist](https://github.com/lobodava/artisan-orm/blob/master/docs/releasing.md).

## What's new in 4.0

- **Multi-target**: `netstandard2.1`, `net8.0`, `net10.0`.
- **`BulkCopy` / `BulkCopyAs`** — high-throughput inserts via `SqlBulkCopy`, fed by `MapperFor` mappers.
- **`ReadToLists`** — read two, three or four result sets into a tuple of strongly typed lists in one call.
- **`ReadToAsyncEnumerable<T>` / `ReadAsAsyncEnumerable<T>`** — `IAsyncEnumerable<T>` streaming.
- **`MergeJoin`** — in-memory master/detail/sub-detail joining without ORM-level SQL joins.
- **`RunInTransaction` / `RunInTransactionAsync`** — autocommit-on-return transaction wrappers.
- **Nullable Reference Types** across the whole public API.
- **SourceLink + symbols (.snupkg)** — step-into debugging from any IDE.

See [CHANGELOG.md](https://github.com/lobodava/artisan-orm/blob/master/CHANGELOG.md) for the full list.

## Design articles

The original goal was to save an object graph in one trip to the database.

* one command on the client,
* one request to the application server,
* one access to the database.

Thus the method of [How to Save an Object Graph in Master-Detail Relationship with One Stored Procedure](https://github.com/lobodava/artisan-orm/blob/master/articles/01-object-graph-saving.md) was found.

Then there was a desire of more control over Object-Relational Mapping, better performance and ADO.NET code reduction.

Thus a set of extensions to ADO.NET methods turned into a separate project. Here is a story about [Artisan.Orm or How To Reinvent the Wheel](https://github.com/lobodava/artisan-orm/blob/master/articles/02-artisan-orm.md).

Finally the *object graph saving method* required a new approach to transmitting more details about exceptional cases. [The Artisan Way of Data Reply](https://github.com/lobodava/artisan-orm/blob/master/articles/03-data-reply.md) became such an answer.

For hierarchical data — folder trees, organisation charts and the like — the Id-ParentId model can be combined with SQL Server's `hierarchyid` for the best of both worlds. See [Combination of Id-ParentId and HierarchyId Approaches to Hierarchical Data](https://github.com/lobodava/artisan-orm/blob/master/articles/04-hierarchyid-combination.md).

> Note: the four articles above were originally published on [CodeProject](https://www.codeproject.com/) between 2016 and 2021. CodeProject went read-only in late 2024; the articles have been re-published in [`articles/`](https://github.com/lobodava/artisan-orm/tree/master/articles) under [CC-BY-SA-4.0](https://github.com/lobodava/artisan-orm/blob/master/articles/LICENSE).

## What to read for better understanding

### Compile-time mapper validation

The package includes a Roslyn analyzer that checks `MapperFor` registrations, required methods,
delegate-compatible signatures, duplicate registrations, and calls that need a registered mapper.
Diagnostics are errors by default and run automatically during `dotnet build` with a normal
`PackageReference`. Runtime mapping and reflection checks remain in place.

The analyzer requires Roslyn 4.8 or later (for example, .NET SDK 8.0.100+). Messages are in English,
with resources ready for additional translations. See [analyzer rules and configuration](https://github.com/lobodava/artisan-orm/blob/master/docs/analyzers.md),
including exceptions for inline mappers, `As` methods, and runtime-only mapper assemblies.

### Wiki and examples

Full information about Artisan.ORM is available in [documentation Wiki](https://github.com/lobodava/artisan-orm/wiki). 

The most interesting articles from Wiki are:

* [What's New in 4.1.0](https://github.com/lobodava/artisan-orm/wiki/Whats-New-in-v4.1)
* [What's New in v4](https://github.com/lobodava/artisan-orm/wiki/Whats-New-in-v4)
* [The Sample](https://github.com/lobodava/artisan-orm/wiki/The-Sample)
* [Getting Started](https://github.com/lobodava/artisan-orm/wiki/Getting-Started)
* [Read Methods Understanding](https://github.com/lobodava/artisan-orm/wiki/Read-Methods-Understanding)
* [Mappers](https://github.com/lobodava/artisan-orm/wiki/Mappers)
* [cmd.AddTableParam](https://github.com/lobodava/artisan-orm/wiki/cmd.AddTableParam)
* [BulkCopy](https://github.com/lobodava/artisan-orm/wiki/BulkCopy)
* [MergeJoin](https://github.com/lobodava/artisan-orm/wiki/MergeJoin)
* [Streaming with IAsyncEnumerable](https://github.com/lobodava/artisan-orm/wiki/Streaming-Async-Enumerable)
* [Code Generation](https://github.com/lobodava/artisan-orm/wiki/Code-Generation)


## Some propositions, statements and additional information

Artisan.ORM was created to meet the following requirements:
* interactions with database should mostly be made through *stored procedures*;
* all calls to database should be encapsulated into *repository methods*;
* a *repository method* should be able to read or save a *complex object graph* with one *stored procedure*;
* it should work with the highest possible performance, even at the expense of the convenience and development time.

Artisan.ORM provides the following tools for these tasks.

* Row-by-row reads with `SqlDataReader`
* Synchronous and asynchronous extensions to [SqlCommand](https://github.com/lobodava/artisan-orm/wiki/SqlCommand-Extensions) and [SqlDataReader](https://github.com/lobodava/artisan-orm/wiki/SqlDataReader-Extentions)
* Static [mappers](https://github.com/lobodava/artisan-orm/wiki/Mappers) with compile-time validation
* [User-defined table types](https://github.com/lobodava/artisan-orm/wiki/User-Defined-Table-Types) for passing rows to stored procedures
* [Negative IDs](https://github.com/lobodava/artisan-orm/blob/master/Artisan.Orm/NegativeIdentity.cs) for new entities
* [Stored procedure examples](https://github.com/lobodava/artisan-orm/wiki/Negative-identities-and-object-graph-saving) for reading and saving object graphs

More examples of the Artisan.ORM usage are available in the [Tests](https://github.com/lobodava/artisan-orm/tree/master/Tests) and [Database](https://github.com/lobodava/artisan-orm/tree/master/Database) projects.
