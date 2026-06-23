# GraphQL File Uploads

The sample app demonstrates file uploads using the [multipart request specification](https://github.com/jaydenseric/graphql-multipart-request-spec). This is not the only way to achieve file uploads, but it showcases a concept for how this should work.

## Codegen Approach (Recommended)

When using the codegen plugin, file uploads use generated operation metadata and a `RequestBodyPassThroughConverterFactory` to bypass GraphQL conversion for multipart bodies.

### 1. Register a passthrough converter

Register a `RequestBodyPassThroughConverterFactory` **before** the `GraphConverter` so that `MultipartBody` and `RequestBody` instances bypass GraphQL conversion:

```kotlin
val retrofit = Retrofit.Builder()
    .addConverterFactory(RequestBodyPassThroughConverterFactory())
    .addConverterFactory(GraphConverter.create(context, registry = GeneratedGraphQLRegistry))
    .baseUrl(baseUrl)
    .build()
```

### 2. Use generated operation metadata

The generated operation object provides the document text and operation name for the upload mutation:

```kotlin
val request = UploadToStorageBucket.request(upload = filePath)
// Returns GraphQLRequest<UploadToStorageBucketVariables>

// Build MultipartBody from the GraphQLRequest fields
val multipartBody = MultipartBody.Builder()
    .setType(MultipartBody.FORM)
    .addFormDataPart("operations", request.toJson())
    .addFormDataPart("map", """{"0": ["variables.upload"]}""")
    .addFormDataPart("0", filename, fileRequestBody)
    .build()
```

### 3. Content-Type handling

Use an OkHttp interceptor that only injects `Content-Type: application/graphql` when the body has no content type set. This ensures multipart requests keep their `multipart/form-data` content type:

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

## Server Setup

Big thanks to [Youssef Habri](https://github.com/youssefhabri) for building a development [graphql-file-upload](https://github.com/youssefhabri/graphql-file-upload), that implements the spec mentioned above at short notice. Please visit the repository and use the provided docker instructions to set up the server.

## Further Reading

- [Code Generation](Codegen) — Full codegen reference
- [Getting Started](Getting-Started) — Quick start guide
- [Switching to Codegen](Codegen-Migration) — Migrating from asset-based workflow
