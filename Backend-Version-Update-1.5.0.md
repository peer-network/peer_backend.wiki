[Markdown Live Preview](https://markdownlivepreview.com/)
[Reset](https://markdownlivepreview.com/#)
[Copy](https://markdownlivepreview.com/#)

1234567891011121314151617181920212223242526272829303132333435363738394041
# GraphQL Schema Update Log

## 1.4.0 → 1.5.0

---

## Guest Schema Version 1.4.0 → Version 1.5.0

### Changes in the Schema


GraphQL Schema Update Log
1.4.0 → 1.5.0
Guest Schema Version 1.4.0 → Version 1.5.0
Changes in the Schema
Modified Mutation: verifyAccount
Change: Return type changed from custom type verifyAccount to DefaultResponse.

Before:

verifyAccount(userid: ID!): verifyAccount!
After:

verifyAccount(userid: ID!): DefaultResponse!
Modified Mutation: requestPasswordReset
Change: Return type changed from StandardResponse to DefaultResponse!.

Before:

requestPasswordReset(email: String!): StandardResponse
After:

requestPasswordReset(email: String!): DefaultResponse!
Modified Mutation: resetPassword
Change: Return type changed from StandardResponse to DefaultResponse.

Before:

resetPassword(token: String!, password: String!): StandardResponse
After:

resetPassword(token: String!, password: String!): DefaultResponse
Modified Mutation: contactus
Change: Return type changed from StandardResponse! to ContactusResponse!.

Before:

contactus(name: String!, email: String!, message: String!): StandardResponse!
After:

contactus(name: String!, email: String!, message: String!): ContactusResponse!
Added Type: ContactusResponsePayload
type ContactusResponsePayload {
  msgid: Decimal,
  email: String,
  name: String,
  message: String,
  ip: String,
  createdat: String
}
Modified Type: ContactusResponse
Change: Field affectedRows changed from type JSON to ContactusResponsePayload.

Before:

type StandardResponse {
  status: String!
  ResponseCode: String
  affectedRows: JSON
}
After:

type ContactusResponse {
  status: String!
  ResponseCode: String
  affectedRows: ContactusResponsePayload
}
Added Input Field: referralUuid to RegistrationInput
Before:

input RegistrationInput {
  email: String!
  password: String!
  username: String!
  pkey: String
}
After:

input RegistrationInput {
  email: String!
  password: String!
  username: String!
  pkey: String
  referralUuid: ID
}
User Schema Version 1.4.0 → Version 1.5.0
Changes in the Schema
Added Queries
getReferralInfo: ReferralInfoResponse!
referralList(offset: Int, limit: Int): ReferralListResponse!
getActionPrices: GetActionPricesResponse!
Modified Query: listTodaysInteractions
Change: Return type changed from StandardResponse! to ListTodaysInteractionsResponse!.

Before:

listTodaysInteractions: StandardResponse!
After:

listTodaysInteractions: ListTodaysInteractionsResponse!
Modified Field in Type: Post
Field Modified: tags

Change: From custom scalar TagList! to list of strings [String]!.

Before:

tags: TagList!
After:

tags: [String]!
Added Types
type ListTodaysInteractionsResponse {
  status: String!
  ResponseCode: String
  affectedRows: TodaysInteractionsData
}

type TodaysInteractionsData {
  totalInteractions: Decimal
  totalScore: Decimal
  totalDetails: TodaysInteractionsDetailsData
}

type TodaysInteractionsDetailsData {
  views: Decimal
  likes: Decimal
  dislikes: Decimal
  comments: Decimal
  viewsScore: Decimal
  likesScore: Decimal
  dislikesScore: Decimal
  commentsScore: Decimal
}

type GemstersResponse {
  status: String!
  counter: Int!
  ResponseCode: String
  affectedRows: GemstersData
}

type GemstersData {
  winStatus: WinStatus
  userStatus: [GemstersUserStatus]
}

type WinStatus {
  totalGems: Decimal
  gemsintoken: Decimal
  bestatigung: Decimal
}

type GemstersUserStatus {
  userid: ID
  gems: Decimal
  tokens: Decimal
  percentage: Decimal
  details: [GemstersUserStatusDetails]
}

type GemstersUserStatusDetails {
  gemid: ID
  userid: ID
  postid: ID
  fromid: ID
  gems: Decimal
  numbers: Decimal
  whereby: Decimal
  createdat: Date
}

type GemsterResponse {
  status: String!
  ResponseCode: String
  affectedRows: DailyGemStatusData
}

type LiquidityPoolResponse {
  status: String!
  counter: Int!
  ResponseCode: String
  affectedRows: LiquidityPoolData
}

type LiquidityPoolData {
  overallTotalNumbers: Decimal
  overallTotalNumbersq: Decimal
  posts: [LiquidityPoolPostData]
}

type LiquidityPoolPostData {
  postid: ID
  totalNumbers: Decimal
  totalNumbersq: Decimal
  transactionCount: Decimal
}

type TestingPoolResponse {
  status: String!
  counter: Int!
  ResponseCode: String
  affectedRows: LiquidityPoolData
}

type PostCommentsResponse {
  status: String!
  counter: Int!
  ResponseCode: String
  affectedRows: [PostCommentsData]
}

type PostCommentsData {
  commentid: ID
  userid: ID
  postid: ID
  parentid: ID
  content: String
  createdat: Date
  amountlikes: Decimal
  isliked: Boolean
  user: Userinfo
  subcomments: [PostSubCommentsData]
}

type PostSubCommentsData {
  commentid: ID
  userid: ID
  postid: ID
  parentid: ID
  content: String
  createdat: Date
  amountlikes: Decimal
  amountreplies: Decimal
  isliked: Boolean
  user: Userinfo
}

type PercentBeforeTransactionResponse {
  status: String!
  ResponseCode: String
  affectedRows: PercentBeforeTransactionData
}

type PercentBeforeTransactionData {
  inviterId: ID
  tosend: Decimal
  percentTransferred: Decimal
}

type RefreshMarketCapResponse {
  status: String!
  ResponseCode: String
  affectedRows: RefreshMarketCapData
}

type RefreshMarketCapData {
  NumberOfTokens: Decimal
  NumberOfGems: Decimal
  coverage: Decimal
  TokenPrice: Decimal
  GemsPrice: Decimal
}

type DailyGemStatusResponse {
  status: String!
  ResponseCode: String
  affectedRows: DailyGemStatusData
}

type DailyGemStatusData {
  d0: Decimal
  d1: Decimal
  d2: Decimal
  d3: Decimal
  d4: Decimal
  d5: Decimal
  w0: Decimal
  m0: Decimal
  y0: Decimal
}

type DailyGemsResultsResponse {
  status: String!
  ResponseCode: String
  affectedRows: DailyGemsResultsData
}

type DailyGemsResultsData {
  data: [DailyGemsResultsUserData]
  totalGems: Decimal
}

type DailyGemsResultsUserData {
  userid: ID
  pkey: ID
  gems: Decimal
}

type ReferralInfoResponse {
  status: String
  ResponseCode: String
  referralUuid: ID
  referralLink: String
}

type ReferralListResponse {
  status: String!
  counter: Int!
  ResponseCode: String!
  affectedRows: ReferralUsers!
}

type ReferralUsers {
  invitedBy: ProfileUser
  iInvited: [ProfileUser!]!
}

type ActionPriceResult {
  postPrice: Float!
  likePrice: Float!
  dislikePrice: Float!
  commentPrice: Float!
}

type GetActionPricesResponse {
  status: String!
  ResponseCode: String!
  affectedRows: ActionPriceResult!
}