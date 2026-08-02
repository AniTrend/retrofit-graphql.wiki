# Getting Started

retrofit-graphql supports two workflows for executing GraphQL operations with Retrofit:

1. **Code Generation (backend-neutral)** — Build-time generation of operation constants, variable classes, and typed request helpers from `.graphql` files, used with `GraphQLConverterFactory` and an explicit `GraphQLTransportCodec`.
2. **Asset-Based Queries (legacy, `:compat`)** — Runtime discovery of `.graphql` files from `assets/` using `@GraphQuery` annotations through the deprecated `GraphConverter`.

This guide covers both approaches.

## Quick Start: Code Generation

### 1. Apply the plugin and add dependencies

```kotlin
plugins {
    id("co.anitrend.retrofit.graphql.codegen") version "{tag}"
}

dependencies {
    implementation("com.github.AniTrend.retrofit-graphql:runtime:{tag}")
    implementation("com.github.AniTrend.retrofit-graphql:api:{tag}")
    implementation("com.github.AniTrend.retrofit-graphql:serialization-kotlinx:{tag}") // or :serialization-gson
}
```

### 2. Configure the DSL

```kotlin
retrofitGraphQL {
    packageName.set("co.anitrend.retrofit.graphql.generated")
    schema.set(file("src/main/graphql/schema.graphql"))
    operations.from(fileTree("src/main/graphql") {
        include("**/*.graphql")
    })
    common {
        generateVariables.set(true)
        // serializationBackend is strict and used as-is: NONE stays plain (no auto-selection)
        serializationBackend.set(SerializationBackend.KOTLINX)  // or GSON or NONE
    }
    scalars {
        map("DateTime", "kotlin.String")
        map("GitObjectID", "kotlin.String")
    }
}
```

### 3. Define your `.graphql` files

Place operation files under `src/main/graphql/`:

```graphql
# src/main/graphql/queries/GetMarketPlaceApps.graphql
query GetMarketPlaceApps($first: Int, $after: String, $before: String) {
    marketplaceListings(first: $first, after: $after, before: $before) {
        edges {
            cursor
            node {
                ... MarketPlaceListingCore
            }
        }
        pageInfo {
            ... PageInfo
        }
        totalCount
    }
}
```

### 4. Wire the converter

The backend-neutral factory requires an explicit codec; there is no default backend:

```kotlin
val factory = GraphQLConverterFactory.create(
    codec = KotlinxGraphQLTransportCodec(),   // or GsonGraphQLTransportCodec()
    registry = GeneratedGraphQLRegistry,
)

val retrofit = Retrofit.Builder()
    .addConverterFactory(factory)
    .baseUrl(baseUrl)
    .build()
```

### 5. Define your Retrofit interface

Use the neutral request/response contracts:

```kotlin
interface GitHubService {
    @POST("/graphql")
    suspend fun getMarketPlaceApps(
        @Body request: GraphQLOperationRequest<GetMarketPlaceAppsVariables>,
    ): Response<GraphQLResponse<MarketPlaceListings>>
}
```

### 6. Make the request

```kotlin
val request = GetMarketPlaceApps.request(
    first = 15,
    after = cursor,
)
val response = service.getMarketPlaceApps(request)
```

The generated `.request(...)` factory returns a `GraphQLOperationRequest<GetMarketPlaceAppsVariables>` with type-safe named parameters. Nullable parameters default to `null`.

See [Code Generation](Codegen) for the full DSL reference and [Switching to Codegen](Codegen-Migration) for migrating from the asset-based workflow.

## Understanding the Generated Output

When `generateVariables = true`, the plugin generates:

| Output | Description |
|--------|-------------|
| `GeneratedGraphQLRegistry` | `GraphQLDocumentRegistry` implementation — provides document text and APQ hashes |
| Operation objects (e.g. `GetMarketPlaceApps`) | Constants: `.document`, `.name`, `.hash`; factory: `.request(...)` |
| Variable classes (e.g. `GetMarketPlaceAppsVariables`) | Data class implementing `GraphQLVariables` |
| Enum classes | GraphQL enum types as Kotlin enum classes |
| Input object classes | GraphQL input types as Kotlin data classes |

## Model Design

The model creation is up to the developer — this is where retrofit-graphql differs from Apollo. You design your own response models and the library handles the request side.

Tools to help:
- [JSON To Kotlin Class](https://plugins.jetbrains.com/plugin/9960-json-to-kotlin-class-jsontokotlinclass-) — IntelliJ plugin
- [jsonschema2pojo](http://www.jsonschema2pojo.org/) — Online tool

## GraphQLResponse (backend-neutral)

The neutral top-level response wrapper:

```kotlin
data class GraphQLResponse<T>(
    val data: GraphQLData<T> = GraphQLData.Absent,
    val errors: List<GraphQLResponseError> = emptyList(),
    val extensions: GraphQLValue.ObjectValue? = null,
)
```

`GraphQLData` distinguishes a missing `data` entry (`GraphQLData.Absent`) from an explicit `data: null` (`GraphQLData.Present(null)`). Error `message` is required and non-null, error `path` is typed (`GraphQLPathSegment.Field`/`Index`), and `extensions` are `GraphQLValue.ObjectValue` trees. Use it as your Retrofit return type with your own model as the type parameter.

## Legacy: GraphContainer / GraphError (`:compat`, deprecated)

The deprecated serializer-coupled wrappers are still available through `:compat` (or `:library`) for the legacy `GraphConverter` flow:

```kotlin
data class GraphContainer<T>(
    val data: T? = null,
    val errors: List<GraphError>? = null,
    val extensions: Map<Any, Any>? = null,
)
```

Legacy error handling via `GraphErrorUtil`:

```kotlin
fun Response<*>?.getError(): List<GraphError>? {
    try {
        if (this != null) {
            val responseBody = errorBody()
            val message = responseBody?.string()
            if (responseBody != null && !message.isNullOrBlank()) {
                val graphErrors = message.getGraphQLError()
                if (graphErrors != null)
                    return graphErrors
            }
        }
    } catch (ex: Exception) {
        ex.printStackTrace()
    }
    return null
}
```

New code should use `GraphQLResponse`/`GraphQLResponseError` with the neutral factory instead.

## Alternative: Asset-Based Queries (legacy, `:compat`)

If you prefer runtime file discovery from `assets/` without code generation:

### 1. Add dependencies

```kotlin
dependencies {
    implementation("com.github.AniTrend.retrofit-graphql:runtime:{tag}")
    implementation("com.github.AniTrend.retrofit-graphql:api:{tag}")
    implementation("com.github.AniTrend.retrofit-graphql:annotations:{tag}")
    implementation("com.github.AniTrend.retrofit-graphql:compat:{tag}") // legacy GraphConverter/GraphContainer surface
}
```

### 2. Place `.graphql` files in assets

```
src/main/assets/graphql/queries/GetMarketPlaceApps.graphql
```

### 3. Annotate your Retrofit method

```kotlin
@POST("/graphql")
@GraphQuery("GetMarketPlaceApps")
suspend fun getMarketPlaceApps(
    @Body builder: QueryContainerBuilder,
): Response<GraphContainer<MarketPlaceListings>>
```

### 4. Build the request with QueryContainerBuilder

```kotlin
val builder = QueryContainerBuilder()
    .putVariable("first", 15)
    .putVariable("after", "some_cursor_id")

val response = service.getMarketPlaceApps(builder)
```

The `QueryContainerBuilder` is a holder for GraphQL variables, operation name, and persisted query extensions. It remains supported through `:compat` for projects that prefer manual construction, but it is deprecated.

## Further Reading

- [Code Generation](Codegen) — Full codegen DSL reference
- [Switching to Codegen](Codegen-Migration) — Migrating from asset-based to codegen
- [GraphQL File Uploads](Sample/GraphQL-File-Uploads) — Multipart upload patterns
- [Persisted Queries](Sample/Persisted-Queries) — APQ protocol setup
- [Migration Guide](Migration-Guide) — Migrating from `:library` to modular dependencies
- [Home](Home) — Project overview
