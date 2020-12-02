**List** - Search for tags. <br>
`e621.tagsList({ name_matches, category, order, hide_empty, has_wiki, has_artist, limit, page})`
* `Optional`:
   * `name_matches`: Filter pools based on their name.
   * `category`: Filter by the category of the tag.
   * `order`: Change the sort order based on "date", "count", or "name".
   * `hide_empty`: Hide tags with zero visible posts.
   * `has_wiki`: Show tags with, without, or independent of having a wiki page. Pass "true", "false", or "".
   * `has_artist`: Show tags that are or are not artists. Pass "true", "false", or "".
   * `limit`: Limit the maximum number of tags to request for. Maximum of 1000.
   * `page`: The page that will be returned.