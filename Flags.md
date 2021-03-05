**List** - Search for flag(s).<br>
`e621.postFlagList({ creator_id, post_id, creator_name })`
* `Optional`:
   * `creator_id`: Filter based on the creator ID.
   * `post_id`: Filter based on the post ID.
   * `limit`: The maximum amount of search results to return. 
***
**Create** - Create a flag.<br>
`e621.postFlagCreate(post_id, reason_name, { parent_id })`
* `post_id`: The ID of the post to create a flag for.
* `reason_name`: One of "dnp_artist", "pay_content", "trace", "previously_deleted", "real_porn", "corrupt", "inferior", or "user".
* `Optional`:
   * `parent_id`: _Only required_ when `reason_name` equals "inferior".

reason_name option description:
* `dnp_artist`: This post belongs to an artist on the Do Not Post list.
* `pay_content`: This post is from a commercial site.
* `trace`: This post is a trace of another post.
* `previously_deleted`: This post was deleted previously for another reason.
* `real_porn`: This post contains real pornography.
* `corrupt`: This post contains media that is corrupt.
* `inferior`: This post is an inferior version of another post. (You must supply a `parent_id`)
* `user`: I am the uploader and I uploaded this file/media by mistake.