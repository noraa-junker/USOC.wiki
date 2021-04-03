# Function `$U->getErrorSite($error):string`
* since [Pb2.0Bfx0](https://github.com/Case-Games/USOC/releases/tag/Pb2.0Bfx0)
* returns `bool`
* in file [`/includes/getErrorSite.inc.php`](https://github.com/Case-Games/USOC/blob/master/includes/getErrorSite.inc.php)

Returns the HTML code for an HTTP error. Please note it must be one of the errors with an error page mentioned in [[reference:HTTP errors]].

This function is used to display errors on rerquests  to `error?E={Code}`.

## Argumets
### `$error`
The error code.
## Return value
The HTML code

## Example
```PHP
$U->getErrorSIte("404");
```