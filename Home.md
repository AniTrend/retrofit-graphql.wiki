# Overview

## Features

- Automated peristed queries
- GraphQL fragment resolution (resolves fragment references)
- Customizable logger (allows you to add a custom logger)
- Customizable discovery plugin (allows you to define where and how to look for graphql files)

## Configuring the sample app

- Register for an api key for the client, follow this [guide](https://developer.github.com/v4/guides/forming-calls/#authenticating-with-graphql)
- After acquiring an api key put it in the follwoing directory `./app/.config/secrets.properties` with the following format: `token="YOUR_API_TOEKN_KEY_GOES_HERE"`

See **GraphQL File Uploads** if you want to test that too

### v2.x Modular Architecture

Starting with v2.x, the library has been split into composable modules. The old `:library` aggregator is deprecated but still available for backward compatibility. See the [Migration Guide](Migration-Guide) for details on upgrading your project.

**New capabilities in v2.x:**
- **Code Generation Plugin** — Replace `.graphql` files in `assets/` with build-time generated types. Apply `id("co.anitrend.retrofit.graphql.codegen")` to your project. See [Code Generation](Codegen) for the full guide.
- **Type-Safe Request Helpers** — Generated operation objects provide `.request(...)` factory methods returning `GraphQLRequest<TVariables>` with named, type-safe parameters.
- **Optional Response Models** — Enable `generateResponses` to generate kotlinx-serializable `{OperationName}Data` classes that match each operation's JSON shape, including aliases, conditionals, and abstract GraphQL types.
- **Enum Class Generation** — GraphQL enum types generate as Kotlin enum classes.
- **Scalar Mappings** — Map custom GraphQL scalars to Kotlin types via `scalars { map("DateTime", "kotlin.String") }` in the DSL.
- **Smaller Footprint** — Depend only on the modules your project needs.
- **Registry-Based Resolution** — Wire a `GraphQLDocumentRegistry` into the converter for faster query resolution without asset scanning.

## Wiki Pages

- [Getting Started](Getting-Started) — Quick start with codegen or asset-based workflows
- [Code Generation](Codegen) — Full codegen DSL reference and generated output guide
- [Switching to Codegen](Codegen-Migration) — Migrate from asset-based to codegen workflow
- [Migration Guide](Migration-Guide) — Migrating from `:library` to modular dependencies
- [GraphQL File Uploads](GraphQL-File-Uploads) — Multipart upload patterns
- [Persisted Queries](Persisted-Queries) — Automatic Persisted Queries (APQ) setup
