## 1.5.0 → 1.6.0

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
