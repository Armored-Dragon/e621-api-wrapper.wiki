**List** - Search for pools. <br>
`e621.poolsList({ name_matches, id, description_matches, creator_name, creator_id, is_active, is_deleted, category, order, limit })`
* `Optional`:
   * `name_matches`: Filter pools based on their name.
   * `id`: Filter pools based on ID.
   * `description_matches`: Filter pools based on their description.
   * `creator_name`: Filter pools based on their creator name.
   * `creator_id`: Filter pools based on their creator ID.
   * `is_active`: Filter based on active status. Can be "true", "false", or "undefined".
   * `is_deleted`: Filter based on deletion status. Can be "true", "false", or "undefined".
   * `category`: Filter based on the category string name.
   * `order`: Change the order of the results.
   * `limit`: The maximum amount of search results to return.
***
**Create** - Create pools. <br>
`e621.poolsCreate(name, category, { description, is_locked })`
* `name`: The name of the pool. 
* `category`: The category of the pool.
* `Optional`: 
   * `description`: The description of the pool. 
   * `is_locked`: If the pool should be locked. 
***
**Update** - Update a pool. <br>
`e621.poolsUpdate(pool_id, { name, description, post_ids, is_active, category })`
* `pool_id`: The target pool's ID.
* `Optional`: 
   * `name`: The new name of the pool to set.
   * `description`: The new description of the pool.
   * `post_ids`: Space delimited list of post IDs in order of where they should be in the pool.
   * `is_active`: The new active status of the pool.
   * `category`: The new category of the pool.
***
**Revert** - Revert a pool. <br>
`e621.poolsRevert(pool_id, version_id)`
* `pool_id`: The target pool's ID.
* `version_id`: The version ID of the pool to revert to.