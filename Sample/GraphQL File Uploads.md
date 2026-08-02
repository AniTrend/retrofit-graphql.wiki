# GraphQL File Uploads

The sample app demonstrates file uploads using the [multipart request specification](https://github.com/jaydenseric/graphql-multipart-request-spec). This is not the only way to achieve file uploads, but it showcases a concept for how this should work.

## The Multipart Payload

A GraphQL multipart upload body has three parts:

- `operations` — the GraphQL request (document, operation name, variables) as JSON
- `map` — a JSON object mapping each file form field name to the variable path it fills, e.g. `{"upload_file": ["variables.upload"]}`
- the file part itself, named as referenced in the map (e.g. `upload_file`)

## Sample App Flow (legacy bucket endpoint)

The sample app keeps the upload mutation on the legacy `GraphConverter` flow (`:compat`) because the upload mutation targets the separate bucket schema, which is excluded from codegen. The GitHub API endpoints use the backend-neutral `GraphQLConverterFactory` + `KotlinxGraphQLTransportCodec` path; the bucket endpoints keep the legacy `GraphConverter`/`GraphContainer` flow.

### 1. Wire the Retrofit instance

Register a `RequestBodyPassThroughConverterFactory` **before** the GraphQL converter so that `MultipartBody` and `RequestBody` instances bypass GraphQL conversion:

```kotlin
// Legacy (deprecated, :compat) bucket endpoint in the sample app
val graphQLJson = KotlinxGraphQLJson(
    Json { ignoreUnknownKeys = true; encodeDefaults = false }
)

val retrofit = Retrofit.Builder()
    .addConverterFactory(RequestBodyPassThroughConverterFactory)
    .addConverterFactory(
        GraphConverter.create(
            context = context,
            json = graphQLJson,
            registry = registry,
        )
    )
    .baseUrl(baseUrl)
    .build()
```

The same passthrough factory is registered before the converter on the backend-neutral path (`GraphQLConverterFactory.create(codec = ...)`); the sample registers it on both Retrofit instances.

### 2. Create the upload request

The upload operation object provides the document text and operation name. The sample app maintains the bucket operation manually (`UploadToStorageBucket`) because it is excluded from codegen; generated operation objects have the same shape and also expose a `.request(...)` factory:

```kotlin
val request = UploadToStorageBucket.request(upload = filePath)
// Sample app (legacy, :compat): returns GraphQLRequest<UploadToStorageBucketVariables>
// Codegen path: generated .request(...) factories return GraphQLOperationRequest<TVariables>
```

### 3. Build the multipart body

`UploadMutationHelper.createMultiPartBody(gson)` (sample app) builds the three parts. Gson is used directly for the JSON parts because the operations payload is constructed from `GraphQLRequest` objects whose `extensions` may contain `@Transient` fields, and because the multipart body is assembled outside the Retrofit converter chain:

```kotlin
// operations part: the request with variables.upload replaced by the file
// form field name, serialized with Gson
val operations = request.copy(
    variables = requireNotNull(request.variables).copy(upload = "upload_file")
)
val operationsJson = gson.toJson(operations)

// map part: maps the file form field to the variable path
val mapJson = gson.toJson(mapOf("upload_file" to listOf("variables.upload")))

val multipartBody = MultipartBody.Builder()
    .setType(MultipartBody.FORM)
    // jsonMediaType = "application/json".toMediaTypeOrNull()
    .addFormDataPart("operations", null, operationsJson.toRequestBody(jsonMediaType))
    .addFormDataPart("map", null, mapJson.toRequestBody(jsonMediaType))
    // imageMediaType = "image/webp".toMediaTypeOrNull() in the sample
    .addPart(
        MultipartBody.Part.createFormData(
            "upload_file", file.name, file.asRequestBody(imageMediaType)
        )
    )
    .build()
```

The Retrofit endpoint accepts the prebuilt body directly; the passthrough factory ensures it is not re-serialized:

```kotlin
// Legacy (deprecated, :compat) bucket endpoint
@POST("graphql")
suspend fun uploadToStorageBucket(
    @Body body: MultipartBody,
): Response<GraphContainer<UploadResult>>
```

On the codegen/neutral path the endpoint is declared with the neutral contracts instead (`GraphQLOperationRequest<TVariables>` body, `GraphQLResponse<T>` return), and the multipart mechanics are unchanged.

### 4. Content-Type handling

Use an OkHttp interceptor that only injects a content type when the body has none set. This ensures multipart requests keep their `multipart/form-data` content type while ordinary GraphQL requests get `application/graphql` (the sample uses `GraphConverter.MIME_TYPE`):

```kotlin
class GraphClientInterceptor : Interceptor {
    override fun intercept(chain: Interceptor.Chain): Response {
        val request = chain.request()
        val body = request.body
        val contentType = body?.contentType()
        val newRequest = if (contentType == null) {
            request.newBuilder()
                .header("Content-Type", "application/graphql")
                .build()
        } else {
            request
        }
        return chain.proceed(newRequest)
    }
}
```

### 5. R8

The Gson upload path requires two app-owned keep rules (`GraphQLRequest` and `UploadToStorageBucketVariables`). See [R8 / ProGuard](R8-ProGuard) for details.

## Server Setup

Big thanks to [Youssef Habri](https://github.com/youssefhabri) for building a development [graphql-file-upload](https://github.com/youssefhabri/graphql-file-upload), that implements the spec mentioned above at short notice. Please visit the repository and use the provided docker instructions to set up the server.

## Further Reading

- [Code Generation](Codegen) — Full codegen reference
- [Getting Started](Sample/Getting-Started) — Quick start guide
- [Switching to Codegen](Codegen-Migration) — Migrating from asset-based workflow
- [Migration Guide](Migration-Guide) — Legacy `:compat` vs backend-neutral converter paths
