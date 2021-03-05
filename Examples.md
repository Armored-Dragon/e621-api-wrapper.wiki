## Including 

```js
const e621_api_wrapper = require(`e621-api-wrapper`);
const e621 = new e621_api_wrapper('Post Auto Updater', { 'My_username_string', 'api_key_string' });
```
This will set up the `e621` constant with everything it needs to preform it's tasks.
This wrapper will automatically supply the requests with the header 'Post Auto Updater/(by Armored Dragon)'. 

## List Posts
```js
(async() => {
	const e621_post_list = await e621.postsList({limit: 3, tags: 'eevee rating:s'})
	console.log(e621_post_list);
})()
```
This will list posts with the tags `eevee` and `rating:s` and it will `limit` the returned posts to `3`.
