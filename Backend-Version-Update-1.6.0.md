## 1.5.0 → 1.6.0

# 🚀 Features
- **Video thumbnails support**: Added manual upload and auto-generation if not provided.
- **Referral verification**: Introduced new referral verification logic with validation and testing.
- **Post feed sorting**: Personalized post feed based on friends and followers.
- **Company account support**: Ability to register and manage company-type accounts.
- **User roles**: Added role assignment during registration and referral flow.
- **UserPreferences module**: Added model, mapper, builder, and full CRUD support.
- **Content View Preferences**: Implemented feature and API to store/view post preferences.
- **Postman integration**: Merged multiple collections and added support for 001/002/003 flow in Newman.
- **GraphQL schema improvements**: Added new types, migrations, and schema updates.
- **GQL Builder API**: New flexible API for GraphQL schema construction.
- **SQL migrations**: Added new fields, renamed existing ones, updated data types.
- **Local CI setup**: Introduced Dockerfile, Makefile, override and environment files.
- **Global constants config**.
- **WebM format support**.
- **Transaction history**.
- **GraphQL schema builder improvements**.
- **Increased file upload limits**.

# 🐛 Bug Fixes
- Fixed response code returned when there are no posts.
- Fixed GraphQL errors in referral verification.
- Resolved duplicate `UserInfo` creation on registration.
- Fixed invalid `user-info` GraphQL types and schema mismatches.
- Removed unused fee import and deprecated commission logic.
- Fixed bad validation logic in `contentFilterService`.
- Tag validation patterns.
- Base64 and MIME-type issues.
- Audio upload bugs for WebM/Ogg formats.

# 🧪 Tests & QA
- Added tests for:
  - List posts
  - Referral verification (incl. string edge-cases)
  - `forMe` filter
  - `UserPreferences`
  - Content View Preferences
- Postman collections updated and grouped (001/002/003).
- SQL change detection job added for CI notification system.

# 🧹 Refactoring
- Fixed 49+ PHPStan issues across services and mappers.
- Cleaned up UUID logic, response codes, and GraphQL parameter types.
- Renamed SQL fields and updated migration structure.
- Removed debug code and temporary fallback logic.
- Replaced all hardcoded validation limits with `ConstantsConfig` and resolved conflicts in constant files.

# 🔧 DevOps / CI / Infrastructure
- Added full support for local CI: Dockerfiles, Makefile, override configs.
- Combined and renamed Postman collections (001, 002, 003).
- Synced YAML and JSON files for CI / Newman compatibility.
- Removed legacy import scripts and renamed validation jobs.
- Improved Composer install stability.
- Updated staging URLs.
- Cleaned up Newman Discord notifications.


# GraphQL API Schema Changelog

| Change Type | Name / Details | File |
|-------------|----------------|------|
| **New Query** | `getTransactionHistory(type, direction, start_date, end_date, limit, offset, sort): TransactionResponse!` | admin_schema.graphl, schema.graphl |
| **New Query** | `postInteractions(getOnly, postOrCommentId, offset, limit): PostInteractionResponse` | admin_schema.graphl, schema.graphl |
| **New Mutation** | `updateUserPreferences(userPreferences: UserPreferencesInput): UserPreferencesResponse!` | admin_schema.graphl, schema.graphl |
| **New Mutation** | `verifyReferralString(referralString: String!): ReferralResponse!` | schemaguest.graphl |
| **New Enum** | `TokenMovementFilterType { TRANSACTION, AIRDROP, MINT, PAYMENT, BURN }` | admin_schema.graphl, schema.graphl |
| **New Enum** | `GetOnly { VIEW, LIKE, DISLIKE, COMMENTLIKE }` | admin_schema.graphl, schema.graphl |
| **New Enum** | `DirectionFilterType { INCOME, DEDUCTION }` | admin_schema.graphl, schema.graphl |
| **New Enum** | `SortFilterType { NEWEST, OLDEST }` | admin_schema.graphl, schema.graphl |
| **Enum Update** | `ContentFilterType` → added `MYGRANDMAHATES` | admin_schema.graphl, schema.graphl |
| **Enum Update** | `PostFilterType` → added `VIEWED` | admin_schema.graphl, schema.graphl |
| **Enum Update** | `PostSortType` → added `FOR_ME` | admin_schema.graphl, schema.graphl |
| **New Input** | `UserPreferencesInput { contentFilteringSeverityLevel: ContentFilterType }` | admin_schema.graphl, schema.graphl |
| **New Type** | `Transaction` | admin_schema.graphl, schema.graphl |
| **New Type** | `TransactionResponse { status, responseCode, affectedRows: [Transaction!] }` | admin_schema.graphl, schema.graphl |
| **New Type** | `UserPreferences` | admin_schema.graphl, schema.graphl |
| **New Type** | `UserPreferencesResponse { status, ResponseCode, affectedRows: UserPreferences }` | admin_schema.graphl, schema.graphl |
| **New Type** | `PostInteractionResponse { status, ResponseCode, affectedRows: [ProfileUser!] }` | admin_schema.graphl, schema.graphl |
| **New Type** | `ReferralResponse { status, ResponseCode, affectedRows: ReferralInfo }` | schemaguest.graphl |
| **New Type** | `ReferralInfo { uid, username, slug, img }` | schemaguest.graphl |
| **Refactor** | `Userinfo` → `BasicUserInfo` | admin_schema.graphl, schema.graphl |
| **Refactor** | `Userinforesponse` → `BasicUserInfoResponse` | admin_schema.graphl, schema.graphl |
| **Type Change** | `PostCommentsData.user` → `BasicUserInfo` | admin_schema.graphl |
| **Type Change** | `PostSubCommentsData.user` → `BasicUserInfo` | admin_schema.graphl |
| **Field Add** | `HelloResponse` → `companyAccountId: ID` | admin_schema.graphl, bridge_schema.graphl, schema.graphl, schemaguest.graphl |
| **Field Add** | `UserInfo` → `userPreferences: UserPreferences` | admin_schema.graphl, schema.graphl |
| **Input Change** | `RegistrationInput.referralUuid` → now **required** (`ID!`) | schemaguest.graphl |


# Database Changelog

| Change Type | Name / Details | File |
|-------------|----------------|------|
| **New Table** | `transactions` | 20250723000000_transactions_table.sql |
| **Column** | `transactionid UUID PRIMARY KEY` | 20250723000000_transactions_table.sql |
| **Column** | `transuniqueid UUID NOT NULL` | 20250723000000_transactions_table.sql |
| **Column** | `transactiontype VARCHAR(255) DEFAULT NULL` | 20250723000000_transactions_table.sql |
| **Column** | `senderid UUID DEFAULT NULL` → **FK** to `users(uid)` | 20250723000000_transactions_table.sql |
| **Column** | `recipientid UUID DEFAULT NULL` → **FK** to `users(uid)` | 20250723000000_transactions_table.sql |
| **Column** | `tokenamount VARCHAR(255) DEFAULT 0 NOT NULL` | 20250723000000_transactions_table.sql |
| **Column** | `transferaction VARCHAR(255) DEFAULT NULL` | 20250723000000_transactions_table.sql |
| **Column** | `message VARCHAR(255) DEFAULT NULL` | 20250723000000_transactions_table.sql |
| **Column** | `createdat TIMESTAMP WITHOUT TIME ZONE DEFAULT CURRENT_TIMESTAMP NOT NULL` | 20250723000000_transactions_table.sql |
| **Constraint** | `fk_senderid` → Foreign key to `users(uid)` | 20250723000000_transactions_table.sql |
| **Constraint** | `fk_recipientid` → Foreign key to `users(uid)` | 20250723000000_transactions_table.sql |
