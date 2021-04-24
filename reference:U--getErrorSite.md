# Function `$U->getErrorSite($error):string`
* since [Pb2.0Bfx0](https://github.com/Case-Games/USOC/releases/tag/Pb2.0Bfx0)
* returns `bool`
* in file [`(root)`](./reference:(root))[`/includes`](./reference:(root):includes)[`/functions`](./reference:(root):includes:functions)[`/getErrorSite.inc.php`](./reference:(root):includes:functions:getErrorSite.inc.php)

Returns the HTML code for an HTTP error. Please note it must be one of the errors with an error page mentioned in [[reference:HTTP errors]].

This function is used to display errors on requests  to `error?E={Code}`.

## Arguments
### `$error`
The error code.
## Return value
The HTML code of the requested error page.

## Example
```PHP
$U->getErrorSIte("404");
```