# rattle-openapi

Pure-Rattle **OpenAPI v3.1.0** specification builder, structural linter, and runtime HTTP contract router & JSON Schema 2020-12 request validator.

## Highlights
- **OpenAPI 3.1.0 Builder**: Programmatically constructs `openapi: "3.1.0"` documents (`info`, `servers`, templated `paths`, `parameters`, `requestBody`, `responses`, `components/schemas`, and `components/securitySchemes`).
- **Static Linter (`lint`)**: Detects duplicate `operationId`s, undeclared `{path}` template parameters, non-required path parameters, and broken `#/components/schemas/...` `$ref`s.
- **Runtime Contract Router (`OpenApiRouter`)**: Matches templated URLs (`/api/v1/markets/{market_id}`), extracts path/query/header parameters with primitive type checking, and validates JSON request bodies against compiled `rattle-jsonschema` schemas.

## License
Apache-2.0
