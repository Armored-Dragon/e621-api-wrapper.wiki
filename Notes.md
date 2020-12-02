**List** - Search for a post.<br>
`e621.notesList({ body_matches, note_id, post_tags_match, creator_name, creator_id, is_active, limit })`
* `Optional`:
   * `body_matches`: The note's contents to match against.
   * `note_id`: Filter for notes based on ID.
   * `post_tags_match`: Filter for a single post.
   * `creator_name`: Filter by the creator name.
   * `creator_id`: Filter by the creator ID.
   * `is_active`: Filter by the "active" status of the note. Can be `true`, `false`, or `undefined`. Undefined will not return a filtered response.
   * `limit`: The maximum amount of search results to return. 
***
**Create** - Create a note.<br>
`e621.notesCreate(post_id, x, y, width, height, body)`
* `post_id`: The target post's ID.
* `x`: The x coordinate of the top left of the note in pixels, from the top left of the post.
* `y`: The y coordinate of the top left of the note in pixels, from the top left of the post.
* `width`: The width of the note.
* `height`: The height of the note.
* `body`: The contents of the note.
***
**Update** - Update a note.<br>
`e621.notesUpdate(note_id, x, y, width, height, body)`
* `note_id`: The target note's ID.
* `x`: The x coordinate of the top left of the note in pixels, from the top left of the post.
* `y`: The y coordinate of the top left of the note in pixels, from the top left of the post.
* `width`: The width of the note.
* `height`: The height of the note.
* `body`: The contents of the note.
***
**Delete** - Delete a note. <br>
`e621.notesDelete(note_id)`
* `note_id`: The target note's ID.
***
**Revert** - Revert a note to a previous version. <br>
`e621.notesRevert(note_id, version_id)`
* `note_id`: The target note's ID.
* `version_id`: The version ID of the note to revert to.