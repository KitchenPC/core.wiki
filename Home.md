# KitchenPC developer guide

KitchenPC is a .NET recipe engine for applications that need structured recipes, normalized ingredients, natural-language ingredient parsing, unit conversion, shopping-list aggregation, menus, queues, recipe search, or meal modeling.

The engine contains domain and fluent APIs; it does not prescribe a user interface. Use the database-free XML context for experiments, connect the PostgreSQL adapter for a persistent application, or implement the persistence and search interfaces for another architecture.

## Start here

1. Follow [Getting started](Getting-Started) to run KitchenPC from the sample XML snapshot.
2. Read [Contexts and configuration](Contexts-and-Configuration) before choosing `StaticContext` or `DBContext`.
3. Use [PostgreSQL and database provisioning](PostgreSQL-and-Database-Provisioning) to create a persistent sample database.
4. Explore the complete, runnable [KitchenPC Samples](https://github.com/KitchenPC/Samples).

## Feature guides

| Goal | Guide |
| --- | --- |
| Search, browse, read, rate, or create recipes | [Recipes and search](Recipes-and-Search) |
| Parse `a dozen eggs` and normalize quantities | [Ingredient parsing and units](Ingredient-Parsing-and-Units) |
| Combine recipe ingredients and typed items | [Shopping lists and aggregation](Shopping-Lists-and-Aggregation) |
| Save recipe collections for a user | [Menus and recipe queues](Menus-and-Recipe-Queues) |
| Find efficient recipe combinations for a pantry | [Recipe modeler](Recipe-Modeler) |
| Host KitchenPC in ASP.NET Core | [ASP.NET Core integration](ASP.NET-Core-Integration) |
| Reduce database startup and memory | [DBContext capability profiles](DBContext-Capability-Profiles) |
| Diagnose engine or NLP behavior | [Logging and diagnostics](Logging-and-Diagnostics) |
| Replace storage, search, identity, or NLP data | [Architecture and extension points](Architecture-and-Extension-Points) |

## Packages

- [`KitchenPC.Core`](https://www.nuget.org/packages/KitchenPC.Core) contains contexts, domain models, NLP, aggregation, categorization, the recipe modeler, and fluent APIs.
- [`KitchenPC.DB`](https://www.nuget.org/packages/KitchenPC.DB) adds the NHibernate persistence adapter and built-in relational recipe search.
- [`KitchenPC.Core.AspNetCore`](https://www.nuget.org/packages/KitchenPC.Core.AspNetCore) adds ASP.NET Core dependency-injection and request-identity integration without imposing a web-framework dependency on other applications.
- All three packages target .NET 8 and .NET 10. The maintained samples target .NET 10.
- The project uses the [MIT License](https://github.com/KitchenPC/core/blob/main/LICENSE).

This Wiki documents the current public API. The older KitchenPC blog articles are useful historical context, but their initialization, package, and framework details predate current releases.

## Reference

- [Core concepts and data model](Core-Concepts-and-Data-Model)
- [API quick reference](API-Quick-Reference)
- [Troubleshooting](Troubleshooting)
- [Build, test, and contribute](Build-Test-and-Contribute)
- [Upgrade to KitchenPC 2.0](Upgrading-to-2.0)
- [Core repository](https://github.com/KitchenPC/core)
- [Samples repository](https://github.com/KitchenPC/Samples)
- [KitchenPC website](https://www.kitchenpc.com/)
