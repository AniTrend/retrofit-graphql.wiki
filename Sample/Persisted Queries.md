# Automatic Persisted Queries

## Backend-Neutral Path (new)

When using the codegen plugin with `generateHashes = true` (the default), SHA-256 hashes are generated as constants in `GraphQLHashes`. Generated `.request(...)` factories return the neutral `GraphQLOperationRequest<TVariables>`; attach the persisted query extension with `withPersistedQuery(...)`:

```kotlin
val request = GetMarketPlaceApps.request(first = 15, after = null)
    .withPersistedQuery(sha256Hash = GraphQLHashes.GetMarketPlaceApps)
```

`GraphQLOperationRequest.withPersistedQuery(sha256Hash, version = 1)` returns a new request whose `extensions` carry the Apollo protocol shape (`extensions.persistedQuery = { version, sha256Hash }`) as a `GraphQLValue.ObjectValue`, so every `GraphQLTransportCodec` implementation serializes it without reflection and without extra R8 keep rules.

The library does not perform the APQ negotiation itself: due to the declarative nature of Retrofit services and because the details of the protocol can differ depending on the backend, it would not make sense for the library to do the negotiation under the hood. Therefore it requires some setup on your part. For APQ negotiation, send a GET request with the hash first; if the server responds with `PersistedQueryNotFound`, fall back to the full POST request with the document body.

On the legacy typed kotlinx request path (`:compat`), `GraphQLRequest.withPersistedQuery()` also works: `GraphQLRequest.extensions` remains `@Transient`, but `KotlinxGraphQLJson.encode()` merges supported extension values, including `PersistedQuery`, into the outgoing JSON.

## Asset-Based Approach (legacy, `:compat`)

The asset-based flow predates codegen and ships from the deprecated modules (`:compat` for the URL parameter types and `:android-assets` for the hash calculator). Persisted queries allows clients to use HTTP GET instead of HTTP POST, making it easier to cache in a CDN (which might not allow caching of HTTP POST). The automated part is that the protocol allows clients to register new query id:s on the fly, so they do not have to be known by the server beforehand.

Apollo outlines the protocol in a blog post: [Improve GraphQL Performance with Automatic Persisted Queries](https://blog.apollographql.com/improve-graphql-performance-with-automatic-persisted-queries-c31d27b8e6ea). And the exact protocol can be found here: [Persisted Query support with Apollo Link](https://github.com/apollographql/apollo-link-persisted-queries)

### Implementation (Asset-Based, legacy)

Since one query potentially requires two web requests, there will also be two methods in the Retrofit service declaration:

```kotlin
@GET("graphql")
@Headers("Content-Type: application/json")
fun getTrendingPersistedQuery(
    @Query("extensions") extensions: String,
    @Query("operationName") operationName: String,
    @Query("variables") variables: String,
): Call<GraphContainer<TrendingFeed>>

@POST("graphql")
@GraphQuery("Trending")
@Headers("Content-Type: application/json")
fun getTrending(@Body queryContainerBuilder: QueryContainerBuilder): Call<GraphContainer<TrendingFeed>>
```

Additionally, the protocol relies on the client sending a SHA256 hash calculated from the query. Only the contents of the query, not the whole web request body. You can use the `PersistedQueryHashCalculator` for this (deprecated, `:android-assets`).

```kotlin
private fun persistedQueryRequest() {
    val queryName = "Trending"
    val persistedQueryHashCalculator = PersistedQueryHashCalculator(context?.applicationContext)
    val queryContainerBuilder = QueryContainerBuilder()
        .setOperationName(queryName)
        .putVariable("type", feedType)
        .putPersistedQueryHash(persistedQueryHashCalculator.getOrCreateAPQHash(queryName).orEmpty())

    val container = queryContainerBuilder.build()
    val queryParameters: PersistedQueryUrlParameters =
        PersistedQueryUrlParameterBuilder(container, Gson()).build()

    val indexModel = WebFactory.getInstance(context)
        .createService(IndexModel::class.java)

    val persistedQueryRequest = indexModel.getTrendingUsingPersistedQuery(
        queryParameters.extensions,
        queryParameters.operationName,
        queryParameters.variables,
    )
    val fallbackRequest = indexModel.getTrending(queryContainerBuilder)

    doPersistedQueryNegotiation(
        persistedQueryRequest,
        fallbackRequest,
        result = { trendingFeed: TrendingFeed? ->
            // do something with TrendingFeed
        },
        error = { error: Throwable? ->
            // handle error
        },
    )
}
```

Assuming that you use `retrofit2.Call` as your way of performing asynchronous web requests using Retrofit, an implementation of the negotiation part could look as such:

```kotlin
private fun <T> doPersistedQueryNegotiation(
    request: Call<GraphContainer<T>>,
    fallbackRequest: Call<GraphContainer<T>>,
    result: (T?) -> Unit,
    error: (Throwable?) -> Unit,
) {
    request.enqueue(object : retrofit2.Callback<GraphContainer<T>> {
        override fun onResponse(call: Call<GraphContainer<T>>, response: Response<GraphContainer<T>>) {
            if (shouldUseFallbackRequest(response.body())) {
                // using fallback request
                fallbackRequest.enqueue(object : retrofit2.Callback<GraphContainer<T>> {
                    override fun onResponse(
                        call: Call<GraphContainer<T>>,
                        response: Response<GraphContainer<T>>,
                    ) {
                        // persisted Query successfully registered
                        handleResponse(response, result, error)
                    }

                    override fun onFailure(call: Call<GraphContainer<T>>, t: Throwable) {
                        error.invoke(t)
                    }
                })
            } else {
                // persisted Query responded successfully
                handleResponse(response, result, error)
            }
        }

        override fun onFailure(call: Call<GraphContainer<T>>, t: Throwable) {
            // Error during initial persisted query request
            error.invoke(t)
        }
    })
}

private fun <T> shouldUseFallbackRequest(graphContainer: GraphContainer<T>?): Boolean {
    if (graphContainer!!.errors != null) {
        for ((message) in graphContainer.errors!!) {
            if (PersistedQueryErrors.APQ_QUERY_NOT_FOUND_ERROR.equals(message!!, ignoreCase = true)) {
                // Persisted query not found
                return true
            } else if (PersistedQueryErrors.APQ_NOT_SUPPORTED_ERROR.equals(message, ignoreCase = true)) {
                // Persisted query not supported
                return true
            }
        }
    }
    return false
}

private fun <T> handleResponse(
    response: Response<GraphContainer<T>>,
    result: (T?) -> Unit,
    error: (Throwable?) -> Unit,
) {
    if (response.isSuccessful && response.body()?.errors.isNullOrEmpty()) {
        result.invoke(response.body()?.data)
    } else {
        error.invoke(HttpException(response))
    }
}
```

## Further Reading

- [Code Generation](Codegen) — Full codegen reference
- [Getting Started](Sample/Getting-Started) — Quick start guide
- [Migration Guide](Migration-Guide) — Legacy `:compat` vs backend-neutral converter paths
