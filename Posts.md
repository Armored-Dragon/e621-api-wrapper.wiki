**List** - Search for a post.<br>
`e621.postList({ tags, page, limit })`
* `Optional`:
   * `tags`: A space separated string of tags to include with your search.
   * `page`: The page to search. 
   * `limit`: The maximum amount of search results to return. 
***
**Create** - Create a post. <br>
`e621.postsCreate(file, tags, rating, source, { description, parent_id, md5_confirmation })`
* `file`: A URL or a file directory of a picture.
* `tags`: The tags to apply to the posts with upload.
* `rating`: The rating of the post. (e,q,s)
* `source`: A new line spaced string of source URLs to apply to the post with upload. 
* `Optional`: 
   * `description`: The description to apply to the post with upload. 
   * `parent_id`: The ID of the parent post to set to this post with upload. 
   * `md5_confirmation`: An MD5 hash of the file to supply with the upload for verification perpouses. 
      * This is done automatically when supplying `file` with a file directory.
***
**Vote** - Vote on a post. <br>
`e621.postsVote(post_id, score, { no_unvote })`
* `post_id`: The target post's ID to vote upon.
* `score`: The score to give the post. "up" or "down".
* `Optional`: 
   * `no_unvote`: Set to True to override any previous vote.
***
**Favorite** - Favorite a post. <br>
`e621.postsFavorite(post_id, {favorite})`
* `post_id`: The target post's ID to favorite.
* `Optional`: 
   * `favorite`: Set to `0` to remove the favorite.
***
**Update** - Update a post. <br>
`e621.postsUpdate(post_id, { tag_string_diff, source_diff, parent_id, description, rating, edit_reason, lock_rating, lock_notes })`
* `post_id`: The target post.
* `Optional`: 
   * `tag_string_diff`: A space separated list of tag changes.
   * `source_diff`: A newline separated list of tag changes.
   * `parent_id`: The id of the parent post.
   * `description`: The description of the post.
   * `rating`: The rating of the post.
   * `edit_reason`: The reason of the edit.
   * `lock_rating`: Lock the rating of the post.
   * `lock_notes`: Lock the notes on the post.