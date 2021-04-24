# Function `$U->editSetting(string $name, string $value):bool`
* since [Pb2.4Bfx0](https://github.com/Case-Games/USOC/releases/tag/Pb2.4Bfx0)
* returns `bool`
* in file [`(root)`](./reference:(root))[`/includes`](./reference:(root):includes)[`/functions`](./reference:(root):includes:functions)[`/editSetting.inc.php`](./reference:(root):includes:functions:editSetting.inc.php)

Changes the value of a setting. This function doesn't check the permission of the user or other things. This needs to be done before calling the function:
* Check if setting is blocked.
* Check if the currently logged in user has the permission `Backend` `Settings`.
* If the setting exists.

## Arguments
### `$name`
Name of the setting
### `$value`
New value.
## Return value
`True` if setting changing has succeeded and `False` if setting changing couldn't finish.

## Example
```PHP
$U->editSetting("site.name", "Test website");
```