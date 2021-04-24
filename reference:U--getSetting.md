# Function `$U->getSetting($name):string`
* since [Pb2.0Bfx0RCA](https://github.com/Case-Games/USOC/releases/tag/Pb2.0Bfx0RCA)
* returns `string`
* in file [`(root)`](./reference:(root))[`/includes`](./reference:(root):includes)[`/functions`](./reference:(root):includes:functions)[`/getSetting.inc.php`](./reference:(root):includes:functions:getSetting.inc.php)

Returns a setting value from the settings database table.

## Arguments
### `$name`
Name of the setting
## Return value
The value from the database.

## Example
```PHP
$U->getSetting("site.name");
```