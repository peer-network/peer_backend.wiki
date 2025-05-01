
# GraphQL Schema Update Log

## 1.2.0 → 1.3.0

---

## Guest Schema

### Mutation: `verifiedAccount` → `verifyAccount`

**Before:**
```graphql
verifiedAccount(userid: ID!): verifiedAccount!
```

**After:**
```graphql
verifyAccount(userid: ID!): verifyAccount!
```

---

### Mutations Added

```graphql
requestPasswordReset(email: String!): StandardResponse
resetPassword(token: String!, password: String!): StandardResponse
```

---

## User Schema

---

### Query: `searchuser` → `searchUser`

**Before:**
```graphql
searchuser(userid: ID, username: String, offset: Int, limit: Int): UserSearchResponse!
```

**After:**
```graphql
searchUser(userid: ID, username: String, offset: Int, limit: Int): UserListResponse!
```

---

### Query: `getallusers` → `listUsers`

**Before:**
```graphql
getallusers(offset: Int, limit: Int): UserSearchResponse!
```

**After:**
```graphql
listUsers(offset: Int, limit: Int): UserListResponse!
```

---

### Query: `profile` → `getProfile`

**Before:**
```graphql
profile(userid: ID, postLimit: Int): ProfileInfo!
```

**After:**
```graphql
getProfile(userid: ID, postLimit: Int): ProfileInfo!
```

---

### Query: `follows` → `listFollowRelations`

**Before:**
```graphql
follows(userid: ID, offset: Int, limit: Int): UserFollows!
```

**After:**
```graphql
listFollowRelations(userid: ID, offset: Int, limit: Int): FollowRelationsResponse!
```

---

### Query: `friends` → `listFriends`

**Before:**
```graphql
friends(offset: Int, limit: Int): UserFriends!
```

**After:**
```graphql
listFriends(offset: Int, limit: Int): UserFriendsResponse!
```

---

### Query: `blockedlist` → `listBlockedUsers`

**Before:**
```graphql
blockedlist(offset: Int, limit: Int): UserBlocked!
```

**After:**
```graphql
listBlockedUsers(offset: Int, limit: Int): BlockedUsersResponse!
```

---

### Query: `getallposts` → `listPosts`

**Argument Type Changes:**
- `filterBy`: `FilterType!` → `PostFilterType!`
- `IgnorList`: `IgnoredList` → `IgnoreOption`
- `sortBy`: `SortType` → `PostSortType`

**Before:**
```graphql
getallposts(filterBy: [FilterType!], IgnorList: IgnoredList, sortBy: SortType, userid: ID, postid: ID, title: String, tag: String, from: Date, to: Date, offset: Int, limit: Int, commentOffset: Int, commentLimit: Int): GetAllPostResponse!
```

**After:**
```graphql
listPosts(filterBy: [PostFilterType!], IgnorList: IgnoreOption, sortBy: PostSortType, userid: ID, postid: ID, title: String, tag: String, from: Date, to: Date, offset: Int, limit: Int, commentOffset: Int, commentLimit: Int): PostListResponse!
```

---

### Query: `parentcomments` → `listChildComments`

**Before:**
```graphql
parentcomments(parent: ID!, offset: Int, limit: Int): CommentResponse!
```

**After:**
```graphql
listChildComments(parent: ID!, offset: Int, limit: Int): CommentResponse!
```

---

### Query: `tags` → `listTags`

**Before:**
```graphql
tags(offset: Int, limit: Int): TagSearchResponse!
```

**After:**
```graphql
listTags(offset: Int, limit: Int): TagSearchResponse!
```

---

### Query: `tagsearch` → `searchTags`

**Before:**
```graphql
tagsearch(tagname: String!, offset: Int, limit: Int): TagSearchResponse!
```

**After:**
```graphql
searchTags(tagName: String!, offset: Int, limit: Int): TagSearchResponse!
```

---

### Query: `searchchat` → `getChat`

**Before:**
```graphql
searchchat(chatid: ID!, messageOffset: Int, messageLimit: Int): ChatResponse!
```

**After:**
```graphql
getChat(chatid: ID!, messageOffset: Int, messageLimit: Int): ChatResponse!
```

---

### Query: `readMessages` → `listChatMessages`

**Before:**
```graphql
readMessages(chatid: ID!, offset: Int, limit: Int): AddChatmessageResponse!
```

**After:**
```graphql
listChatMessages(chatid: ID!, offset: Int, limit: Int): AddChatmessageResponse!
```

---

### Mutation: `updateName` → `updateUsername`

**Before:**
```graphql
updateName(username: String!, password: String!): DefaultResponse!
```

**After:**
```graphql
updateUsername(username: String!, password: String!): DefaultResponse!
```

---

### Mutation: `updateMail` → `updateEmail`

**Before:**
```graphql
updateMail(email: String!, password: String!): DefaultResponse!
```

**After:**
```graphql
updateEmail(email: String!, password: String!): DefaultResponse!
```

---

### Mutation: `updateBiography` → `updateBio`

**Before:**
```graphql
updateBiography(biography: String!): DefaultResponse!
```

**After:**
```graphql
updateBio(biography: String!): DefaultResponse!
```

---

### Mutation: `updateProfilePicture` → `updateProfileImage`

**Before:**
```graphql
updateProfilePicture(img: String!): DefaultResponse!
```

**After:**
```graphql
updateProfileImage(img: String!): DefaultResponse!
```

---

### Mutation: `userFollow` → `toggleUserFollowStatus`

**Before:**
```graphql
userFollow(userid: ID!): setFollowUseresponse!
```

**After:**
```graphql
toggleUserFollowStatus(userid: ID!): FollowStatusResponse!
```

---

### Mutation: `userBlock` → `toggleBlockUserStatus`

**Before:**
```graphql
userBlock(userid: ID!): DefaultResponse!
```

**After:**
```graphql
toggleBlockUserStatus(userid: ID!): DefaultResponse!
```

---

### Mutation: `resolveActionPost` → `resolvePostAction`

**Enum Changed:** `ActionType` → `PostActionType`

**Before:**
```graphql
resolveActionPost(action: ActionType!, postid: ID!): DefaultResponse!
```

**After:**
```graphql
resolvePostAction(action: PostActionType!, postid: ID!): DefaultResponse!
```
