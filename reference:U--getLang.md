# Function `$U->getLang(string $string):string`
* since [Pb2.0Bfx0RCA](https://github.com/Case-Games/USOC/releases/tag/Pb2.0Bfx0RCA)
* returns `string`
* in file [`(root)`](./reference:(root))[`/includes`](./reference:(root):includes)[`/functions`](./reference:(root):includes:functions)[`/getLang.inc.php`](./reference:(root):includes:getLang.inc.php)

Returns a translated string. It always returns the string of the current language set in the `site.lang` setting. 

If the string isn't translated it returns the English string.

If the string can't be found it throws an exception.

It takes the string from `/lang/{language-code}.json`.

## Arguments
### `$string`
The name of the string.
## Return value
The translated string.
## Example
```PHP
$U->getString("errors.404");
```