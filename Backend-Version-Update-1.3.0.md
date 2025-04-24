# GraphQL Schema Update Log

## 1.2.0 → 1.3.0

## Guest Schema Version 1.2.0 → Version 1.3.0

### Changes in the Schema

#### Added Fields to HelloResponse

**Type Modified:** type HelloResponse

**Change:** Added new fields `currentVersion: String` and `wikiLink: String`.

**Before:**
```graphql
type HelloResponse {
  currentuserid: ID
}
```

**After:**
```graphql
type HelloResponse {
  currentuserid: ID
  currentVersion: String
  wikiLink: String
}
```

### Impact:

Clients can now retrieve metadata such as currentVersion and wikiLink.


## User Schema Version 1.2.0 → Version 1.3.0

### Changes in the Schema

#### Updated getallposts Query Parameters

**Field Modified:** Query → getallposts

**Change:** Replaced `postOffset` and `postLimit` with `offset` and `limit`.

**Before:**
```graphql
getallposts(filterBy: [FilterType!], IgnorList: IgnoredList, sortBy: SortType, userid: ID, postid: ID, title: String, tag: String, from: Date, to: Date, postOffset: Int, postLimit: Int, commentOffset: Int, commentLimit: Int): GetAllPostResponse!
```

**After:**
```graphql
getallposts(filterBy: [FilterType!], IgnorList: IgnoredList, sortBy: SortType, userid: ID, postid: ID, title: String, tag: String, from: Date, to: Date, offset: Int, limit: Int, commentOffset: Int, commentLimit: Int): GetAllPostResponse!
```

### Impact:

Pagination params standardized to `offset` and `limit`. Clients using `postOffset`/`postLimit` must update requests.


#### Added Mutation resolveTransfer

**Type Modified:** Mutation

**Change:** Added new mutation `resolveTransfer(recipient: ID!, numberoftokens: Int!): DefaultResponse!`.

### Impact:

Clients can now invoke token transfers via GraphQL.


#### Added Fields to HelloResponse

**Type Modified:** HelloResponse

**Change:** Field `currentuserid` changed from `String` to `ID`. Added `currentVersion` and `wikiLink`.

**Before:**
```graphql
type HelloResponse {
  currentuserid: String
}
```

**After:**
```graphql
type HelloResponse {
  currentuserid: ID
  currentVersion: String
  wikiLink: String
}
```

### Impact:

Schema becomes more consistent (ID over String), and more metadata is exposed.


#### Added Field counter to AddChatmessageResponse

**Type Modified:** AddChatmessageResponse

**Change:** New field `counter: Int!` added.

**Before:**
```graphql
type AddChatmessageResponse {
  status: String!
  ResponseCode: String
  affectedRows: [Chatmessageinfo]
}
```

**After:**
```graphql
type AddChatmessageResponse {
  status: String!
  counter: Int!
  ResponseCode: String
  affectedRows: [Chatmessageinfo]
}
```

### Impact:

Clients can now get message count directly after chat message operations.
