# Function `userHasPermission(string $module, string $submodule = "", string $subsubmodule = "", bool $debug = False):bool`
* since [Pb2.5Bfx0](https://github.com/Case-Games/USOC/releases/tag/Pb2.5Bfx0)
* returns `bool`
* in file [`(root)`](./reference:(root))[`/includes`](./reference:(root):includes)[`/functions`](./reference:(root):includes:functions)[`/userHasPermission.inc.php`](./reference:(root):includes:functions:userHasPermission.inc.php)

Queries if the currently logged in user has a permission to do something. More information for the permission system can be found [[here|reference:permission system]].

## Arguments
### `$module`
Name of the module.
### `$submodule`
* Optional
Name of the submodule.
### `$subsubmodule`
* Optional
Name of the subsubmodule.
## Return value
`True` if the user has the permission and `False` if not.

## Example
```PHP
$U->userHasPermission("Login","Login","2FA"); // True
```