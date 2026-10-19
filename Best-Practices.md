# HTTP
The GraphQL API for huslejenaevn.dk is served over HTTPS via a single endpoint which expresses the full set of capabilities of the service. This makes it easy to use tools such as [GraphiQL](https://github.com/graphql/graphiql), [Strawberry Shake](https://chillicream.com/docs/strawberryshake) and others.

# JSON
The GraphQL API for huslejenaevn.dk respond using JSON and supports use of compression with `Accept-Encoding` HTTP header. Both Gzip and Brotli are supported and we encourage clients to send the header:

```
Accept-Encoding: br, gzip
```

# Versioning
The GraphQL API for huslejenaevn.dk is not versioned and only returns the data that is explicitly requested, so new capabilities can be added via new types and new fields on those types without creating a breaking change.

# Nullability
Most fields in the GraphQL API for huslejenaevn.dk are nullable, and clients should be prepared to receive `null` for any field which is not marked as non-nullable in the schema. Identifiers such as `id` (`UUID!`) and enum fields such as `caseStatus` and `categoryOfRent` are non-nullable. Enum fields return `NOT_SET` when no value has been registered.

# Pagination
The GraphQL API for huslejenaevn.dk exposes specific query objects used for offset-based paging with the arguments `skip` and `take`. See [[Queries]].