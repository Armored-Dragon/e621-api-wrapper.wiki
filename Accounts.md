**List** - Search for accounts.<br>
`e621.accountList({ account_id, level, can_approve_posts, can_upload_free, limit })`
* `Optional`:
   * `account_id`: The account ID of the user.
   * `level`: Filter by the level of the user.
   * `can_approve_posts`: Filter by users who can approve posts.
   * `can_upload_free`: Filter by users who can upload freely without a review.
   * `limit`: The maximum amount of search results to return.
***
**Get account** - Get a specific account from a username.<br>
`e621.getAccount(name)`
* `name`: The name of the account to retrieve. 