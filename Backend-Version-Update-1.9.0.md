### GraphQL: Queries
- Add listUsersV2(contentFilterBy, userid, username, offset, limit) (src/Graphql/schema/schema.graphql).
- Add ads queries: listAdvertisementPosts(...), advertisementHistory(...) (src/Graphql/schema/schema.graphql).
- Deprecate searchUser(...) in favor of listUsersV2 (src/Graphql/schema/schema.graphql).
- Deprecate listUsers(...) in favor of listUsersV2 (src/Graphql/schema/schema.graphql).
### GraphQL: Mutations
- Add resolveTransferV2(recipient, numberoftokens: Decimal!, message?: String) (src/Graphql/schema/schema.graphql, src/GraphQLSchemaBuilder.php).
- Deprecate resolveTransfer(recipient, numberoftokens: Int!) (src/Graphql/schema/schema.graphql).
### GraphQL: Types/Fields
- Deprecate response fields in favor of meta.*:
status and ResponseCode deprecated across multiple responses (src/Graphql/schema/types/response.graphql).
- Deprecate ProfileInfo.postLimit (“use listPosts with userid”) (src/Graphql/schema/schema.graphql).
- Deprecate Profile media list fields:
imageposts, textposts, videoposts, audioposts (“use listPosts by userid”) (src/Graphql/schema/types/types.graphql).
- Add types to support new features: ads rows, interaction metrics, transfer tokens, logs, transactions, etc. (src/Graphql/schema/types/types.graphql).
- Add/adjust enums/inputs/scalars to support moderation, ads, and decimal tokens (src/Graphql/schema/types/{enums,inputs,scalars}.graphql).
### Auth/Errors
- Return 401 on invalid access tokens for API requests (behavioral change; see src/Handler/GraphQLHandler.php and response codes config).
### REST
- Add GET /health endpoint for liveness checks (src/config/routes.php).
- Stricter request validation: invalid/missing GraphQL query returns 400 with user‑friendly message (src/Handler/GraphQLHandler.php, src/config/backend-config-for-editing/response-codes-editable.json).