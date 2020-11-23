# Basics
This page contains the basic how-tos of this wrapper.
Downloading the package, including the package on your project.

## Downloading
In your working directory, run the command: `npm install e621-api-wrapper`.

## Including
Typically for projects, you can include this wrapper in a single line:
```javascript
const e621 = new (require(`e621-api-wrapper`)).e621({ project_name, username, api_key, base_url });
```
Or alternatively, you can split it into two, easier to understand lines.
```javascript
const e621_api_wrapper = require(`e621-api-wrapper`);
const e621 = new e621_api_wrapper({ project_name, username, api_key, base_url });
```
To use an account, you can supply a `username` **and** `api_key`.
* `Options`:
   * `project_name`: The name of the project you are making. This is what will show up in the User-Agent.
   * `username`: (optional) The username of the account to sign in with.
   * `api_key`: (optional) The API key of the account to sign in with.
   * `base_url`: (optional) The base url to use. (Default: `https://e621.net`)